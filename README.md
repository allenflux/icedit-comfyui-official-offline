<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="ICEdit · 用自然语言指令编辑图像的指定区域"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/173-icedit-diptych.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

把原图与编辑区域组成双联画布，将自然语言修改指令编码成 ICEdit 所需的条件。可直接使用上游节点处理过的图像，继续做局部或整体编辑。

## 使用示例

![载入待编辑图像 → 创建双联画布 → 编码文字修改指令 → 组合条件送入采样器](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**3** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install icedit-comfyui-official-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **DiptychCreate~**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [DiptychCreate~](#node-1) | `DiptychCreate` | 1 / 1 | `IMAGE` · `MASK` |
| [ICEFConditioning~](#node-2) | `ICEFConditioning` | 5 / 0 | `CONDITIONING` · `LATENT` |
| [InContextEditInstruction~](#node-3) | `InContextEditInstruction` | 2 / 0 | `CONDITIONING` |

<a name="node-1"></a>

### DiptychCreate~

工作流标识 `DiptychCreate`　·　菜单 `In-context_Editing_Framework`

![DiptychCreate~ · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 可选 | `image_input` | `IMAGE` | 图像批次 |
| 输出 1 | `diptych` | `IMAGE` | 图像批次 |
| 输出 2 | `maskDiptych` | `MASK` | 遮罩 |
| 输出 3 | `original_image` | `IMAGE` | 图像批次 |

<a name="node-2"></a>

### ICEFConditioning~

工作流标识 `ICEFConditioning`　·　菜单 `In-context_Editing_Framework`

![ICEFConditioning~ · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `In_context` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `diptych` | `IMAGE` | 图像批次 |
| 必填 | `maskDiptych` | `MASK` | 遮罩 |
| 输出 1 | `In_context` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-3"></a>

### InContextEditInstruction~

工作流标识 `InContextEditInstruction`　·　菜单 `In-context_Editing_Framework`

![InContextEditInstruction~ · 接线图](docs-cn/art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `editText` | `STRING` | 文本 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 输出 1 | `In_context` | `CONDITIONING` | 条件数据 |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# icedit-comfyui-official-offline

Offline-ready, memory-guarded repackaging of [ICEdit-ComfyUI-official](https://github.com/hayd-zju/ICEdit-ComfyUI-official) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`1` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
