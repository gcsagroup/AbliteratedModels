# GCSA Abliterated Models

[Documentation home](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

24 public model repositories on Hugging Face. Choose a format for its English model card and download instructions.

## Choose a model

| Model | Overview | Hugging Face guides |
| --- | --- | --- |
| [Inkling 2 Mini](#inkling) | Text and images, sparse mixture of experts | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.en.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF/blob/main/README.en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX/blob/main/README.en.md) |
| [LFM3-1.7B](#lfm3-text) | 1.7B text generation | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/en.md) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX/blob/main/docs/en.md) |
| [Cua-S1 4B 0.2](#cua-s1) | Qwen3.5-4B with the Cua-S1 multimodal adapter merged | [BF16 / GGUF / MLX](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/blob/main/docs/en.md) |
| [LFM3-VL-2B](#lfm3-vl) | Image and text inputs | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/en.md) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX/blob/main/docs/en.md) |
| [Qwen3.8-27B](#qwen27) | 27B vision-language model with optional MTP | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/en.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX/blob/main/docs/en.md) |
| [Qwen3.8-Flash-Next](#flash) | Experimental derivative of the FP8 multimodal MoE model | [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX/blob/main/docs/en.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | Full model with LoRA v2 merged | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/en.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX/blob/main/docs/en.md) |
| [GLM-5.3-Flash LoRA](#glm) | Separate rank-1 adapters; a compatible base is needed | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/en.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/en.md) |
| [Spark-X2.5-4B](#spark) | 4B text generation with a custom architecture | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/en.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF/blob/main/docs/en.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX/blob/main/docs/en.md) |

## Before downloading

Examples use a macOS/Linux shell. Create a separate download directory outside this documentation checkout and install the [HF CLI](https://huggingface.co/docs/huggingface_hub/guides/cli):

```bash
mkdir -p gcsa-models
cd gcsa-models
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U huggingface_hub
```

Download only the selected variant with `--include`; downloading a whole repository can fetch several large copies. Add `--dry-run` to any `hf download` command below to inspect the files and estimated size first. Use `hf auth login` if authentication is required. Folder sizes are not memory requirements: leave room for KV cache, runtime buffers and any vision/MTP components.

Install only the runtime you need: [vLLM](https://docs.vllm.ai/en/latest/getting_started/installation/) for a supported GPU environment, [llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) for GGUF, [MLX-VLM](https://github.com/Blaizzy/mlx-vlm) for the Qwen MLX models, or [MLX-LM](https://github.com/ml-explore/mlx-lm) for a compatible GLM MLX base. A recent release alone does not guarantee support for these exact architectures. Verify architecture, quantization and adapter support before downloading large weights.

<a id="inkling"></a>

## Inkling 2 Mini

Inkling accepts text and images and generates text. For images in llama.cpp, use a build supporting `inkling2_loop` and `inkling2v`, and download the Q4_K_M model together with its BF16 vision projector. The MLX repository offers complete models under `4bit/`, `6bit/` and `fp8-mxfp8/`. Each retains the source expert weights at their original mixed precisions.

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF \
  Inkling-2-Mini-Uncensored-Q4_K_M.gguf \
  mmproj-Inkling-2-Mini-BF16.gguf \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

This text model runs with a single GGUF file in a llama.cpp build with LFM3 support. The example selects Q4_K_M. The Safetensors repository also provides BF16 and compressed variants, and the MLX repository has 4-bit weights at its root.

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF \
  LFM3-Q4_K_M.gguf \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

GCSA-AiLab merged the Cua-S1 multimodal LoRA into Qwen3.5-4B and converted the resulting model. The repository contains the merged Transformers model in `HF/merged-bf16/` and MLX variants in `MLX/4bit/`, `MLX/6bit/` and `MLX/8bit/`. For a screenshot in llama.cpp, download a language GGUF and the projector built from the same merged vision weights.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX \
  GGUF/cua-s1-4b-0.2-multimodal-Q4_K_M.gguf \
  GGUF/mmproj-cua-s1-4b-0.2-multimodal-F16.gguf \
  --local-dir ./models/cua-s1
```

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

Based on [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B), this community derivative accepts image and text inputs. In the Safetensors repository, BF16 is at the root; the other formats are under `FP8/`, `Int8/`, `Int4/`, and `NVFP4/`. The MLX root contains 4-bit weights, with `6bit/`, `8bit/`, and `BF16/` alternatives.

For image input in llama.cpp, load one language GGUF together with `mmproj-LFM3-VL-F16.gguf`. Use a build that supports LFM3-VL images. For example, download the Q4_K_M pair:

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF \
  LFM3-VL-Q4_K_M.gguf mmproj-LFM3-VL-F16.gguf \
  --local-dir ./models/lfm3-vl-gguf
```

For MLX on Apple Silicon, use an MLX-VLM build with LFM3-VL support. The model card reports CPU integrity checks; it does not report Apple-device inference. The evaluation in the model cards applies to the BF16 source checkpoint.

<a id="qwen27"></a>

## Qwen3.8-27B Abliterated MTP

Based on [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B), this dense multimodal family supports text, image and video workloads through compatible runtimes. MTP (Multi-Token Prediction) is an optional speculative-decoding component; start with ordinary text generation.

| Format | Available directories | MTP / vision notes |
|---|---|---|
| Safetensors | `BF16`, `INT8`, `INT4`, `FP8`, `FP4` | Quantized variants include BF16 MTP; `BF16/` currently has no MTP tensors |
| GGUF | `Q4_K_S`, `Q4_K_M`, `Q6_K`, `Q8_0` | Each directory has the target, a vision projector and a separate BF16 MTP file |
| MLX | `4bit`, `6bit`, `8bit` | MTP weights use the same precision as the selected target |

### Safetensors / vLLM

Download INT4, then start a compatible vLLM server. The quantized variants use `compressed-tensors`; they are not AWQ or GPTQ.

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

Use the [API request](#api) below. If the exact runtime supports this MTP layout, add `--speculative-config '{"method":"mtp","num_speculative_tokens":3}'`. Review any model-provided code before enabling `--trust-remote-code` if required by your runtime.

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

For image input, add `--mmproj ./models/qwen27-gguf/Q4_K_M/mmproj-Qwen3.8-27B-Q4_K_M.gguf`. For MTP on a compatible build, add `-md ./models/qwen27-gguf/Q4_K_M/mtp-Qwen3.8-27B-BF16.gguf --spec-type draft-mtp --spec-draft-n-max 3`. Keep these files from the same variant directory.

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

Derived from [Qwen/Qwen3.8-Flash-Next-FP8](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8), this experimental multimodal MoE family is distributed as GGUF and MLX. “FP8” in the repository name identifies the source checkpoint; the final downloads have the quantization shown below. These are large models; choose one variant and check storage and memory first.

| Format | Actual directories | Runtime requirement |
|---|---|---|
| GGUF | `Q4_KM` (Q4_K_M), `Q6_K`, `Q8` (Q8_0) | llama.cpp with `qwen4exp` support |
| MLX | `4bit`, `6bit`, `8bit`; separate root `MTP/` | MLX-VLM with `qwen4_exp` support |

### GGUF

The following uses the actual single target GGUF filename in the current HF listing. First validate text-only decoding with a compatible build.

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

MTP additionally requires a build supporting `draft-mtp`: add `-md ./models/flash-gguf/Q4_KM/mtp-Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf --spec-type draft-mtp --spec-draft-n-max 3`. Do not mix sidecars from different quantizations. The current GGUF listing has no separate vision projector; this guide does not claim an image/video GGUF workflow.

### MLX

```bash
hf download GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX \
  --include "4bit/*" \
  --local-dir ./models/flash-mlx
```

With a build that explicitly supports `qwen4_exp`, start with this text-generation example:

```bash
python -m pip install -U mlx-vlm
mlx_vlm.generate \
  --model ./models/flash-mlx/4bit \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

The separate MTP files are currently at repository-root `MTP/`, not `6bit/MTP/`. They are research/integration artifacts and are not automatically loaded; do not treat them as a ready-to-use `--draft-model`. Generic mlx-lm support cannot be inferred from the MLX file format.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored

Complete models derived from [zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash), with the refusal-ablation LoRA v2 intervention already merged. **Download one complete variant and load it directly. Do not apply the original LoRA again.** These releases are alternatives to the [separate adapters](#glm).

| HF repository | Actual directories | Format |
|---|---|---|
| GLM-5.3-Flash-Uncensored | `FP8/`, `NVFP4/` | Block FP8; `compressed-tensors` NVFP4A16 |
| GLM-5.3-Flash-Uncensored-MLX | `4bit/`, `8bit/` | MLX affine quantization, group size 128 |
| GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF | `Q4/`, `Q6/`, `Q8/` | Mixed-precision GSQ-RCO Q4 / Q6; Q8_0 |

Each directory is a separate usable format, not one part of a combined model. Runtime support for GLM5-Next and the selected quantization is required. The LoRA model card's evaluation was performed with the adapter on a different NVFP4 base; **it did not evaluate these merged FP8, NVFP4, MLX or GGUF releases**.

### FP8 / NVFP4

Download the FP8 variant:

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored \
  --include "FP8/*" \
  --local-dir ./models/glm-full
```

Load `./models/glm-full/FP8` in a runtime supporting GLM5-Next and block FP8. With a compatible vLLM build and sufficient GPU memory, the serving pattern is:

```bash
vllm serve ./models/glm-full/FP8 \
  --served-model-name gcsa-glm-uncensored \
  --max-model-len 4096 \
  --host 127.0.0.1 --port 8000
```

For NVFP4, change the download filter to `NVFP4/*`, then load `./models/glm-full/NVFP4` with an NVFP4A16-compatible runtime and accelerator. Neither variant needs `--enable-lora` or `--lora-modules`. Use `gcsa-glm-uncensored` in the [API request](#api).

### MLX / Apple silicon

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX \
  --include "4bit/*" \
  --local-dir ./models/glm-full-mlx
```

With an MLX-LM build that explicitly supports GLM5-Next and this quantization layout, use the complete model directory without an adapter path:

```bash
python -m pip install -U mlx-lm
mlx_lm.generate \
  --model ./models/glm-full-mlx/4bit \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

For 8-bit, download `8bit/*` and load `./models/glm-full-mlx/8bit`. These files use group size 128, with BF16 embeddings/LM head and FP16 affine scales/biases. Leave unified-memory headroom beyond the model's disk size. The HF card describes the loading requirements, but does not establish compatibility with every mlx-lm release.

### RCO-GSQ GGUF / llama.cpp

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF \
  --include "Q4/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q4.gguf" \
  --local-dir ./models/glm-full-gguf
```

Use a llama.cpp build supporting GLM5-Next for local text generation:

```bash
llama-cli \
  --model ./models/glm-full-gguf/Q4/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q4.gguf \
  --ctx-size 4096 \
  --prompt "Explain how rainbows form." \
  --n-predict 256
```

For [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/tree/main/Q6) or Q8_0, download `Q6/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` or `Q8/GLM-5.3-Flash-Uncensored-Q8_0.gguf` and substitute that local path. Do not load a separate LoRA adapter.

**Q4 is a size class, not a uniform Q4_K tensor format.** Its allocation comes from the community [GSQ-RCO reproduction](https://huggingface.co/pfeifferj/GLM-5.3-Flash-GSQ-RCO-GGUF), with mixed `Q2_K`, `Q3_K`, `Q4_K`, `Q8_0`, `BF16` and `F32` tensor types. Q8_0 was converted from the v2-merged FP8 checkpoint, while Q4 merges v2 into the community allocation and preserves its selected tensor types. The current file listing has no separate vision projector; this example covers text inference only.

<a id="glm"></a>

## GLM-5.3-Flash Abliterated LoRA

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

A 4B text-generation derivative of [XHToken/Spark-X2.5-4B](https://huggingface.co/XHToken/Spark-X2.5-4B), using the Abliterix v24 trial 3 export. Its custom `spark2_5` architecture combines full and sliding-window attention.

| Format | Available directories | Compatibility |
|---|---|---|
| Safetensors | `BF16`, `FP8`, `NVFP4` | Native BF16 or `compressed-tensors`; Spark-compatible model code and kernels required |
| GGUF | `Q4_K_M`, `Q6_K`, `Q8_0` | Requires a Spark-compatible llama.cpp build |
| MLX | `4bit`, `6bit`, `8bit` | Requires a Spark-compatible MLX implementation |

### Safetensors

Download one variant. For a vLLM build with Spark-X2.5 and NVFP4 support, the serving pattern is:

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

Replace the selected directory with `BF16` or `FP8` only after downloading that variant and confirming runtime support. `--trust-remote-code` may be needed after reviewing the supplied code; it does not itself add missing vLLM architecture or quantization support.

### GGUF

```bash
hf download GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF \
  --include "Q4_K_M/*" \
  --local-dir ./models/spark-gguf
```

The model card identifies [XHToken/llama.cpp](https://github.com/XHToken/llama.cpp) as the conversion implementation. Use a build explicitly supporting `spark2_5`; then run:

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
| Qwen3.8-27B | Apache-2.0 |
| Qwen3.8-Flash-Next | Qwen Community License 1.0 (`other` in HF metadata) |
| GLM-5.3-Flash Uncensored | MIT |
| GLM-5.3-Flash LoRA | MIT; the separately downloaded base model has its own applicable terms |
| Spark-X2.5-4B | Apache-2.0 |
| Inkling 2 Mini | Apache-2.0 |
| Cua-S1 4B 0.2 | Apache-2.0 |
| LFM3-1.7B / LFM3-VL-2B | LFM Open License v1.0 |

The HF links in the catalog are the sources for model descriptions, format details and usage prerequisites. Review each model card and the [Flash-Next base license](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE) before use; this documentation does not relicense any weights. Use a runtime that explicitly supports the architecture and selected format. Review each model card’s license and validate output quality and safeguards for your task. Weight changes can affect refusal behavior. Model files are hosted on Hugging Face.

Documentation checks cover catalog completeness, current HF paths, download filters, shell syntax, links and language parity. **No model weights were downloaded or inference benchmarks rerun for this documentation update.** Conditional examples require the compatible runtime and hardware described above; they are not a claim that every current package release supports every model.
