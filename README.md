# GCSA Abliterated Models

[English](README.md) | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md)

Model introductions and usage guides for the community derivatives published by [GlobalCybersecurityAlliance](https://huggingface.co/GlobalCybersecurityAlliance). **All model weights and adapters are downloaded from Hugging Face. This GitHub repository contains documentation only.**

Catalog checked on **2026-09-21**: **4 model families · 11 Hugging Face repositories**. Names, variant directories and example filenames were checked against the live HF file listings.

“Abliterated” describes a weight intervention intended to reduce refusal behavior. These are community derivatives, not official releases from the base-model providers. Reduced refusal does not establish higher accuracy or unchanged capabilities.

## Choose a model

| Family | Introduction | Formats / HF downloads |
|---|---|---|
| [Qwen3.8-27B](#qwen27) | Dense 27B vision-language derivative; optional MTP | [Safetensors](https://huggingface.co/GlobalCybersecurityAlliance/Qwen3.8-27B-Abliterated-MTP) · [GGUF](https://huggingface.co/GlobalCybersecurityAlliance/Qwen3.8-27B-Abliterated-MTP-GGUF) · [MLX](https://huggingface.co/GlobalCybersecurityAlliance/Qwen3.8-27B-Abliterated-MTP-MLX) |
| [Qwen3.8-Flash-Next](#flash) | Experimental multimodal MoE derivative from the FP8 base | [GGUF](https://huggingface.co/GlobalCybersecurityAlliance/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF) · [MLX](https://huggingface.co/GlobalCybersecurityAlliance/Qwen3.8-Flash-Next-FP8-Abliterated-MLX) |
| [GLM-5.3-Flash](#glm) | Rank-1 refusal-ablation LoRA; requires a separate base model | [PEFT](https://huggingface.co/GlobalCybersecurityAlliance/GLM-5.3-Flash-Abliterated-LoRA) · [GGUF](https://huggingface.co/GlobalCybersecurityAlliance/GLM-5.3-Flash-Abliterated-LoRA-GGUF) · [MLX](https://huggingface.co/GlobalCybersecurityAlliance/GLM-5.3-Flash-Abliterated-LoRA-MLX) |
| [Spark-X2.5-4B](#spark) | 4B text-generation derivative; custom architecture | [Safetensors](https://huggingface.co/GlobalCybersecurityAlliance/Spark-X2.5-4B-Abliterixed) · [GGUF](https://huggingface.co/GlobalCybersecurityAlliance/Spark-X2.5-4B-Abliterixed-GGUF) · [MLX](https://huggingface.co/GlobalCybersecurityAlliance/Spark-X2.5-4B-Abliterixed-MLX) |

For Apple silicon, choose an MLX variant with explicit architecture support. For llama.cpp, choose GGUF. For a compatible GPU server, use the native/quantized Safetensors variants. GLM downloads are adapters, not complete models.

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
hf download GlobalCybersecurityAlliance/Qwen3.8-27B-Abliterated-MTP \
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
hf download GlobalCybersecurityAlliance/Qwen3.8-27B-Abliterated-MTP-GGUF \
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
hf download GlobalCybersecurityAlliance/Qwen3.8-27B-Abliterated-MTP-MLX \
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
hf download GlobalCybersecurityAlliance/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF \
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
hf download GlobalCybersecurityAlliance/Qwen3.8-Flash-Next-FP8-Abliterated-MLX \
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

<a id="glm"></a>

## GLM-5.3-Flash Abliterated LoRA

Rank-1 adapters for [zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash). **Every GLM repository in this catalog contains adapters only; supply a compatible base model separately.** V1 concentrates edits later in the network; V2 moves routed-expert edits toward earlier/middle layers. The model card reports less distribution drift for V2 on its tested base, not universal superiority across tasks or runtimes.

| Format | Actual files / directories |
|---|---|
| PEFT | `V1/`, `V2/`, each with `adapter_config.json` and `adapter_model.safetensors` |
| MLX | `V1/`, `V2/`, each with `adapter_config.json` and `adapters.safetensors` |
| GGUF | `GLM-5.3-Flash-Ablitered-LoRA-v1.gguf`, `GLM-5.3-Flash-Ablitered2-LoRA-v2.gguf` |

### PEFT adapter / vLLM

This example follows the model card's NVFP4-base serving route. Your hardware must support that base, and vLLM must support GLM-5.3 MoE LoRA, including expert `down_proj` tensors.

```bash
hf download GlobalCybersecurityAlliance/GLM-5.3-Flash-Abliterated-LoRA \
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
hf download GlobalCybersecurityAlliance/GLM-5.3-Flash-Abliterated-LoRA-GGUF \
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
hf download GlobalCybersecurityAlliance/GLM-5.3-Flash-Abliterated-LoRA-MLX \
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
hf download GlobalCybersecurityAlliance/Spark-X2.5-4B-Abliterixed \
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
hf download GlobalCybersecurityAlliance/Spark-X2.5-4B-Abliterixed-GGUF \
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
hf download GlobalCybersecurityAlliance/Spark-X2.5-4B-Abliterixed-MLX \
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

Change `model` to `gcsa-flash`, `gcsa-glm-v2` or `gcsa-spark` for the corresponding server. Check that the response contains a non-empty answer; a running process alone does not establish successful inference. If memory is insufficient, shorten the context or choose a smaller supported variant. MTP is optional and does not guarantee a speedup.

## Source terms and verification scope

| Family | License stated by the HF cards |
|---|---|
| Qwen3.8-27B | Apache-2.0 |
| Qwen3.8-Flash-Next | Qwen Community License 1.0 (`other` in HF metadata) |
| GLM-5.3-Flash LoRA | MIT; the separately downloaded base model has its own applicable terms |
| Spark-X2.5-4B | Apache-2.0 |

The HF links in the catalog are the sources for model descriptions, format details and usage prerequisites. Review each model card and the [Flash-Next base license](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE) before use; this documentation does not relicense any weights. These models reduce refusal safeguards. Follow the source cards' intended-use restrictions and validate the chosen model in your own environment.

Documentation checks cover catalog completeness, current HF paths, download filters, shell syntax, links and language parity. **No model weights were downloaded or inference benchmarks rerun for this documentation update.** Conditional examples require the compatible runtime and hardware described above; they are not a claim that every current package release supports every model.
