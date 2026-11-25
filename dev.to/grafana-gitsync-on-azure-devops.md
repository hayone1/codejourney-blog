---
title: 'Grafana GitSync on Azure DevOps'
published: true
description: How to take full advantage of Grafana Git Sync in Azure DevOps.
tags: 'azuredevops, monitoring, observability, kubernetes'
cover_image: 'https://raw.githubusercontent.com/hayone1/codejourney-blog/main/public/images/covers/grafana-gitsync-on-azure-devops.png'
canonical_url: 'https://codejourney.io/blog/grafana-gitsync-on-azure-devops'
id: XXX
date: '2026-11-24T02:27:20Z'
---

Grafana's Git Sync feature lets you sync your dashboards as JSON/YAML files in Git and manage them as code. This brings the auditability and automation goodies of Git with the added benefit of bi-directional synchronization.<br>
You also get enhanced integrations features like automated pull request comments with dashboard preview for specific Git providers such as GitHub, GitLab and Bitbucket.

Any provider that's not directly supported is meant to use [pure git](https://grafana.com/docs/grafana-cloud/learn-and-build/as-code/git-sync/usage-limits/#the-pure-git-repository-type) which offers Git over HTTPS, with no provider-specific logic. Seeing as there is no specific support for Azure DevOps, pure git seems like the obvious way out until you realize that pure git only supports Smart HTTP protocol v2 while Azure DevOps only uses v1.

Fear not though, we will explore a neat solution to this dilemma.

{% details TL;DR %}

