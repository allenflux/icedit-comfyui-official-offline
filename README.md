# ICEdit

简体中文 · [English](README.en.md)

## 简介

把原图与编辑区域组成双联画布，将自然语言修改指令编码成 ICEdit 所需的条件。

**主要功能**

- 将原图与编辑区域拼成双栏图，并输出对应蒙版
- 通过 `editText` 输入自然语言编辑指令
- 分别输出负向条件和潜变量

<a name="catalog"></a>

[查看全部 3 个节点及接线图](#ports)

## 示例

<details>
<summary>用文字指令编辑图像</summary>

将原图与编辑区域并排放在同一张画布上，再用自然语言描述要修改的内容。上游节点已处理过的图像也能直接接入，继续做局部编辑。

相关节点　[DiptychCreate~](#node-1) · [InContextEditInstruction~](#node-3) · [ICEFConditioning~](#node-2)

![用文字指令编辑图像](docs-cn/art/workflow.svg)

![DiptychCreate~ 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>创建双栏编辑画布</summary>

通过 `image_input` 直接接入 `128 × 64` 的图像，将原图和编辑区域并排放置。

示例节点　[DiptychCreate~](#node-1)

![创建双栏编辑画布](docs-cn/art/node-001.svg)

</details>

<details>
<summary>将照片转换为水彩画</summary>

![将照片转换为水彩画](assets/ICEF_workflow.png)

</details>

## ComfyUI 工作流

[创建双栏编辑画布 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/173-icedit-diptych.json)

预览图尺寸应为 `1024 × 256` 像素。

[将照片转换为水彩画 · JSON](example_workflow/ICEF_workflow.json) · [不经放大直接编辑发色与衣纹 · JSON](example_workflow/ICEF_with_no_upscale_workflow.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install icedit-comfyui-official-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `DiptychCreate~`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>DiptychCreate~</summary>

工作流标识 `DiptychCreate`　·　菜单 `In-context_Editing_Framework`

![DiptychCreate~ · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 可选 | `image_input` | `IMAGE` | 图像批次 |
| 输出 1 | `diptych` | `IMAGE` | 图像批次 |
| 输出 2 | `maskDiptych` | `MASK` | 遮罩 |
| 输出 3 | `original_image` | `IMAGE` | 图像批次 |

</details>

<a name="node-2"></a>

<details>
<summary>ICEFConditioning~</summary>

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

</details>

<a name="node-3"></a>

<details>
<summary>InContextEditInstruction~</summary>

工作流标识 `InContextEditInstruction`　·　菜单 `In-context_Editing_Framework`

![InContextEditInstruction~ · 接线图](docs-cn/art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `editText` | `STRING` | 文本 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 输出 1 | `In_context` | `CONDITIONING` | 条件数据 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
