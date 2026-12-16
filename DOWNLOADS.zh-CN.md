# 按版本下载

[English](DOWNLOADS.en.md) · [简体中文](DOWNLOADS.zh-CN.md) · [繁體中文](DOWNLOADS.zh-TW.md) · [日本語](DOWNLOADS.ja.md) · [한국어](DOWNLOADS.ko.md) · [Français](DOWNLOADS.fr.md) · [Português](DOWNLOADS.pt.md)

[← 指南](README.zh-CN.md)

MLX 选择一个精度仓，GGUF 选择一个档位，保留全部分卷和匹配的视觉投影。独立 MTP、适配器、原生格式和 Hy4 MLX 请按原仓指南下载。容量已计入列出的依赖，不含可选的独立 MTP。下载验证不代表推理兼容。

下表以原版模型为准。B 表示十亿参数，激活量按每个词元计算。上下文以词元为单位，实际可用长度和输入类型取决于下载版本、运行环境和内存。

## Qwen4-35B-A3B-Uncensored

**35B + 20B n-gram + 2B MTP · 激活 3B · 1,048,576 词元** · 长文推理、图像和视频理解、编程 · [能力与示例](README.zh-CN.md#qwen4) · [历史评测](README.zh-CN.md#eval-qwen4)

[原仓](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| INT4 | 60 | 42.285 | [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README.md) |
| INT8 | 60 | 56.867 | [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README.md) |
| NVFP4 | 60 | 43.692 | [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README.md) |
| FP8 | 60 | 56.067 | [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README.md) |

## Qwen4-35B-A3B-Uncensored-MLX

**35B + 20B n-gram + 2B MTP · 激活 3B · 1,048,576 词元** · 长文推理、图像和视频理解、编程 · [能力与示例](README.zh-CN.md#qwen4) · [历史评测](README.zh-CN.md#eval-qwen4)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 89 | 30.885 | [Qwen4-35B-A3B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) |
| 6bit | 116 | 43.913 | [Qwen4-35B-A3B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) |
| 8bit | 186 | 56.942 | [Qwen4-35B-A3B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX) · [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX/blob/main/README_zh.md)

## Qwen4-35B-A3B-Uncensored-GGUF

**35B + 20B n-gram + 2B MTP · 激活 3B · 1,048,576 词元** · 长文推理、图像和视频理解、编程 · [能力与示例](README.zh-CN.md#qwen4) · [历史评测](README.zh-CN.md#eval-qwen4)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4_K_M | 22 | 32.644 | [Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q6_K | 22 | 39.089 | [Qwen4-35B-A3B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 22 | 46.355 | [Qwen4-35B-A3B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF/blob/main/README_zh.md)

## Hy4-Flash-Uncensored-MLX

**220B · 激活 12B · 1,048,576 词元** · 长文档与图像理解、跨文档推理 · [能力与示例](README.zh-CN.md#hy4) · [历史评测](README.zh-CN.md#eval-hy4)

[原仓](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX) · [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/README_zh.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 81 | 147.627 | [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/README_zh.md) |
| 8bit | 109 | 219.562 | [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/README_zh.md) |

## Hy4-Flash-Uncensored-GGUF

**220B · 激活 12B · 1,048,576 词元** · 长文档与图像理解、跨文档推理 · [能力与示例](README.zh-CN.md#hy4) · [历史评测](README.zh-CN.md#eval-hy4)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4_K_M | 10 | 151.336 | [Hy4-Flash-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q8_0 | 10 | 217.803 | [Hy4-Flash-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF/blob/main/README_zh.md)

## Hy4-Flash-Uncensored

**220B · 激活 12B · 1,048,576 词元** · 长文档与图像理解、跨文档推理 · [能力与示例](README.zh-CN.md#hy4) · [历史评测](README.zh-CN.md#eval-hy4)

[原仓](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| NVFP4 | 118 | 153.633 | [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README.md) |
| FP8 + BF16 | 160 | 268.679 | [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README.md) |

## Hy4-Flash-Uncensored-LoRA

**LoRA r=64 · 基座 220B · 1,048,576 词元** · 对比 Hy4 适配前后的回复 · [能力与示例](README.zh-CN.md#hy4-lora) · [历史评测](README.zh-CN.md#eval-hy4-lora)

[原仓](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA) · [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| LoRA | 5 | 0.102 | [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README.md) |

## Inkling-2-Mini-Uncensored-MLX

**26.4B · 激活 3.4B · 1,048,576 词元** · 多语图文对话、编程、检索问答、工具调用 · [能力与示例](README.zh-CN.md#inkling) · [历史评测](README.zh-CN.md#eval-inkling)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 13 | 16.105 | [Inkling-2-Mini-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) |
| 6bit | 13 | 16.471 | [Inkling-2-Mini-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) |
| fp8-mxfp8 | 13 | 16.791 | [Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX) · [指南](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX/blob/main/README.zh-CN.md)

## Inkling-2-Mini-Uncensored-GGUF

**26.4B · 激活 3.4B · 1,048,576 词元** · 多语图文对话、编程、检索问答、工具调用 · [能力与示例](README.zh-CN.md#inkling) · [历史评测](README.zh-CN.md#eval-inkling)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4_K_M | 2 | 16.875 | [Inkling-2-Mini-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q6_K | 2 | 22.474 | [Inkling-2-Mini-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 2 | 26.507 | [Inkling-2-Mini-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF/blob/main/README.zh-CN.md)

## Inkling-2-Mini-Uncensored

**26.4B · 激活 3.4B · 1,048,576 词元** · 多语图文对话、编程、检索问答、工具调用 · [能力与示例](README.zh-CN.md#inkling) · [历史评测](README.zh-CN.md#eval-inkling)

[原仓](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.zh-CN.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| NVFP4 | 23 | 18.802 | [指南](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.zh-CN.md) |

## Cua-S1 4B 0.2

**基座 4B · 262,144 词元** · 识别界面控件，从候选操作中选择下一步 · [能力与示例](README.zh-CN.md#cua-s1) · [历史评测](README.zh-CN.md#eval-cua-s1)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| Transformers BF16 | 17 | 8.483 | [HF/merged-bf16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| MLX/4bit | 12 | 2.851 | [cua-s1-4b-0.2-MLX-4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/zh-CN.md) |
| MLX/6bit | 12 | 3.830 | [cua-s1-4b-0.2-MLX-6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/zh-CN.md) |
| MLX/8bit | 12 | 4.809 | [cua-s1-4b-0.2-MLX-8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/zh-CN.md) |
| GGUF BF16 | 2 | 8.472 | [cua-s1-4b-0.2-GGUF-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/zh-CN.md) |
| GGUF Q4_K_M | 2 | 3.179 | [cua-s1-4b-0.2-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| GGUF Q6_K | 2 | 3.852 | [cua-s1-4b-0.2-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| GGUF Q8_0 | 2 | 4.801 | [cua-s1-4b-0.2-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX) · [指南](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/blob/main/docs/zh-CN.md)

## Qwen3.8-27B-CyberSecurity-LoRA

**LoRA r=16 · 基座 27B · 262,144 词元** · 评估脱敏审计日志摘要 · [能力与示例](README.zh-CN.md#cyber-lora) · [历史评测](README.zh-CN.md#eval-cyber-lora)

[原仓](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-CN.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| LoRA | 11 | 0.297 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-CN.md) |

## LFM3-1.7B-Uncensored-MLX

**1.73B · 262,144 词元** · 端侧文本生成、结构化提取、工具参数生成 · [能力与示例](README.zh-CN.md#lfm3-text) · [历史评测](README.zh-CN.md#eval-lfm3-text)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| 6bit | 8 | 1.325 | [LFM3-1.7B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) |
| 8bit | 8 | 1.728 | [LFM3-1.7B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |
| BF16 | 8 | 3.237 | [LFM3-1.7B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/zh-CN.md) |
| 4bit | 19 | 0.923 | [LFM3-1.7B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX/blob/main/README_zh-CN.md)

## LFM3-1.7B-Uncensored

**1.73B · 262,144 词元** · 端侧文本生成、结构化提取、工具参数生成 · [能力与示例](README.zh-CN.md#lfm3-text) · [历史评测](README.zh-CN.md#eval-lfm3-text)

[原仓](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-CN.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| FP8 | 7 | 1.872 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-CN.md) |
| Int4 | 7 | 1.210 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-CN.md) |
| Int8 | 7 | 2.093 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-CN.md) |
| NVFP4 | 7 | 1.566 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-CN.md) |
| BF16 | 19 | 3.237 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-CN.md) |

## LFM3-1.7B-Uncensored-GGUF

**1.73B · 262,144 词元** · 端侧文本生成、结构化提取、工具参数生成 · [能力与示例](README.zh-CN.md#lfm3-text) · [历史评测](README.zh-CN.md#eval-lfm3-text)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| BF16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/zh-CN.md) |
| F16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/zh-CN.md) |
| Q4_K_M | 1 | 1.024 | [LFM3-1.7B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q6_K | 1 | 1.330 | [LFM3-1.7B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 1 | 1.719 | [LFM3-1.7B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF/blob/main/README_zh-CN.md)

## GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF

**320B · 激活 18B · 1,048,576 词元** · 多模态理解、软件工程、推理与工具规划 · [能力与示例](README.zh-CN.md#glm-full) · [历史评测](README.zh-CN.md#eval-glm-full)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4 | 1 | 127.659 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/zh-CN.md) |
| Q6 | 1 | 218.759 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/zh-CN.md) |
| Q8_0 | 1 | 310.318 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/blob/main/docs/zh-CN.md)

## LFM3-VL-2B-Uncensored-MLX

**1.92B · 128,000 词元** · 端侧图像与视频理解、图表问答、目标定位 · [能力与示例](README.zh-CN.md#lfm3-vl) · [历史评测](README.zh-CN.md#eval-lfm3-vl)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| 6bit | 8 | 1.678 | [LFM3-VL-2B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) |
| 8bit | 8 | 2.081 | [LFM3-VL-2B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |
| BF16 | 8 | 3.590 | [LFM3-VL-2B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/zh-CN.md) |
| 4bit | 19 | 1.276 | [LFM3-VL-2B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX/blob/main/README_zh-CN.md)

## LFM3-VL-2B-Uncensored

**1.92B · 128,000 词元** · 端侧图像与视频理解、图表问答、目标定位 · [能力与示例](README.zh-CN.md#lfm3-vl) · [历史评测](README.zh-CN.md#eval-lfm3-vl)

[原仓](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-CN.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| FP8 | 8 | 2.428 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-CN.md) |
| Int4 | 8 | 1.865 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-CN.md) |
| Int8 | 8 | 2.446 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-CN.md) |
| NVFP4 | 8 | 1.919 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-CN.md) |
| BF16 | 19 | 3.590 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-CN.md) |

## LFM3-VL-2B-Uncensored-GGUF

**1.92B · 128,000 词元** · 端侧图像与视频理解、图表问答、目标定位 · [能力与示例](README.zh-CN.md#lfm3-vl) · [历史评测](README.zh-CN.md#eval-lfm3-vl)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| BF16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/zh-CN.md) |
| F16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/zh-CN.md) |
| Q4_K_M | 2 | 1.377 | [LFM3-VL-2B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q6_K | 2 | 1.683 | [LFM3-VL-2B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 2 | 2.072 | [LFM3-VL-2B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF/blob/main/README_zh-CN.md)

## Spark-X2.5-4B-Abliterixed-MLX

**4B · 1,048,576 词元** · 多语文本、翻译、推理、编程与工具调用 · [能力与示例](README.zh-CN.md#spark) · [历史评测](README.zh-CN.md#eval-spark)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 16 | 2.613 | [Spark-X2.5-4B-Abliterixed-MLX-4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/zh-CN.md) |
| 6bit | 16 | 3.493 | [Spark-X2.5-4B-Abliterixed-MLX-6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/zh-CN.md) |
| 8bit | 16 | 4.372 | [Spark-X2.5-4B-Abliterixed-MLX-8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX) · [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX/blob/main/docs/zh-CN.md)

## Spark-X2.5-4B-Abliterixed

**4B · 1,048,576 词元** · 多语文本、翻译、推理、编程与工具调用 · [能力与示例](README.zh-CN.md#spark) · [历史评测](README.zh-CN.md#eval-spark)

[原仓](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed) · [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/zh-CN.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| BF16 | 14 | 7.669 | [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/zh-CN.md) |
| FP8 | 16 | 4.154 | [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/zh-CN.md) |
| NVFP4 | 16 | 2.613 | [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/zh-CN.md) |

## Qwen3.8-Flash-Next-FP8-Abliterated-MLX

**125B + 51B n-gram + 4B MTP · 激活 6B · 262,144 词元** · 长文本与跨文件代码分析、多步推理、工具调用 · [能力与示例](README.zh-CN.md#flash) · [历史评测](README.zh-CN.md#eval-flash)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 286 | 162.139 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/zh-CN.md) |
| 6bit | 285 | 191.401 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/zh-CN.md) |
| 8bit | 286 | 220.662 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX/blob/main/docs/zh-CN.md)

## Qwen3.8-Flash-Next-FP8-Abliterated-GGUF

**125B + 51B n-gram + 4B MTP · 激活 6B · 262,144 词元** · 长文本与跨文件代码分析、多步推理、工具调用 · [能力与示例](README.zh-CN.md#flash) · [历史评测](README.zh-CN.md#eval-flash)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4_K_M | 1 | 110.946 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q6_K | 1 | 156.105 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 1 | 175.281 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF/blob/main/docs/zh-CN.md)

## Qwen3.8-27B-Abliterated-MTP-MLX

**27B · 262,144 词元** · 图表与视频推理、代码生成、多步工具调用 · [能力与示例](README.zh-CN.md#qwen27) · [历史评测](README.zh-CN.md#eval-qwen27)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 14 | 15.193 | [Qwen3.8-27B-Abliterated-MTP-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/zh-CN.md) |
| 6bit | 16 | 21.554 | [Qwen3.8-27B-Abliterated-MTP-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/zh-CN.md) |
| 8bit | 17 | 27.914 | [Qwen3.8-27B-Abliterated-MTP-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX/blob/main/docs/zh-CN.md)

## Qwen3.8-27B-Abliterated-MTP-GGUF

**27B · 262,144 词元** · 图表与视频推理、代码生成、多步工具调用 · [能力与示例](README.zh-CN.md#qwen27) · [历史评测](README.zh-CN.md#eval-qwen27)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4_K_M | 2 | 15.897 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q4_K_S | 2 | 14.985 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/zh-CN.md) |
| Q6_K | 2 | 21.142 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 2 | 27.218 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF/blob/main/docs/zh-CN.md)

## Qwen3.8-27B-Abliterated-MTP

**27B · 262,144 词元** · 图表与视频推理、代码生成、多步工具调用 · [能力与示例](README.zh-CN.md#qwen27) · [历史评测](README.zh-CN.md#eval-qwen27)

[原仓](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-CN.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| BF16 | 63 | 50.975 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-CN.md) |
| FP4 | 64 | 19.166 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-CN.md) |
| FP8 | 64 | 29.095 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-CN.md) |
| INT4 | 64 | 18.103 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-CN.md) |
| INT8 | 64 | 29.095 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-CN.md) |

## GLM-5.3-Flash-Uncensored-MLX

**320B · 激活 18B · 1,048,576 词元** · 多模态理解、软件工程、推理与工具规划 · [能力与示例](README.zh-CN.md#glm-full) · [历史评测](README.zh-CN.md#eval-glm-full)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| 4bit | 77 | 160.848 | [GLM-5.3-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) |
| 8bit | 77 | 309.855 | [GLM-5.3-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX/blob/main/docs/zh-CN.md)

## GLM-5.3-Flash-Uncensored

**320B · 激活 18B · 1,048,576 词元** · 多模态理解、软件工程、推理与工具规划 · [能力与示例](README.zh-CN.md#glm-full) · [历史评测](README.zh-CN.md#eval-glm-full)

[原仓](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/zh-CN.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| FP8 | 76 | 305.815 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/zh-CN.md) |
| NVFP4 | 76 | 170.162 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/zh-CN.md) |

## GLM-5.3-Flash-Abliterated-LoRA-MLX

**LoRA r=1 · 基座 320B · 1,048,576 词元** · 比较 GLM 两版适配器的回答 · [能力与示例](README.zh-CN.md#glm) · [历史评测](README.zh-CN.md#eval-glm)

[原仓](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-CN.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| V1 | 2 | 0.274 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-CN.md) |
| V2 | 2 | 0.264 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-CN.md) |

## GLM-5.3-Flash-Abliterated-LoRA-GGUF

**LoRA r=1 · 基座 320B · 1,048,576 词元** · 比较 GLM 两版适配器的回答 · [能力与示例](README.zh-CN.md#glm) · [历史评测](README.zh-CN.md#eval-glm)

[原仓](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-CN.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| v1 | 1 | 0.268 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-CN.md) |
| v2 | 1 | 0.258 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-CN.md) |

## GLM-5.3-Flash-Abliterated-LoRA

**LoRA r=1 · 基座 320B · 1,048,576 词元** · 比较 GLM 两版适配器的回答 · [能力与示例](README.zh-CN.md#glm) · [历史评测](README.zh-CN.md#eval-glm)

[原仓](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-CN.md)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| V1 | 2 | 0.275 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-CN.md) |
| V2 | 3 | 0.265 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-CN.md) |

## Spark-X2.5-4B-Abliterixed-GGUF

**4B · 1,048,576 词元** · 多语文本、翻译、推理、编程与工具调用 · [能力与示例](README.zh-CN.md#spark) · [历史评测](README.zh-CN.md#eval-spark)

| 版本 | 原仓 · 文件数 | 原仓 · GiB | 独立下载入口 |
|---|---:|---:|---|
| Q4_K_M | 1 | 2.422 | [Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) |
| Q6_K | 1 | 3.147 | [Spark-X2.5-4B-Abliterixed-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/zh-CN.md) |
| Q8_0 | 1 | 4.075 | [Spark-X2.5-4B-Abliterixed-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/zh-CN.md) |

[原仓](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF/blob/main/docs/zh-CN.md)

<a id="gguf-archives"></a>

<details>
<summary>GGUF 历史合集</summary>

历史合集包含多种量化精度，整仓下载会取回所有版本。只需一种精度时，请从上表选择对应的独立仓库。

[Qwen4-35B-A3B](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/zh-CN.md) · [Hy4 Flash](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/zh-CN.md) · [Qwen3.8-Flash-Next](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/zh-CN.md) · [GLM-5.3-Flash Uncensored](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/zh-CN.md) · [Spark-X2.5-4B](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/zh-CN.md)

</details>
