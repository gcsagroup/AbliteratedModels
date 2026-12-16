# GCSA Abliterated Models

[Documentation home](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[Download by variant · 101](DOWNLOADS.en.md)**

Search oMLX for the full repository ID. Check the format and precision at the end of its name. For Cua-S1, choose one of three MLX or four GGUF repositories. The original bundles are reference sources. Downloading a whole bundle can fetch several versions.

## Choose a model

The prompts below are examples. Image, video and tool support depend on the files in your chosen variant and the runtime.

| Model | Example tasks | Precision and format |
| --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4) | Debug interfaces using screenshots and code, then draft tests | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_EN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/en.md) |
| [Hy4 Flash](#hy4) | Track changes across long documents and locate the relevant passages | [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README_EN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/en.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/README.md) |
| [Hy4 Flash LoRA](#hy4-lora) | Compare replies with and without the Hy4 adapter | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md) |
| [Inkling 2 Mini](#inkling) | Turn whiteboard sketches into diagram code | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.en.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/en.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/en.md) |
| [LFM3-1.7B](#lfm3-text) | Extract fields, JSON and tool arguments from text locally | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/en.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/en.md) |
| [Cua-S1 4B 0.2](#cua-s1) | Choose the next UI action from a screenshot and a list of options | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/en.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/en.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| [LFM3-VL-2B](#lfm3-vl) | Read receipts, charts and screenshots on device | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/en.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/en.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/en.md) |
| [Qwen3.8-27B](#qwen27) | Cross-check reports against charts, with optional MTP decoding | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/en.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/en.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora) | Compare summaries of redacted audit logs on a compatible base | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md) |
| [Qwen3.8-Flash-Next](#flash) | Trace API changes through docs and code to plan migrations | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/en.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | Trace bugs across code and logs and draft regression tests | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/en.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/en.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/en.md) |
| [GLM-5.3-Flash LoRA](#glm) | Compare V1 and V2 adapter responses on the same GLM base | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/en.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/en.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/en.md) |
| [Spark-X2.5-4B](#spark) | Chat across languages, translate UI strings and explain short code snippets | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/en.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/en.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/en.md) |

<a id="pilot-downloads"></a>

## oMLX examples

[Qwen4 MLX 4-bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/en.md) · [Cua-S1 MLX 4-bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/en.md) · [Cua-S1 GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/en.md)

The GGUF results also include older bundles. In oMLX, search for `gcsa cua q4` to find Q4_K_M, `gcsa cua gguf-q` to compare Q4, Q6 and Q8, or `gcsa cua gguf bf16` for BF16.

Each GGUF repository contains one precision. Keep all shards and the included vision projector in one directory. Separate MTP files are optional and come from the matching precision in the original repository.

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

## Choose one variant per directory

Preview a selection with `--dry-run`. Use a separate `--include` for each pattern, or pass exact filenames as positional arguments. For a root-level variant, exclude only the other quantization directories. Keep model code, tokenizer files, processor files, index-referenced shards and nested dependencies. For Qwen4 keep `tokenizer-compat/` and `tiktoken.model`. For LFM3 keep the selected root BF16 or 4-bit files and exclude the other variant directories. Remove `--dry-run` when the preview contains exactly the files you need.

For Flash-Next GGUF, each precision has one main file. Text decoding requires only that file. For optional MTP, fetch the matching `mtp-*.gguf` from the corresponding directory in the source repository. The MLX source repository has its own optional `MTP/` with an index and 14 shards. For Qwen3.8-27B GGUF use the projector for the chosen quantization, and fetch its separate BF16 MTP file only for speculative decoding. For native INT4, INT8, FP8 and FP4 keep the MTP weights referenced by the index. The source Inkling checkpoint also contains a separate `mtp.safetensors`.

<a id="hy4"></a>

## Hy4 Flash

Hy4 Flash answers questions about long documents and images. Give it several editions of a product manual, the revision history and appendices to trace changes clause by clause and flag inconsistencies.

**Example prompt**

> Compare warranty periods across editions. Quote the old and new terms with version and page numbers, then flag passages in the appendices that still use the old period.

**Usage note** Tencent lists a 1M-token context window for the base model. Usable length depends on the runtime and memory. Images require vision support and, for GGUF, the matching mmproj file.

[Source model](https://huggingface.co/tencent/Hy4-flash-FP8)

Choose one Hy4 format. The native root contains mixed FP8/BF16 weights. For NVFP4, keep the complete `NVFP4/` directory, including every shard referenced by its index. For MLX, select one complete `4bit/` or `8bit/` directory. Keep all four `engram-*.bin` files (61.47 GiB together), `hy4_mlx/`, `dfly.safetensors`, `dfly_head.safetensors` and `vision.safetensors`. A compatible Hy4 runtime is required.

For Hy4 GGUF choose all nine shards of one precision. For image input include `hy4_trial22_mmproj.gguf` and keep the projector beside the local GGUF shards for automatic pairing. Image inference was not tested in this pilot. The separate PEFT LoRA requires an explicitly selected compatible `tencent/Hy4-flash-FP8` base.

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

This general-purpose mixture-of-experts model can reason over long texts and produce explanations, code and tests. With a compatible vision runtime, it can interpret images and videos, for example to diagnose layout issues from screenshots.

**Example prompt**

> Compare this phone screenshot with the CSS. Why is the checkout button hidden? Suggest the smallest fix and one test for narrow screens.

**Usage note** A3B means the language model activates about 3 billion parameters per token. Budget memory for the other expert weights, n-gram embeddings and context cache too.

[Source model](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)

For oMLX on Apple silicon, select the dedicated **MLX 4-bit** repository (about **30.41 GiB**). Keep all 69 shards with the index and the native tokenizer files. Check Qwen4 support in the runtime first.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

We used the oMLX 0.8.6rc2 downloader with an exact list of files from the original repository. The 4-bit MLX files passed hash and index checks, and oMLX detected the model. The only text test asked for the sum of `2+3` and returned `5`. We ran no benchmark or image test. oMLX blocks custom code by default. For Qwen4 we enabled `trust_remote_code` only in an isolated process. Enable it only for a trusted model after reviewing its code.

For other runtimes, preview one of the following downloads. Remove `--dry-run` only from the command you choose.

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

Inkling 2 Mini is a sparse mixture-of-experts model that combines images and text to generate explanations or code. One use is turning a hand-drawn sketch into an editable flowchart.

**Example prompt**

> Convert the returns process on this whiteboard to Mermaid code. List decision nodes with only one outgoing arrow. Leave missing branches out.

**Usage note** Check the direction of any blurry arrows against the original. For the model to preview the result, the app must provide a rendering tool and the runtime must support Inkling tool calls.

[Source model](https://huggingface.co/thinkingmachines/Inkling-2-Mini)

Inkling accepts text and images and generates text. For images in llama.cpp, use a build supporting `inkling2_loop` and `inkling2v`, and download the Q4_K_M model together with its BF16 vision projector. The MLX repository offers complete models under `4bit/`, `6bit/` and `fp8-mxfp8/`. Each retains the source expert weights at their original mixed precisions.

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

LFM3-1.7B is a compact text model for local assistants. It can extract fields from messages, produce structured data and fill in arguments from a tool definition.

**Example prompt**

> Alex will proofread the poster by Friday. Sam will handle printing. Return JSON with the owner, task and deadline for each item. Use null for missing values.

**Usage note** Include reference material for knowledge-intensive tasks. This small model is best suited to bounded tasks and may struggle with complex multi-step reasoning or autonomous coding.

[Source model](https://huggingface.co/LiquidAI/LFM3-1.7B)

This text model runs with a single GGUF file in a llama.cpp build with LFM3 support. The example selects Q4_K_M. The Safetensors repository also provides BF16 and compressed variants, and the MLX repository has 4-bit weights at its root.

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

Cua-S1 uses a screenshot and a task description to choose the next control or action from a list of candidates. It can guide a desktop assistant through an interface.

**Example prompt**

> I want to switch the calendar from month to week view. Look at the screenshot and return only the number of the button to click.

**Usage note** The host application numbers the controls, performs the click and sends back a fresh screenshot. Refresh the candidates whenever the interface changes.

[Source model](https://huggingface.co/cua-ai/cua-s1-4b-0.2)

GCSA-AiLab merged the Cua-S1 multimodal LoRA into Qwen3.5-4B and converted the resulting model. [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/en.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/en.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/en.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/en.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/en.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/en.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/en.md)

MLX 4-bit is about **2.85 GiB** including the processor and BF16 vision component.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

We used the oMLX 0.8.6rc2 downloader with an exact list of files from the original repository. The 4-bit MLX files passed hash and index checks, and oMLX detected the model. The only text test asked for the sum of `2+3` and returned `5`. We ran no benchmark or image test.

For screenshots with GGUF, choose Q4_K_M and its F16 projector (**3.18 GiB** together). Keep both files in one directory.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

We used the oMLX 0.8.6rc2 downloader to fetch Q4_K_M and its F16 projector from the original repository by filename. Hash checks and pairing during model discovery passed. Inference requires a compatible backend. Splash was unavailable on the test machine, so we did not run GGUF inference.

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

LFM3-VL-2B answers questions about images on your device. It can extract fields from receipts, read charts or locate a control in an app screenshot.

**Example prompt**

> Read this bar chart of electricity usage. List the two months with the highest usage and their values. Keep the unit from the vertical axis and flag any estimates.

**Usage note** Ask one focused visual question at a time. For small print or crowded scales, crop around the relevant area while keeping the legend and axes visible.

[Source model](https://huggingface.co/LiquidAI/LFM3-VL-2B)

Based on [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B), this community derivative accepts image and text inputs. In the Safetensors repository, BF16 is at the root; the other formats are under `FP8/`, `Int8/`, `Int4/`, and `NVFP4/`. The MLX root contains 4-bit weights, with `6bit/`, `8bit/`, and `BF16/` alternatives.

For image input in llama.cpp, load one language GGUF together with `mmproj-LFM3-VL-F16.gguf`. Use a build that supports LFM3-VL images. For example, download the Q4_K_M pair:

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

For MLX on Apple Silicon, use an MLX-VLM build with LFM3-VL support. The model card reports CPU integrity checks; it does not report Apple-device inference. The evaluation in the model cards applies to the BF16 source checkpoint.

<a id="qwen27"></a>

## Qwen3.8-27B Abliterated MTP

The dense multimodal base model can interpret text, images and video. It offers adjustable reasoning effort and can generate answers, code or tool calls for an application to execute. For example, it can cross-check a report’s figures against its charts.

**Example prompt**

> Compare the line chart with the monthly report. Where does the text label year-over-year growth as month-over-month growth? Give the month, the figure and a corrected sentence.

**Usage note** Images require the vision components. MTP is for speculative decoding. Check the answers with MTP off first, then compare generation speed on the same prompts with it on.

[Source model](https://huggingface.co/Qwen/Qwen3.8-27B)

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

Fetch the optional MTP file from the matching directory of the original repository. Remove `--dry-run` after checking the preview.

```bash
hf download GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF \
  Q4_K_M/mtp-Qwen3.8-27B-BF16.gguf \
  --local-dir ./models/qwen27-gguf --dry-run
```

For image input, add `--mmproj ./models/qwen27-gguf/mmproj-Qwen3.8-27B-Q4_K_M.gguf`. For MTP on a compatible build, add `-md ./models/qwen27-gguf/Q4_K_M/mtp-Qwen3.8-27B-BF16.gguf --spec-type draft-mtp --spec-draft-n-max 3`. Use the matching precision for every file.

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

This experimental mixture-of-experts model uses sparse attention to process long texts. It can reason through multiple steps, write code and propose tool calls. One use is to compare several documents with code, trace the impact of an API change and plan a migration.

**Example prompt**

> Compare both versions of the API docs with these three clients. For each call site, list deprecated parameters, their replacements and the tests to add.

**Usage note** FP8 describes the source checkpoint. Check the precision of your chosen variant. The current GGUF release has no separate vision projector, so start with text and code.

[Source model](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8)

Derived from [Qwen/Qwen3.8-Flash-Next-FP8](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8), this experimental multimodal MoE family is distributed as GGUF and MLX. “FP8” in the repository name identifies the source checkpoint; the final downloads have the quantization shown below. These are large models; choose one variant and check storage and memory first.

| Format | Actual directories | Runtime requirement |
|---|---|---|
| GGUF | `Q4_KM` (Q4_K_M), `Q6_K`, `Q8` (Q8_0) | llama.cpp with `qwen4exp` support |
| MLX | `4bit`, `6bit`, `8bit`; separate root `MTP/` | MLX-VLM with `qwen4_exp` support |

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

Fetch the optional MTP file from the matching directory of the original repository. Remove `--dry-run` after checking the preview.

```bash
hf download GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF \
  Q4_KM/mtp-Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf \
  --local-dir ./models/flash-gguf --dry-run
```

MTP additionally requires a build supporting `draft-mtp`: add `-md ./models/flash-gguf/Q4_KM/mtp-Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf --spec-type draft-mtp --spec-draft-n-max 3`. Do not mix sidecars from different quantizations. The current GGUF listing has no separate vision projector; this guide does not claim an image/video GGUF workflow.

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

The separate MTP files are currently at the source repository’s root `MTP/`, not `6bit/MTP/`. They are research/integration artifacts and are not automatically loaded; do not treat them as a ready-to-use `--draft-model`. Generic mlx-lm support cannot be inferred from the MLX file format.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored

GLM-5.3-Flash can use requirements, code and test logs together to diagnose a bug. It can trace calls across files, suggest a patch and draft a regression test.

**Example prompt**

> Use this order handler and failure log to trace how a retry deducts stock twice. Suggest the smallest fix and write a test that reproduces the bug.

**Usage note** The full model already incorporates LoRA V2. The upstream model accepts images, but these GGUF files come without a separate vision projector. Use them for text and run generated tests in your project.

[Source model](https://huggingface.co/zai-org/GLM-5.3-Flash)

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

These two rank-1 LoRAs let you compare how changes to GLM-5.3-Flash’s refusal behavior affect its answers. Keep the prompt and sampling settings fixed and check which details the base model, V1 and V2 preserve.

**Example prompt**

> Rewrite this heavy rain alert in three sentences for elementary school students. Keep the start time, affected areas and safety advice.

**Usage note** Use a separate compatible base model and load one adapter at a time. V1 focuses on later layers. V2 moves some routed expert changes to early and middle layers.

[Source model](https://huggingface.co/zai-org/GLM-5.3-Flash)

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

Spark-X2.5-4B is a 4-billion-parameter text model for multilingual chat, translation, rewriting and explaining short code snippets. For software localization, supply the interface strings and a glossary and ask for translations in the original format.

**Example prompt**

> Translate these button labels and error messages into French and Japanese. Keep the keys, placeholders and line breaks in the original order.

**Usage note** Use a runtime that supports the spark2_5 hybrid attention architecture. The GGUF and MLX conversions underwent structural checks without inference testing.

[Source model](https://huggingface.co/XHToken/Spark-X2.5-4B)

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

This guide checks download selections. The reported text generation used the two original 4-bit MLX checkpoints. No visual, performance or GGUF inference benchmark was run in this pilot.

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

This rank-64 PEFT adapter adjusts when Hy4 Flash declines a request. Give the same conversation to the base model and the adapted model to compare relevance and omissions.

**Example prompt**

> Turn this refund dispute into a support handoff. Separate facts that both parties agree on from claims that still need checking.

**Usage note** Supply Tencent’s Hy4-flash-FP8 separately. The runtime must support LoRA on the routed experts’ up projections. Use the merged release if that feature is unavailable.

[Source model](https://huggingface.co/tencent/Hy4-flash-FP8)

[Model guide](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

Use this rank-16 PEFT LoRA for a controlled comparison on defensive tasks. Give the base model the same redacted logs and audit rules with and without the adapter, then compare timelines, evidence citations and how it flags missing information.

**Example prompt**

> Put these permission changes in chronological order. Cite the log ID for each change and flag any with no recorded approval.

**Usage note** Supply a compatible GCSA Qwen3.8-27B base model separately. Training rewards do not establish audit accuracy. Have a person review the findings.

[Source model](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP)

[Model guide](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md)
