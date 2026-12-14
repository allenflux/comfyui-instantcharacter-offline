<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="InstantCharacter · 让同一参考角色出现在不同场景中"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

用角色参考图和文字描述生成新的场景。调整 subject_scale 可以改变参考角色对画面的影响，方便在不同构图中复用同一角色。

## 使用示例

![加载本地角色模型 → 接入角色参考图 → 描述新场景并调整角色权重 → 生成角色场景图](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.6**　·　**3** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-instantcharacter-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **InstantCharacter Generate**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [InstantCharacter Generate](#node-1) | `InstantCharacterGenerate` | 8 / 1 | `IMAGE` |
| [InstantCharacter Load Model](#node-2) | `InstantCharacterLoadModel` | 3 / 0 | `INSTANTCHAR_PIPE` |
| [InstantCharacter Load Model From Local Checkpoints](#node-3) | `InstantCharacterLoadModelFromLocal` | 5 / 0 | `INSTANTCHAR_PIPE` |

<a name="node-1"></a>

### InstantCharacter Generate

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

<a name="node-2"></a>

### InstantCharacter Load Model

工作流标识 `InstantCharacterLoadModel`　·　菜单 `InstantCharacter`

![InstantCharacter Load Model · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cpu_offload` | `BOOLEAN` | 布尔值 |
| 必填 | `hf_token` | `STRING` | 文本 |
| 必填 | `ip_adapter_name` | `COMBO` | 下拉选项 |
| 输出 1 | `INSTANTCHAR_PIPE` | `INSTANTCHAR_PIPE` | — |

<a name="node-3"></a>

### InstantCharacter Load Model From Local Checkpoints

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

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
