# Seed3D Studio

## Overview

[Seed3D Studio](https://ai.byteplus.com/ark/seed3dstudio) is a general\-purpose tool for visual 3D creation. It integrates Seed3D generative models and offers three ways to work: agent chat, a visual studio, and a CLI. You can quickly turn text or reference images into editable, downloadable, and printable 3D assets and use the platform to create, refine, and deliver those assets.

## Access requirements

> **Note**

* > Before using Seed3D Studio, contact your BytePlus account team to submit an allowlist request for access.

* > Model service activation applies to the entire account and is managed by the primary account. We recommend using the primary account to activate the models you need in ModelArk before using Seed3D Studio. For the activation page and instructions, see [Model Activation Management](activation-management.md).

* > Before using Seed3D Studio, read the following agreements: [BytePlus General Terms for AI Services](https://docs.byteplus.com/en/docs/legal/AI-Services-terms), [Specific Terms for BytePlus Model Services](https://docs.byteplus.com/en/docs/legal/docs-service-specific-terms#s-specific-terms-for-the-byteplus-model-services).

### Primary or personal accounts

1. On the [Seed3D Studio](https://ai.byteplus.com/ark/seed3dstudio) home page, click **Login** and sign in. Select the models you need in the **Open the required model with one click** dialog. Before activating model services, use **Bind payment method** to link a payment method to your account. After activation, Seed3D Studio automatically creates a dedicated inference endpoint (EP) for that account.

2. To use an existing endpoint, go to [Profile > Access points](https://ai.byteplus.com/ark/seed3dstudio/profile/open-management) and paste an endpoint ID from the inference endpoint list in the ModelArk console. You can bind the endpoint after the ID is validated.

### IAM users

> **Note**

* > The primary account must grant the IAM policies listed in the following table based on how the IAM user will use Seed3D Studio.

* > If the page indicates that you lack the permissions to manage model services, ask the primary account administrator to grant them in IAM.

|Usage scenario |Capabilities |Required IAM policies |
|---|---|---|
|Use existing endpoints (recommended) |Bind an inference endpoint created by the primary account, create assets, and view usage. This option does not grant permission to activate models or create endpoints. |`ArkGlobalInitAccess` at the global level and `ArkReadOnlyAccess` in the project that owns the endpoint |
|Activate model services independently |Activate models, create dedicated inference endpoints, create assets, and view usage. |Global `ArkFullAccess` |

**Setup**

1. Sign in as an IAM user and follow the instructions for your assigned IAM policies:

   * `ArkFullAccess`: Select and activate the required models in the **One\-click model service activation** dialog. Seed3D Studio automatically creates a dedicated endpoint for the IAM user.

   * `ArkGlobalInitAccess` + `ArkReadOnlyAccess`: Follow the prompts to go to [Profile > Access points](https://ai.byteplus.com/ark/seed3dstudio/profile/open-management) and paste the endpoint ID provided by the primary account. You can bind the endpoint after the ID is validated.

2. To use an existing endpoint, follow the endpoint binding instructions in [Primary or personal accounts](https://docs.byteplus.com/en/docs/178/129227#primary-account-setup).

## Billing and usage

Seed3D Studio does not charge a separate fee. You pay only for model calls, which are billed through the inference endpoints bound to your current account.

* **Studio usage**: In Seed3D Studio, go to [Profile > Usage](https://ai.byteplus.com/ark/seed3dstudio/profile/usage) to view task history and usage.

* **Billing details**: Use the primary account to view bills and charge details in [BytePlus Billing Center](https://console.byteplus.com/finance/overview).

## Using Seed3D Studio

### Home page

#### Creation options

The home page offers two ways to create assets. You can also click **Try an example** to show the built\-in examples and start with one.

* **Image to 3D**: Drag and drop an image to upload it and go directly to the corresponding workspace.

* **Agent creation**: Open the agent chat canvas.

#### Featured model gallery

The **Featured models** gallery displays official examples by category. Click **Remix** on an example to reuse its inputs and start creating.

### Agent creation

[Agent creation](https://ai.byteplus.com/ark/seed3dstudio/workspace/agent) combines chat with a freeform canvas. Use natural language to generate or refine images and generate 3D models. The canvas shows how the assets were generated from one another.

#### New projects and conversations

1. Enter a natural\-language instruction in the input box. You can use a built\-in example as a starting point.

2. Select a **Confirmation mode** to control whether generation requests require an additional confirmation:

   * **Confirm each task**: Each generation request displays a tool confirmation card. Confirm the request to create a billable task. If you cancel, no task is created.

   * **Automatic execution**: Generation requests in the current browser run without confirmation. Use this mode for consecutive generations.

#### Canvas controls

The canvas shows generated results and imported assets as nodes. Connections between nodes show how one asset was generated from another. You can group nodes, regenerate their assets, or edit them.

1. Select one or more nodes to reference in the current chat turn. The selected images or models automatically become reference images or reference models for that turn. You can also type `@` in the input box to open a list of available references.

2. Edit the canvas:

   * Group multiple nodes or rename a group.

   * Canvas shortcuts:

      |Shortcut |Action |
      |---|---|
      |V / H |Switch between the selection and hand tools |
      |Hold Space and drag |Pan temporarily |
      |⌘A |Select all |
      |⌘G |Group selected nodes |
      |⌘Z / ⌘⇧Z |Undo / redo |

### Image generation

Open [Image generation](https://ai.byteplus.com/ark/seed3dstudio/workspace/image) to create images.

You can generate a single image or multiple views. After a task succeeds, you can reuse its prompt and restore its settings. You can refine the generated image or import it into the 3D generation workspace in one click and use it to generate a model.

#### Single\-image generation

1. (Optional) Upload a reference image by dropping it in the upload area, selecting a local file, or pasting the image.

2. (Required) Enter a prompt. You can use a preset template or click **Inspiration Dice** for prompt ideas.

3. Set **Aspect ratio**, **Resolution**, **Generation quantity**, and **Format**. Review the estimated total cost, then click **Generate**.

#### Multi\-view generation

You can upload only one front\-view reference image. Select **Three views**, **Four views**, or **Six views**.

#### Image refinement

On the card for a successfully generated image, click **Refine pictures**. Draw a box around the area of the original image you want to change and describe the changes. You can also upload a reference image. When you submit the changes, Seed3D Studio creates a separate refinement task. You can use the refined image as a reference for later generation tasks.

### 3D model generation

Open [Model generation](https://ai.byteplus.com/ark/seed3dstudio/workspace/generate) to create 3D models.

#### Task inputs and generation settings

1. **Input**: Upload one image or up to six images from different views to generate a model. You can also select an existing model from **Model library** on the right or upload a local model.

2. While the model is being generated, you can switch to an earlier task card, open another workspace, or refresh the page. When you return to the task, you can check its progress and view the result once it finishes.

3. **Generation settings**:

   |Setting |Description |
   |---|---|
   |**Quality** |**Low** (about 100K faces), **Medium** (about 500K), **High** (about 1.5M), **Extra high** (about 2M), and **Ultra** (about 2.5M). |
   |**Surface mode** |When **Quality** is set to **High** or higher, choose **Keep the details** or **Smooth** to control how the mesh faces are displayed. |
   |**Face count** |Choose a level to set the target face count. After generation, the details panel shows the model's triangle and vertex counts. |
   |**Generate texture** |Choose whether to generate a model with textures. Texture quality options are 4K and 8K. |

#### Model preview

* **View modes**: The viewer offers six modes: **Material preview**, **Unlit**, **Untextured preview**, **Wireframe**, **Normal**, and **Stylized**.

* **Camera controls**: Rotate, pan, and zoom. The viewer supports Blender shortcuts. To bring the entire model into view, press `Home` or click **Reset perspective**.

* **Environment lighting**: Choose from six built\-in HDR presets. **White Studio** is the default. You can adjust the lighting intensity and rotation.

* **Texture preview**: For textured models, switch between maps such as base color and roughness.

#### Model transfer to an editor with DCC Bridge

The model viewer can send models to a local digital content creation (DCC) editor for further work or simulation.

1. **Prerequisites**: Install the DCC editor locally. Install and enable its Bridge extension or plugin.

2. **Procedure**: Choose the target editor and follow the [DCC Bridge documentation](https://ai.byteplus.com/ark/seed3dstudio/docs) to install the Bridge. With the editor running and the Bridge enabled, send the model from the viewer to the editor.

### Texture generation

Open [Texture generation](https://ai.byteplus.com/ark/seed3dstudio/workspace/texture). In **Model library** on the right, select a generated model to texture, then upload a single reference image or reference images from multiple views.

### 3D printing

Use [3D printing](https://ai.byteplus.com/ark/seed3dstudio/workspace/print) to prepare models for printing, such as desktop ornaments. When you upload a model, the workspace checks its printability and flags problem faces. You can separate colors automatically, repair the model manually, add a platform, then export a 3MF or STL file or send the model to Bambu Studio for slicing.

#### Model import and print preparation

1. Import a model into the **3D printing workbench**. Seed3D Studio automatically checks whether the model can be printed. It reports the severity, measurements, and locations of issues such as holes and highlights them on the model.

   * **Valid closed meshes**: You can export them directly.

   * **Models with issues**: Follow the prompts. If the model has textures and is eligible for repair, you can repair it locally. Seed3D Studio automatically checks it again.

2. After the model passes the printability check, choose a color separation method:

   * **Auto colors**: Generate a palette based on the specified number of colors.

   * **Filaments**: Select filament slots and corresponding colors. You can also import a 3MF configuration and retain its print process presets.

   You can adjust the number of filament slots, noise reduction, and smoothing. Color separation updates automatically when you change the settings.

#### Recolor, add a platform, and export

1. (Optional) **Recolor**: Paint over a distinct region of the model with the brush to change that region's color.

2. (Optional) **Add platform**: Adjust the platform's dimensions, rotation, scale, and thickness. Preview the model and platform together, then export the combined result.

3. Export the result as 3MF or STL, or send it to Bambu Studio. STL carries no color information and supports single\-color printing only. When you send the model to Bambu Studio, the colors are automatically matched to the registered filament colors.

### SimReady

[SimReady](https://ai.byteplus.com/ark/seed3dstudio/workspace/simready) prepares textured models for embodied AI simulation. It packages models as simulation assets, adds physical properties such as colliders, dimensions, and friction coefficients, and produces a quality report and validation artifacts.

#### Physical settings and SimReady asset generation

1. In **Model library**, select a source model. The source must be a static GLB model with an embedded base color texture.

2. Set the required **Target axis**. **Mass** and **Target size** are optional. If you leave either blank, Seed3D Studio infers the value.

3. Submit the supported source model to generate the SimReady asset.

#### Task results and downloads

1. When the task finishes, review the physical properties and the quality report. You can drag the **Quality Report** panel or dock it back on the left.

2. In the simulation view, toggle overlays for colliders, dimensions, friction coefficients, and other properties.

3. Download the files listed in the task: the asset package (USD / GLB and an asset manifest), physical properties, and quality report. You can also download the simulation verification report.

### Asset library

[Asset Library](https://ai.byteplus.com/ark/seed3dstudio/assets?type=model) organizes assets into models, images, and projects. Tasks submitted from the agent workspace appear under [Project](https://ai.byteplus.com/ark/seed3dstudio/assets?type=project).

#### Bulk deletion and download

Select multiple assets to delete them together or download them in a ZIP file.

#### Model sharing and link management

1. After a model finishes generating, click **Share** to copy a public link. To turn off sharing, go to the **Sharing model page**. Imported models currently do not support public sharing.

2. When visitors open a public link without signing in, the page automatically loads an interactive 3D model. Visitors can rotate the model, zoom in or out, switch view modes, or reset the view. They see the same geometry statistics as the model owner. Downloads are currently unavailable.

## Seed3D Studio CLI

To submit generation tasks, check progress, or download results from the command line, see the [Seed3D Studio CLI quickstart](seed3d-studio-cli-quickstart.md).
