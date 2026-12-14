# InstantCharacter

用角色参考图和文字描述生成新的场景。调整 subject_scale 可以改变参考角色对画面的影响，方便在不同构图中复用同一角色。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["加载本地角色模型"] --> B["接入角色参考图"] --> C["描述新场景并调整角色权重"] --> D["生成角色场景图"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.6**　·　**3** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-instantcharacter-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **InstantCharacter Generate**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [InstantCharacter Generate](#node-1) | `InstantCharacterGenerate` | 8 / 1 | `IMAGE` |
| [InstantCharacter Load Model](#node-2) | `InstantCharacterLoadModel` | 3 / 0 | `INSTANTCHAR_PIPE` |
| [InstantCharacter Load Model From Local Checkpoints](#node-3) | `InstantCharacterLoadModelFromLocal` | 5 / 0 | `INSTANTCHAR_PIPE` |

<a name="node-1"></a>

### InstantCharacter Generate

工作流标识 `InstantCharacterGenerate`　·　菜单 `InstantCharacter`

```mermaid
flowchart LR
    N["InstantCharacter Generate"]
    A["guidance_scale · FLOAT<br/>height · INT<br/>num_inference_steps · INT<br/>pipe · INSTANTCHAR_PIPE<br/>另有 4 项"] -->|必填| N
    B["subject_image · IMAGE"] -->|可选| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["InstantCharacter Load Model"]
    A["cpu_offload · BOOLEAN<br/>hf_token · STRING<br/>ip_adapter_name · COMBO"] -->|必填| N
    N -->|输出| Z["INSTANTCHAR_PIPE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cpu_offload` | `BOOLEAN` | 布尔值 |
| 必填 | `hf_token` | `STRING` | 文本 |
| 必填 | `ip_adapter_name` | `COMBO` | 下拉选项 |
| 输出 1 | `INSTANTCHAR_PIPE` | `INSTANTCHAR_PIPE` | — |

<a name="node-3"></a>

### InstantCharacter Load Model From Local Checkpoints

工作流标识 `InstantCharacterLoadModelFromLocal`　·　菜单 `InstantCharacter`

```mermaid
flowchart LR
    N["InstantCharacter Load Model From Local Checkpoints"]
    A["base_model_path · STRING<br/>cpu_offload · BOOLEAN<br/>image_encoder_2_path · STRING<br/>image_encoder_path · STRING<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["INSTANTCHAR_PIPE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_model_path` | `STRING` | 文本 |
| 必填 | `cpu_offload` | `BOOLEAN` | 布尔值 |
| 必填 | `image_encoder_2_path` | `STRING` | 文本 |
| 必填 | `image_encoder_path` | `STRING` | 文本 |
| 必填 | `ip_adapter_path` | `STRING` | 文本 |
| 输出 1 | `INSTANTCHAR_PIPE` | `INSTANTCHAR_PIPE` | — |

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
