---
title: 'Migrate Nexus to Azure Artifacts'
description: 'Move pypi, npm, nuget and maven2 packages from Sonatype Nexus 2 or 3 to Azure Artifacts, with filters and safe re-runs.'
tags: 'azuredevops, devops, python, migration'
cover_image: 'https://raw.githubusercontent.com/hayone1/codejourney-blog/main/public/images/migrate-nexus-to-azure-artifacts/cover/cover-coderlegion.png'
canonical_url: 'https://codejourney.io/blog/migrate-nexus-to-azure-artifacts'
---

A while back I was given a project to move all our artifacts out of Sonatype Nexus into Azure Artifacts. This included python, node, dotnet and maven/gradle artifacts. Moving the docker images was another project entirely. I didn't find any comprehensive solution online and this was pre-AI adoption for us. So I built a cli solution and called it [nexus-azure-migrate](https://github.com/hayone1/nexus-azure-migrate).<br>
It's the last major software I built without AI (though it's now AI enabled) and it allows you to smoothly transfer your artifacts from Nexus 2 and Nexus 3 into Azure Artifacts. So let's go migrate some artifacts!

## TL;DR: migrate Nexus packages in four steps

1. Create an Azure Artifacts feed and a personal access token (PAT) with **Packaging (Read & write)**.
2. Install the CLI: `uv tool install nexus-azure-migrate`. Also install `npm`, `dotnet` or `mvn` for the formats you want to migrate.
3. Put the Nexus credentials, the PAT and a feed URL per format in a `.env` file.
4. Download, verify, then upload:

```sh
uv run --env-file .env nexus-azure-migrate migrate -f '(pypi|npm|nuget|maven2)' -a download
uv run --env-file .env nexus-azure-migrate migrate -f '(pypi|npm|nuget|maven2)' -a upload
```

You can stop and re-run the command as often as you like without worrying about duplicates.

## How the nexus-azure-migrate CLI moves each package

The nexus-azure-migrate cli has pretty good filter support, which we'll look into. When you apply the filters, the cli will do the following:

1. Lists every asset in the repositories. On Nexus 3 it uses the public REST API. On Nexus 2 it walks the repository's folder tree.
2. Downloads the assets that match your name and version filters. By default it downloads into `./nexus-packages/<format>/...`.
3. Publishes each file to Azure Artifacts with `twine` (pypi), `npm publish` (npm), `dotnet nuget push` (nuget) or `mvn deploy:deploy-file` (maven2).
4. Renames the file with a marker extension, so the next run won't try to re-upload it.

