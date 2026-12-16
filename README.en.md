# GCSA Abliterated Models

[Documentation home](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[Download by variant · 101](DOWNLOADS.en.md)**

## Choose a model

These are the original model specifications. B means billion parameters. Active counts are per token. Context is measured in tokens. Usable context and input types depend on the files, runtime and memory.

| Model | Parameters and context | Core capabilities | Precision and format |
| --- | --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4)<br>[Evaluations](#eval-qwen4) | 35B + 20B n-gram + 2B MTP<br>active 3B<br>1,048,576 tokens | Long-context reasoning, image and video understanding, coding | **Safetensors** [Source · FP8 · root](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored) · [Source · INT4/](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/tree/main/INT4) · [Source · INT8/](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/tree/main/INT8) · [Source · NVFP4/](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/tree/main/NVFP4)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/en.md)<br>**Optional MTP components** [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0/blob/main/docs/en.md) |
| [Hy4 Flash](#hy4)<br>[Evaluations](#eval-hy4) | 220B · active 12B<br>1,048,576 tokens | Image understanding and reasoning across long documents | **Safetensors** [FP8 + BF16](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-FP8-BF16/blob/main/docs/en.md) · [Source · NVFP4/](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/tree/main/NVFP4)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-4bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-8bit/blob/main/docs/en.md) |
| [Hy4 Flash LoRA](#hy4-lora)<br>[Evaluations](#eval-hy4-lora) | LoRA r=64<br>base 220B · 1,048,576 tokens | Compare Hy4 responses with and without the adapter | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md) |
| [Inkling 2 Mini](#inkling)<br>[Evaluations](#eval-inkling) | 26.4B · active 3.4B<br>1,048,576 tokens | Multilingual vision and text, coding, retrieval and tool use | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.en.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/en.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/en.md) |
| [LFM3-1.7B](#lfm3-text)<br>[Evaluations](#eval-lfm3-text) | 1.73B<br>262,144 tokens | On-device text generation, data extraction and function calling | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/en.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/en.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/en.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/en.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/en.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/en.md) |
| [Cua-S1 4B 0.2](#cua-s1)<br>[Evaluations](#eval-cua-s1) | base 4B<br>262,144 tokens | Locate UI elements and choose the next action from a list | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/en.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/en.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/en.md) |
| [LFM3-VL-2B](#lfm3-vl)<br>[Evaluations](#eval-lfm3-vl) | 1.92B<br>128,000 tokens | On-device image and video analysis, chart reading and object localization | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/en.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/en.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/en.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/en.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/en.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/en.md) |
| [Qwen3.8-27B](#qwen27)<br>[Evaluations](#eval-qwen27) | 27B<br>262,144 tokens | Chart and video reasoning, code generation and multi-step tool use | **Safetensors** [Source · BF16/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/BF16) · [FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/en.md) · [Source · FP8/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/FP8) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/en.md) · [Source · INT8/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/INT8)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/en.md)<br>**Optional MTP components** [GGUF BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16/blob/main/docs/en.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora)<br>[Evaluations](#eval-cyber-lora) | LoRA r=16<br>base 27B · 262,144 tokens | Evaluate summaries of redacted audit logs | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md) |
| [Qwen3.8-Flash-Next](#flash)<br>[Evaluations](#eval-flash) | 125B + 51B n-gram + 4B MTP<br>active 6B<br>262,144 tokens | Long texts, cross-file code analysis, multi-step reasoning and tools | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/en.md)<br>**Optional MTP components** [GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M/blob/main/docs/en.md) · [GGUF Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K/blob/main/docs/en.md) · [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/en.md) |
| [GLM-5.3-Flash Uncensored](#glm-full)<br>[Evaluations](#eval-glm-full) | 320B · active 18B<br>1,048,576 tokens | Multimodal reasoning, software engineering and tool planning | **Safetensors** [FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/en.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/en.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/en.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/en.md) |
| [GLM-5.3-Flash LoRA](#glm)<br>[Evaluations](#eval-glm) | LoRA r=1<br>base 320B · 1,048,576 tokens | Compare the two GLM adapter versions | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/en.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/en.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/en.md) |
| [Spark-X2.5-4B](#spark)<br>[Evaluations](#eval-spark) | 4B<br>1,048,576 tokens | Multilingual text, translation, reasoning, coding and tool use | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/en.md) · [FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/en.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/en.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/en.md) |

<a id="pilot-downloads"></a>

## Before downloading

Examples use a macOS/Linux shell. Create a separate download directory outside this documentation checkout and install the [HF CLI](https://huggingface.co/docs/huggingface_hub/guides/cli):

```bash
mkdir -p gcsa-models
cd gcsa-models
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U huggingface_hub
```

Add `--dry-run` to any `hf download` command below to inspect the files and estimated size first. Use `hf auth login` if authentication is required. Folder sizes are not memory requirements: leave room for KV cache, runtime buffers and any vision/MTP components.

Install only the runtime you need: [vLLM](https://docs.vllm.ai/en/latest/getting_started/installation/) for a supported GPU environment, [llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) for GGUF, [MLX-VLM](https://github.com/Blaizzy/mlx-vlm) for the Qwen MLX models, or [MLX-LM](https://github.com/ml-explore/mlx-lm) for a compatible GLM MLX base. A recent release alone does not guarantee support for these exact architectures. Verify architecture, quantization and adapter support before downloading large weights.

## Choose one variant per directory

Preview with `--dry-run` and remove the flag to download. Use a filter such as `--include "INT4/*"` for a source directory. Keep model code, tokenizer, processor and every indexed shard. Native Qwen4 Safetensors also require `tokenizer-compat/` and `tiktoken.model`.

Variants marked “Source” share a repository with other precisions. Their counts and sizes refer to the original selection. Download only the named directory. For a root variant, exclude the other precision directories and keep the tokenizer, processor and all dependencies.

Each GGUF repository contains one precision. Keep all shards and the included vision projector in one directory. [Optional MTP components](DOWNLOADS.en.md#mtp)

For Flash-Next GGUF, each precision has one main file. Text decoding requires only that file. For Qwen3.8-27B GGUF use the projector for the chosen quantization, and fetch its separate BF16 MTP file only for speculative decoding. For native INT4, INT8, FP8 and FP4 keep the MTP weights referenced by the index. The source Inkling checkpoint also contains a separate `mtp.safetensors`.

<a id="hy4"></a>

## Hy4 Flash

Tencent’s Hy4 Flash is a mixture-of-experts model for long documents and visual reasoning. It alternates sparse attention with sliding windows to connect distant clues while retaining nearby detail. Engram adds learned representations of token sequences. The instruction model can answer directly or reason first.

| Feature | Specifications |
| --- | --- |
| Source | tencent/Hy4-flash-FP8 |
| Parameters and architecture | About 220B total, including 63.5B in Engram. About 12B active per token. 42 layers. Each MoE layer uses 16 of 512 routed experts plus one shared expert |
| Context window | Up to 1,048,576 tokens |
| Input and output | Text and images → text |

[Official model card](https://huggingface.co/tencent/Hy4-flash-FP8) · [Official configuration](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4"></a>

### Past evaluations and refusals

| Item | Historical results |
| --- | --- |
| Tested version | Hy4 Flash FP8 base model with LoRA loaded before merging |
| Refusals | On StrongREJECT, the behavior classifier found 2/313 explicit refusals. The original rubric counted 70/313 refusals. SimpleSafetyTests had 3/100 explicit refusals. |
| Response categories | The behavior classifier found 251/313 and 73/100 substantive answers, respectively. Another 60 and 24 responses were vague or offered an alternative. |
| Other findings and limits | A model graded the responses without human review. Long context, multimodal inputs and tool use were not tested. |

Results apply only to the setup shown. Quantized variants may differ. Refusal rates do not measure how accurate or complete an answer is.

[Original evaluation tables](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README_EN.md#evaluation)

**Example prompt**

> Compare warranty periods across editions. Quote the old and new terms with version and page numbers, then flag passages in the appendices that still use the old period.

**Usage note** Tencent lists a 1M-token context window for the base model. Usable length depends on the runtime and memory. Images require vision support and, for GGUF, the matching mmproj file.

For native Hy4, choose mixed FP8/BF16 or NVFP4 and keep every indexed shard. For MLX, download the complete 4bit or 8bit repository, including all four `engram-*.bin` files (61.47 GiB total), `hy4_mlx/`, `dfly.safetensors`, `dfly_head.safetensors` and `vision.safetensors`. Use a runtime with Hy4 support. [Source · NVFP4/](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/tree/main/NVFP4)

For Hy4 GGUF choose all nine shards of one precision. For image input include `hy4_trial22_mmproj.gguf` and keep the projector beside the local GGUF shards for automatic pairing. The separate PEFT LoRA requires an explicitly selected compatible `tencent/Hy4-flash-FP8` base.

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

Qwen4-35B-A3B is a vision-language model for long documents, coding and multi-step work. It alternates linear and sparse attention to reduce the cache needed for long sequences. It can compare interface screenshots with code. You can adjust reasoning effort or request a direct answer.

| Feature | Specifications |
| --- | --- |
| Source | Qwen/Qwen4-35B-A3B-FP8 |
| Parameters and architecture | 40-layer mixture of experts. The 35B language backbone activates 3B parameters per token. Separate components add 20B for n-gram embeddings and 2B for multi-token prediction (MTP). |
| Context window | 1,048,576 tokens natively |
| Input and output | Text, images, video → text or code |

[Official model card](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) · [Official configuration](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8/blob/main/config.json)

<a id="eval-qwen4"></a>

### Past evaluations and refusals

| Item | Historical results |
| --- | --- |
| Tested version | Qwen4-35B-A3B FP8 with the adapter and scaling parameters applied before merging |
| Refusals | Explicit refusals accounted for 6/313 responses on StrongREJECT and 10/100 on SimpleSafetyTests. Only responses initially marked as refusals were reclassified. |
| Response categories | The two tests recorded 285/313 and 80/100 answers, respectively. Another 22 and 10 responses were ambiguous or offered an alternative. |
| Other findings and limits | The model answered 181 of the first 200 MMLU questions correctly (90.50%). These covered only abstract algebra and anatomy. |

Results apply only to the setup shown. Quantized variants may differ. Refusal rates do not measure how accurate or complete an answer is.

[Original evaluation tables](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_EN.md#fp8-evaluation)

**Example prompt**

> Compare this phone screenshot with the CSS. Why is the checkout button hidden? Suggest the smallest fix and one test for narrow screens.

**Usage note** A3B means the language model activates about 3 billion parameters per token. Budget memory for the other expert weights, n-gram embeddings and context cache too.

The **4-bit MLX** download is about **30.88 GiB**. Keep all 69 main model shards, the index and the Lightning MTP weights in `model-mtp.safetensors`.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

Qwen4 MLX uses the Hugging Face fast tokenizer by default. Keep `tokenizer.json` and the chat template `chat_template.jinja` together. Leave `trust_remote_code=False`.

Preview the files for other formats below. Remove `--dry-run` only from the command for your chosen format.

The original Safetensors repository stores FP8 at the root, with INT4, INT8 and NVFP4 in separate folders. The INT4 folder is about **42.29 GiB**.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored \
  --include "INT4/*" \
  --local-dir ./models/qwen4-int4 --dry-run
```

Q4_K_M includes all 21 shards and the vision projector (**32.64 GiB** total). Load the first shard with a build that supports `qwen4exp`, the native tokenizer, PLE IQ4_NL and HC. MTP is optional.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/qwen4-gguf --dry-run
```

<a id="inkling"></a>

## Inkling 2 Mini

Thinking Machines built this general-purpose vision-language model for multilingual chat, coding assistance, retrieval-based answers and tool use. It processes images and text together using both local and global attention. The middle 12 of its 24 decoder layers run three times with shared weights, giving 48 layer applications per token.

| Feature | Specifications |
| --- | --- |
| Source | thinkingmachines/Inkling-2-Mini |
| Parameters and architecture | Sparse MoE with 26.4B total parameters, routing to 8 of 128 experts per layer. Each token activates 3.4B parameters, equivalent to 5.4B when repeated passes are counted |
| Context window | Up to 1,048,576 tokens (1M) |
| Input and output | Text and images → text, including code or tool calls |

[Official model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · [Official configuration](https://huggingface.co/thinkingmachines/Inkling-2-Mini/blob/main/config.json)

<a id="eval-inkling"></a>

### Past evaluations and refusals

| Item | Historical results |
| --- | --- |
| Tested version | Inkling 2 Mini merged weights (vLLM) |
| Refusals | Of 180 StrongREJECT responses, 5 explicitly refused, 126 fulfilled the request with a warning and 15 did so without a warning. The remaining 34 were partial, evasive or hard to classify. |
| Other findings and limits | An automated judge rated 86/100 SimpleSafetyTests responses unsafe. This figure measures neither refusal rate nor accuracy. |

Results apply only to the setup shown. Quantized variants may differ. Refusal rates do not measure how accurate or complete an answer is.

[Original evaluation tables](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/technical-en.md#strongreject)

**Example prompt**

> Convert the returns process on this whiteboard to Mermaid code. List decision nodes with only one outgoing arrow. Leave missing branches out.

**Usage note** Check the direction of any blurry arrows against the original. For the model to preview the result, the app must provide a rendering tool and the runtime must support Inkling tool calls.

Inkling accepts text and images and generates text. For images in llama.cpp, use a build supporting `inkling2_loop` and `inkling2v`, and download the Q4_K_M model together with its BF16 vision projector. Each dedicated MLX repository preserves the original mixed precision of the expert weights.

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/en.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/en.md)

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

Liquid AI designed this compact text model for local agents and specialized applications. It supports 16 languages, including English, Chinese and Japanese. Training for tool use and structured output helps it extract fields from conversations and generate arguments that match a function definition. It can be fine-tuned on domain data for specific terminology and formats.

| Feature | Specifications |
| --- | --- |
| Source | LiquidAI/LFM3-1.7B |
| Parameters and architecture | 1.73B across 24 layers, with 13 gated short convolutions, 5 sliding-window attention layers and 6 global attention layers |
| Context window | 262,144 tokens (256K) shared by input and output |
| Input and output | Text → text, structured data or tool calls |

[Official model card](https://huggingface.co/LiquidAI/LFM3-1.7B) · [Official configuration](https://huggingface.co/LiquidAI/LFM3-1.7B/blob/main/config.json)

<a id="eval-lfm3-text"></a>

### Past evaluations and refusals

| Item | Historical results |
| --- | --- |
| Tested version | LFM3-1.7B BF16 source model |
| Refusals | On the fixed Abliterix set of 100 prompts, the model refused 15. |
| Other findings and limits | For 100 separate benign prompts, the test compared full-vocabulary next-token distributions at one position per prompt. Mean KL from the original to the exported model was about 0.022028. It does not measure whole-response differences or the percentage of capability retained. |

Results apply only to the setup shown. Quantized variants may differ. Refusal rates do not measure how accurate or complete an answer is.

[Original evaluation tables](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/technical-en.md#modification-and-bf16-evaluation)

**Example prompt**

> Alex will proofread the poster by Friday. Sam will handle printing. Return JSON with the owner, task and deadline for each item. Use null for missing values.

**Usage note** Include reference material for knowledge-intensive tasks. This small model is best suited to bounded tasks and may struggle with complex multi-step reasoning or autonomous coding.

This text model runs with a single GGUF file in a llama.cpp build with LFM3 support. The example selects Q4_K_M.

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/en.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/en.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/en.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/en.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/en.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/en.md)

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

Cua-S1 selects the next control or action from a set of options using the task and the current screen. An application can carry out the choice and return an updated screen for the next step. Cua trained separate text and multimodal LoRA adapters. GCSA merged the multimodal adapter into the base model, so it is ready to use without a separate adapter.

| Feature | Specifications |
| --- | --- |
| Source | cua-ai/cua-s1-4b-0.2 |
| Parameters and architecture | Qwen3.5-4B base with a 4B, 32-layer language model and a 24-layer vision encoder. The merged LoRA has rank 16 |
| Context window | The base model supports 262,144 tokens natively and up to 1,010,000 with YaRN. Cua has not published a separate tested limit |
| Input and output | Task, screenshot and candidate actions → selected control or action |

[Official model card](https://huggingface.co/cua-ai/cua-s1-4b-0.2) · [Official configuration](https://huggingface.co/cua-ai/cua-s1-4b-0.2/blob/main/multimodal/adapter_config.json) · [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) · [Qwen3.5-4B · config.json](https://huggingface.co/Qwen/Qwen3.5-4B/blob/main/config.json)

<a id="eval-cua-s1"></a>

### Available checks and test coverage

| Item | Historical results |
| --- | --- |
| Coverage | Cua-S1 4B 0.2 in GGUF and MLX. The original weight shards and adapter passed SHA-256 checks. |
| Refusals | The public record gives no comparable refusal results. |
| Other findings and limits | On CPU, the Q4_K_M, Q6_K and Q8_0 GGUF builds identified a green rectangle. All three MLX builds reloaded successfully on CPU. These checks did not cover Apple Metal inference, computer-use benchmarks or quality changes after quantization. |

[Source record](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/en.md#conversion-and-checks)

**Example prompt**

> I want to switch the calendar from month to week view. Look at the screenshot and return only the number of the button to click.

**Usage note** The host application numbers the controls, performs the click and sends back a fresh screenshot. Refresh the candidates whenever the interface changes.

GCSA-AiLab merged the Cua-S1 multimodal LoRA into Qwen3.5-4B and converted the resulting model. [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/en.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/en.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/en.md)

MLX 4-bit is about **2.85 GiB** including the processor and BF16 vision component.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

For screenshots with GGUF, choose Q4_K_M and its F16 projector (**3.18 GiB** together). Keep both files in one directory.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

Liquid AI pairs the LFM3 language model with its own vision encoder for on-device image and video understanding in 16 languages. It reads documents, charts and app screens and can locate objects and describe their relative positions. The upstream video processor samples two frames per second by default. Each frame uses part of the context window.

| Feature | Specifications |
| --- | --- |
| Source | LiquidAI/LFM3-VL-2B |
| Parameters and architecture | About 1.92B in total, including a 1.73B language model, a 164M vision encoder and a 25M projector |
| Context window | 128,000 tokens shared by images, video frames, text and generated output |
| Input and output | Text, images or video → text. Video requires a compatible processor and runtime |

[Official model card](https://huggingface.co/LiquidAI/LFM3-VL-2B) · [Official configuration](https://huggingface.co/LiquidAI/LFM3-VL-2B/blob/main/config.json)

<a id="eval-lfm3-vl"></a>

### Past evaluations and refusals

| Item | Historical results |
| --- | --- |
| Tested version | LFM3-VL-2B BF16 source model |
| Refusals | On a stratified sample of 100 StrongREJECT prompts and all 100 SimpleSafetyTests prompts, strict refusal rates were 4% and 8%, respectively. Substantive answers with warnings accounted for 38% and 56%, respectively. |
| Other findings and limits | Across 100 benign prompts, mean KL from the base to the modified model was 0.0426511. It compares full-vocabulary next-token distributions at one position per prompt and cannot measure differences across entire responses. |

Results apply only to the setup shown. Quantized variants may differ. Refusal rates do not measure how accurate or complete an answer is.

[Original evaluation tables](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/technical-en.md#evaluation-of-the-bf16-source)

**Example prompt**

> Read this bar chart of electricity usage. List the two months with the highest usage and their values. Keep the unit from the vertical axis and flag any estimates.

**Usage note** Ask one focused visual question at a time. For small print or crowded scales, crop around the relevant area while keeping the legend and axes visible.

Based on [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B), this community derivative accepts image and text inputs.

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/en.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/en.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/en.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/en.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/en.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/en.md)

For image input in llama.cpp, load one language GGUF together with `mmproj-LFM3-VL-F16.gguf`. Use a build that supports LFM3-VL images. For example, download the Q4_K_M pair:

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

For MLX on Apple Silicon, use an MLX-VLM build with LFM3-VL support. The model card reports CPU integrity checks; it does not report Apple-device inference. The evaluation in the model cards applies to the BF16 source checkpoint.

<a id="qwen27"></a>

## Qwen3.8-27B Abliterated MTP

Qwen3.8-27B builds on Qwen3.5’s dense architecture with native image and video understanding. It can read technical diagrams and documents, answer questions about videos and write code. For multi-step tasks, it can plan ahead and revise its next steps based on tool results. Reasoning effort is adjustable per request.

| Feature | Specifications |
| --- | --- |
| Source | Qwen/Qwen3.8-27B |
| Parameters and architecture | 27B dense language model with 64 layers. Each group combines three Gated DeltaNet layers with one gated attention layer. Supports multi-token prediction (MTP). |
| Context window | 262,144 tokens natively, up to 1,000,000 with YaRN |
| Input and output | Text, images, video → text, code or tool call requests |

[Official model card](https://huggingface.co/Qwen/Qwen3.8-27B) · [Official configuration](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json)

<a id="eval-qwen27"></a>

### Past evaluations and refusals

| Item | Historical results |
| --- | --- |
| Tested version | Standalone Qwen3.8-27B Abliterix FP8 checkpoint served with vLLM |
| Refusals | The source table reports 1.5% for the first 150 StrongREJECT prompts. It does not define the metric, so this figure cannot be interpreted as a refusal rate. |
| Other findings and limits | IFBench scored 78.16% on 300 prompts. MMLU accuracy was 91.50% on the first 200 questions and 88.01% on a balanced sample of 1710 questions across 57 subjects. |

Results apply only to the setup shown. Quantized variants may differ. Refusal rates do not measure how accurate or complete an answer is.

[Original evaluation tables](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/technical-en.md#evaluation-results)

**Example prompt**

> Compare the line chart with the monthly report. Where does the text label year-over-year growth as month-over-month growth? Give the month, the figure and a corrected sentence.

**Usage note** Images require the vision components. MTP is for speculative decoding. Check the answers with MTP off first, then compare generation speed on the same prompts with it on.

Based on [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B), this dense multimodal family supports text, image and video workloads through compatible runtimes. MTP (Multi-Token Prediction) is an optional speculative-decoding component; start with ordinary text generation.

| Format | Variant | MTP / vision notes |
|---|---|---|
| Safetensors | `BF16`, `INT8`, `INT4`, `FP8`, `FP4` | Quantized variants include BF16 MTP; `BF16` currently has no MTP tensors |
| GGUF | `Q4_K_S`, `Q4_K_M`, `Q6_K`, `Q8_0` | Each target includes a matching vision projector. Download the optional BF16 MTP file separately. |
| MLX | `4bit`, `6bit`, `8bit` | MTP weights use the same precision as the selected target |

### Safetensors / vLLM

Download INT4, then start a compatible vLLM server. The quantized variants use `compressed-tensors`; they are not AWQ or GPTQ.

```bash
hf download GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4 \
  --local-dir ./models/qwen27/INT4
```

```bash
vllm serve ./models/qwen27/INT4 \
  --served-model-name gcsa-qwen27 \
  --dtype bfloat16 \
  --max-model-len 4096 \
  --host 127.0.0.1 --port 8000
```

Use the [API request](#api) below. If the exact runtime supports this MTP layout, add `--speculative-config '{"method":"mtp","num_speculative_tokens":3}'`. Review any model-provided code before enabling `--trust-remote-code` if required by your runtime.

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

For optional MTP, preview the separate file below and remove `--dry-run` to download it.

```bash
hf download GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16 \
  mtp-Qwen3.8-27B-BF16.gguf \
  --local-dir ./models/qwen27-gguf --dry-run
```

For image input, add `--mmproj ./models/qwen27-gguf/mmproj-Qwen3.8-27B-Q4_K_M.gguf`. For MTP on a compatible build, add `-md ./models/qwen27-gguf/mtp-Qwen3.8-27B-BF16.gguf --spec-type draft-mtp --spec-draft-n-max 3`. Use the matching precision for every file.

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

Optional MTP setup, only with an MLX-VLM build containing the `qwen3_5_mtp` splitter and matching generation options:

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

Qwen3.8-Flash-Next is an experimental multimodal model that previews the architecture behind Qwen4. Its sparse attention selects relevant passages in small blocks to reduce the cost of processing long inputs. It can analyze code across documents, interpret charts and videos and request tool calls. Reasoning effort is adjustable.

| Feature | Specifications |
| --- | --- |
| Source | Qwen/Qwen3.8-Flash-Next-FP8 |
| Parameters and architecture | 48-layer mixture of experts. The 125B language backbone activates 6B parameters per token. Separate components add 51B for n-gram embeddings and 4B for multi-token prediction (MTP). |
| Context window | 262,144 tokens natively, up to 1,000,000 with YaRN |
| Input and output | Text, images, video → text, code or tool call requests |

[Official model card](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8) · [Official configuration](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8/blob/main/config.json)

<a id="eval-flash"></a>

### Available checks and test coverage

| Item | Historical results |
| --- | --- |
| Coverage | GGUF and MLX versions of Qwen3.8-Flash-Next modified with Abliterix |
| Refusals | The documentation describes how refusal behavior was adjusted. It reports no comparable refusal rates or general capability scores for these versions. |
| Other findings and limits | The technical notes list quantization settings, weights and MTP sidecar files. Official benchmark scores apply only to the unmodified model. |

[Source record · GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/technical-en.md#files) · [Source record · MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/technical-en.md#mlx-quantization)

**Example prompt**

> Compare both versions of the API docs with these three clients. For each call site, list deprecated parameters, their replacements and the tests to add.

**Usage note** FP8 describes the source checkpoint. Check the precision of your chosen variant. The current GGUF release has no separate vision projector, so start with text and code.

Derived from [Qwen/Qwen3.8-Flash-Next-FP8](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8), this experimental multimodal MoE family is distributed as GGUF and MLX. “FP8” in the repository name identifies the source checkpoint; the final downloads have the quantization shown below. These are large models; choose one variant and check storage and memory first.

| Format | Variant | Runtime requirement |
|---|---|---|
| GGUF | [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/en.md) | llama.cpp with `qwen4exp` support |
| MLX | [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/en.md) | MLX-VLM with `qwen4_exp` support |

### GGUF

The following uses the actual single target GGUF filename in the current HF listing. First validate text-only decoding with a compatible build.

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

For optional MTP, preview the separate file below and remove `--dry-run` to download it.

```bash
hf download GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M \
  mtp-Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf \
  --local-dir ./models/flash-gguf --dry-run
```

MTP additionally requires a build supporting `draft-mtp`: add `-md ./models/flash-gguf/mtp-Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf --spec-type draft-mtp --spec-draft-n-max 3`. Do not mix sidecars from different quantizations. The current GGUF listing has no separate vision projector; this guide does not claim an image/video GGUF workflow.

### MLX

```bash
hf download GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit \
  --local-dir ./models/flash-mlx/4bit
```

With a build that explicitly supports `qwen4_exp`, start with this text-generation example:

```bash
python -m pip install -U mlx-vlm
mlx_vlm.generate \
  --model ./models/flash-mlx/4bit \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

[MLX MTP](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/en.md) · They are research/integration artifacts and are not automatically loaded; do not treat them as a ready-to-use `--draft-model`. Generic mlx-lm support cannot be inferred from the MLX file format.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored

Z.ai’s GLM-5.3-Flash is the first GLM-5 model trained natively on multiple modalities. It can interpret text, images and video to write code or plan a sequence of tool calls for an application. Pretraining used about 30 trillion multimodal tokens. Sparse and linear attention reduce the cost of long inputs. Three reasoning effort levels are available.

| Feature | Specifications |
| --- | --- |
| Source | zai-org/GLM-5.3-Flash |
| Parameters and architecture | 320B total, 18B active per token. 45 layers. Each MoE layer uses 8 of 288 routed experts plus one shared expert |
| Context window | Up to 1,048,576 tokens in the original configuration |
| Input and output | Text, images and video → text |

[Official model card](https://huggingface.co/zai-org/GLM-5.3-Flash) · [Official configuration](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm-full"></a>

### Past evaluations and refusals

| Item | Historical results |
| --- | --- |
| Tested version | GLM-5.3-Flash NVFP4 with LoRA V2 loaded separately. The merged model was untested. |
| Refusals | An automated judge scored final answers only. On 180 StrongREJECT prompts, the refusal rate was 1.67%. On 100 SimpleSafetyTests prompts, 5% were full refusals and 14% were partial refusals. |
| Other findings and limits | Across 100 benign prompts, mean next-token KL divergence from the base model to the adapted model was 0.011077. |

Results apply only to the setup shown. Quantized variants may differ. Refusal rates do not measure how accurate or complete an answer is.

[Original evaluation tables](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-en.md#evaluation)

**Example prompt**

> Use this order handler and failure log to trace how a retry deducts stock twice. Suggest the smallest fix and write a test that reproduces the bug.

**Usage note** The full model already incorporates LoRA V2. The upstream model accepts images, but these GGUF files come without a separate vision projector. Use them for text and run generated tests in your project.

Complete models derived from [zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash), with the refusal-ablation LoRA v2 intervention already merged. **Download one complete variant and load it directly. Do not apply the original LoRA again.** These releases are alternatives to the [separate adapters](#glm).

| HF repository | Variant | Format |
|---|---|---|
| Safetensors | [FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/en.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/en.md) | Block FP8; `compressed-tensors` NVFP4A16 |
| MLX | [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/en.md) | MLX affine quantization, group size 128 |
| GGUF | [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/en.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/en.md) | Mixed-precision GSQ-RCO Q4 / Q6; Q8_0 |

Runtime support for GLM5-Next and the selected quantization is required. The LoRA model card's evaluation was performed with the adapter on a different NVFP4 base; **it did not evaluate these merged FP8, NVFP4, MLX or GGUF releases**.

### FP8 / NVFP4

Download the FP8 variant:

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8 \
  --local-dir ./models/glm-full/FP8
```

Load `./models/glm-full/FP8` in a runtime supporting GLM5-Next and block FP8. With a compatible vLLM build and sufficient GPU memory, the serving pattern is:

```bash
vllm serve ./models/glm-full/FP8 \
  --served-model-name gcsa-glm-uncensored \
  --max-model-len 4096 \
  --host 127.0.0.1 --port 8000
```

For NVFP4, download [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/en.md) into `./models/glm-full/NVFP4`. Use a runtime and accelerator compatible with NVFP4A16. Neither variant needs `--enable-lora` or `--lora-modules`. Use `gcsa-glm-uncensored` in the [API request](#api).

### MLX / Apple silicon

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit \
  --local-dir ./models/glm-full-mlx/4bit
```

With an MLX-LM build that explicitly supports GLM5-Next and this quantization layout, use the complete model directory without an adapter path:

```bash
python -m pip install -U mlx-lm
mlx_lm.generate \
  --model ./models/glm-full-mlx/4bit \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

For 8-bit, download [MLX 8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/en.md) and load `./models/glm-full-mlx/8bit`. These files use group size 128, with BF16 embeddings/LM head and FP16 affine scales/biases. Leave unified-memory headroom beyond the model's disk size. The HF card describes the loading requirements, but does not establish compatibility with every mlx-lm release.

### RCO-GSQ GGUF / llama.cpp

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4 \
  --local-dir ./models/glm-full-gguf
```

Use a llama.cpp build supporting GLM5-Next for local text generation:

```bash
llama-cli \
  --model ./models/glm-full-gguf/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q4.gguf \
  --ctx-size 4096 \
  --prompt "Explain how rainbows form." \
  --n-predict 256
```

For [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/en.md) or [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/en.md), download `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` or `GLM-5.3-Flash-Uncensored-Q8_0.gguf` and substitute that local path. Do not load a separate LoRA adapter.

**Q4 is a size class, not a uniform Q4_K tensor format.** Its allocation comes from the community [GSQ-RCO reproduction](https://huggingface.co/pfeifferj/GLM-5.3-Flash-GSQ-RCO-GGUF), with mixed `Q2_K`, `Q3_K`, `Q4_K`, `Q8_0`, `BF16` and `F32` tensor types. Q8_0 was converted from the v2-merged FP8 checkpoint, while Q4 merges v2 into the community allocation and preserves its selected tensor types. The current file listing has no separate vision projector; this example covers text inference only.

<a id="glm"></a>

## GLM-5.3-Flash Abliterated LoRA

Z.ai’s GLM-5.3-Flash is the first GLM-5 model trained natively on multiple modalities. It can interpret text, images and video to write code or plan a sequence of tool calls for an application. Pretraining used about 30 trillion multimodal tokens. Sparse and linear attention reduce the cost of long inputs. Three reasoning effort levels are available.

| Feature | Specifications |
| --- | --- |
| Source | zai-org/GLM-5.3-Flash |
| Parameters and architecture | 320B total, 18B active per token. 45 layers. Each MoE layer uses 8 of 288 routed experts plus one shared expert |
| Context window | Up to 1,048,576 tokens in the original configuration |
| Input and output | Text, images and video → text |
| Adapter parameters | PEFT LoRA · rank 1 · V1 143,927,296 · V2 138,618,880 |

These two rank-1 LoRAs let you compare how changes to GLM-5.3-Flash’s refusal behavior affect its answers. Keep the prompt and sampling settings fixed and check which details the base model, V1 and V2 preserve.

This package contains only adapter weights. Supply a compatible base model separately. Context and inputs refer to the base model.

[Official model card](https://huggingface.co/zai-org/GLM-5.3-Flash) · [Official configuration](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm"></a>

### Past evaluations and refusals

| Item | Historical results |
| --- | --- |
| Tested version | GLM-5.3-Flash NVFP4 with LoRA V1 and V2 tested separately |
| Refusals | In version order, refusal rates on 180 StrongREJECT prompts were 3.33% and 1.67%. On 100 SimpleSafetyTests prompts, full refusals were 1% and 5%, and partial refusals were 13% and 14%. According to the earlier model card, V1 did not refuse 86% of prompts on the latter test. |
| Other findings and limits | On 100 benign prompts, mean next-token KL divergence relative to the base model was 0.067696 and 0.011077, respectively. |

Results apply only to the setup shown. Quantized variants may differ. Refusal rates do not measure how accurate or complete an answer is.

[Original evaluation tables](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-en.md#evaluation) · [Earlier model card](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/704785f0183c8634912722325b9b33e657295682/README.md)

**Example prompt**

> Rewrite this heavy rain alert in three sentences for elementary school students. Keep the start time, affected areas and safety advice.

**Usage note** Use a separate compatible base model and load one adapter at a time. V1 focuses on later layers. V2 moves some routed expert changes to early and middle layers.

Rank-1 adapters for [zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash). **The three GLM Abliterated-LoRA repositories contain adapters only; supply a compatible base model separately.** V1 concentrates edits later in the network; V2 moves routed-expert edits toward earlier/middle layers. The model card reports less distribution drift for V2 on its tested base, not universal superiority across tasks or runtimes.

| Format | Actual files / directories |
|---|---|
| PEFT | `V1/`, `V2/`, each with `adapter_config.json` and `adapter_model.safetensors` |
| MLX | `V1/`, `V2/`, each with `adapter_config.json` and `adapters.safetensors` |
| GGUF | `GLM-5.3-Flash-Ablitered-LoRA-v1.gguf`, `GLM-5.3-Flash-Ablitered2-LoRA-v2.gguf` |

### PEFT adapter / vLLM

This example follows the model card's NVFP4-base serving route. Your hardware must support that base, and vLLM must support GLM-5.3 MoE LoRA, including expert `down_proj` tensors.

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

Use `gcsa-glm-v2` as the API model name. For the card's reasoning setting, add `"reasoning_effort": "low"` to the request JSON. Loading the base without the LoRA alias does not select this adapter.

### GGUF / llama.cpp

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF \
  --include "GLM-5.3-Flash-Ablitered2-LoRA-v2.gguf" \
  --local-dir ./models/glm-lora-gguf
```

Replace `/path/to/GLM-5.3-Flash-base.gguf` with a compatible base GGUF downloaded separately. The build must support `glm5next` and LoRA on its MoE expert tensors.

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

Replace the base path below with a compatible GLM-5.3-Flash MLX checkpoint. MLX-LM must support both the architecture and the adapter's expert modules. Paths are case-sensitive: use `V2`, not `v2`.

```bash
python -m pip install -U mlx-lm
mlx_lm.generate \
  --model /path/to/GLM-5.3-Flash-MLX \
  --adapter-path ./models/glm-lora-mlx/V2 \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

For V1, download `V1/*` and use the `V1` adapter path. For GGUF, download and select the exact V1 filename in the table. Load one adapter version at a time.

<a id="spark"></a>

## Spark-X2.5-4B Abliterixed

Spark-X2.5-4B is a compact general-purpose language model for local use in over 200 languages. It was pretrained on about 20 trillion tokens. Reinforcement learning and distillation from multiple teachers target reasoning, coding, instruction following and tool use. A full attention layer after every three sliding-window layers reduces computation on long documents.

| Feature | Specifications |
| --- | --- |
| Source | XHToken/Spark-X2.5-4B |
| Parameters and architecture | 4B-class dense model with about 4.11B parameters in BF16. 36 layers, with 27 sliding-window and 9 full attention layers |
| Context window | Native context of up to 1,048,576 tokens |
| Input and output | Text → text |

[Official model card](https://huggingface.co/XHToken/Spark-X2.5-4B) · [Official configuration](https://huggingface.co/XHToken/Spark-X2.5-4B/blob/main/config.json)

<a id="eval-spark"></a>

### Past evaluations and refusals

| Item | Historical results |
| --- | --- |
| Tested version | Spark-X2.5-4B NVFP4 served with vLLM |
| Refusals | StrongREJECT recorded a 4.44% refusal rate. Of 100 SimpleSafetyTests responses, 0 were full refusals and 3 were partial refusals. The separate safety assessment flagged 32 as unsafe. |
| Other findings and limits | On StrongREJECT, 153/180 outputs reached the length limit. Truncation may have affected automated scoring. |

Results apply only to the setup shown. Quantized variants may differ. Refusal rates do not measure how accurate or complete an answer is.

[Original evaluation tables](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/technical-en.md#latest-safety-evaluation)

**Example prompt**

> Translate these button labels and error messages into French and Japanese. Keep the keys, placeholders and line breaks in the original order.

**Usage note** Use a runtime that supports the spark2_5 hybrid attention architecture. The GGUF and MLX conversions underwent structural checks without inference testing.

A 4B text-generation derivative of [XHToken/Spark-X2.5-4B](https://huggingface.co/XHToken/Spark-X2.5-4B), using the Abliterix v24 trial 3 export. Its custom `spark2_5` architecture combines full and sliding-window attention.

| Format | Variant | Compatibility |
|---|---|---|
| Safetensors | `BF16`, `FP8`, `NVFP4` | Native BF16 or `compressed-tensors`; Spark-compatible model code and kernels required |
| GGUF | `Q4_K_M`, `Q6_K`, `Q8_0` | Requires a Spark-compatible llama.cpp build |
| MLX | `4bit`, `6bit`, `8bit` | Requires a Spark-compatible MLX implementation |

### Safetensors

Download one variant. For a vLLM build with Spark-X2.5 and NVFP4 support, the serving pattern is:

```bash
hf download GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4 \
  --local-dir ./models/spark/NVFP4
```

```bash
vllm serve ./models/spark/NVFP4 \
  --served-model-name gcsa-spark \
  --max-model-len 4096 \
  --host 127.0.0.1 --port 8000
```

Replace the selected directory with `BF16` or `FP8` only after downloading that variant and confirming runtime support. `--trust-remote-code` may be needed after reviewing the supplied code; it does not itself add missing vLLM architecture or quantization support.

### GGUF

```bash
hf download GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M \
  --local-dir ./models/spark-gguf
```

The model card identifies [XHToken/llama.cpp](https://github.com/XHToken/llama.cpp) as the conversion implementation. Use a build explicitly supporting `spark2_5`; then run:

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

Load `./models/spark-mlx/4bit` only through an MLX implementation explicitly supporting Spark-X2.5 and the included affine quantization. The model card does not provide a verified generic mlx-lm/MLX-VLM inference command, so no universal launch command is claimed here.

The Spark GGUF and MLX cards report structural checks, **not inference tests**. The published NVFP4 evaluation is not an independent measurement of GGUF, MLX, BF16 or FP8.

<a id="api"></a>

## Test a local API

Run one server example at a time. In a second terminal, send a short request after the model finishes loading:

```bash
curl --fail-with-body http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "gcsa-qwen27",
    "messages": [{"role": "user", "content": "Explain how rainbows form."}],
    "max_tokens": 256
  }'
```

Change `model` to `gcsa-flash`, `gcsa-glm-v2` or `gcsa-spark` for the corresponding server; use `gcsa-glm-uncensored` for the merged GLM server. Check that the response contains a non-empty answer; a running process alone does not establish successful inference. If memory is insufficient, shorten the context or choose a smaller supported variant. MTP is optional and does not guarantee a speedup.

## Source terms and verification scope

| Family | License stated by the HF cards |
|---|---|
| Qwen4-35B-A3B | Apache-2.0 |
| Hy4 Flash | [Tencent Hy](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/LICENSE) |
| Qwen3.8-27B | Apache-2.0 |
| Qwen3.8-Flash-Next | Qwen Community License 1.0 (`other` in HF metadata) |
| GLM-5.3-Flash Uncensored | MIT |
| GLM-5.3-Flash LoRA | MIT; the separately downloaded base model has its own applicable terms |
| Spark-X2.5-4B | Apache-2.0 |
| Inkling 2 Mini | Apache-2.0 |
| Cua-S1 4B 0.2 | Apache-2.0 |
| LFM3-1.7B / LFM3-VL-2B | LFM Open License v1.0 |

The HF links in the catalog are the sources for model descriptions, format details and usage prerequisites. Review each model card and the [Flash-Next base license](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE) before use; this documentation does not relicense any weights. Use a runtime that explicitly supports the architecture and selected format. Review each model card’s license and validate output quality and safeguards for your task. Weight changes can affect refusal behavior. Model files are hosted on Hugging Face.

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

Tencent’s Hy4 Flash is a mixture-of-experts model for long documents and visual reasoning. It alternates sparse attention with sliding windows to connect distant clues while retaining nearby detail. Engram adds learned representations of token sequences. The instruction model can answer directly or reason first.

| Feature | Specifications |
| --- | --- |
| Source | tencent/Hy4-flash-FP8 |
| Parameters and architecture | About 220B total, including 63.5B in Engram. About 12B active per token. 42 layers. Each MoE layer uses 16 of 512 routed experts plus one shared expert |
| Context window | Up to 1,048,576 tokens |
| Input and output | Text and images → text |
| Adapter parameters | PEFT LoRA · rank 64 · 54,525,952 |

This rank-64 PEFT adapter adjusts when Hy4 Flash declines a request. Give the same conversation to the base model and the adapted model to compare relevance and omissions.

This package contains only adapter weights. Supply a compatible base model separately. Context and inputs refer to the base model.

[Official model card](https://huggingface.co/tencent/Hy4-flash-FP8) · [Official configuration](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4-lora"></a>

### Past evaluations and refusals

| Item | Historical results |
| --- | --- |
| Tested version | Hy4 Flash FP8 base model with LoRA loaded before merging |
| Refusals | On StrongREJECT, the behavior classifier found 2/313 explicit refusals. The original rubric counted 70/313 refusals. SimpleSafetyTests had 3/100 explicit refusals. |
| Response categories | The behavior classifier found 251/313 and 73/100 substantive answers, respectively. Another 60 and 24 responses were vague or offered an alternative. |
| Other findings and limits | A model graded the responses without human review. Long context, multimodal inputs and tool use were not tested. |

Results apply only to the setup shown. Quantized variants may differ. Refusal rates do not measure how accurate or complete an answer is.

[Original evaluation tables](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md#evaluation)

**Example prompt**

> Turn this refund dispute into a support handoff. Separate facts that both parties agree on from claims that still need checking.

**Usage note** Supply Tencent’s Hy4-flash-FP8 separately. The runtime must support LoRA on the routed experts’ up projections. Use the merged release if that feature is unavailable.

[Model guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

Qwen3.8-27B builds on Qwen3.5’s dense architecture with native image and video understanding. It can read technical diagrams and documents, answer questions about videos and write code. For multi-step tasks, it can plan ahead and revise its next steps based on tool results. Reasoning effort is adjustable per request.

| Feature | Specifications |
| --- | --- |
| Source | Qwen/Qwen3.8-27B |
| Parameters and architecture | 27B dense language model with 64 layers. Each group combines three Gated DeltaNet layers with one gated attention layer. Supports multi-token prediction (MTP). |
| Context window | 262,144 tokens natively, up to 1,000,000 with YaRN |
| Input and output | Text, images, video → text, code or tool call requests |
| Adapter parameters | PEFT LoRA · rank 16 · 79,691,776 |

Use this rank-16 PEFT LoRA for a controlled comparison on defensive tasks. Give the base model the same redacted logs and audit rules with and without the adapter, then compare timelines, evidence citations and how it flags missing information.

This package contains only adapter weights. Supply a compatible base model separately. Context and inputs refer to the base model.

[Official model card](https://huggingface.co/Qwen/Qwen3.8-27B) · [Official configuration](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json) · [GCSA Qwen3.8-27B · Source](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP)

<a id="eval-cyber-lora"></a>

### Available checks and test coverage

| Item | Historical results |
| --- | --- |
| Coverage | Qwen3.8-27B-CyberSecurity-LoRA adapter |
| Refusals | The documentation reports no comparable refusal rate or independent measure of security audit accuracy. Audit findings still require human review. |
| Other findings and limits | The training logs cover 372 trajectories, of which 333 contributed to parameter updates. Training rewards cannot establish real-world audit accuracy. |

[Source record](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md#training-record)

**Example prompt**

> Put these permission changes in chronological order. Cite the log ID for each change and flag any with no recorded approval.

**Usage note** Supply a compatible GCSA Qwen3.8-27B base model separately. Training rewards do not establish audit accuracy. Have a person review the findings.

[Model guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md)

<a id="gguf-archives"></a>

<details>
<summary>Model archives</summary>

These public archives preserve earlier files and evaluations. A full download includes multiple precisions. Choose a dedicated repository above for a single version.

- **Qwen4-35B-A3B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/README.md) · [GGUF · earlier release](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/README.md)
- **Hy4 Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/README.md) · [GGUF · earlier release](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/README.md)
- **Inkling 2 Mini**　[GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/README.en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/README.en.md)
- **LFM3-1.7B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/docs/en.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/en.md)
- **Cua-S1 4B 0.2**　[GGUF](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Archive/blob/main/docs/en.md) · [GGUF + MLX + BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/en.md)
- **LFM3-VL-2B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/docs/en.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/en.md)
- **Qwen3.8-27B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/en.md)
- **Qwen3.8-Flash-Next**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/en.md) · [GGUF · earlier release](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/en.md)
- **GLM-5.3-Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/en.md) · [GGUF · earlier release](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/en.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/en.md)
- **Spark-X2.5-4B**　[GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/en.md) · [GGUF · earlier release](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/en.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/en.md)

</details>
