
[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white)](https://github.com/pre-commit/pre-commit)
[![Copier](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/copier-org/copier/master/img/badge/badge-black.json)](https://github.com/copier-org/copier)
[![Actions status](https://www.github.com/ejfine/rytermedia-com/actions/workflows/ci.yaml/badge.svg?branch=main)](https://www.github.com/ejfine/rytermedia-com/actions)
[![Open in Dev Containers](https://img.shields.io/static/v1?label=Dev%20Containers&message=Open&color=blue)](https://vscode.dev/redirect?url=vscode://ms-vscode-remote.remote-containers/cloneInVolume?url=https://www.github.com/ejfine/rytermedia-com)
[![OpenIssues](https://isitmaintained.com/badge/open/ejfine/rytermedia-com.svg)](https://isitmaintained.com/project/ejfine/rytermedia-com)



# Development


## Download files from S3 locally
If you haven't recently authenticated into AWS:

```bash
aws sso login
```

or if you are running in a browser-based GitHub Codespace:

```bash
aws sso login --use-device-code
```

Then:

```bash
aws s3 sync s3://manual-artifacts--rytermedia-com--prod-adf4c0c/rytermedia_app/public/s3 ./rytermedia_app/public/s3
```

## Start the webserver

```bash
pnpm --dir=rytermedia_app dev
```

Multi-step workflows are defined as [Task](https://taskfile.dev) tasks. Run `task --list` to see them; the definitions live in `.config/taskfiles/`, and `Taskfile.yaml` in the repo root is only a shim that includes them.

## Frontend
- To start a local development server (accessible at localhost:3000): `pnpm --dir=rytermedia_app dev`
- To generate the production build to prepare for deployment to the cloud: `pnpm --dir=rytermedia_app generate`

## Infrastructure Deployments
Run a Pulumi Preview: `uv --directory=./infrastructure run python -m infrastructure.pulumi_deploy --stack=dev`
Deploy the dev stack: `uv --directory=./infrastructure run python -m infrastructure.pulumi_deploy --stack=dev --up`


## Updating from the template
This repository uses a copier template. To pull in the latest updates from the template, run `task copier-update`

<!--
============== WARNING ==============================================================================
File is managed by copier template: gh:LabAutomationAndScreening/copier-base-template.git
See .config/.copier-managed-files.json for details.

You are welcome to make changes to this file in your repo if they are custom to your project,
but if the change should be shared with other projects, please backport it to the template repo.
=====================================================================================================
-->
