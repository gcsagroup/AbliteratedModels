# Download by variant

[English](DOWNLOADS.en.md) · [简体中文](DOWNLOADS.zh-CN.md) · [繁體中文](DOWNLOADS.zh-TW.md) · [日本語](DOWNLOADS.ja.md) · [한국어](DOWNLOADS.ko.md) · [Français](DOWNLOADS.fr.md) · [Português](DOWNLOADS.pt.md)

[← Guide](README.en.md)

Choose one MLX repository or one GGUF precision. Keep all parts and the matching vision projector together. Use the original guide for separate MTP files, adapters, native formats and Hy4 MLX. Sizes include the listed dependencies and exclude optional standalone MTP files. Download checks do not test inference.

These are the original model specifications. B means billion parameters. Active counts are per token. Context is measured in tokens. Usable context and input types depend on the files, runtime and memory.

## Qwen4-35B-A3B-Uncensored

**35B + 20B n-gram + 2B MTP · active 3B · 1,048,576 tokens** · Long-context reasoning, image and video understanding, coding · [Capabilities and examples](README.en.md#qwen4) · [Evaluations](README.en.md#eval-qwen4)

[Original repository](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_EN.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| INT4 | 60 | 42.285 | [Guide](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_EN.md) |
| INT8 | 60 | 56.867 | [Guide](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_EN.md) |
| NVFP4 | 60 | 43.692 | [Guide](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_EN.md) |
| FP8 | 60 | 56.067 | [Guide](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_EN.md) |

## Qwen4-35B-A3B-Uncensored-MLX

**35B + 20B n-gram + 2B MTP · active 3B · 1,048,576 tokens** · Long-context reasoning, image and video understanding, coding · [Capabilities and examples](README.en.md#qwen4) · [Evaluations](README.en.md#eval-qwen4)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 89 | 30.885 | [Qwen4-35B-A3B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/en.md) |
| 6bit | 116 | 43.913 | [Qwen4-35B-A3B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/en.md) |
| 8bit | 186 | 56.942 | [Qwen4-35B-A3B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX/blob/main/README.md)

## Qwen4-35B-A3B-Uncensored-GGUF

**35B + 20B n-gram + 2B MTP · active 3B · 1,048,576 tokens** · Long-context reasoning, image and video understanding, coding · [Capabilities and examples](README.en.md#qwen4) · [Evaluations](README.en.md#eval-qwen4)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4_K_M | 22 | 32.644 | [Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q6_K | 22 | 39.089 | [Qwen4-35B-A3B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 22 | 46.355 | [Qwen4-35B-A3B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF/blob/main/README.md)

## Hy4-Flash-Uncensored-MLX

**220B · active 12B · 1,048,576 tokens** · Image understanding and reasoning across long documents · [Capabilities and examples](README.en.md#hy4) · [Evaluations](README.en.md#eval-hy4)

[Original repository](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX) · [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/README.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 81 | 147.627 | [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/README.md) |
| 8bit | 109 | 219.562 | [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/README.md) |

## Hy4-Flash-Uncensored-GGUF

**220B · active 12B · 1,048,576 tokens** · Image understanding and reasoning across long documents · [Capabilities and examples](README.en.md#hy4) · [Evaluations](README.en.md#eval-hy4)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4_K_M | 10 | 151.336 | [Hy4-Flash-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q8_0 | 10 | 217.803 | [Hy4-Flash-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF) · [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF/blob/main/README.md)

## Hy4-Flash-Uncensored

**220B · active 12B · 1,048,576 tokens** · Image understanding and reasoning across long documents · [Capabilities and examples](README.en.md#hy4) · [Evaluations](README.en.md#eval-hy4)

[Original repository](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored) · [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README_EN.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| NVFP4 | 118 | 153.633 | [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README_EN.md) |
| FP8 + BF16 | 160 | 268.679 | [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README_EN.md) |

## Hy4-Flash-Uncensored-LoRA

**LoRA r=64 · base 220B · 1,048,576 tokens** · Compare Hy4 responses with and without the adapter · [Capabilities and examples](README.en.md#hy4-lora) · [Evaluations](README.en.md#eval-hy4-lora)

[Original repository](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA) · [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| LoRA | 5 | 0.102 | [Guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md) |

## Inkling-2-Mini-Uncensored-MLX

**26.4B · active 3.4B · 1,048,576 tokens** · Multilingual vision and text, coding, retrieval and tool use · [Capabilities and examples](README.en.md#inkling) · [Evaluations](README.en.md#eval-inkling)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 13 | 16.105 | [Inkling-2-Mini-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/en.md) |
| 6bit | 13 | 16.471 | [Inkling-2-Mini-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/en.md) |
| fp8-mxfp8 | 13 | 16.791 | [Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX) · [Guide](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX/blob/main/README.en.md)

## Inkling-2-Mini-Uncensored-GGUF

**26.4B · active 3.4B · 1,048,576 tokens** · Multilingual vision and text, coding, retrieval and tool use · [Capabilities and examples](README.en.md#inkling) · [Evaluations](README.en.md#eval-inkling)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4_K_M | 2 | 16.875 | [Inkling-2-Mini-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q6_K | 2 | 22.474 | [Inkling-2-Mini-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 2 | 26.507 | [Inkling-2-Mini-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF) · [Guide](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF/blob/main/README.en.md)

## Inkling-2-Mini-Uncensored

**26.4B · active 3.4B · 1,048,576 tokens** · Multilingual vision and text, coding, retrieval and tool use · [Capabilities and examples](README.en.md#inkling) · [Evaluations](README.en.md#eval-inkling)

[Original repository](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored) · [Guide](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.en.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| NVFP4 | 23 | 18.802 | [Guide](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.en.md) |

## Cua-S1 4B 0.2

**base 4B · 262,144 tokens** · Locate UI elements and choose the next action from a list · [Capabilities and examples](README.en.md#cua-s1) · [Evaluations](README.en.md#eval-cua-s1)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| Transformers BF16 | 17 | 8.483 | [HF/merged-bf16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| MLX/4bit | 12 | 2.851 | [cua-s1-4b-0.2-MLX-4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/en.md) |
| MLX/6bit | 12 | 3.830 | [cua-s1-4b-0.2-MLX-6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/en.md) |
| MLX/8bit | 12 | 4.809 | [cua-s1-4b-0.2-MLX-8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/en.md) |
| GGUF BF16 | 2 | 8.472 | [cua-s1-4b-0.2-GGUF-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/en.md) |
| GGUF Q4_K_M | 2 | 3.179 | [cua-s1-4b-0.2-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/en.md) |
| GGUF Q6_K | 2 | 3.852 | [cua-s1-4b-0.2-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/en.md) |
| GGUF Q8_0 | 2 | 4.801 | [cua-s1-4b-0.2-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX) · [Guide](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/blob/main/docs/en.md)

## Qwen3.8-27B-CyberSecurity-LoRA

**LoRA r=16 · base 27B · 262,144 tokens** · Evaluate summaries of redacted audit logs · [Capabilities and examples](README.en.md#cyber-lora) · [Evaluations](README.en.md#eval-cyber-lora)

[Original repository](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| LoRA | 11 | 0.297 | [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md) |

## LFM3-1.7B-Uncensored-MLX

**1.73B · 262,144 tokens** · On-device text generation, data extraction and function calling · [Capabilities and examples](README.en.md#lfm3-text) · [Evaluations](README.en.md#eval-lfm3-text)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| 6bit | 8 | 1.325 | [LFM3-1.7B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/en.md) |
| 8bit | 8 | 1.728 | [LFM3-1.7B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/en.md) |
| BF16 | 8 | 3.237 | [LFM3-1.7B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/en.md) |
| 4bit | 19 | 0.923 | [LFM3-1.7B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX) · [Guide](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX/blob/main/docs/en.md)

## LFM3-1.7B-Uncensored

**1.73B · 262,144 tokens** · On-device text generation, data extraction and function calling · [Capabilities and examples](README.en.md#lfm3-text) · [Evaluations](README.en.md#eval-lfm3-text)

[Original repository](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored) · [Guide](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/en.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| FP8 | 7 | 1.872 | [Guide](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/en.md) |
| Int4 | 7 | 1.210 | [Guide](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/en.md) |
| Int8 | 7 | 2.093 | [Guide](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/en.md) |
| NVFP4 | 7 | 1.566 | [Guide](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/en.md) |
| BF16 | 19 | 3.237 | [Guide](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/en.md) |

## LFM3-1.7B-Uncensored-GGUF

**1.73B · 262,144 tokens** · On-device text generation, data extraction and function calling · [Capabilities and examples](README.en.md#lfm3-text) · [Evaluations](README.en.md#eval-lfm3-text)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| BF16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/en.md) |
| F16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/en.md) |
| Q4_K_M | 1 | 1.024 | [LFM3-1.7B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q6_K | 1 | 1.330 | [LFM3-1.7B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 1 | 1.719 | [LFM3-1.7B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF) · [Guide](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF/blob/main/docs/en.md)

## GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF

**320B · active 18B · 1,048,576 tokens** · Multimodal reasoning, software engineering and tool planning · [Capabilities and examples](README.en.md#glm-full) · [Evaluations](README.en.md#eval-glm-full)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4 | 1 | 127.659 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/en.md) |
| Q6 | 1 | 218.759 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/en.md) |
| Q8_0 | 1 | 310.318 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF) · [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/blob/main/docs/en.md)

## LFM3-VL-2B-Uncensored-MLX

**1.92B · 128,000 tokens** · On-device image and video analysis, chart reading and object localization · [Capabilities and examples](README.en.md#lfm3-vl) · [Evaluations](README.en.md#eval-lfm3-vl)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| 6bit | 8 | 1.678 | [LFM3-VL-2B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/en.md) |
| 8bit | 8 | 2.081 | [LFM3-VL-2B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/en.md) |
| BF16 | 8 | 3.590 | [LFM3-VL-2B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/en.md) |
| 4bit | 19 | 1.276 | [LFM3-VL-2B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX) · [Guide](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX/blob/main/docs/en.md)

## LFM3-VL-2B-Uncensored

**1.92B · 128,000 tokens** · On-device image and video analysis, chart reading and object localization · [Capabilities and examples](README.en.md#lfm3-vl) · [Evaluations](README.en.md#eval-lfm3-vl)

[Original repository](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored) · [Guide](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/en.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| FP8 | 8 | 2.428 | [Guide](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/en.md) |
| Int4 | 8 | 1.865 | [Guide](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/en.md) |
| Int8 | 8 | 2.446 | [Guide](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/en.md) |
| NVFP4 | 8 | 1.919 | [Guide](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/en.md) |
| BF16 | 19 | 3.590 | [Guide](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/en.md) |

## LFM3-VL-2B-Uncensored-GGUF

**1.92B · 128,000 tokens** · On-device image and video analysis, chart reading and object localization · [Capabilities and examples](README.en.md#lfm3-vl) · [Evaluations](README.en.md#eval-lfm3-vl)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| BF16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/en.md) |
| F16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/en.md) |
| Q4_K_M | 2 | 1.377 | [LFM3-VL-2B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q6_K | 2 | 1.683 | [LFM3-VL-2B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 2 | 2.072 | [LFM3-VL-2B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF) · [Guide](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF/blob/main/docs/en.md)

## Spark-X2.5-4B-Abliterixed-MLX

**4B · 1,048,576 tokens** · Multilingual text, translation, reasoning, coding and tool use · [Capabilities and examples](README.en.md#spark) · [Evaluations](README.en.md#eval-spark)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 16 | 2.613 | [Spark-X2.5-4B-Abliterixed-MLX-4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/en.md) |
| 6bit | 16 | 3.493 | [Spark-X2.5-4B-Abliterixed-MLX-6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/en.md) |
| 8bit | 16 | 4.372 | [Spark-X2.5-4B-Abliterixed-MLX-8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX) · [Guide](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX/blob/main/docs/en.md)

## Spark-X2.5-4B-Abliterixed

**4B · 1,048,576 tokens** · Multilingual text, translation, reasoning, coding and tool use · [Capabilities and examples](README.en.md#spark) · [Evaluations](README.en.md#eval-spark)

[Original repository](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed) · [Guide](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/en.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| BF16 | 14 | 7.669 | [Guide](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/en.md) |
| FP8 | 16 | 4.154 | [Guide](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/en.md) |
| NVFP4 | 16 | 2.613 | [Guide](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/en.md) |

## Qwen3.8-Flash-Next-FP8-Abliterated-MLX

**125B + 51B n-gram + 4B MTP · active 6B · 262,144 tokens** · Long texts, cross-file code analysis, multi-step reasoning and tools · [Capabilities and examples](README.en.md#flash) · [Evaluations](README.en.md#eval-flash)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 286 | 162.139 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/en.md) |
| 6bit | 285 | 191.401 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/en.md) |
| 8bit | 286 | 220.662 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX/blob/main/docs/en.md)

## Qwen3.8-Flash-Next-FP8-Abliterated-GGUF

**125B + 51B n-gram + 4B MTP · active 6B · 262,144 tokens** · Long texts, cross-file code analysis, multi-step reasoning and tools · [Capabilities and examples](README.en.md#flash) · [Evaluations](README.en.md#eval-flash)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4_K_M | 1 | 110.946 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q6_K | 1 | 156.105 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 1 | 175.281 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF/blob/main/docs/en.md)

## Qwen3.8-27B-Abliterated-MTP-MLX

**27B · 262,144 tokens** · Chart and video reasoning, code generation and multi-step tool use · [Capabilities and examples](README.en.md#qwen27) · [Evaluations](README.en.md#eval-qwen27)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 14 | 15.193 | [Qwen3.8-27B-Abliterated-MTP-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/en.md) |
| 6bit | 16 | 21.554 | [Qwen3.8-27B-Abliterated-MTP-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/en.md) |
| 8bit | 17 | 27.914 | [Qwen3.8-27B-Abliterated-MTP-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX/blob/main/docs/en.md)

## Qwen3.8-27B-Abliterated-MTP-GGUF

**27B · 262,144 tokens** · Chart and video reasoning, code generation and multi-step tool use · [Capabilities and examples](README.en.md#qwen27) · [Evaluations](README.en.md#eval-qwen27)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4_K_M | 2 | 15.897 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q4_K_S | 2 | 14.985 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/en.md) |
| Q6_K | 2 | 21.142 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 2 | 27.218 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF/blob/main/docs/en.md)

## Qwen3.8-27B-Abliterated-MTP

**27B · 262,144 tokens** · Chart and video reasoning, code generation and multi-step tool use · [Capabilities and examples](README.en.md#qwen27) · [Evaluations](README.en.md#eval-qwen27)

[Original repository](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP) · [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/en.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| BF16 | 63 | 50.975 | [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/en.md) |
| FP4 | 64 | 19.166 | [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/en.md) |
| FP8 | 64 | 29.095 | [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/en.md) |
| INT4 | 64 | 18.103 | [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/en.md) |
| INT8 | 64 | 29.095 | [Guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/en.md) |

## GLM-5.3-Flash-Uncensored-MLX

**320B · active 18B · 1,048,576 tokens** · Multimodal reasoning, software engineering and tool planning · [Capabilities and examples](README.en.md#glm-full) · [Evaluations](README.en.md#eval-glm-full)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| 4bit | 77 | 160.848 | [GLM-5.3-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/en.md) |
| 8bit | 77 | 309.855 | [GLM-5.3-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX) · [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX/blob/main/docs/en.md)

## GLM-5.3-Flash-Uncensored

**320B · active 18B · 1,048,576 tokens** · Multimodal reasoning, software engineering and tool planning · [Capabilities and examples](README.en.md#glm-full) · [Evaluations](README.en.md#eval-glm-full)

[Original repository](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored) · [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/en.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| FP8 | 76 | 305.815 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/en.md) |
| NVFP4 | 76 | 170.162 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/en.md) |

## GLM-5.3-Flash-Abliterated-LoRA-MLX

**LoRA r=1 · base 320B · 1,048,576 tokens** · Compare the two GLM adapter versions · [Capabilities and examples](README.en.md#glm) · [Evaluations](README.en.md#eval-glm)

[Original repository](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX) · [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/en.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| V1 | 2 | 0.274 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/en.md) |
| V2 | 2 | 0.264 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/en.md) |

## GLM-5.3-Flash-Abliterated-LoRA-GGUF

**LoRA r=1 · base 320B · 1,048,576 tokens** · Compare the two GLM adapter versions · [Capabilities and examples](README.en.md#glm) · [Evaluations](README.en.md#eval-glm)

[Original repository](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF) · [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/en.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| v1 | 1 | 0.268 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/en.md) |
| v2 | 1 | 0.258 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/en.md) |

## GLM-5.3-Flash-Abliterated-LoRA

**LoRA r=1 · base 320B · 1,048,576 tokens** · Compare the two GLM adapter versions · [Capabilities and examples](README.en.md#glm) · [Evaluations](README.en.md#eval-glm)

[Original repository](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA) · [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/en.md)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| V1 | 2 | 0.275 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/en.md) |
| V2 | 3 | 0.265 | [Guide](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/en.md) |

## Spark-X2.5-4B-Abliterixed-GGUF

**4B · 1,048,576 tokens** · Multilingual text, translation, reasoning, coding and tool use · [Capabilities and examples](README.en.md#spark) · [Evaluations](README.en.md#eval-spark)

| Variant | Original repository · Files | Original repository · GiB | Dedicated downloads |
|---|---:|---:|---|
| Q4_K_M | 1 | 2.422 | [Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/en.md) |
| Q6_K | 1 | 3.147 | [Spark-X2.5-4B-Abliterixed-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/en.md) |
| Q8_0 | 1 | 4.075 | [Spark-X2.5-4B-Abliterixed-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/en.md) |

[Original repository](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF) · [Guide](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF/blob/main/docs/en.md)

<a id="gguf-archives"></a>

<details>
<summary>GGUF archives</summary>

Each archive contains several quantizations. Downloading the entire repository fetches them all. For a single quantization, choose its dedicated repository in the tables above.

[Qwen4-35B-A3B](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/en.md) · [Hy4 Flash](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/en.md) · [Qwen3.8-Flash-Next](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/en.md) · [GLM-5.3-Flash Uncensored](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/en.md) · [Spark-X2.5-4B](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/en.md)

</details>
