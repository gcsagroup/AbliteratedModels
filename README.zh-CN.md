# GCSA Abliterated Models

[文档首页](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[按版本下载 · 101](DOWNLOADS.zh-CN.md)**

在 oMLX 中搜索完整仓库 ID，核对名称末尾的格式和精度。Cua-S1 有 3 个 MLX 独立仓、4 个 GGUF 独立仓。原合集只作来源参考，整仓下载会取回多个版本。

## 模型选择

以下示例供试用。图像、视频和工具调用取决于所选版本的组件及运行端支持。

| 模型 | 适合的任务 | 精度与格式 |
| --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4) | 结合截图与代码排查界面问题，编写测试 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |
| [Hy4 Flash](#hy4) | 跨长文档追踪版本变化，定位原文 | [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/README_zh.md) |
| [Hy4 Flash LoRA](#hy4-lora) | 在 Hy4 基座上对比适配前后的回答 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README.md) |
| [Inkling 2 Mini](#inkling) | 把白板草图转成流程图代码 | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/zh-CN.md) |
| [LFM3-1.7B](#lfm3-text) | 在本地从文本提取字段，生成 JSON 或工具参数 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/zh-CN.md) |
| [Cua-S1 4B 0.2](#cua-s1) | 根据截图和目标，从候选操作中选出下一步 | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/zh-CN.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| [LFM3-VL-2B](#lfm3-vl) | 在设备端读取票据、图表和截图 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/zh-CN.md) |
| [Qwen3.8-27B](#qwen27) | 核对报告与图表，支持可选的 MTP 推测解码 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/zh-CN.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora) | 在兼容基座上对照评估脱敏审计日志摘要 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-CN.md) |
| [Qwen3.8-Flash-Next](#flash) | 跨文档和代码追踪 API 变更，规划迁移 | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/zh-CN.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | 结合代码与日志定位故障，生成回归测试 | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/zh-CN.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/zh-CN.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |
| [GLM-5.3-Flash LoRA](#glm) | 在 GLM 基座上对比 V1 与 V2 的回答 | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-CN.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-CN.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-CN.md) |
| [Spark-X2.5-4B](#spark) | 多语对话、界面翻译和短代码解释 | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/zh-CN.md) |

<a id="pilot-downloads"></a>

## oMLX 选档示例

[Qwen4 MLX 4-bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [Cua-S1 MLX 4-bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/zh-CN.md) · [Cua-S1 GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/zh-CN.md)

GGUF 搜索结果里也有旧合集。在 oMLX 中搜 `gcsa cua q4` 可直达 Q4_K_M，搜 `gcsa cua gguf-q` 可对比 Q4、Q6、Q8 三档，搜 `gcsa cua gguf bf16` 可找到 BF16。

每个 GGUF 独立仓只含一种主模型精度。请将全部分卷和随附的视觉投影放在同一目录。可选的独立 MTP 文件从原仓对应精度目录另取。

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

## 每个目录只下载一个版本

先加 `--dry-run` 预览。多个筛选规则分别使用 `--include`，或直接列出准确文件名。选仓根版本时只排除其他量化目录，保留模型代码、分词器、处理器、索引引用的分片及所需子目录。Qwen4 须保留 `tokenizer-compat/` 和 `tiktoken.model`。LFM3 的 BF16 或 MLX 4 位根版本只排除其他档位子目录。 预览与所需文件一致后，去掉 `--dry-run` 再执行下载。

Flash-Next GGUF 每档只有一个主文件，文本解码下载该文件即可。可选 MTP 取原仓对应精度目录中的 `mtp-*.gguf`。MLX 的可选 `MTP/` 位于原仓根目录，含索引和 14 个分片。Qwen3.8-27B GGUF 的视觉投影必须与档位匹配，独立 BF16 MTP 仅在启用推测解码时另取。原生 INT4、INT8、FP8、FP4 均需保留索引引用的 MTP 权重。Inkling 源权重还需保留单独的 `mtp.safetensors`。

<a id="hy4"></a>

## Hy4 Flash

Hy4 Flash 可结合长文和图片回答问题，跨多版产品手册、修订记录和附录逐条梳理变更，找出前后矛盾的说明。

**示例问题**

> 逐版核对保修期限，列出变动前后的条款、版本号和页码，标出附录中仍沿用旧期限的段落。

**使用提示**　腾讯基座的上下文上限约为 100 万词元，实际长度受运行环境和内存限制。读图需视觉组件，GGUF 版还需配套的 mmproj。

[来源模型](https://huggingface.co/tencent/Hy4-flash-FP8)

Hy4 原仓根目录提供 FP8/BF16 混合权重。选 NVFP4 时下载完整 `NVFP4/`，保留索引引用的所有分片。MLX 选择整个 `4bit/` 或 `8bit/`，包括四个 `engram-*.bin`（合计 61.47 GiB）、`hy4_mlx/`、`dfly.safetensors`、`dfly_head.safetensors` 和 `vision.safetensors`，并使用支持 Hy4 的运行时。

Hy4 GGUF 每档九个分卷。处理图像还需 `hy4_trial22_mmproj.gguf`，本地自动配对时把投影与主文件放在同一目录。本轮未测试图像推理。独立 PEFT LoRA 需要显式指定兼容的 `tencent/Hy4-flash-FP8` 基座。

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

通用混合专家模型能读长文、分步推理，生成说明、代码与测试。运行端支持时可理解图像和视频，如对照截图排查布局问题。

**示例问题**

> 对照手机截图和这段 CSS，找出结算按钮被遮挡的原因，给出最小改动和一个窄屏测试用例。

**使用提示**　A3B 表示语言模型每个词元约激活 30 亿参数。估算内存时还要计入其余专家权重、n-gram 嵌入和上下文缓存。

[来源模型](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)

在 Apple 芯片的 Mac 上使用 oMLX 时，选择独立的 **MLX 4 位**仓库，约 **30.41 GiB**。请保留全部 69 个分片、索引和原生分词器文件，先确认运行端支持 Qwen4。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

本次用 oMLX 0.8.6rc2 自带下载器按原仓精确文件清单下载了 MLX 4 位版。哈希与索引核验通过，oMLX 能识别模型。仅用 `2+3` 测试文本推理，得到 `5`。未做基准评测或图像测试。 oMLX 默认拒绝加载自定义代码。Qwen4 测试仅在隔离进程中启用 `trust_remote_code`。请先核对代码，只对可信模型开启此选项。

使用其他运行端时，可先用以下命令预览下载内容。只在选定的命令中去掉 `--dry-run`。

原生 Safetensors 仓的根目录为 FP8，另有独立的 INT4、INT8 和 NVFP4 目录。INT4 目录约 **42.29 GiB**。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored \
  --include "INT4/*" \
  --local-dir ./models/qwen4-int4 --dry-run
```

Q4_K_M 独立仓包含 21 个分卷和视觉投影，共 **32.64 GiB**。使用支持 `qwen4exp`、原生分词器、PLE IQ4_NL 和 HC 的构建加载第一卷。MTP 可选。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/qwen4-gguf --dry-run
```

<a id="inkling"></a>

## Inkling 2 Mini

Inkling 2 Mini 是稀疏混合专家模型，能结合图像和文字生成解释或代码，适合把手绘草图转成可编辑的流程图。

**示例问题**

> 把白板上的退货流程转成 Mermaid 代码。列出只有一个出口的判断节点，别自行补画分支。

**使用提示**　请对照原图核实模糊箭头的方向。若要让模型调用渲染器预览，应用须提供工具，运行端须支持 Inkling 工具调用。

[来源模型](https://huggingface.co/thinkingmachines/Inkling-2-Mini)

Inkling 接受文本和图像输入，生成文本。使用 llama.cpp 处理图像时，需要支持 `inkling2_loop` 和 `inkling2v` 的版本。下例下载 Q4_K_M 模型和配套的 BF16 视觉投影文件。MLX 仓库的 `4bit/`、`6bit/`、`fp8-mxfp8/` 各有一个完整版本，专家权重保留源模型的混合精度。

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

LFM3-1.7B 是面向本地助手的轻量文本模型。它能从消息中提取字段、生成结构化数据，也能根据工具定义填写调用参数。

**示例问题**

> 小林周五前校对海报，小周负责印刷。按负责人、任务、截止日输出 JSON，缺失值用 null。

**使用提示**　涉及具体业务知识时请附上相关资料。复杂的多步推理和自主编程超出这款小模型的推荐范围。

[来源模型](https://huggingface.co/LiquidAI/LFM3-1.7B)

这是文本生成模型。在支持 LFM3 的 llama.cpp 中加载一个 GGUF 文件即可，下例选择 Q4_K_M。Safetensors 仓库提供 BF16 和多种压缩格式，MLX 仓库根目录提供 4 位权重。

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

Cua-S1 根据屏幕截图和操作目标，从候选控件或动作中选出下一步。桌面助手可用它判断如何在应用中导航。

**示例问题**

> 我要把日历从月视图切换到周视图。请看截图，只返回应该点击的按钮编号。

**使用提示**　应用负责给控件编号、执行点击并回传新截图。界面变化后要更新候选列表。

[来源模型](https://huggingface.co/cua-ai/cua-s1-4b-0.2)

GCSA-AiLab 将 Cua-S1 的多模态 LoRA 合并到 Qwen3.5-4B，再导出各个格式。 [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/zh-CN.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/zh-CN.md)

MLX 4 位版约 **2.85 GiB**，含处理器文件和 BF16 视觉组件。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

本次用 oMLX 0.8.6rc2 自带下载器按原仓精确文件清单下载了 MLX 4 位版。哈希与索引核验通过，oMLX 能识别模型。仅用 `2+3` 测试文本推理，得到 `5`。未做基准评测或图像测试。

用 GGUF 读取截图时，选择 Q4_K_M 和配套的 F16 视觉投影，共 **3.18 GiB**。两个文件放在同一目录。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

本次用 oMLX 0.8.6rc2 自带下载器按文件名从原仓下载 Q4_K_M 和 F16 视觉投影。哈希校验和扫描配对均通过。推理需要兼容的运行后端。测试机未安装 Splash，未运行 GGUF 推理。

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

LFM3-VL-2B 面向设备端图像理解，可根据图片和文字问题作答。适合从票据中提取字段、读图表或指出应用截图中某个控件的位置。

**示例问题**

> 读这张用电量柱状图，列出用电量最高的两个月及其读数。保留纵轴单位，估算值请标明。

**使用提示**　优先一次问清一个视觉问题。小字或刻度密集时，裁出相关区域并保留图例和坐标轴。

[来源模型](https://huggingface.co/LiquidAI/LFM3-VL-2B)

基于 [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) 的社区衍生模型，支持图像和文本输入。Safetensors 根目录为 BF16，其他格式在 `FP8/`、`Int8/`、`Int4/` 和 `NVFP4/`。MLX 根目录为 4 位，另有 `6bit/`、`8bit/`、`BF16/`。

在 llama.cpp 中处理图像，需要同时加载一个语言 GGUF 和 `mmproj-LFM3-VL-F16.gguf`，并使用支持 LFM3-VL 图像输入的构建。以下示例下载 Q4_K_M 和配套视觉文件：

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Apple 芯片上请使用支持 LFM3-VL 的 MLX-VLM。模型卡记录了 CPU 完整性检查，未记录 Apple 设备推理测试。模型卡中的评测只适用于源 BF16 检查点。

<a id="qwen27"></a>

## Qwen3.8-27B Abliterated MTP

稠密多模态基座可理解文本、图像和视频，支持调节推理深度，能生成回答、代码或供应用执行的工具调用请求。例如，可对照报告图表和正文核对数据。

**示例问题**

> 对照折线图和月报，找出正文把同比写成环比的地方，列出月份、数值和修订后的句子。

**使用提示**　图像输入需要视觉组件。MTP 用于推测解码，可先关闭它验证回答，再用同一批问题比较开启前后的生成速度。

[来源模型](https://huggingface.co/Qwen/Qwen3.8-27B)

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
hf download GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M \
  --local-dir ./models/qwen27-gguf
```

```bash
llama-server \
  --model ./models/qwen27-gguf/Qwen3.8-27B-Q4_K_M.gguf \
  --alias gcsa-qwen27 \
  --ctx-size 4096 \
  --host 127.0.0.1 --port 8000
```

可选的 MTP 文件从原仓对应精度目录另取。核对预览后移除 `--dry-run` 再下载。

```bash
hf download GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF \
  Q4_K_M/mtp-Qwen3.8-27B-BF16.gguf \
  --local-dir ./models/qwen27-gguf --dry-run
```

图像输入需添加 `--mmproj ./models/qwen27-gguf/mmproj-Qwen3.8-27B-Q4_K_M.gguf`。兼容构建上启用 MTP 时，添加 `-md ./models/qwen27-gguf/Q4_K_M/mtp-Qwen3.8-27B-BF16.gguf --spec-type draft-mtp --spec-draft-n-max 3`。请使用同一精度的配套文件。

### MLX / Apple silicon

```bash
hf download GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit \
  --local-dir ./models/qwen27-mlx/4bit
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

这款实验性混合专家模型用稀疏注意力处理长文本，可分步推理、生成代码和工具调用请求。适合对照多份文档和代码，追踪接口变更并规划迁移。

**示例问题**

> 对照两版 API 文档和这三个客户端，按调用位置列出已弃用的参数、替代写法和需要补的测试。

**使用提示**　FP8 指源模型精度。实际下载精度以所选版本为准。当前 GGUF 没有独立视觉投影，建议先用纯文本和代码验证。

[来源模型](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8)

源自 [Qwen/Qwen3.8-Flash-Next-FP8](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8)，这是以 GGUF 和 MLX 分发的实验性多模态 MoE 模型系列。仓库名称中的“FP8”表示源检查点，实际下载精度以下表为准。模型体积很大，请只选一个版本，并先确认磁盘和内存容量。

| 格式 | 实际目录 | 运行时要求 |
|---|---|---|
| GGUF | `Q4_KM`（Q4_K_M）、`Q6_K`、`Q8`（Q8_0） | 支持 `qwen4exp` 的 llama.cpp |
| MLX | `4bit`、`6bit`、`8bit`；根目录另有 `MTP/` | 支持 `qwen4_exp` 的 MLX-VLM |

### GGUF

以下使用当前 HF 文件清单中的单个主模型 GGUF 文件名。请先用兼容构建验证纯文本解码。

```bash
hf download GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M \
  --local-dir ./models/flash-gguf
```

```bash
llama-server \
  --model ./models/flash-gguf/Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf \
  --alias gcsa-flash \
  --ctx-size 4096 \
  --host 127.0.0.1 --port 8000
```

可选的 MTP 文件从原仓对应精度目录另取。核对预览后移除 `--dry-run` 再下载。

```bash
hf download GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF \
  Q4_KM/mtp-Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf \
  --local-dir ./models/flash-gguf --dry-run
```

MTP 还要求构建支持 `draft-mtp`：添加 `-md ./models/flash-gguf/Q4_KM/mtp-Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf --spec-type draft-mtp --spec-draft-n-max 3`。不要混用不同量化版本的配套文件。当前 GGUF 清单没有独立视觉投影器，本文不承诺该 GGUF 的图像或视频使用流程。

### MLX

```bash
hf download GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit \
  --local-dir ./models/flash-mlx/4bit
```

安装明确支持 `qwen4_exp` 的构建后，可先使用以下文本生成示例：

```bash
python -m pip install -U mlx-vlm
mlx_vlm.generate \
  --model ./models/flash-mlx/4bit \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

独立 MTP 文件当前位于原仓根目录 `MTP/`，不是 `6bit/MTP/`。这些文件用于研究和运行时集成，不会自动加载，不能直接当作可用的 `--draft-model`。采用 MLX 文件格式也不表示通用 mlx-lm 已支持该架构。

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored

GLM-5.3-Flash 可结合需求、代码和测试日志排错，追踪跨文件调用，给出修复建议和回归测试草稿。

**示例问题**

> 结合这段订单代码和失败日志，找出重试后重复扣库存的路径，给出最小修改和一个能复现问题的测试。

**使用提示**　完整版已合并 LoRA V2。上游基座支持读图，本系列 GGUF 未附独立视觉投影，建议用于文本。请在项目中运行生成的测试。

[来源模型](https://huggingface.co/zai-org/GLM-5.3-Flash)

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
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit \
  --local-dir ./models/glm-full-mlx/4bit
```

MLX-LM 构建明确支持 GLM5-Next 及此量化布局时，直接指定完整模型目录，不传入适配器路径：

```bash
python -m pip install -U mlx-lm
mlx_lm.generate \
  --model ./models/glm-full-mlx/4bit \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

使用 8-bit 时，下载 [MLX 8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) 并加载 `./models/glm-full-mlx/8bit`。这些文件采用 group size 128，词嵌入和 LM head 保留 BF16，affine scale/bias 使用 FP16。统一内存需在模型文件体积之外预留运行空间。HF 模型卡说明了加载要求，并未证明所有 mlx-lm 版本都兼容。

### RCO-GSQ GGUF / llama.cpp

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4 \
  --local-dir ./models/glm-full-gguf
```

使用支持 GLM5-Next 的 llama.cpp 构建进行本地文本生成：

```bash
llama-cli \
  --model ./models/glm-full-gguf/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q4.gguf \
  --ctx-size 4096 \
  --prompt "Explain how rainbows form." \
  --n-predict 256
```

使用 [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/zh-CN.md) 或 [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/zh-CN.md) 时，下载 `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` 或 `GLM-5.3-Flash-Uncensored-Q8_0.gguf`，再替换为对应的本地路径。不要另外加载 LoRA 适配器。

**Q4 表示体积类别，并非所有张量都是统一 Q4_K 格式。** 其量化分配来自社区的 [GSQ-RCO 复现](https://huggingface.co/pfeifferj/GLM-5.3-Flash-GSQ-RCO-GGUF)，混合使用 `Q2_K`、`Q3_K`、`Q4_K`、`Q8_0`、`BF16` 和 `F32` 张量类型。Q8_0 从合并 v2 后的 FP8 转换；Q4 则把 v2 合并进社区量化分配，并保留各张量选定的类型。当前文件清单没有独立视觉投影器，本示例仅涵盖文本推理。

<a id="glm"></a>

## GLM-5.3-Flash Abliterated LoRA

这两款秩为 1 的 LoRA 调整 GLM-5.3-Flash 的拒答行为。固定提示词和采样设置，比较基座、V1 和 V2 各自保留的关键信息。

**示例问题**

> 把这则暴雨预警改写成三句适合小学生阅读的通知。保留生效时间、受影响地区和避险建议。

**使用提示**　另备兼容基座，每次只加载一款。V1 的改动集中在较后层，V2 将部分路由专家的改动移至前中层。

[来源模型](https://huggingface.co/zai-org/GLM-5.3-Flash)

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

Spark-X2.5-4B 有 40 亿参数，适合多语对话、翻译、改写和解释短代码。翻译软件界面时，可附上术语表并要求按原格式输出。

**示例问题**

> 把这些按钮和报错提示翻译成英文和日文。保留每行的键名、占位符和换行符，按原顺序输出。

**使用提示**　运行端须支持 spark2_5 混合注意力架构。GGUF 和 MLX 版转换时做了结构检查，未测试推理。

[来源模型](https://huggingface.co/XHToken/Spark-X2.5-4B)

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
hf download GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M \
  --local-dir ./models/spark-gguf
```

模型卡注明转换使用 [XHToken/llama.cpp](https://github.com/XHToken/llama.cpp)。请使用明确支持 `spark2_5` 的构建，再运行：

```bash
llama-server \
  --model ./models/spark-gguf/XHToken--Spark-X2.5-4B-Abliterixed-v24-trial3-Q4_K_M.gguf \
  --alias gcsa-spark \
  --ctx-size 4096 \
  --host 127.0.0.1 --port 8000
```

### MLX

```bash
hf download GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit \
  --local-dir ./models/spark-mlx/4bit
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
| Qwen4-35B-A3B | Apache-2.0 |
| Hy4 Flash | [Tencent Hy](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/LICENSE) |
| Qwen3.8-27B | Apache-2.0 |
| Qwen3.8-Flash-Next | Qwen Community License 1.0（HF 元数据标为 `other`） |
| GLM-5.3-Flash Uncensored | MIT |
| GLM-5.3-Flash LoRA | MIT；另行下载的基础模型还需遵守其适用条款 |
| Spark-X2.5-4B | Apache-2.0 |
| Inkling 2 Mini | Apache-2.0 |
| Cua-S1 4B 0.2 | Apache-2.0 |
| LFM3-1.7B / LFM3-VL-2B | LFM Open License v1.0 |

目录中的 HF 链接是模型介绍、格式详情和使用前提的来源。使用前请阅读各模型卡及 [Flash-Next 基础模型许可证](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE)；本文档不改变任何权重的授权条款。请选择明确支持该架构和格式的运行时，查看对应模型卡的许可证，并按实际任务验证输出质量与安全保护。权重改动可能影响拒答行为。模型文件从 Hugging Face 下载。

本文验证的是下载文件选择。两项文本生成测试使用原仓 MLX 4 位权重，本轮未做视觉、性能或 GGUF 推理评测。

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

这个秩为 64 的 PEFT 适配器调整 Hy4 Flash 的拒答行为。对比加载前后对同一段对话的回复，检查是否切题、有无遗漏。

**示例问题**

> 把这段退款争议对话整理成客服交接单，分开写明双方已确认的事实和仍需核实的说法。

**使用提示**　需另备腾讯 Hy4-flash-FP8。若运行端不支持在路由专家的上投影层加载 LoRA，可选已合并版。

[来源模型](https://huggingface.co/tencent/Hy4-flash-FP8)

[模型说明](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README.md)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

可用这份秩为 16 的 PEFT LoRA 评估防御性任务。提供脱敏日志和审计规则，对比加载前后的事件时间线、证据引用和缺失信息标注。

**示例问题**

> 按时间整理这组权限变更记录，逐项引用日志编号，标出哪些变更缺少审批记录。

**使用提示**　需要另备兼容的 GCSA Qwen3.8-27B 基座。训练奖励不能说明审计准确率，结论应由人工复核。

[来源模型](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP)

[模型说明](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-CN.md)