The 2 solutions to combine are [git-v2-azuredevops-proxy](https://artifacthub.io/packages/helm/git-v2-azuredevops-proxy/git-v2-azuredevops-proxy) and [Grafana Git Sync PR Preview](https://marketplace.visualstudio.com/items?itemName=hayone1.grafana-git-sync-preview).

1. Install the [proxy](https://artifacthub.io/packages/helm/git-v2-azuredevops-proxy/git-v2-azuredevops-proxy) with Helm next to Grafana, pointing it at your Azure DevOps repository.
2. Whitelist the proxy's in-cluster address in grafana, and configure a pure git repository in grafana that points at this address.
3. Install the [PR Preview extension](https://marketplace.visualstudio.com/items?itemName=hayone1.grafana-git-sync-preview) in Azure DevOps, and add its task to a pipeline that runs as build validation on your pull requests.

{% enddetails %}

## Azure DevOps Proxy

Azure DevOps Proxy ([git-v2-azuredevops-proxy](https://github.com/Dominik-esb/git-v2-azuredevops-proxy)) is a Smart HTTP server that translates protocol v1 into protocol v2 on behalf of Azure DevOps. It's the exact solution that Grafana needs for Git Sync to work. Let's explore how to set it up.

> 💡 The examples in this post uses kubernetes but can also be implemented with docker-compose or just docker.

### Requirements

- A Kubernetes cluster.
- An Azure DevOps personal access token with **Code (Read & Write)** on the repository. Authentication can be done via Entra workload identity or client id/secret but I chose PAT for simplicity in this guide.

### Great to have

- A [Gateway API](https://gateway-api.sigs.k8s.io/) implementation, for Grafana's public hostname.
- [cert-manager](https://cert-manager.io/) with API access to your domain's DNS, or any other way to get a trusted TLS certificate for Grafana's hostname. In this post, I used hetzner to manage the domain.
- A CNI that enforces NetworkPolicies, such as Cilium, Calico.
- [Crossplane](https://www.crossplane.io/) if you want to manage grafana with Infrastructure as Code(IaC).

{% details Step 0: Routing and Certificate for Grafana %}

Follow through with this section if you have a domain and want to setup your grafana instance to be accessible over https, otherwise, [skip to step 1](claude: link to step 1)

### Envoy Gateway

Install Envoy Gateway Chart(or any gateway implementation of your choice).

```sh
# this chart also comes with the gateway api crd
# but you may probably want to manage that separately.
helm install envoy-gateway oci://docker.io/envoyproxy/gateway-helm \
  --version v1.10.0 -n envoy-gateway-system --create-namespace --wait
```

Create the `GatewayClass` that Gateways use to pick Envoy Gateway:

```yaml
# gatewayclass.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: envoy
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

```sh
kubectl apply -f gatewayclass.yaml
```

> 💡 On k3s, the bundled Traefik already takes ports 80 and 443. Install k3s with `--disable=traefik` so that those ports are free for Envoy Gateway's LoadBalancer to use.

### Cert Manager

#### Install cert manager.

```sh
helm repo add jetstack https://charts.jetstack.io
helm upgrade --install cert-manager jetstack/cert-manager -n cert-manager \
  --create-namespace --set crds.enabled=true --wait
```

#### Install Cluster issuer

The cluster issuer enables the issuing of signed TLS certificates across all namespaces in a cluster.
This example uses Hetzner's [cert-manager webhook](https://github.com/hetzner/cert-manager-webhook-hetzner). cert-manager also supports many [default providers](https://cert-manager.io/docs/configuration/acme/dns01/#supported-dns01-providers) and many [webhook providers](https://github.com/topics/cert-manager-webhook).

Create a read & write API token in the [Hetzner Console](https://console.hetzner.com/) (*your project > Security > API tokens*). A `ClusterIssuer` reads its Secrets from the `cert-manager` namespace, so store the token there, then install the webhook:

```sh
kubectl -n cert-manager create secret generic hetzner --from-literal=token='<your Hetzner API token>'

helm repo add hcloud https://charts.hetzner.cloud
helm install cert-manager-webhook-hetzner hcloud/cert-manager-webhook-hetzner --version 0.9.1 -n cert-manager --wait
```

```yaml
# cluster-issuer.yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      # cert-manager creates this Secret itself and keeps your Let's Encrypt account key in it.
      # There is nothing to create here.
      name: letsencrypt-account
    solvers:
      - dns01:
          webhook:
            groupName: acme.hetzner.com
            solverName: hetzner
            config:
              tokenSecretKeyRef:   # the Secret created above
                name: hetzner
                key: token
```

```sh
kubectl apply -f cluster-issuer.yaml
```

### Install Gateway & Certificate

```yaml
# gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public
  namespace: grafana
spec:
  gatewayClassName: envoy   # Envoy Gateway; use your own GatewayClass
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.example.com"
      tls:
        certificateRefs:
          - name: public-tls
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: public-tls
  namespace: grafana
spec:
  secretName: public-tls
  issuerRef:
    kind: ClusterIssuer
    name: letsencrypt
  dnsNames:
    - "*.example.com"   # covers grafana.example.com and any later hostname
```

{% enddetails %}


### Step 1: Install the proxy

Store the PAT in a Secret and reference it in the helm chart.

```sh
kubectl -n grafana create secret generic azure-devops-pat --from-literal=AZURE_PAT='<your PAT>'
```

```yaml
# git-proxy-helm-values.yaml
repos:
  # limit it to the specific dashboard repos
  - https://dev.azure.com/contoso/Monitoring/_git/dashboards # use your own repos

upstream:
  auth: pat
  pat:
    existingSecret: azure-devops-pat   # key AZURE_PAT

# Skipping proxyAuth because the network policy below is safe enough.
proxyAuth: none

syncInterval: 30   # seconds between fetches from Azure DevOps

persistence:
  size: 5Gi   # the mirrors of your repositories live here

networkPolicy:
  # by default, only admits pods labelled app.kubernetes.io/name: grafana
  enabled: true
```

```sh
helm install git-proxy oci://ghcr.io/dominik-esb/charts/git-v2-azuredevops-proxy \
  --version 2.2.0 -n grafana -f git-proxy-helm-values.yaml --wait
```

> 💡 Don't forget that the chart also supports Microsoft Entra workload identity (`upstream.auth: entraWorkloadIdentity`) and client secrets (`entraClientSecret`). See the [chart's README](https://artifacthub.io/packages/helm/git-v2-azuredevops-proxy/git-v2-azuredevops-proxy).

### Step 2: Install Grafana

Create the grafana admin secret and reference it in the helm chart. Git Sync is on by default in Grafana 13.

```sh
# Added a `credentials` key, so that Crossplane can authenticate. See Step 3
PASSWORD='<a strong password>'
kubectl -n grafana create secret generic grafana-admin \
  --from-literal=admin-user=admin \
  --from-literal=admin-password="$PASSWORD" \
  --from-literal=credentials="{\"auth\": \"admin:$PASSWORD\"}"
```

```yaml
# grafana-helm-values.yaml
admin:
  # the Secret has the keys admin-user and admin-password, as created above
  existingSecret: grafana-admin

# only needed to enable url access to grafana itself
route:
  main:
    enabled: true
    parentRefs:
      - name: public
        sectionName: https
    hostnames:
      - grafana.example.com

grafana.ini:
  server:
    root_url: https://grafana.example.com
  provisioning:
    # allow the proxy's service url over http://
    allowed_git_urls: git-proxy-git-v2-azuredevops-proxy.grafana.svc.cluster.local
    allow_insecure: true

persistence:
  enabled: true
  size: 5Gi
```

```sh
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm install grafana grafana-community/grafana --version 14.5.0 -n grafana -f grafana-helm-values.yaml --wait
```

> 🔒 With `allow_insecure`, Git traffic between Grafana and the proxy crosses the pod network unencrypted, and the setting applies to every Git Sync repository in this Grafana, including ones with real tokens. It's good practice to run a CNI that encrypts traffic between pods anyway, such as Cilium or Calico with WireGuard, or a service mesh with mTLS. Then nothing in the cluster travels in cleartext. If you'd rather keep `allow_insecure` off, the bonus section at the end show how to give the proxy its own HTTPS certificate.

{% Step 2.1: Install Crossplane and Grafana Provider %}

If you want to manage grafana as code then install crossplane and setup the grafana provider.

```sh
helm repo add crossplane-stable https://charts.crossplane.io/stable
helm install crossplane crossplane-stable/crossplane --version 2.5.0 -n crossplane-system --create-namespace --wait
```

```yaml
# provider.yaml
apiVersion: pkg.crossplane.io/v1
kind: Provider
metadata:
  name: provider-grafana
spec:
  package: xpkg.upbound.io/grafana/provider-grafana:v2.18.1
```

```sh
kubectl apply -f provider.yaml
kubectl wait provider.pkg.crossplane.io/provider-grafana --for=condition=Healthy --timeout=10m
```

After the provider is ready, configure it to connect to grafana.

```yaml
# providerconfig.yaml
apiVersion: grafana.m.crossplane.io/v1beta1
kind: ProviderConfig
metadata:
  name: grafana
  namespace: grafana
spec:
  url: http://grafana.grafana.svc
  credentials:
    source: Secret
    secretRef:
      name: grafana-admin
      namespace: grafana
      # `credentials` key of the `grafana-admin` Secret from step 2:
      key: credentials
```

> 💡 The `credentials` key also accepts a service account token instead of `user:password`. You can create the service account from the UI under *Administration > Users and access > Service accounts* with the **Admin** role, add a token, and use `{"auth": "<token>"}` as the `credentials` value.


{% enddetails %}

### Step 3: Connect Git Sync to the proxy

{% From Grafana UI %}

In Grafana, go to **Administration > Provisioning**, configure Git Sync with the **Pure Git** type, and fill in:

| Field | Value |
|---|---|
| Repository URL | `http://git-proxy-git-v2-azuredevops-proxy.grafana.svc.cluster.local/dashboards.git` |
| Branch | `main` |
| Path | `dashboards/` |
| Username | `git`. Required field but ignored in this example (proxyAuth: none). |
| Token | `unused`. Required field but ignored in this example (proxyAuth: none). |

{% enddetails %}

{% As IaC %}

```yaml
# grafana/repositories/dashboards.yaml
apiVersion: oss.grafana.m.crossplane.io/v1alpha1
kind: RepositoryV0Alpha1
metadata:
  name: dashboards
  namespace: grafana
spec:
  providerConfigRef:
    kind: ProviderConfig
    name: grafana
  forProvider:
    metadata:
      uid: dashboards   # the repository's name in Grafana
    spec:
      title: Dashboards
      type: git
      git:
        url: http://git-proxy-git-v2-azuredevops-proxy.grafana.svc.cluster.local/dashboards.git
        branch: main
        path: dashboards/
        tokenUser: git # Required field but ignored in this example (proxyAuth: none)
      sync:
        enabled: true
        target: folder
        intervalSeconds: 60
      workflows: [write, branch]   # save to main, or to a new branch for a pull request
    secure:
      token:
        create: unused # Required field but ignored in this example (proxyAuth: none)
    secureVersion: 1
```

```sh
kubectl apply -f providerconfig.yaml -f grafana/repositories/dashboards.yaml
# Check that that SYNCED and READY is True.
kubectl -n grafana get repositoryv0alpha1.oss.grafana.m.crossplane.io
```

{% enddetails %}



Within a minute the repository should turn healthy and the dashboards under `dashboards/` show up in a Grafana folder. Edit one in Grafana and save it: the commit lands in Azure DevOps, with your Grafana user as the author.

> ⏱ Changes pushed to Azure DevOps reach Grafana after up to `syncInterval` (the proxy) plus `intervalSeconds` (Git Sync).

## Combining it with Grafana Git Sync PR Preview

The proxy makes Git Sync work, but on GitHub, Git Sync does one more thing: it comments on every pull request with links to view each changed dashboard as it is now, and as it will look after the merge. Azure DevOps reviewers get none of that. They only see a wall of JSON or YAML.

[Grafana Git Sync PR Preview](https://marketplace.visualstudio.com/items?itemName=hayone1.grafana-git-sync-preview) is an Azure Pipelines extension that brings that comment to Azure Repos. Its task diffs the pull request, finds the dashboards under the folders Git Sync watches, and posts (or updates) one comment with the links. The preview links open Grafana's own preview page, which reads the pull request branch through the proxy. Nothing is saved to Grafana.

### Step 1: Install the extension

Install [Grafana Git Sync PR Preview](https://marketplace.visualstudio.com/items?itemName=hayone1.grafana-git-sync-preview) in your Azure DevOps organization.

The task comments with the pipeline's own token, so it needs no PAT. Give the project's build service **Contribute to pull requests** on the repository instead: *Project settings > Repositories > dashboards > Security > `<project>` Build Service*.

### Step 2: Add the pipeline

With the repository definition from step 3 committed, the repository looks like this:

```text
dashboards/
  platform/service-health.yaml
grafana/repositories/dashboards.yaml
azure-pipelines.yml
```

```yaml
# azure-pipelines.yml
trigger: none

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self
    fetchDepth: 2   # the task diffs HEAD against HEAD^1, the target branch

  - task: GrafanaGitSyncPreview@1
    inputs:
      grafanaUrl: https://grafana.example.com
      repositoriesFile: grafana/repositories/*.yaml
```

The task reads the same `RepositoryV0Alpha1` file as Crossplane: the folder from `spec.git.path`, and the Grafana repository name from `metadata.uid`. Its links always match what Git Sync syncs. If you'd rather not commit that file, map folders to Grafana repository names inline with `repositorySource: inline` and `repositories: dashboards=dashboards`.

Create a pipeline from this file, then add it as a **build validation** policy on `main` (*Project settings > Repositories > dashboards > Policies > main*). Azure Repos ignores the YAML `pr:` trigger, so the policy is what runs it on every pull request.

### Step 3: Open a pull request

Change a dashboard, add another, and open a pull request into `main`. The build validation runs, and the task posts this comment:

> 📊 **Grafana dashboard changes in this pull request**
>
> | Dashboard | Change | Links |
> |---|---|---|
> | **Service health**<br>`dashboards/platform/service-health.yaml` | modified | current · preview |
> | **Checkout funnel**<br>`dashboards/shop/checkout-funnel.yaml` | added | preview |
>
> Previews render `dashboards/p95-latency` without saving anything to Grafana. A new push can take a minute to reach the preview.

**current** opens the live dashboard. **preview** opens the dashboard from the pull request branch, with a button that leads back to the pull request:

![Grafana preview of the Service health dashboard from the pull request branch. The new p95 latency panel shows under the existing Requests per second and Error rate panels, and a banner offers View saved version and View pull request in repository.](https://raw.githubusercontent.com/hayone1/codejourney-blog/main/public/images/screenshots/grafana-gitsync-on-azure-devops-preview-modified.png)

A dashboard that only exists on the branch gets a preview too:

![Grafana preview of the new Checkout funnel dashboard, with Orders, Carts and Payments stats above a Conversion chart, and a banner saying the resource is loaded from the branch with a View pull request in repository button.](https://raw.githubusercontent.com/hayone1/codejourney-blog/main/public/images/screenshots/grafana-gitsync-on-azure-devops-preview-added.png)

Every new push updates the same comment instead of adding another. A dashboard that doesn't parse is listed under a warning, and the run fails, so a broken file never reaches `main`.

This works both ways. A change made in Grafana with the `branch` workflow is pushed through the proxy to a new branch in Azure DevOps. Open a pull request from it, and reviewers get the same links before anything reaches `main`.

> 🌿 No pull request yet? Run the same pipeline on any branch. The task then lists every dashboard on that branch, with preview links, on the run's summary page.

## Bonus: HTTPS inside the cluster

`allow_insecure` exists because Let's Encrypt can't issue a certificate for `*.svc.cluster.local`. Your own certificate authority can, though. cert-manager can run one, the proxy can serve HTTPS with its certificate, and Grafana only has to trust that authority.

First the authority: a self-signed issuer creates the root certificate, and a CA issuer signs certificates with it. Then a certificate for the proxy's Service:

```yaml
# internal-ca.yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: internal-root-ca
  namespace: cert-manager   # a CA ClusterIssuer reads its Secret from here
spec:
  isCA: true
  commonName: Internal Root CA
  secretName: internal-root-ca
  duration: 87600h   # 10 years
  privateKey:
    algorithm: ECDSA
    size: 256
  issuerRef:
    kind: ClusterIssuer
    name: selfsigned
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: internal-ca
spec:
  ca:
    secretName: internal-root-ca
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: git-proxy-internal-tls
  namespace: grafana
spec:
  secretName: git-proxy-internal-tls
  dnsNames:
    - git-proxy-git-v2-azuredevops-proxy.grafana.svc.cluster.local
  issuerRef:
    kind: ClusterIssuer
    name: internal-ca
```

```sh
kubectl apply -f internal-ca.yaml
kubectl -n grafana wait certificate/git-proxy-internal-tls --for=condition=Ready
```

> 💡 A wildcard only covers one DNS label. `*.svc.cluster.local` matches `x.svc.cluster.local`, but not a Service, whose name is `<service>.<namespace>.svc.cluster.local`. If you want one certificate for every Service in a namespace, use `*.grafana.svc.cluster.local`.

The certificate's Secret holds `tls.crt` and `tls.key` for the proxy, and `ca.crt`, the authority's certificate, for whoever needs to trust it. Add the Secret to `git-proxy-values.yaml`, and the proxy serves HTTPS on its Service's port `8443`:

```yaml
tls:
  existingSecret: git-proxy-internal-tls
```

In `grafana-values.yaml`, turn `allow_insecure` off and hand Grafana only `ca.crt` from that Secret, not the proxy's private key. `SSL_CERT_DIR` adds that folder to the certificates Grafana trusts:

```yaml
grafana.ini:
  provisioning:
    allowed_git_urls: git-proxy-git-v2-azuredevops-proxy.grafana.svc.cluster.local
    allow_insecure: false

extraSecretMounts:
  - name: internal-ca
    secretName: git-proxy-internal-tls
    mountPath: /etc/grafana/internal-ca
    readOnly: true
    items:
      - key: ca.crt
        path: ca.crt

env:
  SSL_CERT_DIR: /etc/ssl/certs:/etc/grafana/internal-ca
```

```sh
helm upgrade git-proxy oci://ghcr.io/dominik-esb/charts/git-v2-azuredevops-proxy \
  --version 2.2.0 -n grafana -f git-proxy-values.yaml --wait
helm upgrade grafana grafana-community/grafana --version 14.5.0 -n grafana -f grafana-values.yaml --wait
```

Finally, point the repository at the HTTPS port. Grafana asks for the token again whenever the URL changes, so increase `secureVersion` in the same edit:

```yaml
      git:
        url: https://git-proxy-git-v2-azuredevops-proxy.grafana.svc.cluster.local:8443/dashboards.git
  # ...
    secureVersion: 2
```

Without the new `secureVersion`, Crossplane reports `a new token is required when changing the repository URL`, and Grafana keeps the old URL.

## Wrapping up

Azure DevOps may not be on Grafana's list of supported providers, but with a small proxy next to Grafana and one pipeline task, it gets the full Git Sync experience: two-way sync, and pull requests where reviewers see dashboards instead of JSON. Both projects are open source, so if you hit a rough edge, issues and pull requests are welcome.

*Originally published at [codejourney.io](https://codejourney.io/blog/grafana-gitsync-on-azure-devops).*
