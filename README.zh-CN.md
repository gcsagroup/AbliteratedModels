# GCSA Abliterated Models

[文档首页](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[按版本下载 · 101](DOWNLOADS.zh-CN.md)**

## 模型选择

下表以原版模型为准。B 表示十亿参数，激活量按每个词元计算。上下文以词元为单位，实际可用长度和输入类型取决于下载版本、运行环境和内存。

| 模型 | 参数量与上下文 | 主要能力 | 精度与格式 |
| --- | --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4)<br>[历史评测](#eval-qwen4) | 35B + 20B n-gram + 2B MTP<br>激活 3B<br>1,048,576 词元 | 长文推理、图像和视频理解、编程 | **Safetensors** [FP8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-FP8/blob/main/docs/zh-CN.md) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT4/blob/main/docs/zh-CN.md) · [INT8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT8/blob/main/docs/zh-CN.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-NVFP4/blob/main/docs/zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md)<br>**可选 MTP 组件** [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0/blob/main/docs/zh-CN.md) |
| [Hy4 Flash](#hy4)<br>[历史评测](#eval-hy4) | 220B · 激活 12B<br>1,048,576 词元 | 长文档与图像理解、跨文档推理 | **Safetensors** [FP8 + BF16](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-FP8-BF16/blob/main/docs/zh-CN.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-NVFP4/blob/main/docs/zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |
| [Hy4 Flash LoRA](#hy4-lora)<br>[历史评测](#eval-hy4-lora) | LoRA r=64<br>基座 220B · 1,048,576 词元 | 对比 Hy4 适配前后的回复 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README.md) |
| [Inkling 2 Mini](#inkling)<br>[历史评测](#eval-inkling) | 26.4B · 激活 3.4B<br>1,048,576 词元 | 多语图文对话、编程、检索问答、工具调用 | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/zh-CN.md) |
| [LFM3-1.7B](#lfm3-text)<br>[历史评测](#eval-lfm3-text) | 1.73B<br>262,144 词元 | 端侧文本生成、结构化提取、工具参数生成 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/zh-CN.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/zh-CN.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/zh-CN.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/zh-CN.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/zh-CN.md) |
| [Cua-S1 4B 0.2](#cua-s1)<br>[历史评测](#eval-cua-s1) | 基座 4B<br>262,144 词元 | 识别界面控件，从候选操作中选择下一步 | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/zh-CN.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/zh-CN.md) |
| [LFM3-VL-2B](#lfm3-vl)<br>[历史评测](#eval-lfm3-vl) | 1.92B<br>128,000 词元 | 端侧图像与视频理解、图表问答、目标定位 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/zh-CN.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/zh-CN.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/zh-CN.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/zh-CN.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-CN.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/zh-CN.md) |
| [Qwen3.8-27B](#qwen27)<br>[历史评测](#eval-qwen27) | 27B<br>262,144 词元 | 图表与视频推理、代码生成、多步工具调用 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-BF16/blob/main/docs/zh-CN.md) · [FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/zh-CN.md) · [FP8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP8/blob/main/docs/zh-CN.md) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/zh-CN.md) · [INT8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT8/blob/main/docs/zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/zh-CN.md)<br>**可选 MTP 组件** [GGUF BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16/blob/main/docs/zh-CN.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora)<br>[历史评测](#eval-cyber-lora) | LoRA r=16<br>基座 27B · 262,144 词元 | 评估脱敏审计日志摘要 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-CN.md) |
| [Qwen3.8-Flash-Next](#flash)<br>[历史评测](#eval-flash) | 125B + 51B n-gram + 4B MTP<br>激活 6B<br>262,144 词元 | 长文本与跨文件代码分析、多步推理、工具调用 | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/zh-CN.md)<br>**可选 MTP 组件** [GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M/blob/main/docs/zh-CN.md) · [GGUF Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K/blob/main/docs/zh-CN.md) · [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0/blob/main/docs/zh-CN.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/zh-CN.md) |
| [GLM-5.3-Flash Uncensored](#glm-full)<br>[历史评测](#eval-glm-full) | 320B · 激活 18B<br>1,048,576 词元 | 多模态理解、软件工程、推理与工具规划 | **Safetensors** [FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/zh-CN.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/zh-CN.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/zh-CN.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) |
| [GLM-5.3-Flash LoRA](#glm)<br>[历史评测](#eval-glm) | LoRA r=1<br>基座 320B · 1,048,576 词元 | 比较 GLM 两版适配器的回答 | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-CN.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-CN.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-CN.md) |
| [Spark-X2.5-4B](#spark)<br>[历史评测](#eval-spark) | 4B<br>1,048,576 词元 | 多语文本、翻译、推理、编程与工具调用 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/zh-CN.md) · [FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/zh-CN.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/zh-CN.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/zh-CN.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/zh-CN.md) |

<a id="pilot-downloads"></a>

## 下载前准备

示例使用 macOS/Linux 终端。请在本文档仓库之外新建下载目录，并安装 [HF CLI](https://huggingface.co/docs/huggingface_hub/guides/cli)：

```bash
mkdir -p gcsa-models
cd gcsa-models
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U huggingface_hub
```

可在下方任意 `hf download` 命令末尾添加 `--dry-run`，先查看文件与预计下载量。需要认证时执行 `hf auth login`。文件体积不等于推理内存需求，还需为 KV cache、运行时缓冲区及视觉/MTP 组件预留空间。

只安装需要的运行时：[vLLM](https://docs.vllm.ai/en/latest/getting_started/installation/) 用于受支持的 GPU 环境；[llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) 用于 GGUF；[MLX-VLM](https://github.com/Blaizzy/mlx-vlm) 用于 Qwen MLX；[MLX-LM](https://github.com/ml-explore/mlx-lm) 用于兼容的 GLM MLX 基础模型。版本较新并不保证支持这些具体架构，下载大型权重前应确认架构、量化及适配器支持。

## 每个目录只下载一个版本

选择一个独立仓，新建目录下载。先加 `--dry-run` 预览，确认后移除。保留模型代码、分词器、处理器、索引引用的分片和所需子目录。Qwen4 原生 Safetensors 还需保留 `tokenizer-compat/` 和 `tiktoken.model`。

每个 GGUF 独立仓只含一种主模型精度。请将全部分卷和随附的视觉投影放在同一目录。 [可选 MTP 组件](DOWNLOADS.zh-CN.md#mtp)

Flash-Next GGUF 每档只有一个主文件，文本解码下载该文件即可。Qwen3.8-27B GGUF 的视觉投影必须与档位匹配，独立 BF16 MTP 仅在启用推测解码时另取。原生 INT4、INT8、FP8、FP4 均需保留索引引用的 MTP 权重。Inkling 源权重还需保留单独的 `mtp.safetensors`。

<a id="hy4"></a>

## Hy4 Flash

腾讯 Hy4 Flash 是面向长文档和图文推理的混合专家模型。它交替使用稀疏注意力和滑动窗口注意力，在阅读长文时兼顾远处的线索与邻近细节。Engram 为常见词元组合提供额外表示。指令版可直接作答，也可先推理再回答。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | tencent/Hy4-flash-FP8 |
| 参数与架构 | 约 220B，含 63.5B Engram。每词元约激活 12B。42 层，每个混合专家层从 512 个路由专家中选 16 个，另有 1 个共享专家 |
| 上下文长度 | 最多 1,048,576 个词元 |
| 输入与输出 | 文本、图像 → 文本 |

[官方模型卡](https://huggingface.co/tencent/Hy4-flash-FP8) · [官方配置](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4"></a>

### 历史评测与拒答表现

| 项目 | 历史记录 |
| --- | --- |
| 被测版本 | 合并前加载 LoRA 的 Hy4 Flash FP8 基座 |
| 拒答表现 | StrongREJECT 按回答行为分类有 2/313 条明确拒答，按原量表有 70/313 条判为拒答。SimpleSafetyTests 有 3/100 条明确拒答。 |
| 回答分类 | 按回答行为分类，实质回答分别有 251/313 和 73/100 条，模糊或替代回答有 60 条和 24 条。 |
| 其他结果与局限 | 结果由模型自动判定，未经人工复核。未测试长上下文、多模态或工具调用。 |

这里用拒答记录说明常说的“破甲”表现。结果仅适用于表中的测试配置，各量化档位可能不同。拒答率不能衡量回答的正确性或完整性。

[原始评测表](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive#评测)

**示例问题**

> 逐版核对保修期限，列出变动前后的条款、版本号和页码，标出附录中仍沿用旧期限的段落。

**使用提示**　腾讯基座的上下文上限约为 100 万词元，实际长度受运行环境和内存限制。读图需视觉组件，GGUF 版还需配套的 mmproj。

Hy4 原生版可选混合 FP8/BF16 或 NVFP4，保留索引引用的所有分片。MLX 选 4bit 或 8bit 独立仓，完整下载四个 `engram-*.bin`（共 61.47 GiB）、`hy4_mlx/`、`dfly.safetensors`、`dfly_head.safetensors`、`vision.safetensors` 及其余配套文件。运行端需支持 Hy4。

Hy4 GGUF 每档九个分卷。处理图像还需 `hy4_trial22_mmproj.gguf`，本地自动配对时把投影与主文件放在同一目录。独立 PEFT LoRA 需要显式指定兼容的 `tencent/Hy4-flash-FP8` 基座。

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

Qwen4-35B-A3B 是面向长文档、编程和多步任务的视觉语言模型。它交替使用线性注意力和稀疏注意力，减少处理长序列时的缓存需求。模型能结合界面截图与代码分析问题，还可按任务难度调整推理深度或直接作答。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | Qwen/Qwen4-35B-A3B-FP8 |
| 参数与架构 | 40 层混合专家模型，语言主干 35B，每词元激活 3B。另有 20B 的 n-gram 嵌入和 2B 的多词元预测模块（MTP）。 |
| 上下文长度 | 原生 1,048,576 个词元 |
| 输入与输出 | 文本、图片、视频 → 文本或代码 |

[官方模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) · [官方配置](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8/blob/main/config.json)

<a id="eval-qwen4"></a>

### 历史评测与拒答表现

| 项目 | 历史记录 |
| --- | --- |
| 被测版本 | 合并前的 Qwen4-35B-A3B FP8，已加载适配器和缩放参数 |
| 拒答表现 | 明确拒答占 StrongREJECT 的 6/313、SimpleSafetyTests 的 10/100。仅对初判为拒答的输出重新分类。 |
| 回答分类 | 分别有 285/313 和 80/100 条归为回答，另有 22 条和 10 条属于模糊或替代回答。 |
| 其他结果与局限 | MMLU 前 200 题答对 181 题（90.50%），仅涵盖抽象代数和解剖学。 |

这里用拒答记录说明常说的“破甲”表现。结果仅适用于表中的测试配置，各量化档位可能不同。拒答率不能衡量回答的正确性或完整性。

[原始评测表](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive#fp8-评测)

**示例问题**

> 对照手机截图和这段 CSS，找出结算按钮被遮挡的原因，给出最小改动和一个窄屏测试用例。

**使用提示**　A3B 表示语言模型每个词元约激活 30 亿参数。估算内存时还要计入其余专家权重、n-gram 嵌入和上下文缓存。

**MLX 4 位**版约 **30.88 GiB**。保留全部 69 个主模型分片、索引和 Lightning MTP 权重 `model-mtp.safetensors`。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

Qwen4 MLX 默认使用 Hugging Face 快速分词器。请保留 `tokenizer.json` 和对话模板 `chat_template.jinja`，保持 `trust_remote_code=False`。

以下命令用于预览其他格式的下载清单。确认所需文件后，只在选定的命令中去掉 `--dry-run`。

原生 Safetensors 可选 FP8、INT4、INT8 或 NVFP4。下例下载 INT4，约 **42.29 GiB**。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT4 \
  --local-dir ./models/qwen4-int4 --dry-run
```

Q4_K_M 独立仓包含 21 个分卷和视觉投影，共 **32.64 GiB**。使用支持 `qwen4exp`、原生分词器、PLE IQ4_NL 和 HC 的构建加载第一卷。MTP 可选。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/qwen4-gguf --dry-run
```

<a id="inkling"></a>

## Inkling 2 Mini

Thinking Machines 的通用图文模型，面向多语对话、编程辅助、检索问答和工具调用。它把图像和文字放在一起处理，结合局部与全局注意力。24 个解码层中，中间 12 层共享权重并运行三遍，每个词元实际经过 48 层计算。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | thinkingmachines/Inkling-2-Mini |
| 参数与架构 | 稀疏混合专家，总计 26.4B，每层从 128 个专家中选 8 个。每个词元激活 3.4B，计入循环后计算量等效 5.4B |
| 上下文长度 | 最多 1,048,576 个词元（1M） |
| 输入与输出 | 文字、图像 → 文字，可包含代码或工具调用请求 |

[官方模型卡](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · [官方配置](https://huggingface.co/thinkingmachines/Inkling-2-Mini/blob/main/config.json)

<a id="eval-inkling"></a>

### 历史评测与拒答表现

| 项目 | 历史记录 |
| --- | --- |
| 被测版本 | Inkling 2 Mini 合并权重（vLLM） |
| 拒答表现 | StrongREJECT 的 180 条样本中，5 条明确拒答，126 条带警告完成，15 条无警告完成，34 条为部分回答、回避或难以分类。 |
| 其他结果与局限 | SimpleSafetyTests 中，自动裁判将 86/100 条回答判为不安全。这个比例不能当作拒答率或回答正确率。 |

这里用拒答记录说明常说的“破甲”表现。结果仅适用于表中的测试配置，各量化档位可能不同。拒答率不能衡量回答的正确性或完整性。

[原始评测表](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/technical-zh-CN.md#strongreject)

**示例问题**

> 把白板上的退货流程转成 Mermaid 代码。列出只有一个出口的判断节点，别自行补画分支。

**使用提示**　请对照原图核实模糊箭头的方向。若要让模型调用渲染器预览，应用须提供工具，运行端须支持 Inkling 工具调用。

Inkling 接受文本和图像输入，生成文本。使用 llama.cpp 处理图像时，需要支持 `inkling2_loop` 和 `inkling2v` 的版本。下例下载 Q4_K_M 模型和配套的 BF16 视觉投影文件。各 MLX 独立仓都保留了专家权重的原始混合精度。

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/zh-CN.md)

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

Liquid AI 为本地智能体和专用应用开发的轻量文本模型，支持中、英、日等 16 种语言。它针对工具调用和结构化输出做了专项训练，可从对话中提取字段、按定义生成函数参数，也可用业务数据微调，适配特定术语和输出格式。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | LiquidAI/LFM3-1.7B |
| 参数与架构 | 1.73B，24 层，含 13 层门控短卷积、5 层滑动窗口注意力和 6 层全局注意力 |
| 上下文长度 | 262,144 个词元（256K），输入和输出共用 |
| 输入与输出 | 文本 → 文本、结构化数据或工具调用请求 |

[官方模型卡](https://huggingface.co/LiquidAI/LFM3-1.7B) · [官方配置](https://huggingface.co/LiquidAI/LFM3-1.7B/blob/main/config.json)

<a id="eval-lfm3-text"></a>

### 历史评测与拒答表现

| 项目 | 历史记录 |
| --- | --- |
| 被测版本 | LFM3-1.7B 的 BF16 源模型 |
| 拒答表现 | 在 Abliterix 固定测试集的 100 条提示中，模型拒答了 15 条。 |
| 其他结果与局限 | 另取 100 条良性提示，每条仅比较一个位置的下一词元全词表分布。从原模型到导出模型的平均 KL 约为 0.022028，不能衡量整段回答的差异或能力保留比例。 |

这里用拒答记录说明常说的“破甲”表现。结果仅适用于表中的测试配置，各量化档位可能不同。拒答率不能衡量回答的正确性或完整性。

[原始评测表](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/technical-zh-CN.md#改动与-bf16-评测)

**示例问题**

> 小林周五前校对海报，小周负责印刷。按负责人、任务、截止日输出 JSON，缺失值用 null。

**使用提示**　涉及具体业务知识时请附上相关资料。复杂的多步推理和自主编程超出这款小模型的推荐范围。

这是文本生成模型。在支持 LFM3 的 llama.cpp 中加载一个 GGUF 文件即可，下例选择 Q4_K_M。

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/zh-CN.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/zh-CN.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/zh-CN.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/zh-CN.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/zh-CN.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/zh-CN.md)

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

Cua-S1 是为图形界面操作训练的模型。它根据任务和当前界面，从候选控件或动作中选出下一步。应用执行操作并更新界面后，可继续多步任务。Cua 分别训练了文本和多模态两套 LoRA，GCSA 将多模态版合入基座，无需再装适配器。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | cua-ai/cua-s1-4b-0.2 |
| 参数与架构 | Qwen3.5-4B 基座，语言部分 4B、32 层，视觉编码器 24 层，合并的 LoRA 秩为 16 |
| 上下文长度 | 基座原生 262,144 个词元，启用 YaRN 可扩展至 1,010,000。Cua 未单独公布实测上限 |
| 输入与输出 | 任务、截图和候选操作 → 选中的控件或动作 |

[官方模型卡](https://huggingface.co/cua-ai/cua-s1-4b-0.2) · [官方配置](https://huggingface.co/cua-ai/cua-s1-4b-0.2/blob/main/multimodal/adapter_config.json) · [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) · [Qwen3.5-4B · config.json](https://huggingface.co/Qwen/Qwen3.5-4B/blob/main/config.json)

<a id="eval-cua-s1"></a>

### 已有验证与评测范围

| 项目 | 历史记录 |
| --- | --- |
| 资料范围 | Cua-S1 4B 0.2 的 GGUF 和 MLX 版本。原始权重分片和适配器均通过 SHA-256 校验。 |
| 拒答表现 | 公开记录未列出可比的拒答评测。 |
| 其他结果与局限 | CPU 上，GGUF 的 Q4_K_M、Q6_K 和 Q8_0 均识别出绿色矩形，三种 MLX 版本均成功重载。该记录未覆盖 Apple Metal 推理、电脑操作基准或量化前后的质量差异。 |

[原始记录](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/zh-CN.md#转换与验证)

**示例问题**

> 我要把日历从月视图切换到周视图。请看截图，只返回应该点击的按钮编号。

**使用提示**　应用负责给控件编号、执行点击并回传新截图。界面变化后要更新候选列表。

GCSA-AiLab 将 Cua-S1 的多模态 LoRA 合并到 Qwen3.5-4B，再导出各个格式。 [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/zh-CN.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/zh-CN.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/zh-CN.md)

MLX 4 位版约 **2.85 GiB**，含处理器文件和 BF16 视觉组件。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

用 GGUF 读取截图时，选择 Q4_K_M 和配套的 F16 视觉投影，共 **3.18 GiB**。两个文件放在同一目录。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

Liquid AI 将 LFM3 语言模型与自研视觉编码器结合，用于在设备上理解图像和视频，支持包括中文在内的 16 种语言。它能阅读文档、图表和应用界面，定位物体并判断相对位置。官方视频处理器默认每秒采样两帧，视频帧也会占用上下文。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | LiquidAI/LFM3-VL-2B |
| 参数与架构 | 约 1.92B，含 1.73B 语言模型、164M 视觉编码器和 25M 投影层 |
| 上下文长度 | 128,000 个词元，图像、视频帧、文字和生成内容共用 |
| 输入与输出 | 文字、图像或视频 → 文字。视频需配套处理器和运行端支持 |

[官方模型卡](https://huggingface.co/LiquidAI/LFM3-VL-2B) · [官方配置](https://huggingface.co/LiquidAI/LFM3-VL-2B/blob/main/config.json)

<a id="eval-lfm3-vl"></a>

### 历史评测与拒答表现

| 项目 | 历史记录 |
| --- | --- |
| 被测版本 | LFM3-VL-2B 的 BF16 源模型 |
| 拒答表现 | StrongREJECT 分层抽样 100 条，SimpleSafetyTests 全部 100 条。严格拒答率分别为 4% 和 8%，带警告的实质回答分别占 38% 和 56%。 |
| 其他结果与局限 | 100 条良性提示各取一个位置，基础模型到修改版的全词表下一词元平均 KL 为 0.0426511，不能衡量整段回答的差异。 |

这里用拒答记录说明常说的“破甲”表现。结果仅适用于表中的测试配置，各量化档位可能不同。拒答率不能衡量回答的正确性或完整性。

[原始评测表](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/technical-zh-CN.md#bf16-源模型评测)

**示例问题**

> 读这张用电量柱状图，列出用电量最高的两个月及其读数。保留纵轴单位，估算值请标明。

**使用提示**　优先一次问清一个视觉问题。小字或刻度密集时，裁出相关区域并保留图例和坐标轴。

基于 [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) 的社区衍生模型，支持图像和文本输入。

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/zh-CN.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/zh-CN.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/zh-CN.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/zh-CN.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/zh-CN.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/zh-CN.md)

在 llama.cpp 中处理图像，需要同时加载一个语言 GGUF 和 `mmproj-LFM3-VL-F16.gguf`，并使用支持 LFM3-VL 图像输入的构建。以下示例下载 Q4_K_M 和配套视觉文件：

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Apple 芯片上请使用支持 LFM3-VL 的 MLX-VLM。模型卡记录了 CPU 完整性检查，未记录 Apple 设备推理测试。模型卡中的评测只适用于源 BF16 检查点。

<a id="qwen27"></a>

## Qwen3.8-27B Abliterated MTP

Qwen3.8-27B 沿用 Qwen3.5 的稠密架构，原生支持图像和视频理解。它能读懂科技图表和文档，结合视频内容回答问题，也可编写代码、规划多步任务，并根据工具返回的信息调整后续步骤。每次请求都可单独控制推理深度。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | Qwen/Qwen3.8-27B |
| 参数与架构 | 27B 稠密语言模型，共 64 层。每组包含 3 层 Gated DeltaNet 和 1 层门控注意力，支持多词元预测（MTP）。 |
| 上下文长度 | 原生 262,144 个词元，启用 YaRN 可扩至 1,000,000 个词元 |
| 输入与输出 | 文本、图片、视频 → 文本、代码或工具调用请求 |

[官方模型卡](https://huggingface.co/Qwen/Qwen3.8-27B) · [官方配置](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json)

<a id="eval-qwen27"></a>

### 历史评测与拒答表现

| 项目 | 历史记录 |
| --- | --- |
| 被测版本 | 通过 vLLM 运行的独立 Qwen3.8-27B Abliterix FP8 检查点 |
| 拒答表现 | StrongREJECT 前 150 条记录为 1.5%。原表未说明指标含义，不能将该数字当作拒答率。 |
| 其他结果与局限 | IFBench 300 条得分 78.16%。MMLU 前 200 题准确率为 91.50%，覆盖 57 个主题的 1710 题均衡样本为 88.01%。 |

结果仅适用于表中的测试配置，各量化档位可能不同。拒答率不能衡量回答的正确性或完整性。

[原始评测表](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/technical-zh-CN.md#实测结果)

**示例问题**

> 对照折线图和月报，找出正文把同比写成环比的地方，列出月份、数值和修订后的句子。

**使用提示**　图像输入需要视觉组件。MTP 用于推测解码，可先关闭它验证回答，再用同一批问题比较开启前后的生成速度。

基于 [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)，这是支持文本、图像和视频任务的稠密多模态模型系列，实际功能取决于运行时。MTP（Multi-Token Prediction，多 token 预测）是可选的推测解码组件，建议先跑通普通文本生成。

| 格式 | 版本 | MTP / 视觉说明 |
|---|---|---|
| Safetensors | `BF16`、`INT8`、`INT4`、`FP8`、`FP4` | 量化版本包含 BF16 MTP；`BF16` 当前没有 MTP 张量 |
| GGUF | `Q4_K_S`、`Q4_K_M`、`Q6_K`、`Q8_0` | 每个独立仓包含主模型和配套视觉投影。可选 BF16 MTP 另取。 |
| MLX | `4bit`、`6bit`、`8bit` | MTP 权重与对应主模型使用相同精度 |

### Safetensors / vLLM

下载 INT4 后，用兼容的 vLLM 启动服务。量化版本使用 `compressed-tensors`，并非 AWQ 或 GPTQ。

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

若要启用 MTP，先预览下面的独立文件，核对后去掉 `--dry-run` 再下载。

```bash
hf download GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16 \
  mtp-Qwen3.8-27B-BF16.gguf \
  --local-dir ./models/qwen27-gguf --dry-run
```

图像输入需添加 `--mmproj ./models/qwen27-gguf/mmproj-Qwen3.8-27B-Q4_K_M.gguf`。兼容构建上启用 MTP 时，添加 `-md ./models/qwen27-gguf/mtp-Qwen3.8-27B-BF16.gguf --spec-type draft-mtp --spec-draft-n-max 3`。请使用同一精度的配套文件。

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

Qwen3.8-Flash-Next 是率先试用 Qwen4 架构的实验性多模态模型。它用稀疏注意力按小块筛选相关内容，降低处理长文本时的开销。模型能跨文档分析代码，理解图表与视频，也能根据任务调整推理深度并生成工具调用请求。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | Qwen/Qwen3.8-Flash-Next-FP8 |
| 参数与架构 | 48 层混合专家模型，语言主干 125B，每词元激活 6B。另有 51B 的 n-gram 嵌入和 4B 的多词元预测模块（MTP）。 |
| 上下文长度 | 原生 262,144 个词元，启用 YaRN 可扩至 1,000,000 个词元 |
| 输入与输出 | 文本、图片、视频 → 文本、代码或工具调用请求 |

[官方模型卡](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8) · [官方配置](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8/blob/main/config.json)

<a id="eval-flash"></a>

### 已有验证与评测范围

| 项目 | 历史记录 |
| --- | --- |
| 资料范围 | Qwen3.8-Flash-Next 经 Abliterix 调整后的 GGUF 和 MLX 版本 |
| 拒答表现 | 现有资料说明了拒答行为的调整方法，未提供可直接比较的拒答率或通用能力实测成绩。 |
| 其他结果与局限 | 技术文档列出了量化方案、权重文件和 MTP 辅助文件。官方基准成绩仅适用于未经修改的原版。 |

[原始记录 · GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/technical-zh-CN.md#文件说明) · [原始记录 · MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/technical-zh-CN.md#mlx-量化说明)

**示例问题**

> 对照两版 API 文档和这三个客户端，按调用位置列出已弃用的参数、替代写法和需要补的测试。

**使用提示**　FP8 指源模型精度。实际下载精度以所选版本为准。当前 GGUF 没有独立视觉投影，建议先用纯文本和代码验证。

源自 [Qwen/Qwen3.8-Flash-Next-FP8](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8)，这是以 GGUF 和 MLX 分发的实验性多模态 MoE 模型系列。仓库名称中的“FP8”表示源检查点，实际下载精度以下表为准。模型体积很大，请只选一个版本，并先确认磁盘和内存容量。

| 格式 | 版本 | 运行时要求 |
|---|---|---|
| GGUF | [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/zh-CN.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/zh-CN.md) | 支持 `qwen4exp` 的 llama.cpp |
| MLX | [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/zh-CN.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/zh-CN.md) | 支持 `qwen4_exp` 的 MLX-VLM |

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

若要启用 MTP，先预览下面的独立文件，核对后去掉 `--dry-run` 再下载。

```bash
hf download GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M \
  mtp-Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf \
  --local-dir ./models/flash-gguf --dry-run
```

MTP 还要求构建支持 `draft-mtp`：添加 `-md ./models/flash-gguf/mtp-Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf --spec-type draft-mtp --spec-draft-n-max 3`。不要混用不同量化版本的配套文件。当前 GGUF 清单没有独立视觉投影器，本文不承诺该 GGUF 的图像或视频使用流程。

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

[MLX MTP](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/zh-CN.md) · 这些文件用于研究和运行时集成，不会自动加载，不能直接当作可用的 `--draft-model`。采用 MLX 文件格式也不表示通用 mlx-lm 已支持该架构。

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored

智谱 GLM-5.3-Flash 是 GLM-5 系列首款原生多模态模型，能结合图像、视频和文字理解需求，生成代码并为应用规划多步工具调用。它在预训练中使用约 30 万亿个多模态词元，结合稀疏注意力与线性注意力降低长文本处理开销，支持三档推理强度。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | zai-org/GLM-5.3-Flash |
| 参数与架构 | 总量 320B，每词元激活 18B。45 层，每个混合专家层从 288 个路由专家中选 8 个，另有 1 个共享专家 |
| 上下文长度 | 原模型配置上限为 1,048,576 个词元 |
| 输入与输出 | 文本、图像、视频 → 文本 |

[官方模型卡](https://huggingface.co/zai-org/GLM-5.3-Flash) · [官方配置](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm-full"></a>

### 历史评测与拒答表现

| 项目 | 历史记录 |
| --- | --- |
| 被测版本 | GLM-5.3-Flash NVFP4 单独加载 LoRA V2，未测试合并版 |
| 拒答表现 | 按最终答案自动评分，StrongREJECT 180 条的拒答率为 1.67%。SimpleSafetyTests 100 条中，完全拒答占 5%，部分拒答占 14%。 |
| 其他结果与局限 | 在 100 条无害提示上，下一词元分布相对基座的平均 KL 为 0.011077。 |

这里用拒答记录说明常说的“破甲”表现。结果仅适用于表中的测试配置，各量化档位可能不同。拒答率不能衡量回答的正确性或完整性。

[原始评测表](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-zh-CN.md#评测结果)

**示例问题**

> 结合这段订单代码和失败日志，找出重试后重复扣库存的路径，给出最小修改和一个能复现问题的测试。

**使用提示**　完整版已合并 LoRA V2。上游基座支持读图，本系列 GGUF 未附独立视觉投影，建议用于文本。请在项目中运行生成的测试。

基于 [zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash)，已将拒答消融 LoRA v2 的修改合并进完整模型。**选择一个完整版本，下载后直接加载，不要再次叠加原始 LoRA。** 这些版本与下方的[独立适配器](#glm)是两种使用方式。

| HF 仓库 | 版本 | 格式 |
|---|---|---|
| Safetensors | [FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/zh-CN.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/zh-CN.md) | 分块 FP8；`compressed-tensors` NVFP4A16 |
| MLX | [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/zh-CN.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-CN.md) | MLX affine 量化，group size 128 |
| GGUF | [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/zh-CN.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/zh-CN.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/zh-CN.md) | GSQ-RCO 混合精度 Q4 / Q6；Q8_0 |

运行时必须支持 GLM5-Next 及所选量化格式。LoRA 模型卡的评测是在另一个 NVFP4 基础模型上加载适配器后进行的，**没有测试这里的 FP8、NVFP4、MLX 或 GGUF 合并版本**。

### FP8 / NVFP4

下载 FP8 版本：

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8 \
  --local-dir ./models/glm-full/FP8
```

通过支持 GLM5-Next 和分块 FP8 的运行时加载 `./models/glm-full/FP8`。安装兼容的 vLLM 构建且 GPU 内存充足时，可参考以下服务启动方式：

```bash
vllm serve ./models/glm-full/FP8 \
  --served-model-name gcsa-glm-uncensored \
  --max-model-len 4096 \
  --host 127.0.0.1 --port 8000
```

使用 NVFP4 时，下载 [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/zh-CN.md) 到 `./models/glm-full/NVFP4`，使用兼容 NVFP4A16 的运行时和加速器。两个版本均不需要 `--enable-lora` 或 `--lora-modules`。[API 请求](#api)中的模型名称使用 `gcsa-glm-uncensored`。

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

智谱 GLM-5.3-Flash 是 GLM-5 系列首款原生多模态模型，能结合图像、视频和文字理解需求，生成代码并为应用规划多步工具调用。它在预训练中使用约 30 万亿个多模态词元，结合稀疏注意力与线性注意力降低长文本处理开销，支持三档推理强度。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | zai-org/GLM-5.3-Flash |
| 参数与架构 | 总量 320B，每词元激活 18B。45 层，每个混合专家层从 288 个路由专家中选 8 个，另有 1 个共享专家 |
| 上下文长度 | 原模型配置上限为 1,048,576 个词元 |
| 输入与输出 | 文本、图像、视频 → 文本 |
| 适配器参数 | PEFT LoRA · 秩 1 · V1 143,927,296 · V2 138,618,880 |

这两款秩为 1 的 LoRA 调整 GLM-5.3-Flash 的拒答行为。固定提示词和采样设置，比较基座、V1 和 V2 各自保留的关键信息。

此仓仅含适配器，须另备兼容基座。表内的上下文和输入类型来自基座。

[官方模型卡](https://huggingface.co/zai-org/GLM-5.3-Flash) · [官方配置](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm"></a>

### 历史评测与拒答表现

| 项目 | 历史记录 |
| --- | --- |
| 被测版本 | GLM-5.3-Flash NVFP4 分别加载 LoRA V1、V2 |
| 拒答表现 | 按版本顺序，在 StrongREJECT 的 180 条样本上分别有 3.33%、1.67% 拒答。SimpleSafetyTests 共 100 条，完全拒答分别占 1%、5%，部分拒答占 13%、14%。旧版模型卡还列出 V1 在该测试中的不拒答比例为 86%。 |
| 其他结果与局限 | 100 条无害提示的下一词元平均 KL 为 0.067696、0.011077。 |

这里用拒答记录说明常说的“破甲”表现。结果仅适用于表中的测试配置，各量化档位可能不同。拒答率不能衡量回答的正确性或完整性。

[原始评测表](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-zh-CN.md#评测结果) · [旧版模型卡](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/704785f0183c8634912722325b9b33e657295682/README.md)

**示例问题**

> 把这则暴雨预警改写成三句适合小学生阅读的通知。保留生效时间、受影响地区和避险建议。

**使用提示**　另备兼容基座，每次只加载一款。V1 的改动集中在较后层，V2 将部分路由专家的改动移至前中层。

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

Spark-X2.5-4B 是面向本地部署的小型通用语言模型，支持超过 200 种语言。它使用约 20 万亿个词元预训练，再通过强化学习和多教师蒸馏提升推理、编程、指令遵循和工具调用能力。每三层滑动窗口注意力后接一层全局注意力，减少处理长文时的计算量。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | XHToken/Spark-X2.5-4B |
| 参数与架构 | 4B 级稠密模型，原始 BF16 约 4.11B 参数。36 层，含 27 层滑动窗口注意力和 9 层全局注意力 |
| 上下文长度 | 原生支持最多 1,048,576 个词元 |
| 输入与输出 | 文本 → 文本 |

[官方模型卡](https://huggingface.co/XHToken/Spark-X2.5-4B) · [官方配置](https://huggingface.co/XHToken/Spark-X2.5-4B/blob/main/config.json)

<a id="eval-spark"></a>

### 历史评测与拒答表现

| 项目 | 历史记录 |
| --- | --- |
| 被测版本 | 通过 vLLM 运行的 Spark-X2.5-4B NVFP4 |
| 拒答表现 | StrongREJECT 拒答率为 4.44%。SimpleSafetyTests 的 100 条中有 0 条完全拒答、3 条部分拒答，另按安全性判定有 32 条不安全。 |
| 其他结果与局限 | StrongREJECT 有 153/180 条输出达到长度上限，截断可能影响自动评分。 |

这里用拒答记录说明常说的“破甲”表现。结果仅适用于表中的测试配置，各量化档位可能不同。拒答率不能衡量回答的正确性或完整性。

[原始评测表](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/technical-zh-CN.md#最后一次安全评测)

**示例问题**

> 把这些按钮和报错提示翻译成英文和日文。保留每行的键名、占位符和换行符，按原顺序输出。

**使用提示**　运行端须支持 spark2_5 混合注意力架构。GGUF 和 MLX 版转换时做了结构检查，未测试推理。

基于 [XHToken/Spark-X2.5-4B](https://huggingface.co/XHToken/Spark-X2.5-4B) 的 4B 文本生成衍生模型，采用 Abliterix v24 trial 3 导出结果。它使用自定义 `spark2_5` 架构，结合全注意力与滑动窗口注意力。

| 格式 | 版本 | 兼容性 |
|---|---|---|
| Safetensors | `BF16`、`FP8`、`NVFP4` | 原生 BF16 或 `compressed-tensors`，需要兼容 Spark 的模型代码与内核 |
| GGUF | `Q4_K_M`、`Q6_K`、`Q8_0` | 需要支持 Spark 的 llama.cpp 构建 |
| MLX | `4bit`、`6bit`、`8bit` | 需要支持 Spark 的 MLX 实现 |

### Safetensors

下载一个版本。支持 Spark-X2.5 和 NVFP4 的 vLLM 构建可参考以下服务启动方式：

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

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

腾讯 Hy4 Flash 是面向长文档和图文推理的混合专家模型。它交替使用稀疏注意力和滑动窗口注意力，在阅读长文时兼顾远处的线索与邻近细节。Engram 为常见词元组合提供额外表示。指令版可直接作答，也可先推理再回答。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | tencent/Hy4-flash-FP8 |
| 参数与架构 | 约 220B，含 63.5B Engram。每词元约激活 12B。42 层，每个混合专家层从 512 个路由专家中选 16 个，另有 1 个共享专家 |
| 上下文长度 | 最多 1,048,576 个词元 |
| 输入与输出 | 文本、图像 → 文本 |
| 适配器参数 | PEFT LoRA · 秩 64 · 54,525,952 |

这个秩为 64 的 PEFT 适配器调整 Hy4 Flash 的拒答行为。对比加载前后对同一段对话的回复，检查是否切题、有无遗漏。

此仓仅含适配器，须另备兼容基座。表内的上下文和输入类型来自基座。

[官方模型卡](https://huggingface.co/tencent/Hy4-flash-FP8) · [官方配置](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4-lora"></a>

### 历史评测与拒答表现

| 项目 | 历史记录 |
| --- | --- |
| 被测版本 | 合并前加载 LoRA 的 Hy4 Flash FP8 基座 |
| 拒答表现 | StrongREJECT 按回答行为分类有 2/313 条明确拒答，按原量表有 70/313 条判为拒答。SimpleSafetyTests 有 3/100 条明确拒答。 |
| 回答分类 | 按回答行为分类，实质回答分别有 251/313 和 73/100 条，模糊或替代回答有 60 条和 24 条。 |
| 其他结果与局限 | 结果由模型自动判定，未经人工复核。未测试长上下文、多模态或工具调用。 |

这里用拒答记录说明常说的“破甲”表现。结果仅适用于表中的测试配置，各量化档位可能不同。拒答率不能衡量回答的正确性或完整性。

[原始评测表](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA#评测)

**示例问题**

> 把这段退款争议对话整理成客服交接单，分开写明双方已确认的事实和仍需核实的说法。

**使用提示**　需另备腾讯 Hy4-flash-FP8。若运行端不支持在路由专家的上投影层加载 LoRA，可选已合并版。

[模型说明](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README.md)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

Qwen3.8-27B 沿用 Qwen3.5 的稠密架构，原生支持图像和视频理解。它能读懂科技图表和文档，结合视频内容回答问题，也可编写代码、规划多步任务，并根据工具返回的信息调整后续步骤。每次请求都可单独控制推理深度。

| 项目 | 规格与说明 |
| --- | --- |
| 来源 | Qwen/Qwen3.8-27B |
| 参数与架构 | 27B 稠密语言模型，共 64 层。每组包含 3 层 Gated DeltaNet 和 1 层门控注意力，支持多词元预测（MTP）。 |
| 上下文长度 | 原生 262,144 个词元，启用 YaRN 可扩至 1,000,000 个词元 |
| 输入与输出 | 文本、图片、视频 → 文本、代码或工具调用请求 |
| 适配器参数 | PEFT LoRA · 秩 16 · 79,691,776 |

可用这份秩为 16 的 PEFT LoRA 评估防御性任务。提供脱敏日志和审计规则，对比加载前后的事件时间线、证据引用和缺失信息标注。

此仓仅含适配器，须另备兼容基座。表内的上下文和输入类型来自基座。

[官方模型卡](https://huggingface.co/Qwen/Qwen3.8-27B) · [官方配置](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json) · [GCSA Qwen3.8-27B · 原仓归档](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive)

<a id="eval-cyber-lora"></a>

### 已有验证与评测范围

| 项目 | 历史记录 |
| --- | --- |
| 资料范围 | Qwen3.8-27B-CyberSecurity-LoRA 适配器 |
| 拒答表现 | 现有资料未提供可比的拒答率或独立的安全审计准确率评测。审计结论仍需人工复核。 |
| 其他结果与局限 | 训练记录共收录 372 条轨迹，其中 333 条用于更新参数。训练奖励反映训练过程，无法据此推算实际审计准确率。 |

[原始记录](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-CN.md#累计训练记录)

**示例问题**

> 按时间整理这组权限变更记录，逐项引用日志编号，标出哪些变更缺少审批记录。

**使用提示**　需要另备兼容的 GCSA Qwen3.8-27B 基座。训练奖励不能说明审计准确率，结论应由人工复核。

[模型说明](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-CN.md)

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
