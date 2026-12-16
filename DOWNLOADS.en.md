# Download by variant

[English](DOWNLOADS.en.md) · [简体中文](DOWNLOADS.zh-CN.md) · [繁體中文](DOWNLOADS.zh-TW.md) · [日本語](DOWNLOADS.ja.md) · [한국어](DOWNLOADS.ko.md) · [Français](DOWNLOADS.fr.md) · [Português](DOWNLOADS.pt.md)

[← Guide](README.en.md)

Choose one precision. File counts and sizes cover model files and dependencies, excluding documentation, manifests and optional MTP packages. Keep all GGUF parts and the matching vision projector. LoRA requires a compatible base model. Download checks do not establish inference compatibility. [Optional MTP components](#mtp)

These are the original model specifications. B means billion parameters. Active counts are per token. Context is measured in tokens. Usable context and input types depend on the files, runtime and memory.

<a id="qwen4-35b-a3b-uncensored"></a>

## Qwen4-35B-A3B · Safetensors

**35B + 20B n-gram + 2B MTP · active 3B · 1,048,576 tokens** · Long-context reasoning, image and video understanding, coding · [Capabilities and examples](README.en.md#qwen4) · [Evaluations](README.en.md#eval-qwen4)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| INT4 | 51 | 42.285 | [Qwen4-35B-A3B-Uncensored-INT4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT4/blob/main/docs/en.md) |
| INT8 | 51 | 56.867 | [Qwen4-35B-A3B-Uncensored-INT8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT8/blob/main/docs/en.md) |
| NVFP4 | 51 | 43.692 | [Qwen4-35B-A3B-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-NVFP4/blob/main/docs/en.md) |
| FP8 | 51 | 56.067 | [Qwen4-35B-A3B-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-FP8/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive/blob/main/README_EN.md)

<a id="qwen4-35b-a3b-uncensored-mlx"></a>

## Qwen4-35B-A3B · MLX

**35B + 20B n-gram + 2B MTP · active 3B · 1,048,576 tokens** · Long-context reasoning, image and video understanding, coding · [Capabilities and examples](README.en.md#qwen4) · [Evaluations](README.en.md#eval-qwen4)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 85 | 30.885 | [Qwen4-35B-A3B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/en.md) |
| 6bit | 112 | 43.913 | [Qwen4-35B-A3B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/en.md) |
| 8bit | 182 | 56.942 | [Qwen4-35B-A3B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/README.md)

<a id="qwen4-35b-a3b-uncensored-gguf"></a>

## Qwen4-35B-A3B · GGUF

**35B + 20B n-gram + 2B MTP · active 3B · 1,048,576 tokens** · Long-context reasoning, image and video understanding, coding · [Capabilities and examples](README.en.md#qwen4) · [Evaluations](README.en.md#eval-qwen4)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4_K_M | 22 | 32.644 | [Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q6_K | 22 | 39.089 | [Qwen4-35B-A3B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 22 | 46.355 | [Qwen4-35B-A3B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/README.md)

<a id="hy4-flash-uncensored-mlx"></a>

## Hy4 Flash · MLX

**220B · active 12B · 1,048,576 tokens** · Image understanding and reasoning across long documents · [Capabilities and examples](README.en.md#hy4) · [Evaluations](README.en.md#eval-hy4)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 79 | 147.627 | [Hy4-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-4bit/blob/main/docs/en.md) |
| 8bit | 107 | 219.562 | [Hy4-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-8bit/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/README.md)

<a id="hy4-flash-uncensored-gguf"></a>

## Hy4 Flash · GGUF

**220B · active 12B · 1,048,576 tokens** · Image understanding and reasoning across long documents · [Capabilities and examples](README.en.md#hy4) · [Evaluations](README.en.md#eval-hy4)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4_K_M | 10 | 151.336 | [Hy4-Flash-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q8_0 | 10 | 217.803 | [Hy4-Flash-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/README.md)

<a id="hy4-flash-uncensored"></a>

## Hy4 Flash · Safetensors

**220B · active 12B · 1,048,576 tokens** · Image understanding and reasoning across long documents · [Capabilities and examples](README.en.md#hy4) · [Evaluations](README.en.md#eval-hy4)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| NVFP4 | 116 | 153.633 | [Hy4-Flash-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-NVFP4/blob/main/docs/en.md) |
| FP8 + BF16 | 155 | 268.679 | [Hy4-Flash-Uncensored-FP8-BF16](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-FP8-BF16/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive/blob/main/README_EN.md)

## Hy4-Flash-Uncensored-LoRA

**LoRA r=64 · base 220B · 1,048,576 tokens** · Compare Hy4 responses with and without the adapter · [Capabilities and examples](README.en.md#hy4-lora) · [Evaluations](README.en.md#eval-hy4-lora)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| LoRA | 2 | 0.102 | [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA) · [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md)

<a id="inkling-2-mini-uncensored-mlx"></a>

## Inkling 2 Mini · MLX

**26.4B · active 3.4B · 1,048,576 tokens** · Multilingual vision and text, coding, retrieval and tool use · [Capabilities and examples](README.en.md#inkling) · [Evaluations](README.en.md#eval-inkling)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 13 | 16.105 | [Inkling-2-Mini-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/en.md) |
| 6bit | 13 | 16.471 | [Inkling-2-Mini-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/en.md) |
| fp8-mxfp8 | 13 | 16.791 | [Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/README.en.md)

<a id="inkling-2-mini-uncensored-gguf"></a>

## Inkling 2 Mini · GGUF

**26.4B · active 3.4B · 1,048,576 tokens** · Multilingual vision and text, coding, retrieval and tool use · [Capabilities and examples](README.en.md#inkling) · [Evaluations](README.en.md#eval-inkling)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4_K_M | 2 | 16.875 | [Inkling-2-Mini-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q6_K | 2 | 22.474 | [Inkling-2-Mini-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 2 | 26.507 | [Inkling-2-Mini-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/README.en.md)

## Inkling-2-Mini-Uncensored

**26.4B · active 3.4B · 1,048,576 tokens** · Multilingual vision and text, coding, retrieval and tool use · [Capabilities and examples](README.en.md#inkling) · [Evaluations](README.en.md#eval-inkling)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| NVFP4 | 11 | 18.802 | [Inkling-2-Mini-Uncensored](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored) · [Guide](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.en.md)

## Cua-S1 4B 0.2

**base 4B · 262,144 tokens** · Locate UI elements and choose the next action from a list · [Capabilities and examples](README.en.md#cua-s1) · [Evaluations](README.en.md#eval-cua-s1)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| Transformers BF16 | 14 | 8.483 | [cua-s1-4b-0.2-Transformers-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/en.md) |
| MLX/4bit | 11 | 2.851 | [cua-s1-4b-0.2-MLX-4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/en.md) |
| MLX/6bit | 11 | 3.830 | [cua-s1-4b-0.2-MLX-6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/en.md) |
| MLX/8bit | 11 | 4.809 | [cua-s1-4b-0.2-MLX-8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/en.md) |
| GGUF BF16 | 2 | 8.472 | [cua-s1-4b-0.2-GGUF-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/en.md) |
| GGUF Q4_K_M | 2 | 3.179 | [cua-s1-4b-0.2-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/en.md) |
| GGUF Q6_K | 2 | 3.852 | [cua-s1-4b-0.2-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/en.md) |
| GGUF Q8_0 | 2 | 4.801 | [cua-s1-4b-0.2-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/en.md)

## Qwen3.8-27B-CyberSecurity-LoRA

**LoRA r=16 · base 27B · 262,144 tokens** · Evaluate summaries of redacted audit logs · [Capabilities and examples](README.en.md#cyber-lora) · [Evaluations](README.en.md#eval-cyber-lora)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| LoRA | 2 | 0.297 | [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md)

<a id="lfm3-17b-uncensored-mlx"></a>

## LFM3-1.7B · MLX

**1.73B · 262,144 tokens** · On-device text generation, data extraction and function calling · [Capabilities and examples](README.en.md#lfm3-text) · [Evaluations](README.en.md#eval-lfm3-text)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| 6bit | 7 | 1.325 | [LFM3-1.7B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/en.md) |
| 8bit | 7 | 1.728 | [LFM3-1.7B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/en.md) |
| BF16 | 7 | 3.237 | [LFM3-1.7B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/en.md) |
| 4bit | 7 | 0.923 | [LFM3-1.7B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/docs/en.md)

<a id="lfm3-17b-uncensored"></a>

## LFM3-1.7B · Safetensors

**1.73B · 262,144 tokens** · On-device text generation, data extraction and function calling · [Capabilities and examples](README.en.md#lfm3-text) · [Evaluations](README.en.md#eval-lfm3-text)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| FP8 | 6 | 1.872 | [LFM3-1.7B-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/en.md) |
| Int4 | 6 | 1.210 | [LFM3-1.7B-Uncensored-INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/en.md) |
| Int8 | 6 | 2.093 | [LFM3-1.7B-Uncensored-INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/en.md) |
| NVFP4 | 6 | 1.566 | [LFM3-1.7B-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/en.md) |
| BF16 | 7 | 3.237 | [LFM3-1.7B-Uncensored-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/en.md)

<a id="lfm3-17b-uncensored-gguf"></a>

## LFM3-1.7B · GGUF

**1.73B · 262,144 tokens** · On-device text generation, data extraction and function calling · [Capabilities and examples](README.en.md#lfm3-text) · [Evaluations](README.en.md#eval-lfm3-text)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| BF16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/en.md) |
| F16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/en.md) |
| Q4_K_M | 1 | 1.024 | [LFM3-1.7B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q6_K | 1 | 1.330 | [LFM3-1.7B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 1 | 1.719 | [LFM3-1.7B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/docs/en.md)

<a id="glm-53-flash-uncensored-rco-gsq-gguf"></a>

## GLM-5.3-Flash · RCO-GSQ GGUF

**320B · active 18B · 1,048,576 tokens** · Multimodal reasoning, software engineering and tool planning · [Capabilities and examples](README.en.md#glm-full) · [Evaluations](README.en.md#eval-glm-full)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4 | 1 | 127.659 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/en.md) |
| Q6 | 1 | 218.759 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/en.md) |
| Q8_0 | 1 | 310.318 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/en.md)

<a id="lfm3-vl-2b-uncensored-mlx"></a>

## LFM3-VL-2B · MLX

**1.92B · 128,000 tokens** · On-device image and video analysis, chart reading and object localization · [Capabilities and examples](README.en.md#lfm3-vl) · [Evaluations](README.en.md#eval-lfm3-vl)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| 6bit | 7 | 1.678 | [LFM3-VL-2B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/en.md) |
| 8bit | 7 | 2.081 | [LFM3-VL-2B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/en.md) |
| BF16 | 7 | 3.590 | [LFM3-VL-2B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/en.md) |
| 4bit | 7 | 1.276 | [LFM3-VL-2B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/docs/en.md)

<a id="lfm3-vl-2b-uncensored"></a>

## LFM3-VL-2B · Safetensors

**1.92B · 128,000 tokens** · On-device image and video analysis, chart reading and object localization · [Capabilities and examples](README.en.md#lfm3-vl) · [Evaluations](README.en.md#eval-lfm3-vl)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| FP8 | 7 | 2.428 | [LFM3-VL-2B-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/en.md) |
| Int4 | 7 | 1.865 | [LFM3-VL-2B-Uncensored-INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/en.md) |
| Int8 | 7 | 2.446 | [LFM3-VL-2B-Uncensored-INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/en.md) |
| NVFP4 | 7 | 1.919 | [LFM3-VL-2B-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/en.md) |
| BF16 | 7 | 3.590 | [LFM3-VL-2B-Uncensored-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/en.md)

<a id="lfm3-vl-2b-uncensored-gguf"></a>

## LFM3-VL-2B · GGUF

**1.92B · 128,000 tokens** · On-device image and video analysis, chart reading and object localization · [Capabilities and examples](README.en.md#lfm3-vl) · [Evaluations](README.en.md#eval-lfm3-vl)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| BF16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/en.md) |
| F16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/en.md) |
| Q4_K_M | 2 | 1.377 | [LFM3-VL-2B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q6_K | 2 | 1.683 | [LFM3-VL-2B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 2 | 2.072 | [LFM3-VL-2B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/docs/en.md)

<a id="spark-x25-4b-abliterixed-mlx"></a>

## Spark-X2.5-4B · MLX

**4B · 1,048,576 tokens** · Multilingual text, translation, reasoning, coding and tool use · [Capabilities and examples](README.en.md#spark) · [Evaluations](README.en.md#eval-spark)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 9 | 2.613 | [Spark-X2.5-4B-Abliterixed-MLX-4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/en.md) |
| 6bit | 9 | 3.492 | [Spark-X2.5-4B-Abliterixed-MLX-6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/en.md) |
| 8bit | 9 | 4.372 | [Spark-X2.5-4B-Abliterixed-MLX-8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/en.md)

<a id="spark-x25-4b-abliterixed"></a>

## Spark-X2.5-4B · Safetensors

**4B · 1,048,576 tokens** · Multilingual text, translation, reasoning, coding and tool use · [Capabilities and examples](README.en.md#spark) · [Evaluations](README.en.md#eval-spark)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| BF16 | 8 | 7.669 | [Spark-X2.5-4B-Abliterixed-BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/en.md) |
| FP8 | 9 | 4.154 | [Spark-X2.5-4B-Abliterixed-FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/en.md) |
| NVFP4 | 9 | 2.613 | [Spark-X2.5-4B-Abliterixed-NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/en.md)

<a id="qwen38-flash-next-fp8-abliterated-mlx"></a>

## Qwen3.8-Flash-Next · MLX

**125B + 51B n-gram + 4B MTP · active 6B · 262,144 tokens** · Long texts, cross-file code analysis, multi-step reasoning and tools · [Capabilities and examples](README.en.md#flash) · [Evaluations](README.en.md#eval-flash)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 285 | 162.139 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/en.md) |
| 6bit | 285 | 191.401 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/en.md) |
| 8bit | 285 | 220.662 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/en.md)

<a id="qwen38-flash-next-fp8-abliterated-gguf"></a>

## Qwen3.8-Flash-Next · GGUF

**125B + 51B n-gram + 4B MTP · active 6B · 262,144 tokens** · Long texts, cross-file code analysis, multi-step reasoning and tools · [Capabilities and examples](README.en.md#flash) · [Evaluations](README.en.md#eval-flash)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4_K_M | 1 | 110.946 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q6_K | 1 | 156.105 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 1 | 175.281 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/en.md)

<a id="qwen38-27b-abliterated-mtp-mlx"></a>

## Qwen3.8-27B · MLX

**27B · 262,144 tokens** · Chart and video reasoning, code generation and multi-step tool use · [Capabilities and examples](README.en.md#qwen27) · [Evaluations](README.en.md#eval-qwen27)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 13 | 15.193 | [Qwen3.8-27B-Abliterated-MTP-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/en.md) |
| 6bit | 15 | 21.554 | [Qwen3.8-27B-Abliterated-MTP-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/en.md) |
| 8bit | 16 | 27.914 | [Qwen3.8-27B-Abliterated-MTP-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/en.md)

<a id="qwen38-27b-abliterated-mtp-gguf"></a>

## Qwen3.8-27B · GGUF

**27B · 262,144 tokens** · Chart and video reasoning, code generation and multi-step tool use · [Capabilities and examples](README.en.md#qwen27) · [Evaluations](README.en.md#eval-qwen27)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4_K_M | 2 | 15.897 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q4_K_S | 2 | 14.985 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/en.md) |
| Q6_K | 2 | 21.142 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 2 | 27.218 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/en.md)

<a id="qwen38-27b-abliterated-mtp"></a>

## Qwen3.8-27B · Safetensors

**27B · 262,144 tokens** · Chart and video reasoning, code generation and multi-step tool use · [Capabilities and examples](README.en.md#qwen27) · [Evaluations](README.en.md#eval-qwen27)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| BF16 | 63 | 50.975 | [Qwen3.8-27B-Abliterated-MTP-BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-BF16/blob/main/docs/en.md) |
| FP4 | 64 | 19.166 | [Qwen3.8-27B-Abliterated-MTP-FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/en.md) |
| FP8 | 64 | 29.095 | [Qwen3.8-27B-Abliterated-MTP-FP8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP8/blob/main/docs/en.md) |
| INT4 | 64 | 18.103 | [Qwen3.8-27B-Abliterated-MTP-INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/en.md) |
| INT8 | 64 | 29.095 | [Qwen3.8-27B-Abliterated-MTP-INT8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT8/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/en.md)

<a id="glm-53-flash-uncensored-mlx"></a>

## GLM-5.3-Flash · MLX

**320B · active 18B · 1,048,576 tokens** · Multimodal reasoning, software engineering and tool planning · [Capabilities and examples](README.en.md#glm-full) · [Evaluations](README.en.md#eval-glm-full)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 70 | 160.848 | [GLM-5.3-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/en.md) |
| 8bit | 70 | 309.855 | [GLM-5.3-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/en.md)

<a id="glm-53-flash-uncensored"></a>

## GLM-5.3-Flash · Safetensors

**320B · active 18B · 1,048,576 tokens** · Multimodal reasoning, software engineering and tool planning · [Capabilities and examples](README.en.md#glm-full) · [Evaluations](README.en.md#eval-glm-full)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| FP8 | 70 | 305.815 | [GLM-5.3-Flash-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/en.md) |
| NVFP4 | 70 | 170.162 | [GLM-5.3-Flash-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/en.md)

## GLM-5.3-Flash-Abliterated-LoRA-MLX

**LoRA r=1 · base 320B · 1,048,576 tokens** · Compare the two GLM adapter versions · [Capabilities and examples](README.en.md#glm) · [Evaluations](README.en.md#eval-glm)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| V1 | 2 | 0.274 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/en.md) |
| V2 | 2 | 0.264 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX) · [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/en.md)

## GLM-5.3-Flash-Abliterated-LoRA-GGUF

**LoRA r=1 · base 320B · 1,048,576 tokens** · Compare the two GLM adapter versions · [Capabilities and examples](README.en.md#glm) · [Evaluations](README.en.md#eval-glm)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| v1 | 1 | 0.268 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/en.md) |
| v2 | 1 | 0.258 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF) · [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/en.md)

## GLM-5.3-Flash-Abliterated-LoRA

**LoRA r=1 · base 320B · 1,048,576 tokens** · Compare the two GLM adapter versions · [Capabilities and examples](README.en.md#glm) · [Evaluations](README.en.md#eval-glm)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| V1 | 2 | 0.275 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/en.md) |
| V2 | 3 | 0.265 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA) · [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/en.md)

<a id="spark-x25-4b-abliterixed-gguf"></a>

## Spark-X2.5-4B · GGUF

**4B · 1,048,576 tokens** · Multilingual text, translation, reasoning, coding and tool use · [Capabilities and examples](README.en.md#spark) · [Evaluations](README.en.md#eval-spark)

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4_K_M | 1 | 2.422 | [Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q6_K | 1 | 3.147 | [Spark-X2.5-4B-Abliterixed-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 1 | 4.075 | [Spark-X2.5-4B-Abliterixed-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/en.md) |

[Source archive](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive) · [Guide](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/en.md)

<a id="mtp"></a>

## Optional MTP components

MTP supports speculative decoding with a compatible target model. Match Flash-Next GGUF to the target precision. The 14 MLX shards and index retain the source precision for integration work and cannot be passed directly to `--draft-model`. All four Qwen3.8-27B GGUF variants share the same BF16 MTP file.

| Variant | Files | GiB | Dedicated downloads |
|---|---:|---:|---|
| Qwen4-35B-A3B · GGUF Q8_0 | 1 | 1.880 | [Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0/blob/main/docs/en.md) |
| Qwen3.8-27B · GGUF BF16 | 1 | 5.538 | [Qwen3.8-27B-Abliterated-MTP-GGUF-BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16/blob/main/docs/en.md) |
| Qwen3.8-Flash-Next · GGUF Q4_K_M | 1 | 2.597 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M/blob/main/docs/en.md) |
| Qwen3.8-Flash-Next · GGUF Q6_K | 1 | 3.175 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K/blob/main/docs/en.md) |
| Qwen3.8-Flash-Next · GGUF Q8_0 | 1 | 3.858 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0/blob/main/docs/en.md) |
| Qwen3.8-Flash-Next · MLX | 15 | 2.513 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/en.md) |

<a id="gguf-archives"></a>

<details>
<summary>Model archives</summary>

These public archives preserve earlier files and evaluations. A full download includes multiple precisions. Choose a dedicated repository above for a single version.

- **Qwen4-35B-A3B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/README.md) · [GGUF · earlier release](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/README.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive/blob/main/README_EN.md)
- **Hy4 Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/README.md) · [GGUF · earlier release](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/README.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive/blob/main/README_EN.md)
- **Inkling 2 Mini**　[GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/README.en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/README.en.md)
- **LFM3-1.7B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/docs/en.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/en.md)
- **Cua-S1 4B 0.2**　[GGUF](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Archive/blob/main/docs/en.md) · [GGUF + MLX + BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/en.md)
- **LFM3-VL-2B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/docs/en.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/en.md)
- **Qwen3.8-27B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/en.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/en.md)
- **Qwen3.8-Flash-Next**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/en.md) · [GGUF · earlier release](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/en.md)
- **GLM-5.3-Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/en.md) · [GGUF · earlier release](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/en.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/en.md)
- **Spark-X2.5-4B**　[GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/en.md) · [GGUF · earlier release](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/en.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/en.md)

</details>
