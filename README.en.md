# InstantCharacter

[简体中文](README.md) · English

## About

Generate new scenes from a character reference and a text prompt. Adjust subject_scale to control how strongly the reference shapes the result.

**Features**

- Choose local paths for the base model, image encoders, and adapter
- Tune character and text guidance separately with `subject_scale` and `guidance_scale`
- Offload model components to the CPU

<a name="catalog"></a>

[Browse all 3 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Place a character in a new scene</summary>

Nodes · [InstantCharacter Load Model From Local Checkpoints](#node-3) · [InstantCharacter Generate](#node-1)

![Place a character in a new scene (Chinese diagram)](docs-cn/art/workflow.svg)

![InstantCharacter Load Model From Local Checkpoints wiring diagram](docs-cn/art/node-003.svg)

</details>

<details>
<summary>Show a reference character playing guitar on the street</summary>

![Show a reference character playing guitar on the street](assets/show.jpg)

</details>

## ComfyUI workflow

Start with [InstantCharacter Load Model From Local Checkpoints](#node-3).

1. Load the local character model.
2. Connect a character reference.
3. Describe the scene and adjust subject weight.
4. Generate the new scene.

[Generate a character with local model weights · JSON](workflow/InstantCharacterFromLocal.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-instantcharacter-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `InstantCharacter Generate`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>InstantCharacter Generate</summary>

Workflow ID `InstantCharacterGenerate` · Menu `InstantCharacter`

![InstantCharacter Generate · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `guidance_scale` | `FLOAT` | 0.0 to 10.0 |
| Required | `height` | `INT` | 256 to 2048 |
| Required | `num_inference_steps` | `INT` | 1 to 100 |
| Required | `pipe` | `INSTANTCHAR_PIPE` | — |
| Required | `prompt` | `STRING` | Text |
| Required | `seed` | `INT` | Integer |
| Required | `subject_scale` | `FLOAT` | 0.0 to 2.0 |
| Required | `width` | `INT` | 256 to 2048 |
| Optional | `subject_image` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

</details>

<a name="node-2"></a>

<details>
<summary>InstantCharacter Load Model</summary>

Workflow ID `InstantCharacterLoadModel` · Menu `InstantCharacter`

![InstantCharacter Load Model · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `cpu_offload` | `BOOLEAN` | Boolean |
| Required | `hf_token` | `STRING` | Text |
| Required | `ip_adapter_name` | `COMBO` | Dropdown |
| Output 1 | `INSTANTCHAR_PIPE` | `INSTANTCHAR_PIPE` | — |

</details>

<a name="node-3"></a>

<details>
<summary>InstantCharacter Load Model From Local Checkpoints</summary>

Workflow ID `InstantCharacterLoadModelFromLocal` · Menu `InstantCharacter`

![InstantCharacter Load Model From Local Checkpoints · wiring diagram](docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_model_path` | `STRING` | Text |
| Required | `cpu_offload` | `BOOLEAN` | Boolean |
| Required | `image_encoder_2_path` | `STRING` | Text |
| Required | `image_encoder_path` | `STRING` | Text |
| Required | `ip_adapter_path` | `STRING` | Text |
| Output 1 | `INSTANTCHAR_PIPE` | `INSTANTCHAR_PIPE` | — |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
