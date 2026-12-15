# InstantCharacter

简体中文 · [English](README.en.md)

## 简介

用角色参考图和文字描述生成新的场景。

**主要功能**

- 分别指定本地基础模型、图像编码器和适配器路径
- 用 `subject_scale` 和 `guidance_scale` 分别调整角色与文本引导
- 支持将模型计算所需的部分组件卸载到 CPU

<a name="catalog"></a>

[查看全部 3 个节点及接线图](#ports)

## 示例

<details>
<summary>在新场景中复用角色</summary>

相关节点　[InstantCharacter Load Model From Local Checkpoints](#node-3) · [InstantCharacter Generate](#node-1)

![在新场景中复用角色](docs-cn/art/workflow.svg)

![InstantCharacter Load Model From Local Checkpoints 接线图](docs-cn/art/node-003.svg)

</details>

<details>
<summary>让参考角色在街头弹吉他</summary>

![让参考角色在街头弹吉他](assets/show.jpg)

</details>

## ComfyUI 工作流

在画布上添加 [InstantCharacter Load Model From Local Checkpoints](#node-3)。

选一张角色参考图，用提示词描述新的场景和构图。固定场景描述后逐步调整角色权重，观察人物外形与参考图的相似程度。

[用本地模型生成角色图像 · JSON](workflow/InstantCharacterFromLocal.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-instantcharacter-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `InstantCharacter Generate`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>InstantCharacter Generate</summary>

工作流标识 `InstantCharacterGenerate`　·　菜单 `InstantCharacter`

![InstantCharacter Generate · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `guidance_scale` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `height` | `INT` | 256 ～ 2048 |
| 必填 | `num_inference_steps` | `INT` | 1 ～ 100 |
| 必填 | `pipe` | `INSTANTCHAR_PIPE` | — |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `subject_scale` | `FLOAT` | 0.0 ～ 2.0 |
| 必填 | `width` | `INT` | 256 ～ 2048 |
| 可选 | `subject_image` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

</details>

<a name="node-2"></a>

<details>
<summary>InstantCharacter Load Model</summary>

工作流标识 `InstantCharacterLoadModel`　·　菜单 `InstantCharacter`

![InstantCharacter Load Model · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cpu_offload` | `BOOLEAN` | 布尔值 |
| 必填 | `hf_token` | `STRING` | 文本 |
| 必填 | `ip_adapter_name` | `COMBO` | 下拉选项 |
| 输出 1 | `INSTANTCHAR_PIPE` | `INSTANTCHAR_PIPE` | — |

</details>

<a name="node-3"></a>

<details>
<summary>InstantCharacter Load Model From Local Checkpoints</summary>

工作流标识 `InstantCharacterLoadModelFromLocal`　·　菜单 `InstantCharacter`

![InstantCharacter Load Model From Local Checkpoints · 接线图](docs-cn/art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_model_path` | `STRING` | 文本 |
| 必填 | `cpu_offload` | `BOOLEAN` | 布尔值 |
| 必填 | `image_encoder_2_path` | `STRING` | 文本 |
| 必填 | `image_encoder_path` | `STRING` | 文本 |
| 必填 | `ip_adapter_path` | `STRING` | 文本 |
| 输出 1 | `INSTANTCHAR_PIPE` | `INSTANTCHAR_PIPE` | — |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-instantcharacter-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-InstantCharacter](https://github.com/jax-explorer/ComfyUI-InstantCharacter) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `6` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
