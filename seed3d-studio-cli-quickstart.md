# Seed3D Studio CLI quickstart

Seed3D Studio supports image generation, 3D model creation, and generated asset management. You can use these capabilities in the [Seed3D Studio console](https://ai.byteplus.com/ark/seed3dstudio), or use the `s3dcli` command\-line tool to submit tasks, check progress, and download results.

This guide covers Seed3D Studio CLI installation, login, and first use, with links to command references. For your first use, start with "Installation" and "Getting started".

All examples use the `s3dcli` command. For the parameters supported by your installed version, run `s3dcli COMMAND --help`.

> **tip**

> **Seed3D Studio is currently available only to allowlisted accounts**. Before using the Studio commands in this guide, confirm that your account has access to Seed3D Studio.

## Installation

Node.js 20 or later is required. The package supports x64 / arm64 on macOS, Linux, and Windows, and includes native binaries. You do not need to install Go. Installation does not download additional binaries or perform login.

1. Install the CLI:

   ```Bash
   npm install -g @volcengine/s3d-cli@latest --registry=https://registry.npmjs.org/
   ```

2. Check the version and help to confirm installation:

   ```Bash
   s3dcli --version
   s3dcli --help
   ```

## Getting started

1. Select the BytePlus site in your current terminal and log in to your account:

   ```Bash
   export S3D_SITE=byteplus
   s3dcli auth login
   ```

2. Verify that your account can access Studio:

   ```Bash
   s3dcli auth verify
   ```

3. Check model status:

   ```Bash
   s3dcli models list
   ```

   To activate the models configured in Studio, run `s3dcli models activate`, then check each model's status with `models list`. A successful activation request does not mean that all models are available.

Next, follow the [generation and assets guide](seed3d-studio-cli-generation-and-assets.md) to prepare input JSON, submit generation tasks, query results, and download assets. For existing model assets, follow the [SimReady guide](seed3d-studio-cli-simready.md) to build simulation artifacts.

## Command navigation

|Goal |Commands |Details |
|---|---|---|
|Log in, check status, verify access, and log out |`auth login`, `auth status`, `auth verify`, `auth logout` |[Authentication and configuration](seed3d-studio-cli-auth-and-configuration.md) |
|View help and version |`help`, `version` |[Authentication and configuration](seed3d-studio-cli-auth-and-configuration.md) |
|List models, activate the group or bind one model to an existing endpoint |`models list`, `models activate`, `models bind` |[Generation and assets](seed3d-studio-cli-generation-and-assets.md) |
|Search, rename or delete your projects |`project list`, `project rename`, `project delete` |[Manage your projects](seed3d-studio-cli-generation-and-assets.md#project-management) |
|Generate images from text or reference images |`image submit` |[Image generation example](seed3d-studio-cli-generation-and-assets.md#image-submit) |
|Generate a 3D model from one image, or a Seed3D\-3.0 model from multiple views of the same object |`3d submit` |[Single-image and multiview input examples](seed3d-studio-cli-generation-and-assets.md#3d-submit) |
|Submit image, 3D, or SimReady tasks in batches |`batch submit` |[Batch submission](seed3d-studio-cli-batch.md) |
|Query generation tasks |`task list`, `task show` |[Generation and assets](seed3d-studio-cli-generation-and-assets.md) |
|Browse, view, and download generated assets |`asset list`, `asset show`, `asset download` |[Generation and assets](seed3d-studio-cli-generation-and-assets.md) |
|Generate an image and then a 3D model from text |`+text-to-3d` |[Generation and assets](seed3d-studio-cli-generation-and-assets.md) |
|View SimReady parameters and submit builds |`simready schema`, `simready submit` |[SimReady](seed3d-studio-cli-simready.md) |
|Find, view, and cancel SimReady tasks |`simready task list`, `simready task show`, `simready task cancel` |[SimReady](seed3d-studio-cli-simready.md) |
|View download links and download SimReady artifacts |`simready artifact show`, `simready artifact download` |[SimReady](seed3d-studio-cli-simready.md) |
|View usage, balance, and monthly bills |`usage show`, `billing balance`, `billing list` |[Usage and billing](seed3d-studio-cli-usage-and-billing.md) |
|Query object storage buckets and upload local files |`tos bucket list`, `tos upload` |[TOS file upload](seed3d-studio-cli-tos.md) |

## General conventions

* Use platform command names directly as listed above, such as `s3dcli image submit`. No `studio`, `console`, or `generation` prefix is needed.

* `--input @FILE` reads a local JSON file. Replace placeholders such as `<TASK_ID>` and `<ASSET_ID>` in command templates with the actual returned identifiers before running them.

* Successful image, 3D, and SimReady submissions mean that the request was accepted. You still need to query task status. Generation may incur charges. If a request times out or its result is unknown, query existing tasks before deciding what to do next.

* Studio commands do not support `--direct` or `--dry-run`. For TOS uploads, `--dry-run` displays the local upload plan.

* Download generation results with `asset download`, and SimReady results with `simready artifact download`. The parent directory of the download path must exist, and the target file must not already exist.
