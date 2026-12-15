# ICEdit

[简体中文](README.md) · English

## About

Prepare ICEdit inputs from a source image and a natural-language edit. Pair the image and editing area, then encode the instruction for sampling.

**Features**

- Side-by-side editing canvas with a matching mask
- Natural language editing instructions via `editText`
- Separate negative conditioning and latent outputs

<a name="catalog"></a>

[Browse all 3 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Edit an image with a text instruction</summary>

1. Load the image to edit.
2. Build a two-panel canvas.
3. Encode the editing instruction.
4. Send combined conditioning to the sampler.

Nodes · [DiptychCreate~](#node-1) · [InContextEditInstruction~](#node-3) · [ICEFConditioning~](#node-2)

![Edit an image with a text instruction (Chinese diagram)](docs-cn/art/workflow.svg)

![DiptychCreate~ wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Build a diptych canvas</summary>

A `128 × 64` image supplied through `image_input` sits beside the editing area on a two-panel canvas.

Example node · [DiptychCreate~](#node-1)

![Build a diptych canvas](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Restyle a photo as a watercolor</summary>

![Restyle a photo as a watercolor](assets/ICEF_workflow.png)

</details>

## ComfyUI workflow

[Build a diptych canvas · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/173-icedit-diptych.json)

The preview should measure `1024 × 256` pixels.

[Restyle a photo as a watercolor · JSON](example_workflow/ICEF_workflow.json) · [Edit hair color and clothing patterns without upscaling · JSON](example_workflow/ICEF_with_no_upscale_workflow.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install icedit-comfyui-official-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `DiptychCreate~`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>DiptychCreate~</summary>

Workflow ID `DiptychCreate` · Menu `In-context_Editing_Framework`

![DiptychCreate~ · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `COMBO` | Dropdown |
| Optional | `image_input` | `IMAGE` | Image batch |
| Output 1 | `diptych` | `IMAGE` | Image batch |
| Output 2 | `maskDiptych` | `MASK` | Mask |
| Output 3 | `original_image` | `IMAGE` | Image batch |

</details>

<a name="node-2"></a>

<details>
<summary>ICEFConditioning~</summary>

Workflow ID `ICEFConditioning` · Menu `In-context_Editing_Framework`

![ICEFConditioning~ · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `In_context` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `diptych` | `IMAGE` | Image batch |
| Required | `maskDiptych` | `MASK` | Mask |
| Output 1 | `In_context` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

</details>

<a name="node-3"></a>

<details>
<summary>InContextEditInstruction~</summary>

Workflow ID `InContextEditInstruction` · Menu `In-context_Editing_Framework`

![InContextEditInstruction~ · wiring diagram](docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `editText` | `STRING` | Text |
| Required | `clip` | `CLIP` | Text encoder |
| Output 1 | `In_context` | `CONDITIONING` | Conditioning |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
