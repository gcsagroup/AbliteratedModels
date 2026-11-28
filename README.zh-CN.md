# GCSA Abliterated Models

[文档首页](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

目录收录了 Hugging Face 上的 24 个公开模型仓库。选择格式即可查看简体中文模型卡和下载说明。

## 模型选择

| 模型 | 简介 | Hugging Face 使用说明 |
| --- | --- | --- |
| [Inkling 2 Mini](#inkling) | 稀疏混合专家模型，支持文本和图像输入 | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.zh-CN.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF/blob/main/README.zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX/blob/main/README.zh-CN.md) |
| [LFM3-1.7B](#lfm3-text) | 1.7B 文本生成模型 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-CN.md) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF/blob/main/README_zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX/blob/main/README_zh-CN.md) |
| [Cua-S1 4B 0.2](#cua-s1) | 已合并 Cua-S1 多模态适配器的 Qwen3.5-4B | [BF16 / GGUF / MLX](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/blob/main/docs/zh-CN.md) |
| [LFM3-VL-2B](#lfm3-vl) | 支持图像和文本输入 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-CN.md) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF/blob/main/README_zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX/blob/main/README_zh-CN.md) |
| [Qwen3.8-27B](#qwen27) | 27B 视觉语言模型，可选 MTP | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-CN.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF/blob/main/docs/zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX/blob/main/docs/zh-CN.md) |
| [Qwen3.8-Flash-Next](#flash) | 基于 FP8 多模态 MoE 的实验版本 | [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF/blob/main/docs/zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX/blob/main/docs/zh-CN.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | 已合并 LoRA v2 的完整模型 | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/zh-CN.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/blob/main/docs/zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX/blob/main/docs/zh-CN.md) |
| [GLM-5.3-Flash LoRA](#glm) | 秩 1 独立适配器，需兼容基础模型 | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-CN.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-CN.md) |
| [Spark-X2.5-4B](#spark) | 使用自定义架构的 4B 文本生成模型 | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/zh-CN.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF/blob/main/docs/zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX/blob/main/docs/zh-CN.md) |

## 下载前准备

示例使用 macOS/Linux 终端。请在本文档仓库之外新建下载目录，并安装 [HF CLI](https://huggingface.co/docs/huggingface_hub/guides/cli)：

```bash
mkdir -p gcsa-models
cd gcsa-models
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U huggingface_hub
```

使用 `--include` 只下载选中的版本，整仓下载可能包含多份大型权重。可在下方任意 `hf download` 命令末尾添加 `--dry-run`，先查看文件与预计下载量。需要认证时执行 `hf auth login`。文件体积不等于推理内存需求，还需为 KV cache、运行时缓冲区及视觉/MTP 组件预留空间。

只安装需要的运行时：[vLLM](https://docs.vllm.ai/en/latest/getting_started/installation/) 用于受支持的 GPU 环境；[llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) 用于 GGUF；[MLX-VLM](https://github.com/Blaizzy/mlx-vlm) 用于 Qwen MLX；[MLX-LM](https://github.com/ml-explore/mlx-lm) 用于兼容的 GLM MLX 基础模型。版本较新并不保证支持这些具体架构，下载大型权重前应确认架构、量化及适配器支持。

<a id="inkling"></a>

## Inkling 2 Mini

Inkling 接受文本和图像输入，生成文本。使用 llama.cpp 处理图像时，需要支持 `inkling2_loop` 和 `inkling2v` 的版本。下例下载 Q4_K_M 模型和配套的 BF16 视觉投影文件。MLX 仓库的 `4bit/`、`6bit/`、`fp8-mxfp8/` 各有一个完整版本，专家权重保留源模型的混合精度。

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF \
  Inkling-2-Mini-Uncensored-Q4_K_M.gguf \
  mmproj-Inkling-2-Mini-BF16.gguf \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

这是文本生成模型。在支持 LFM3 的 llama.cpp 中加载一个 GGUF 文件即可，下例选择 Q4_K_M。Safetensors 仓库提供 BF16 和多种压缩格式，MLX 仓库根目录提供 4 位权重。

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF \
  LFM3-Q4_K_M.gguf \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

GCSA-AiLab 将 Cua-S1 的多模态 LoRA 合并到 Qwen3.5-4B，再导出各个格式。Transformers 完整模型位于 `HF/merged-bf16/`，MLX 版本位于 `MLX/4bit/`、`MLX/6bit/` 和 `MLX/8bit/`。用 llama.cpp 读取截图时，请同时下载一个语言 GGUF 和由同一组合并视觉权重导出的投影文件。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX \
  GGUF/cua-s1-4b-0.2-multimodal-Q4_K_M.gguf \
  GGUF/mmproj-cua-s1-4b-0.2-multimodal-F16.gguf \
  --local-dir ./models/cua-s1
```

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

基于 [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) 的社区衍生模型，支持图像和文本输入。Safetensors 根目录为 BF16，其他格式在 `FP8/`、`Int8/`、`Int4/` 和 `NVFP4/`。MLX 根目录为 4 位，另有 `6bit/`、`8bit/`、`BF16/`。

在 llama.cpp 中处理图像，需要同时加载一个语言 GGUF 和 `mmproj-LFM3-VL-F16.gguf`，并使用支持 LFM3-VL 图像输入的构建。以下示例下载 Q4_K_M 和配套视觉文件：

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF \
  LFM3-VL-Q4_K_M.gguf mmproj-LFM3-VL-F16.gguf \
  --local-dir ./models/lfm3-vl-gguf
```

Apple 芯片上请使用支持 LFM3-VL 的 MLX-VLM。模型卡记录了 CPU 完整性检查，未记录 Apple 设备推理测试。模型卡中的评测只适用于源 BF16 检查点。

<a id="qwen27"></a>

## Qwen3.8-27B Abliterated MTP

基于 [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)，这是支持文本、图像和视频任务的稠密多模态模型系列，实际功能取决于运行时。MTP（Multi-Token Prediction，多 token 预测）是可选的推测解码组件，建议先跑通普通文本生成。

| 格式 | 可用目录 | MTP / 视觉说明 |
|---|---|---|
| Safetensors | `BF16`、`INT8`、`INT4`、`FP8`、`FP4` | 量化版本包含 BF16 MTP；`BF16/` 当前没有 MTP 张量 |
| GGUF | `Q4_K_S`、`Q4_K_M`、`Q6_K`、`Q8_0` | 各目录包含主模型、视觉投影器和独立 BF16 MTP 文件 |
| MLX | `4bit`、`6bit`、`8bit` | MTP 权重与对应主模型使用相同精度 |

### Safetensors / vLLM

下载 INT4 后，用兼容的 vLLM 启动服务。量化版本使用 `compressed-tensors`，并非 AWQ 或 GPTQ。

```bash
hf download GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP \
  --include "INT4/*" \
  --local-dir ./models/qwen27
```

```bash
vllm serve ./models/qwen27/INT4 \
  --served-model-name gcsa-qwen27 \
  --dtype bfloat16 \
  --max-model-len 4096 \
  --host 127.0.0.1 --port 8000
```

使用下方的 [API 请求](#api) 测试。确认运行时支持该 MTP 布局后，可添加 `--speculative-config '{"method":"mtp","num_speculative_tokens":3}'`。如果运行时需要 `--trust-remote-code`，应先审阅模型提供的代码。

### GGUF / llama.cpp

```bash
hf download GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF \
  --include "Q4_K_M/*" \
  --local-dir ./models/qwen27-gguf
```

```bash
llama-server \
  --model ./models/qwen27-gguf/Q4_K_M/Qwen3.8-27B-Q4_K_M.gguf \
  --alias gcsa-qwen27 \
  --ctx-size 4096 \
  --host 127.0.0.1 --port 8000
```

图像输入需添加 `--mmproj ./models/qwen27-gguf/Q4_K_M/mmproj-Qwen3.8-27B-Q4_K_M.gguf`。兼容构建上启用 MTP 时，添加 `-md ./models/qwen27-gguf/Q4_K_M/mtp-Qwen3.8-27B-BF16.gguf --spec-type draft-mtp --spec-draft-n-max 3`。配套文件应来自同一版本目录。

### MLX / Apple silicon

```bash
hf download GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX \
  --include "4bit/*" \
  --local-dir ./models/qwen27-mlx
```

```bash
python -m pip install -U mlx-vlm
mlx_vlm.generate \
  --model ./models/qwen27-mlx/4bit \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

可选 MTP 设置，仅适用于包含 `qwen3_5_mtp` 拆分工具及对应生成参数的 MLX-VLM 构建：

```bash
python -m mlx_vlm.speculative.drafters.qwen3_5_mtp.split \
  --model ./models/qwen27-mlx/4bit \
  --output ./models/qwen27-mlx/4bit-mtp-draft

mlx_vlm.generate \
  --model ./models/qwen27-mlx/4bit \
  --draft-model ./models/qwen27-mlx/4bit-mtp-draft \
  --draft-kind mtp --draft-block-size 3 \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

<a id="flash"></a>

## Qwen3.8-Flash-Next FP8 Abliterated

源自 [Qwen/Qwen3.8-Flash-Next-FP8](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8)，这是以 GGUF 和 MLX 分发的实验性多模态 MoE 模型系列。仓库名称中的“FP8”表示源检查点，实际下载精度以下表为准。模型体积很大，请只选一个版本，并先确认磁盘和内存容量。

| 格式 | 实际目录 | 运行时要求 |
|---|---|---|
| GGUF | `Q4_KM`（Q4_K_M）、`Q6_K`、`Q8`（Q8_0） | 支持 `qwen4exp` 的 llama.cpp |
| MLX | `4bit`、`6bit`、`8bit`；根目录另有 `MTP/` | 支持 `qwen4_exp` 的 MLX-VLM |

### GGUF

以下使用当前 HF 文件清单中的单个主模型 GGUF 文件名。请先用兼容构建验证纯文本解码。

```bash
hf download GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF \
  --include "Q4_KM/*" \
  --local-dir ./models/flash-gguf
```

```bash
llama-server \
  --model ./models/flash-gguf/Q4_KM/Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf \
  --alias gcsa-flash \
  --ctx-size 4096 \
  --host 127.0.0.1 --port 8000
```

MTP 还要求构建支持 `draft-mtp`：添加 `-md ./models/flash-gguf/Q4_KM/mtp-Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf --spec-type draft-mtp --spec-draft-n-max 3`。不要混用不同量化版本的配套文件。当前 GGUF 清单没有独立视觉投影器，本文不承诺该 GGUF 的图像或视频使用流程。

### MLX

```bash
hf download GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX \
  --include "4bit/*" \
  --local-dir ./models/flash-mlx
```

安装明确支持 `qwen4_exp` 的构建后，可先使用以下文本生成示例：

```bash
python -m pip install -U mlx-vlm
mlx_vlm.generate \
  --model ./models/flash-mlx/4bit \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

独立 MTP 文件当前位于仓库根目录 `MTP/`，不是 `6bit/MTP/`。这些文件用于研究和运行时集成，不会自动加载，不能直接当作可用的 `--draft-model`。采用 MLX 文件格式也不表示通用 mlx-lm 已支持该架构。

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored

基于 [zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash)，已将拒答消融 LoRA v2 的修改合并进完整模型。**选择一个完整版本，下载后直接加载，不要再次叠加原始 LoRA。** 这些版本与下方的[独立适配器](#glm)是两种使用方式。

| HF 仓库 | 实际目录 | 格式 |
|---|---|---|
| GLM-5.3-Flash-Uncensored | `FP8/`、`NVFP4/` | 分块 FP8；`compressed-tensors` NVFP4A16 |
| GLM-5.3-Flash-Uncensored-MLX | `4bit/`、`8bit/` | MLX affine 量化，group size 128 |
| GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF | `Q4/`, `Q6/`, `Q8/` | GSQ-RCO 混合精度 Q4 / Q6；Q8_0 |

各目录是可以分别使用的格式，不需要拼接加载。运行时必须支持 GLM5-Next 及所选量化格式。LoRA 模型卡的评测是在另一个 NVFP4 基础模型上加载适配器后进行的，**没有测试这里的 FP8、NVFP4、MLX 或 GGUF 合并版本**。

### FP8 / NVFP4

下载 FP8 版本：

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored \
  --include "FP8/*" \
  --local-dir ./models/glm-full
```

通过支持 GLM5-Next 和分块 FP8 的运行时加载 `./models/glm-full/FP8`。安装兼容的 vLLM 构建且 GPU 内存充足时，可参考以下服务启动方式：

```bash
vllm serve ./models/glm-full/FP8 \
  --served-model-name gcsa-glm-uncensored \
  --max-model-len 4096 \
  --host 127.0.0.1 --port 8000
```

使用 NVFP4 时，将下载过滤条件改为 `NVFP4/*`，再用兼容 NVFP4A16 的运行时及加速器加载 `./models/glm-full/NVFP4`。两个版本均不需要 `--enable-lora` 或 `--lora-modules`。[API 请求](#api)中的模型名称使用 `gcsa-glm-uncensored`。

### MLX / Apple silicon

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX \
  --include "4bit/*" \
  --local-dir ./models/glm-full-mlx
```

MLX-LM 构建明确支持 GLM5-Next 及此量化布局时，直接指定完整模型目录，不传入适配器路径：

```bash
python -m pip install -U mlx-lm
mlx_lm.generate \
  --model ./models/glm-full-mlx/4bit \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

使用 8-bit 时，下载 `8bit/*` 并加载 `./models/glm-full-mlx/8bit`。这些文件采用 group size 128，词嵌入和 LM head 保留 BF16，affine scale/bias 使用 FP16。统一内存需在模型文件体积之外预留运行空间。HF 模型卡说明了加载要求，并未证明所有 mlx-lm 版本都兼容。

### RCO-GSQ GGUF / llama.cpp

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF \
  --include "Q4/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q4.gguf" \
  --local-dir ./models/glm-full-gguf
```

使用支持 GLM5-Next 的 llama.cpp 构建进行本地文本生成：

```bash
llama-cli \
  --model ./models/glm-full-gguf/Q4/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q4.gguf \
  --ctx-size 4096 \
  --prompt "Explain how rainbows form." \
  --n-predict 256
```

使用 [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/tree/main/Q6) 或 Q8_0 时，下载 `Q6/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` 或 `Q8/GLM-5.3-Flash-Uncensored-Q8_0.gguf`，再替换为对应的本地路径。不要另外加载 LoRA 适配器。

**Q4 表示体积类别，并非所有张量都是统一 Q4_K 格式。** 其量化分配来自社区的 [GSQ-RCO 复现](https://huggingface.co/pfeifferj/GLM-5.3-Flash-GSQ-RCO-GGUF)，混合使用 `Q2_K`、`Q3_K`、`Q4_K`、`Q8_0`、`BF16` 和 `F32` 张量类型。Q8_0 从合并 v2 后的 FP8 转换；Q4 则把 v2 合并进社区量化分配，并保留各张量选定的类型。当前文件清单没有独立视觉投影器，本示例仅涵盖文本推理。

<a id="glm"></a>

## GLM-5.3-Flash Abliterated LoRA

面向 [zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash) 的秩 1 适配器。**三个 GLM Abliterated-LoRA 仓库都只有适配器，需要另备兼容的基础模型。** V1 的修改更集中于后层；V2 将路由专家修改前移至前中层。模型卡报告 V2 在其测试基础模型上的分布偏移较小，并不代表所有任务或运行时都更好。

| 格式 | 实际文件 / 目录 |
|---|---|
| PEFT | `V1/`、`V2/`，各有 `adapter_config.json` 和 `adapter_model.safetensors` |
| MLX | `V1/`、`V2/`，各有 `adapter_config.json` 和 `adapters.safetensors` |
| GGUF | `GLM-5.3-Flash-Ablitered-LoRA-v1.gguf`、`GLM-5.3-Flash-Ablitered2-LoRA-v2.gguf` |

### PEFT 适配器 / vLLM

示例沿用模型卡的 NVFP4 基础模型服务方式。硬件必须支持该基础模型，vLLM 必须支持 GLM-5.3 MoE LoRA，包括专家 `down_proj` 张量。

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA \
  --include "V2/*" \
  --local-dir ./models/glm-lora
```

```bash
vllm serve RedHatAI/GLM-5.3-Flash-NVFP4 \
  --enable-lora --max-lora-rank 1 \
  --lora-modules gcsa-glm-v2=./models/glm-lora/V2 \
  --max-model-len 4096 \
  --host 127.0.0.1 --port 8000
```

API 的模型名称使用 `gcsa-glm-v2`。需要采用模型卡的推理设置时，在请求 JSON 中加入 `"reasoning_effort": "low"`。只调用基础模型而不指定 LoRA 别名，并不会选中这个适配器。

### GGUF / llama.cpp

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF \
  --include "GLM-5.3-Flash-Ablitered2-LoRA-v2.gguf" \
  --local-dir ./models/glm-lora-gguf
```

将 `/path/to/GLM-5.3-Flash-base.gguf` 替换为另行下载的兼容基础模型 GGUF 路径。构建必须支持 `glm5next` 及其 MoE 专家张量上的 LoRA。

```bash
llama-server \
  --model /path/to/GLM-5.3-Flash-base.gguf \
  --lora ./models/glm-lora-gguf/GLM-5.3-Flash-Ablitered2-LoRA-v2.gguf \
  --alias gcsa-glm-v2 \
  --ctx-size 4096 \
  --host 127.0.0.1 --port 8000
```

### MLX / Apple silicon

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX \
  --include "V2/*" \
  --local-dir ./models/glm-lora-mlx
```

将下方基础模型路径替换为兼容的 GLM-5.3-Flash MLX 检查点。MLX-LM 必须同时支持该架构及适配器的专家模块。路径区分大小写，应使用 `V2`，不是 `v2`。

```bash
python -m pip install -U mlx-lm
mlx_lm.generate \
  --model /path/to/GLM-5.3-Flash-MLX \
  --adapter-path ./models/glm-lora-mlx/V2 \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

使用 V1 时，下载 `V1/*` 并将适配器路径改为 `V1`；GGUF 则下载并选择表中的 V1 完整文件名。一次加载一个适配器版本。

<a id="spark"></a>

## Spark-X2.5-4B Abliterixed

基于 [XHToken/Spark-X2.5-4B](https://huggingface.co/XHToken/Spark-X2.5-4B) 的 4B 文本生成衍生模型，采用 Abliterix v24 trial 3 导出结果。它使用自定义 `spark2_5` 架构，结合全注意力与滑动窗口注意力。

| 格式 | 可用目录 | 兼容性 |
|---|---|---|
| Safetensors | `BF16`、`FP8`、`NVFP4` | 原生 BF16 或 `compressed-tensors`，需要兼容 Spark 的模型代码与内核 |
| GGUF | `Q4_K_M`、`Q6_K`、`Q8_0` | 需要支持 Spark 的 llama.cpp 构建 |
| MLX | `4bit`、`6bit`、`8bit` | 需要支持 Spark 的 MLX 实现 |

### Safetensors

下载一个版本。支持 Spark-X2.5 和 NVFP4 的 vLLM 构建可参考以下服务启动方式：

```bash
hf download GCSA-AiLab/Spark-X2.5-4B-Abliterixed \
  --include "NVFP4/*" \
  --local-dir ./models/spark
```

```bash
vllm serve ./models/spark/NVFP4 \
  --served-model-name gcsa-spark \
  --max-model-len 4096 \
  --host 127.0.0.1 --port 8000
```

如需使用 `BF16` 或 `FP8`，先下载对应版本并确认运行时支持，再修改模型目录。审阅随附代码后可能需要添加 `--trust-remote-code`，但此参数本身无法补齐 vLLM 缺失的架构或量化支持。

### GGUF

```bash
hf download GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF \
  --include "Q4_K_M/*" \
  --local-dir ./models/spark-gguf
```

模型卡注明转换使用 [XHToken/llama.cpp](https://github.com/XHToken/llama.cpp)。请使用明确支持 `spark2_5` 的构建，再运行：

```bash
llama-server \
  --model ./models/spark-gguf/Q4_K_M/XHToken--Spark-X2.5-4B-Abliterixed-v24-trial3-Q4_K_M.gguf \
  --alias gcsa-spark \
  --ctx-size 4096 \
  --host 127.0.0.1 --port 8000
```

### MLX

```bash
hf download GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX \
  --include "4bit/*" \
  --local-dir ./models/spark-mlx
```

请通过明确支持 Spark-X2.5 及随附 affine 量化的 MLX 实现加载 `./models/spark-mlx/4bit`。模型卡没有提供经过验证的通用 mlx-lm/MLX-VLM 推理命令，因此这里不承诺统一启动命令。

Spark 的 GGUF 和 MLX 模型卡记录的是结构核验，**没有进行推理测试**。公开的 NVFP4 评测也不是 GGUF、MLX、BF16 或 FP8 各自的独立实测。

<a id="api"></a>

## 测试本地 API

一次运行一个服务示例。模型加载完成后，在第二个终端发送简短请求：

```bash
curl --fail-with-body http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "gcsa-qwen27",
    "messages": [{"role": "user", "content": "Explain how rainbows form."}],
    "max_tokens": 256
  }'
```

使用其他系列时，将 `model` 改为对应的 `gcsa-flash`、`gcsa-glm-v2` 或 `gcsa-spark`；GLM 合并模型服务使用 `gcsa-glm-uncensored`。应检查响应是否包含非空回答，仅有服务进程运行并不代表推理成功。内存不足时可缩短上下文或选择更小的受支持版本。MTP 是可选优化，不保证一定加速。

## 来源条款与验证范围

| 系列 | HF 模型卡标注的许可证 |
|---|---|
| Qwen3.8-27B | Apache-2.0 |
| Qwen3.8-Flash-Next | Qwen Community License 1.0（HF 元数据标为 `other`） |
| GLM-5.3-Flash Uncensored | MIT |
| GLM-5.3-Flash LoRA | MIT；另行下载的基础模型还需遵守其适用条款 |
| Spark-X2.5-4B | Apache-2.0 |
| Inkling 2 Mini | Apache-2.0 |
| Cua-S1 4B 0.2 | Apache-2.0 |
| LFM3-1.7B / LFM3-VL-2B | LFM Open License v1.0 |

目录中的 HF 链接是模型介绍、格式详情和使用前提的来源。使用前请阅读各模型卡及 [Flash-Next 基础模型许可证](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE)；本文档不改变任何权重的授权条款。请选择明确支持该架构和格式的运行时，查看对应模型卡的许可证，并按实际任务验证输出质量与安全保护。权重改动可能影响拒答行为。模型文件从 Hugging Face 下载。

文档检查覆盖模型目录完整性、当前 HF 路径、下载过滤条件、Shell 语法、链接及七语目录链接。**本次文档整理未下载模型权重，也没有重新运行模型推理或基准评测。** 条件式示例需要上述兼容运行时与硬件，不代表当前每个软件包版本都支持所有模型。
