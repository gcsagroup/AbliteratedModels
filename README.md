# GCSA Abliterated Models

[English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

Model introductions and usage guides for 24 public [GCSA-AiLab model repositories](https://huggingface.co/GCSA-AiLab/models). Model weights and adapters are hosted on Hugging Face.

[GCSA-AiLab](https://huggingface.co/GCSA-AiLab) 的 24 个公开模型仓库及使用指南。模型权重与适配器请从 Hugging Face 下载。

<a id="choose-a-model"></a>

## Public models / 公开模型

| Model | Overview | Hugging Face guides |
| --- | --- | --- |
| <a id="inkling"></a>[Inkling 2 Mini](README.en.md#inkling) | Text and images, sparse mixture of experts | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored) · [GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX) |
| <a id="lfm3-text"></a>[LFM3-1.7B](README.en.md#lfm3-text) | 1.7B text generation | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX) |
| <a id="cua-s1"></a>[Cua-S1 4B 0.2](README.en.md#cua-s1) | Qwen3.5-4B with the Cua-S1 multimodal adapter merged | [BF16 / GGUF / MLX](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX) |
| <a id="lfm3-vl"></a>[LFM3-VL-2B](README.en.md#lfm3-vl) | Image and text inputs | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX) |
| <a id="qwen27"></a>[Qwen3.8-27B](README.en.md#qwen27) | 27B vision-language model with optional MTP | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP) · [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX) |
| <a id="flash"></a>[Qwen3.8-Flash-Next](README.en.md#flash) | Experimental derivative of the FP8 multimodal MoE model | [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX) |
| <a id="glm-full"></a>[GLM-5.3-Flash Uncensored](README.en.md#glm-full) | Full model with LoRA v2 merged | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX) |
| <a id="glm"></a>[GLM-5.3-Flash LoRA](README.en.md#glm) | Separate rank-1 adapters; a compatible base is needed | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX) |
| <a id="spark"></a>[Spark-X2.5-4B](README.en.md#spark) | 4B text generation with a custom architecture | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed) · [GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX) |

GLM GGUF variants: [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/tree/main/Q4) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/tree/main/Q6) · [Q8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/tree/main/Q8).

<a id="before-downloading"></a><a id="test-a-local-api"></a><a id="source-terms-and-verification-scope"></a>

For download commands, runtime requirements and license notes, open the guide for your language above.
