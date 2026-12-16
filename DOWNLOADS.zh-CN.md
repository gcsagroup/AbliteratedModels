# 按版本下载

[English](DOWNLOADS.en.md) · [简体中文](DOWNLOADS.zh-CN.md) · [繁體中文](DOWNLOADS.zh-TW.md) · [日本語](DOWNLOADS.ja.md) · [한국어](DOWNLOADS.ko.md) · [Français](DOWNLOADS.fr.md) · [Português](DOWNLOADS.pt.md)

[← 指南](README.zh-CN.md)

每种精度单独下载。文件数与容量按模型文件及配套依赖估算，排除文档、清单和可选的独立 MTP。GGUF 要保留所有分卷和配套视觉投影。LoRA 需要另备兼容基座。下载验证不代表推理兼容。 [可选 MTP 组件](#mtp)

下表以原版模型为准。B 表示十亿参数，激活量按每个词元计算。上下文以词元为单位，实际可用长度和输入类型取决于下载版本、运行环境和内存。

<a id="qwen4-35b-a3b-uncensored"></a>

## Qwen4-35B-A3B · Safetensors

**35B + 20B n-gram + 2B MTP · 激活 3B · 1,048,576 词元** · 长文推理、图像和视频理解、编程 · [能力与示例](README.zh-CN.md#qwen4) · [历史评测](README.zh-CN.md#eval-qwen4)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| INT4 | 51 | 42.285 | [Qwen4-35B-A3B-Uncensored-INT4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT4/blob/main/docs/zh-CN.md) |
| INT8 | 51 | 56.867 | [Qwen4-35B-A3B-Uncensored-INT8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT8/blob/main/docs/zh-CN.md) |
| NVFP4 | 51 | 43.692 | [Qwen4-35B-A3B-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-NVFP4/blob/main/docs/zh-CN.md) |
| FP8 | 51 | 56.067 | [Qwen4-35B-A3B-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-FP8/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive/blob/main/README.md)

<a id="qwen4-35b-a3b-uncensored-mlx"></a>

## Qwen4-35B-A3B · MLX

**35B + 20B n-gram + 2B MTP · 激活 3B · 1,048,576 词元** · 长文推理、图像和视频理解、编程 · [能力与示例](README.zh-CN.md#qwen4) · [历史评测](README.zh-CN.md#eval-qwen4)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 85 | 30.885 | [Qwen4-35B-A3B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) |
| 6bit | 112 | 43.913 | [Qwen4-35B-A3B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) |
| 8bit | 182 | 56.942 | [Qwen4-35B-A3B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/README_zh.md)

<a id="qwen4-35b-a3b-uncensored-gguf"></a>

## Qwen4-35B-A3B · GGUF

**35B + 20B n-gram + 2B MTP · 激活 3B · 1,048,576 词元** · 长文推理、图像和视频理解、编程 · [能力与示例](README.zh-CN.md#qwen4) · [历史评测](README.zh-CN.md#eval-qwen4)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4_K_M | 22 | 32.644 | [Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q6_K | 22 | 39.089 | [Qwen4-35B-A3B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 22 | 46.355 | [Qwen4-35B-A3B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/README_zh.md)

<a id="hy4-flash-uncensored-mlx"></a>

## Hy4 Flash · MLX

**220B · 激活 12B · 1,048,576 词元** · 长文档与图像理解、跨文档推理 · [能力与示例](README.zh-CN.md#hy4) · [历史评测](README.zh-CN.md#eval-hy4)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 79 | 147.627 | [Hy4-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) |
| 8bit | 107 | 219.562 | [Hy4-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/README_zh.md)

<a id="hy4-flash-uncensored-gguf"></a>

## Hy4 Flash · GGUF

**220B · 激活 12B · 1,048,576 词元** · 长文档与图像理解、跨文档推理 · [能力与示例](README.zh-CN.md#hy4) · [历史评测](README.zh-CN.md#eval-hy4)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4_K_M | 10 | 151.336 | [Hy4-Flash-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q8_0 | 10 | 217.803 | [Hy4-Flash-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/README_zh.md)

<a id="hy4-flash-uncensored"></a>

## Hy4 Flash · Safetensors

**220B · 激活 12B · 1,048,576 词元** · 长文档与图像理解、跨文档推理 · [能力与示例](README.zh-CN.md#hy4) · [历史评测](README.zh-CN.md#eval-hy4)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| NVFP4 | 116 | 153.633 | [Hy4-Flash-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-NVFP4/blob/main/docs/zh-CN.md) |
| FP8 + BF16 | 155 | 268.679 | [Hy4-Flash-Uncensored-FP8-BF16](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-FP8-BF16/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive/blob/main/README.md)

## Hy4-Flash-Uncensored-LoRA

**LoRA r=64 · 基座 220B · 1,048,576 词元** · 对比 Hy4 适配前后的回复 · [能力与示例](README.zh-CN.md#hy4-lora) · [历史评测](README.zh-CN.md#eval-hy4-lora)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| LoRA | 2 | 0.102 | [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA) · [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README.md)

<a id="inkling-2-mini-uncensored-mlx"></a>

## Inkling 2 Mini · MLX

**26.4B · 激活 3.4B · 1,048,576 词元** · 多语图文对话、编程、检索问答、工具调用 · [能力与示例](README.zh-CN.md#inkling) · [历史评测](README.zh-CN.md#eval-inkling)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 13 | 16.105 | [Inkling-2-Mini-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) |
| 6bit | 13 | 16.471 | [Inkling-2-Mini-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) |
| fp8-mxfp8 | 13 | 16.791 | [Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/README.zh-CN.md)

<a id="inkling-2-mini-uncensored-gguf"></a>

## Inkling 2 Mini · GGUF

**26.4B · 激活 3.4B · 1,048,576 词元** · 多语图文对话、编程、检索问答、工具调用 · [能力与示例](README.zh-CN.md#inkling) · [历史评测](README.zh-CN.md#eval-inkling)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4_K_M | 2 | 16.875 | [Inkling-2-Mini-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q6_K | 2 | 22.474 | [Inkling-2-Mini-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 2 | 26.507 | [Inkling-2-Mini-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/README.zh-CN.md)

## Inkling-2-Mini-Uncensored

**26.4B · 激活 3.4B · 1,048,576 词元** · 多语图文对话、编程、检索问答、工具调用 · [能力与示例](README.zh-CN.md#inkling) · [历史评测](README.zh-CN.md#eval-inkling)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| NVFP4 | 11 | 18.802 | [Inkling-2-Mini-Uncensored](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.zh-CN.md)

## Cua-S1 4B 0.2

**基座 4B · 262,144 词元** · 识别界面控件，从候选操作中选择下一步 · [能力与示例](README.zh-CN.md#cua-s1) · [历史评测](README.zh-CN.md#eval-cua-s1)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| Transformers BF16 | 14 | 8.483 | [cua-s1-4b-0.2-Transformers-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/zh-CN.md) |
| MLX/4bit | 11 | 2.851 | [cua-s1-4b-0.2-MLX-4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/zh-CN.md) |
| MLX/6bit | 11 | 3.830 | [cua-s1-4b-0.2-MLX-6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/zh-CN.md) |
| MLX/8bit | 11 | 4.809 | [cua-s1-4b-0.2-MLX-8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/zh-CN.md) |
| GGUF BF16 | 2 | 8.472 | [cua-s1-4b-0.2-GGUF-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/zh-CN.md) |
| GGUF Q4_K_M | 2 | 3.179 | [cua-s1-4b-0.2-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| GGUF Q6_K | 2 | 3.852 | [cua-s1-4b-0.2-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| GGUF Q8_0 | 2 | 4.801 | [cua-s1-4b-0.2-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive) · [指南](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/zh-CN.md)

## Qwen3.8-27B-CyberSecurity-LoRA

**LoRA r=16 · 基座 27B · 262,144 词元** · 评估脱敏审计日志摘要 · [能力与示例](README.zh-CN.md#cyber-lora) · [历史评测](README.zh-CN.md#eval-cyber-lora)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| LoRA | 2 | 0.297 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-CN.md)

<a id="lfm3-17b-uncensored-mlx"></a>

## LFM3-1.7B · MLX

**1.73B · 262,144 词元** · 端侧文本生成、结构化提取、工具参数生成 · [能力与示例](README.zh-CN.md#lfm3-text) · [历史评测](README.zh-CN.md#eval-lfm3-text)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| 6bit | 7 | 1.325 | [LFM3-1.7B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) |
| 8bit | 7 | 1.728 | [LFM3-1.7B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |
| BF16 | 7 | 3.237 | [LFM3-1.7B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/zh-CN.md) |
| 4bit | 7 | 0.923 | [LFM3-1.7B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/README_zh-CN.md)

<a id="lfm3-17b-uncensored"></a>

## LFM3-1.7B · Safetensors

**1.73B · 262,144 词元** · 端侧文本生成、结构化提取、工具参数生成 · [能力与示例](README.zh-CN.md#lfm3-text) · [历史评测](README.zh-CN.md#eval-lfm3-text)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| FP8 | 6 | 1.872 | [LFM3-1.7B-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/zh-CN.md) |
| Int4 | 6 | 1.210 | [LFM3-1.7B-Uncensored-INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/zh-CN.md) |
| Int8 | 6 | 2.093 | [LFM3-1.7B-Uncensored-INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/zh-CN.md) |
| NVFP4 | 6 | 1.566 | [LFM3-1.7B-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/zh-CN.md) |
| BF16 | 7 | 3.237 | [LFM3-1.7B-Uncensored-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/README_zh-CN.md)

<a id="lfm3-17b-uncensored-gguf"></a>

## LFM3-1.7B · GGUF

**1.73B · 262,144 词元** · 端侧文本生成、结构化提取、工具参数生成 · [能力与示例](README.zh-CN.md#lfm3-text) · [历史评测](README.zh-CN.md#eval-lfm3-text)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| BF16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/zh-CN.md) |
| F16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/zh-CN.md) |
| Q4_K_M | 1 | 1.024 | [LFM3-1.7B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q6_K | 1 | 1.330 | [LFM3-1.7B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 1 | 1.719 | [LFM3-1.7B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/README_zh-CN.md)

<a id="glm-53-flash-uncensored-rco-gsq-gguf"></a>

## GLM-5.3-Flash · RCO-GSQ GGUF

**320B · 激活 18B · 1,048,576 词元** · 多模态理解、软件工程、推理与工具规划 · [能力与示例](README.zh-CN.md#glm-full) · [历史评测](README.zh-CN.md#eval-glm-full)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4 | 1 | 127.659 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/zh-CN.md) |
| Q6 | 1 | 218.759 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/zh-CN.md) |
| Q8_0 | 1 | 310.318 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/zh-CN.md)

<a id="lfm3-vl-2b-uncensored-mlx"></a>

## LFM3-VL-2B · MLX

**1.92B · 128,000 词元** · 端侧图像与视频理解、图表问答、目标定位 · [能力与示例](README.zh-CN.md#lfm3-vl) · [历史评测](README.zh-CN.md#eval-lfm3-vl)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| 6bit | 7 | 1.678 | [LFM3-VL-2B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) |
| 8bit | 7 | 2.081 | [LFM3-VL-2B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |
| BF16 | 7 | 3.590 | [LFM3-VL-2B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/zh-CN.md) |
| 4bit | 7 | 1.276 | [LFM3-VL-2B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/README_zh-CN.md)

<a id="lfm3-vl-2b-uncensored"></a>

## LFM3-VL-2B · Safetensors

**1.92B · 128,000 词元** · 端侧图像与视频理解、图表问答、目标定位 · [能力与示例](README.zh-CN.md#lfm3-vl) · [历史评测](README.zh-CN.md#eval-lfm3-vl)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| FP8 | 7 | 2.428 | [LFM3-VL-2B-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/zh-CN.md) |
| Int4 | 7 | 1.865 | [LFM3-VL-2B-Uncensored-INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/zh-CN.md) |
| Int8 | 7 | 2.446 | [LFM3-VL-2B-Uncensored-INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/zh-CN.md) |
| NVFP4 | 7 | 1.919 | [LFM3-VL-2B-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/zh-CN.md) |
| BF16 | 7 | 3.590 | [LFM3-VL-2B-Uncensored-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/README_zh-CN.md)

<a id="lfm3-vl-2b-uncensored-gguf"></a>

## LFM3-VL-2B · GGUF

**1.92B · 128,000 词元** · 端侧图像与视频理解、图表问答、目标定位 · [能力与示例](README.zh-CN.md#lfm3-vl) · [历史评测](README.zh-CN.md#eval-lfm3-vl)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| BF16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/zh-CN.md) |
| F16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/zh-CN.md) |
| Q4_K_M | 2 | 1.377 | [LFM3-VL-2B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q6_K | 2 | 1.683 | [LFM3-VL-2B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 2 | 2.072 | [LFM3-VL-2B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/README_zh-CN.md)

<a id="spark-x25-4b-abliterixed-mlx"></a>

## Spark-X2.5-4B · MLX

**4B · 1,048,576 词元** · 多语文本、翻译、推理、编程与工具调用 · [能力与示例](README.zh-CN.md#spark) · [历史评测](README.zh-CN.md#eval-spark)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 9 | 2.613 | [Spark-X2.5-4B-Abliterixed-MLX-4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/zh-CN.md) |
| 6bit | 9 | 3.492 | [Spark-X2.5-4B-Abliterixed-MLX-6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/zh-CN.md) |
| 8bit | 9 | 4.372 | [Spark-X2.5-4B-Abliterixed-MLX-8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/zh-CN.md)

<a id="spark-x25-4b-abliterixed"></a>

## Spark-X2.5-4B · Safetensors

**4B · 1,048,576 词元** · 多语文本、翻译、推理、编程与工具调用 · [能力与示例](README.zh-CN.md#spark) · [历史评测](README.zh-CN.md#eval-spark)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| BF16 | 8 | 7.669 | [Spark-X2.5-4B-Abliterixed-BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/zh-CN.md) |
| FP8 | 9 | 4.154 | [Spark-X2.5-4B-Abliterixed-FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/zh-CN.md) |
| NVFP4 | 9 | 2.613 | [Spark-X2.5-4B-Abliterixed-NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/zh-CN.md)

<a id="qwen38-flash-next-fp8-abliterated-mlx"></a>

## Qwen3.8-Flash-Next · MLX

**125B + 51B n-gram + 4B MTP · 激活 6B · 262,144 词元** · 长文本与跨文件代码分析、多步推理、工具调用 · [能力与示例](README.zh-CN.md#flash) · [历史评测](README.zh-CN.md#eval-flash)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 285 | 162.139 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/zh-CN.md) |
| 6bit | 285 | 191.401 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/zh-CN.md) |
| 8bit | 285 | 220.662 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/zh-CN.md)

<a id="qwen38-flash-next-fp8-abliterated-gguf"></a>

## Qwen3.8-Flash-Next · GGUF

**125B + 51B n-gram + 4B MTP · 激活 6B · 262,144 词元** · 长文本与跨文件代码分析、多步推理、工具调用 · [能力与示例](README.zh-CN.md#flash) · [历史评测](README.zh-CN.md#eval-flash)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4_K_M | 1 | 110.946 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q6_K | 1 | 156.105 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 1 | 175.281 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/zh-CN.md)

<a id="qwen38-27b-abliterated-mtp-mlx"></a>

## Qwen3.8-27B · MLX

**27B · 262,144 词元** · 图表与视频推理、代码生成、多步工具调用 · [能力与示例](README.zh-CN.md#qwen27) · [历史评测](README.zh-CN.md#eval-qwen27)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 13 | 15.193 | [Qwen3.8-27B-Abliterated-MTP-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/zh-CN.md) |
| 6bit | 15 | 21.554 | [Qwen3.8-27B-Abliterated-MTP-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/zh-CN.md) |
| 8bit | 16 | 27.914 | [Qwen3.8-27B-Abliterated-MTP-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/zh-CN.md)

<a id="qwen38-27b-abliterated-mtp-gguf"></a>

## Qwen3.8-27B · GGUF

**27B · 262,144 词元** · 图表与视频推理、代码生成、多步工具调用 · [能力与示例](README.zh-CN.md#qwen27) · [历史评测](README.zh-CN.md#eval-qwen27)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4_K_M | 2 | 15.897 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q4_K_S | 2 | 14.985 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/zh-CN.md) |
| Q6_K | 2 | 21.142 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 2 | 27.218 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/zh-CN.md)

<a id="qwen38-27b-abliterated-mtp"></a>

## Qwen3.8-27B · Safetensors

**27B · 262,144 词元** · 图表与视频推理、代码生成、多步工具调用 · [能力与示例](README.zh-CN.md#qwen27) · [历史评测](README.zh-CN.md#eval-qwen27)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| BF16 | 63 | 50.975 | [Qwen3.8-27B-Abliterated-MTP-BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-BF16/blob/main/docs/zh-CN.md) |
| FP4 | 64 | 19.166 | [Qwen3.8-27B-Abliterated-MTP-FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/zh-CN.md) |
| FP8 | 64 | 29.095 | [Qwen3.8-27B-Abliterated-MTP-FP8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP8/blob/main/docs/zh-CN.md) |
| INT4 | 64 | 18.103 | [Qwen3.8-27B-Abliterated-MTP-INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/zh-CN.md) |
| INT8 | 64 | 29.095 | [Qwen3.8-27B-Abliterated-MTP-INT8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT8/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/zh-CN.md)

<a id="glm-53-flash-uncensored-mlx"></a>

## GLM-5.3-Flash · MLX

**320B · 激活 18B · 1,048,576 词元** · 多模态理解、软件工程、推理与工具规划 · [能力与示例](README.zh-CN.md#glm-full) · [历史评测](README.zh-CN.md#eval-glm-full)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 70 | 160.848 | [GLM-5.3-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) |
| 8bit | 70 | 309.855 | [GLM-5.3-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/zh-CN.md)

<a id="glm-53-flash-uncensored"></a>

## GLM-5.3-Flash · Safetensors

**320B · 激活 18B · 1,048,576 词元** · 多模态理解、软件工程、推理与工具规划 · [能力与示例](README.zh-CN.md#glm-full) · [历史评测](README.zh-CN.md#eval-glm-full)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| FP8 | 70 | 305.815 | [GLM-5.3-Flash-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/zh-CN.md) |
| NVFP4 | 70 | 170.162 | [GLM-5.3-Flash-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/zh-CN.md)

## GLM-5.3-Flash-Abliterated-LoRA-MLX

**LoRA r=1 · 基座 320B · 1,048,576 词元** · 比较 GLM 两版适配器的回答 · [能力与示例](README.zh-CN.md#glm) · [历史评测](README.zh-CN.md#eval-glm)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| V1 | 2 | 0.274 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-CN.md) |
| V2 | 2 | 0.264 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-CN.md)

## GLM-5.3-Flash-Abliterated-LoRA-GGUF

**LoRA r=1 · 基座 320B · 1,048,576 词元** · 比较 GLM 两版适配器的回答 · [能力与示例](README.zh-CN.md#glm) · [历史评测](README.zh-CN.md#eval-glm)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| v1 | 1 | 0.268 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-CN.md) |
| v2 | 1 | 0.258 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-CN.md)

## GLM-5.3-Flash-Abliterated-LoRA

**LoRA r=1 · 基座 320B · 1,048,576 词元** · 比较 GLM 两版适配器的回答 · [能力与示例](README.zh-CN.md#glm) · [历史评测](README.zh-CN.md#eval-glm)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| V1 | 2 | 0.275 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-CN.md) |
| V2 | 3 | 0.265 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-CN.md)

<a id="spark-x25-4b-abliterixed-gguf"></a>

## Spark-X2.5-4B · GGUF

**4B · 1,048,576 词元** · 多语文本、翻译、推理、编程与工具调用 · [能力与示例](README.zh-CN.md#spark) · [历史评测](README.zh-CN.md#eval-spark)

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4_K_M | 1 | 2.422 | [Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q6_K | 1 | 3.147 | [Spark-X2.5-4B-Abliterixed-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 1 | 4.075 | [Spark-X2.5-4B-Abliterixed-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓归档](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive) · [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/zh-CN.md)

<a id="mtp"></a>

## 可选 MTP 组件

MTP 用于推测解码，必须配合兼容的主模型。Flash-Next GGUF 按主模型精度选择对应文件。MLX 的 14 个分片及索引供集成研究，保留源精度，不能直接作为 `--draft-model`。Qwen3.8-27B 的四个 GGUF 档位共用同一个 BF16 MTP。

| 版本 | 文件数 | GiB | 独立下载入口 |
|---|---:|---:|---|
| Qwen4-35B-A3B · GGUF Q8_0 | 1 | 1.880 | [Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0/blob/main/docs/zh-CN.md) |
| Qwen3.8-27B · GGUF BF16 | 1 | 5.538 | [Qwen3.8-27B-Abliterated-MTP-GGUF-BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16/blob/main/docs/zh-CN.md) |
| Qwen3.8-Flash-Next · GGUF Q4_K_M | 1 | 2.597 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M/blob/main/docs/zh-CN.md) |
| Qwen3.8-Flash-Next · GGUF Q6_K | 1 | 3.175 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K/blob/main/docs/zh-CN.md) |
| Qwen3.8-Flash-Next · GGUF Q8_0 | 1 | 3.858 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0/blob/main/docs/zh-CN.md) |
| Qwen3.8-Flash-Next · MLX | 15 | 2.513 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/zh-CN.md) |

<a id="gguf-archives"></a>

<details>
<summary>历史合集</summary>

这些公开合集保留历史文件和评测。整仓下载会取回多种精度。需要单个版本时，请使用上表中的独立仓。

- **Qwen4-35B-A3B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/README_zh.md) · [GGUF · 早期合集](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/README_zh.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive/blob/main/README.md)
- **Hy4 Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/README_zh.md) · [GGUF · 早期合集](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/README_zh.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive/blob/main/README.md)
- **Inkling 2 Mini**　[GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/README.zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/README.zh-CN.md)
- **LFM3-1.7B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/README_zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/README_zh-CN.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/README_zh-CN.md)
- **Cua-S1 4B 0.2**　[GGUF](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Archive/blob/main/docs/zh-CN.md) · [GGUF + MLX + BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/zh-CN.md)
- **LFM3-VL-2B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/README_zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/README_zh-CN.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/README_zh-CN.md)
- **Qwen3.8-27B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/zh-CN.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/zh-CN.md)
- **Qwen3.8-Flash-Next**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/zh-CN.md) · [GGUF · 早期合集](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/zh-CN.md)
- **GLM-5.3-Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/zh-CN.md) · [GGUF · 早期合集](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/zh-CN.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/zh-CN.md)
- **Spark-X2.5-4B**　[GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/zh-CN.md) · [GGUF · 早期合集](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/zh-CN.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/zh-CN.md)

</details>