![How nexus-azure-migrate moves a package: it lists the assets of the hosted Nexus 2 or 3 repositories, downloads the assets that match the filters into the local folder nexus-packages, uploads each file with twine, npm publish, dotnet nuget push or mvn deploy:deploy-file to the Azure Artifacts feed, and then renames the local file with the marker .uploaded, .remote_exists or .remote_deleted.](https://raw.githubusercontent.com/hayone1/codejourney-blog/main/public/images/migrate-nexus-to-azure-artifacts/diagrams/migration-flow.png)

## Requirements for a Nexus to Azure Artifacts migration

- A Nexus user that can read the repositories you migrate.
- An Azure DevOps organization with a feed for the packages.
- Python 3.14 or newer, or Docker.
- The relevant cli for each format you want to migrate, except for python packages, because `twine` comes with the CLI. For the others, you need to install:

| Format | Tool |
|---|---|
| npm | `npm` |
| nuget | `dotnet` (the CLI calls `dotnet nuget`) |
| maven2 | `mvn` |

## Migrate step by step

### Step 1: Install the nexus-azure-migrate CLI

```sh
uv tool install nexus-azure-migrate
 # or
pipx install nexus-azure-migrate

nexus-azure-migrate --help
```

### Step 1 alternative: Build the Docker image

The repository has a `Dockerfile`. Build the image from a clone:

```sh
git clone https://github.com/hayone1/nexus-azure-migrate
cd nexus-azure-migrate
docker build -t nexus-azure-migrate .
```

<div class="div-green">
<span class="alert-header">Tip:</span>
<span class="alert-body">The image only contains <code>twine</code>, so it can only upload pypi packages. To upload npm, nuget or maven2 packages, run the CLI on a machine that has those tools.</span>
</div>

### Step 2: Create the Azure Artifacts feed and the PAT

In Azure DevOps, open **Artifacts** and select **Create Feed**. Give it a name, for example `migrated`, and choose whether it belongs to a project or to the whole organization.

Then [create a PAT](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate) with the **Custom defined** scope **Packaging > Read & write**.

<div class="div-green">
<span class="alert-header">Tip:</span>
<span class="alert-body">A Microsoft Entra access token works in place of a PAT: <code>az account get-access-token --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv</code>. It expires after about an hour, so it can probably be used for small migrations.</span>
</div>

### Step 3: Configure the Nexus and Azure connection in .env

The CLI reads its settings from environment variables. You can create a `.env` file for this. For `*_REPOSITORY_URL`, you only need to set the URL for the format(s) you plan to migrate:

```sh
 # .env
NEXUS_URL='https://nexus.example.com'
NEXUS_USERNAME='migration'
NEXUS_PASSWORD='<Nexus password>'

AZURE_USERNAME='contoso'            # with a PAT, any value works
AZURE_PASSWORD='<your PAT>'

 # python
PYPI_REPOSITORY_URL='https://pkgs.dev.azure.com/contoso/Platform/_packaging/migrated/pypi/upload/'
 # maven
MAVEN2_REPOSITORY_URL='https://pkgs.dev.azure.com/contoso/Platform/_packaging/migrated/maven/v1'
 # npm: no https:// and no /registry/
NPM_REPOSITORY_URL='pkgs.dev.azure.com/contoso/Platform/_packaging/migrated/npm'
 # nuget
NUGET_REPOSITORY_URL='https://pkgs.dev.azure.com/contoso/Platform/_packaging/migrated/nuget/v3/index.json'
```

For a feed that belongs to the organization, leave out the project segment (`Platform/` here). If the project name has a space, write it as `%20`.

<div class="div-red">
<span class="alert-header">Caution:</span>
<span class="alert-body">dotnet/nuget saves the credentials in <code>nexus-packages/nuget/nuget.config</code>, in clear text on Linux and macOS. You should delete that folder when the migration is done.</span>
</div>

### Step 4: Filter the packages and download them from Nexus

You can download and upload in one command, but I recommend starting with a download, so you can see what the filters select before packages enter your feed. Without filters, the cli will attempt to download everything it has access to.

As of writing this, the following filter flags are supported:

| Option | Filters on | Example |
|---|---|---|
| `-f`, `--format` | The repository format | `-f '^nuget$'` |
| `-r`, `--repository` | The repository name | `-r '^releases$'` |
| `-n`, `--artifact-name` | The file path | `-n '\.whl$'` |
| `--exclude-name` | The file path, to skip | `--exclude-name '\.apk$'` |
| `-s`, `--semver` | The version, as a semver rule | `-s '>=2.0.0'` |
| `-v`, `--package-version` | The version, as a regex | `-v '^1\.4\.'` |
| `--allow-invalid-version` | Keeps files without a valid semver, such as `1.0` or `latest`, and skips the version filters for them | |

<div class="div-green">
<span class="alert-header">Tip:</span>
<span class="alert-body">The cli finds the version in the file path with a semver(<code>major.minor.patch</code>) pattern. Versions like <code>1.0</code> don't match unless you add <code>--allow-invalid-version</code>.</span>
</div>

The filters also combine. For example, this command downloads only the wheels of version 2.0.0 or newer:

```sh
 # you can find a lot more examples in the project's repo.
uv run --env-file .env nexus-azure-migrate migrate -f pypi -n '\.whl$' -s '>=2.0.0' -a download
```

If you indeed want to download every package, you can filter on the format only:

```sh
uv run --env-file .env nexus-azure-migrate migrate -f '(pypi|npm|nuget|maven2)' -a download
```

<div class="div-green">
<span class="alert-header">Tip:</span>
<span class="alert-body">You can add the <code>-r</code>/<code>--repository</code> flag to select only a specific repo. Preferably a lightweight one, before going on to download across all repositories.</span>
</div>

The packages land in `./nexus-packages` by default, with one subfolder per format:

```text
nexus-packages/
  maven2/com/contoso/billing/1.4.2/billing-1.4.2.jar
  maven2/com/contoso/billing/1.4.2/billing-1.4.2.pom
  npm/contoso-ui/contoso-ui-3.1.0.tgz
  nuget/Contoso.Logging/2.0.1/Contoso.Logging.2.0.1.nupkg
  pypi/packages/contoso-auth/0.9.0/contoso_auth-0.9.0-py3-none-any.whl
```

Use `-d` to change the default folder. A file that is still downloading has a `.part` suffix and is renamed when the download completes; this way an interrupted download won't cause a partial download to look complete.

<div class="div-blue">
<span class="alert-header">Note:</span>
<span class="alert-body">The cli has to read every asset name in each selected repository before it applies the filters. On a large Nexus 3 repository, the listing alone can take a while.</span>
</div>

### Step 5: Upload the packages to Azure Artifacts

When you're satisfied with the download folder's content, you can run the upload command. If the download folder has more packages than what you want to upload, you can similarly apply filters to the upload command to select only what you need.

```sh
 # -a upload means upload only
uv run --env-file .env nexus-azure-migrate migrate -f '(pypi|npm|nuget|maven2)' -a upload
```

After each upload, the tool renames the file with one of these markers:

| Marker | Meaning |
|---|---|
| `.uploaded` | The upload worked. |
| `.remote_exists` | The feed already has this version. |
| `.remote_deleted` | The version was deleted from the feed, and Azure Artifacts doesn't let you publish it again. |

![The names a file takes during a migration: billing-1.4.2.jar.part while it downloads, billing-1.4.2.jar when the download completes, then billing-1.4.2.jar.uploaded, .remote_exists or .remote_deleted after the upload. When an upload fails, the name stays the same and the next run retries the file. Files with a marker are skipped by later runs.](https://raw.githubusercontent.com/hayone1/codejourney-blog/main/public/images/migrate-nexus-to-azure-artifacts/diagrams/file-markers.png)

<div class="div-green">
<span class="alert-header">Tip:</span>
<span class="alert-body">Add <code>--no-retain</code> to delete each file after a successful upload. This keeps the disk usage low on a big migration, but you lose the local copy.</span>
</div>

## Migrating from Nexus 2

Add the `--nexus-v2` flag if the Nexus instance is running Nexus 2.

```sh
nexus-azure-migrate migrate -f nuget --nexus-v2 -r 'NuGet Releases' -s '==1.0.1'
```

## Good to know before you start the migration

- **Only hosted repositories are supported.** Proxy and group repositories are not migrated. You generally don't need to migrate those either: an Azure Artifacts feed can use npmjs.com, NuGet.org, PyPI and Maven Central as [upstream sources](https://learn.microsoft.com/en-us/azure/devops/artifacts/concepts/upstream-sources), which do the job of a Nexus proxy repository.
- **maven2 dependencies.** The CLI publishes each maven2 file with `deploy:deploy-file` and a minimal pom with only the `groupId`, `artifactId` and `version`. The dependency list of the original pom doesn't come along. If your builds resolve transitive dependencies from these packages, check that before you switch them over.
- **maven2 folders without a pom.** If a folder has no pom, the tool generates one from the folder layout (`<group>/<artifactId>/<version>/`).
- **npm dist-tags.** npm packages are published with the dist-tag `migrated`, so the feed's `latest` tag doesn't jump to whichever version happened to upload last. Set `latest` yourself after the migration with `npm dist-tag add <package>@<version> latest`.
- **Changed nuget credentials.** If you change the Azure credentials after a nuget run, delete `nexus-packages/nuget/nuget.config` first. Otherwise `dotnet nuget` will keep using the old credentials.
- **Extra arguments.** `MVN_EXTRA_ARGS`, `NPM_EXTRA_ARGS`, `NUGET_EXTRA_ARGS` and `TWINE_EXTRA_ARGS` add arguments to the upload commands. `--mvn-command mvnd` swaps Maven for the faster Maven Daemon.

## Optional: Try the migration on a local Nexus first

The repository has a `compose.yaml` that runs Nexus 3, and a script that creates hosted pypi, npm, nuget and maven2 repositories with small generated packages. It's a quick way to see the tool work before you point it at your real Nexus:

```sh
git clone https://github.com/hayone1/nexus-azure-migrate
cd nexus-azure-migrate
docker compose up -d --wait
uv run python tests/integration/seed_nexus.py

 # Nexus 3 runs at http://localhost:8081 (admin / admin123)
NEXUS_URL=http://localhost:8081 NEXUS_PASSWORD=admin123 \
  uv run nexus-azure-migrate migrate -f '(pypi|npm|nuget|maven2)' -r hosted -a download
```

For Nexus 2, start it with `docker compose --profile nexus2 up -d nexus2` and run `seed_nexus2.py`. It's served at `http://localhost:8082/nexus`.

For the upload side, create a throwaway feed and point the `*_REPOSITORY_URL` variables at it.

## Optional: Let your AI coding agent run the migration

The repository is also a plugin for AI coding agents. The plugin adds a `nexus-azure-migrate` skill that knows how to configure, filter, run and resume a migration:

```sh
 # Claude Code
/plugin marketplace add hayone1/nexus-azure-migrate
/plugin install nexus-azure-migrate@nexus-azure-migrate

 # Codex
codex plugin marketplace add hayone1/nexus-azure-migrate
codex plugin add nexus-azure-migrate@nexus-azure-migrate

 # Gemini CLI
gemini extensions install https://github.com/hayone1/nexus-azure-migrate
```

Other agents can read the skill straight from `plugins/nexus-azure-migrate/skills/nexus-azure-migrate/SKILL.md`.

## Wrapping up: a resumable Nexus to Azure Artifacts migration

A package migration generally has a lot of bookkeeping: what to move, what already moved, what failed, etc. nexus-azure-migrate keeps that bookkeeping in the file names as markers/extensions, so you can filter, retry and resume without a spreadsheet.

- It moves **pypi**, **npm**, **nuget** and **maven2** packages from **Nexus 2 and Nexus 3** hosted repositories.
- **Filters** on format, repository, name and **semver** decide what gets downloaded and uploaded.
- **Download first**, check the folder, then upload, so nothing unexpected reaches your feed.
- The **.uploaded**, **.remote_exists** and **.remote_deleted** markers make every re-run safe.

Try it and feel free to give feedback here or on GitHub.

*Originally published at [codejourney.io](https://codejourney.io/blog/migrate-nexus-to-azure-artifacts).*
