# GCSA Abliterated Models

[文件首頁](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[依版本下載 · 101](DOWNLOADS.zh-TW.md)**

## 模型選擇

下表以原版模型為準。B 代表十億參數，啟用量按每個詞元計算。上下文以詞元為單位，實際可用長度與輸入類型取決於下載版本、執行環境與記憶體。

| 模型 | 參數量與上下文 | 主要能力 | 精度與格式 |
| --- | --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4)<br>[歷史評測](#eval-qwen4) | 35B + 20B n-gram + 2B MTP<br>啟用 3B<br>1,048,576 詞元 | 長文推理、圖像與影片理解、程式設計 | **Safetensors** [FP8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-FP8/blob/main/docs/zh-TW.md) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT4/blob/main/docs/zh-TW.md) · [INT8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT8/blob/main/docs/zh-TW.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-NVFP4/blob/main/docs/zh-TW.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-TW.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md)<br>**選用的 MTP 元件** [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0/blob/main/docs/zh-TW.md) |
| [Hy4 Flash](#hy4)<br>[歷史評測](#eval-hy4) | 220B · 啟用 12B<br>1,048,576 詞元 | 長篇文件及圖像理解、跨文件推理 | **Safetensors** [FP8 + BF16](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-FP8-BF16/blob/main/docs/zh-TW.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-NVFP4/blob/main/docs/zh-TW.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/zh-TW.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md) |
| [Hy4 Flash LoRA](#hy4-lora)<br>[歷史評測](#eval-hy4-lora) | LoRA r=64<br>基礎模型 220B · 1,048,576 詞元 | 比較 Hy4 套用轉接器前後的回覆 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_zh_Hant.md) |
| [Inkling 2 Mini](#inkling)<br>[歷史評測](#eval-inkling) | 26.4B · 啟用 3.4B<br>1,048,576 詞元 | 多語圖文對話、程式設計、檢索問答、工具呼叫 | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.zh-Hant.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/zh-TW.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/zh-TW.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/zh-TW.md) |
| [LFM3-1.7B](#lfm3-text)<br>[歷史評測](#eval-lfm3-text) | 1.73B<br>262,144 詞元 | 裝置端文字生成、結構化擷取、工具參數生成 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/zh-TW.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/zh-TW.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/zh-TW.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/zh-TW.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/zh-TW.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-TW.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/zh-TW.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/zh-TW.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/zh-TW.md) |
| [Cua-S1 4B 0.2](#cua-s1)<br>[歷史評測](#eval-cua-s1) | 基礎模型 4B<br>262,144 詞元 | 辨識介面控制項，從候選操作中選擇下一步 | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/zh-TW.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/zh-TW.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/zh-TW.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/zh-TW.md) |
| [LFM3-VL-2B](#lfm3-vl)<br>[歷史評測](#eval-lfm3-vl) | 1.92B<br>128,000 詞元 | 裝置端圖像與影片理解、圖表問答、物件定位 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/zh-TW.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/zh-TW.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/zh-TW.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/zh-TW.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/zh-TW.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-TW.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/zh-TW.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/zh-TW.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/zh-TW.md) |
| [Qwen3.8-27B](#qwen27)<br>[歷史評測](#eval-qwen27) | 27B<br>262,144 詞元 | 圖表與影片推理、程式碼生成、多步工具呼叫 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-BF16/blob/main/docs/zh-TW.md) · [FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/zh-TW.md) · [FP8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP8/blob/main/docs/zh-TW.md) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/zh-TW.md) · [INT8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT8/blob/main/docs/zh-TW.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/zh-TW.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/zh-TW.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/zh-TW.md)<br>**選用的 MTP 元件** [GGUF BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16/blob/main/docs/zh-TW.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora)<br>[歷史評測](#eval-cyber-lora) | LoRA r=16<br>基礎模型 27B · 262,144 詞元 | 評估去識別化稽核紀錄摘要 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-TW.md) |
| [Qwen3.8-Flash-Next](#flash)<br>[歷史評測](#eval-flash) | 125B + 51B n-gram + 4B MTP<br>啟用 6B<br>262,144 詞元 | 長文與跨檔案程式碼分析、多步推理、工具呼叫 | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/zh-TW.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/zh-TW.md)<br>**選用的 MTP 元件** [GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M/blob/main/docs/zh-TW.md) · [GGUF Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K/blob/main/docs/zh-TW.md) · [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0/blob/main/docs/zh-TW.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/zh-TW.md) |
| [GLM-5.3-Flash Uncensored](#glm-full)<br>[歷史評測](#eval-glm-full) | 320B · 啟用 18B<br>1,048,576 詞元 | 多模態理解、軟體工程、推理與工具規劃 | **Safetensors** [FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/zh-TW.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/zh-TW.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/zh-TW.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/zh-TW.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md) |
| [GLM-5.3-Flash LoRA](#glm)<br>[歷史評測](#eval-glm) | LoRA r=1<br>基礎模型 320B · 1,048,576 詞元 | 比較 GLM 兩版轉接器的回答 | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-TW.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-TW.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-TW.md) |
| [Spark-X2.5-4B](#spark)<br>[歷史評測](#eval-spark) | 4B<br>1,048,576 詞元 | 多語文字、翻譯、推理、程式設計與工具呼叫 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/zh-TW.md) · [FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/zh-TW.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/zh-TW.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/zh-TW.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/zh-TW.md) |

<a id="pilot-downloads"></a>

## 下載前準備

範例使用 macOS/Linux 終端。請在本文件倉庫之外新建下載目錄，並安裝 [HF CLI](https://huggingface.co/docs/huggingface_hub/guides/cli)：

```bash
mkdir -p gcsa-models
cd gcsa-models
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U huggingface_hub
```

可在下方任意 `hf download` 命令末尾新增 `--dry-run`，先檢視檔案與預計下載量。需要認證時執行 `hf auth login`。檔案體積不等於推理記憶體需求，還需為 KV cache、執行環境緩衝區及視覺/MTP 元件預留空間。

只安裝需要的執行環境：[vLLM](https://docs.vllm.ai/en/latest/getting_started/installation/) 用於受支援的 GPU 環境；[llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) 用於 GGUF；[MLX-VLM](https://github.com/Blaizzy/mlx-vlm) 用於 Qwen MLX；[MLX-LM](https://github.com/ml-explore/mlx-lm) 用於相容的 GLM MLX 基礎模型。版本較新並不保證支援這些具體架構，下載大型權重前應確認架構、量化及適配器支援。

## 每個目錄只下載一種版本

選擇一個獨立儲存庫並下載到新目錄。先加上 `--dry-run` 預覽，確認後移除。保留模型程式碼、分詞器、處理器、索引引用的分片和必要子目錄。Qwen4 原生 Safetensors 還需 `tokenizer-compat/` 和 `tiktoken.model`。

每個 GGUF 獨立儲存庫僅包含一種主模型精度。請將所有分卷與隨附的視覺投影放在同一資料夾。 [選用的 MTP 元件](DOWNLOADS.zh-TW.md#mtp)

Flash-Next GGUF 每種精度只有一個主檔，文字解碼只需該檔案。Qwen3.8-27B GGUF 的視覺投影要配合所選精度，獨立 BF16 MTP 僅在推測解碼時另取。原生 INT4、INT8、FP8、FP4 均須保留索引引用的 MTP 權重。Inkling 的來源權重還包含獨立的 `mtp.safetensors`。

<a id="hy4"></a>

## Hy4 Flash

騰訊 Hy4 Flash 是面向長篇文件和圖文推理的混合專家模型。它交替使用稀疏注意力和滑動視窗注意力，閱讀長文時能兼顧遠處的線索與鄰近的細節。Engram 為常見詞元組合提供額外的表示。指令版能直接作答，也能先推理再回答。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | tencent/Hy4-flash-FP8 |
| 參數與架構 | 約 220B，含 63.5B Engram。每個詞元約啟用 12B。42 層，每個混合專家層從 512 個路由專家中選出 16 個，另有 1 個共用專家 |
| 上下文長度 | 最多 1,048,576 個詞元 |
| 輸入與輸出 | 文字、圖像 → 文字 |

[官方模型卡](https://huggingface.co/tencent/Hy4-flash-FP8) · [官方設定](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4"></a>

### 歷史評測與拒答表現

| 項目 | 歷史紀錄 |
| --- | --- |
| 受測版本 | 合併前載入 LoRA 的 Hy4 Flash FP8 基礎模型 |
| 拒答表現 | StrongREJECT 按回答行為分類有 2/313 筆明確拒答，按原量表有 70/313 筆判為拒答。SimpleSafetyTests 有 3/100 筆明確拒答。 |
| 回答分類 | 依回答行為分類，實質回答分別有 251/313 和 73/100 筆，模糊或替代回答有 60 筆和 24 筆。 |
| 其他結果與限制 | 結果由模型自動判定，未經人工複核。未測試長上下文、多模態或工具呼叫。 |

這裡以拒答紀錄說明俗稱的「破甲」表現。結果僅適用於表中的測試設定，各量化版本可能有所不同。拒答率無法衡量回答的正確性或完整性。

[原始評測表](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive#评测)

**範例提示詞**

> 逐版核對保固期限，列出變更前後的條款、版本號碼及頁碼，標出附錄中仍沿用舊期限的段落。

**使用提醒**　騰訊基礎模型的上下文上限約為 100 萬個詞元，實際長度受執行環境與記憶體限制。讀圖需視覺元件，GGUF 版還需搭配對應的 mmproj。

Hy4 原生版可選混合 FP8/BF16 或 NVFP4，保留索引引用的所有分片。MLX 選 4bit 或 8bit 獨立儲存庫，完整下載四個 `engram-*.bin`（共 61.47 GiB）、`hy4_mlx/`、`dfly.safetensors`、`dfly_head.safetensors`、`vision.safetensors` 與其餘配套檔案。執行環境須支援 Hy4。

Hy4 GGUF 每種精度有九個分卷。處理影像還需 `hy4_trial22_mmproj.gguf`，如需自動配對，請將投影檔與主檔放在同一目錄。獨立 PEFT LoRA 需明確指定相容的 `tencent/Hy4-flash-FP8` 基礎模型。

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

Qwen4-35B-A3B 是為長篇文件、程式設計和多步驟任務設計的視覺語言模型。它交替使用線性注意力與稀疏注意力，減少處理長序列時的快取需求。模型能對照介面截圖與程式碼分析問題，也能依任務難度調整推理深度或直接作答。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | Qwen/Qwen4-35B-A3B-FP8 |
| 參數與架構 | 40 層混合專家模型，語言主幹 35B，每個詞元啟用 3B。另有 20B 的 n-gram 嵌入與 2B 的多詞元預測模組（MTP）。 |
| 上下文長度 | 原生 1,048,576 個詞元 |
| 輸入與輸出 | 文字、圖片、影片 → 文字或程式碼 |

[官方模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) · [官方設定](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8/blob/main/config.json)

<a id="eval-qwen4"></a>

### 歷史評測與拒答表現

| 項目 | 歷史紀錄 |
| --- | --- |
| 受測版本 | 合併前的 Qwen4-35B-A3B FP8，已載入轉接器和縮放參數 |
| 拒答表現 | 明確拒答占 StrongREJECT 的 6/313、SimpleSafetyTests 的 10/100。僅對初判為拒答的輸出重新分類。 |
| 回答分類 | 分別有 285/313 和 80/100 筆歸為回答，另有 22 筆和 10 筆屬於模糊或替代回答。 |
| 其他結果與限制 | MMLU 前 200 題答對 181 題（90.50%），僅涵蓋抽象代數和解剖學。 |

這裡以拒答紀錄說明俗稱的「破甲」表現。結果僅適用於表中的測試設定，各量化版本可能有所不同。拒答率無法衡量回答的正確性或完整性。

[原始評測表](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive#fp8-评测)

**範例提示詞**

> 比對手機截圖和這段 CSS，找出結帳按鈕被遮住的原因，給出最小修改和一個窄螢幕測試案例。

**使用提醒**　A3B 表示語言模型每個詞元約啟用 30 億個參數。估算記憶體時，還要計入其餘專家權重、n-gram 嵌入與上下文快取。

**MLX 4 位元**版約 **30.88 GiB**。保留全部 69 個主模型分片、索引和 Lightning MTP 權重 `model-mtp.safetensors`。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

Qwen4 MLX 預設使用 Hugging Face 快速斷詞器。請保留 `tokenizer.json` 和對話範本 `chat_template.jinja`，維持 `trust_remote_code=False`。

以下指令用於預覽其他格式的下載清單。確認所需檔案後，只在選定的指令中移除 `--dry-run`。

原生 Safetensors 可選 FP8、INT4、INT8 或 NVFP4。下例下載 INT4，約 **42.29 GiB**。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT4 \
  --local-dir ./models/qwen4-int4 --dry-run
```

Q4_K_M 獨立儲存庫包含 21 個分卷和視覺投影，共 **32.64 GiB**。請使用支援 `qwen4exp`、原生斷詞器、PLE IQ4_NL 和 HC 的版本載入第一卷。MTP 為選用元件。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/qwen4-gguf --dry-run
```

<a id="inkling"></a>

## Inkling 2 Mini

Thinking Machines 的通用圖文模型，適合多語對話、程式設計輔助、檢索問答和工具呼叫。它將圖像與文字一併處理，結合局部和全域注意力。24 個解碼層中，中間 12 層共用權重並執行三次，每個詞元實際經過 48 層運算。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | thinkingmachines/Inkling-2-Mini |
| 參數與架構 | 稀疏混合專家，總計 26.4B，每層從 128 個專家中選 8 個。每個詞元啟用 3.4B，計入迴圈後運算量相當於 5.4B |
| 上下文長度 | 最多 1,048,576 個詞元（1M） |
| 輸入與輸出 | 文字、圖像 → 文字，可包含程式碼或工具呼叫請求 |

[官方模型卡](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · [官方設定](https://huggingface.co/thinkingmachines/Inkling-2-Mini/blob/main/config.json)

<a id="eval-inkling"></a>

### 歷史評測與拒答表現

| 項目 | 歷史紀錄 |
| --- | --- |
| 受測版本 | Inkling 2 Mini 合併權重（vLLM） |
| 拒答表現 | StrongREJECT 的 180 筆樣本中，5 筆明確拒答，126 筆附警告完成，15 筆未附警告完成，34 筆為部分回答、迴避或難以分類。 |
| 其他結果與限制 | 在 SimpleSafetyTests 中，自動評審將 86/100 筆回答判為不安全。這個比例不能當作拒答率或回答正確率。 |

這裡以拒答紀錄說明俗稱的「破甲」表現。結果僅適用於表中的測試設定，各量化版本可能有所不同。拒答率無法衡量回答的正確性或完整性。

[原始評測表](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/technical-zh-CN.md#strongreject)

**範例提示詞**

> 將白板上的退貨流程轉成 Mermaid 程式碼。列出只有一個出口的判斷節點，請勿自行補畫分支。

**使用提醒**　請對照原圖確認模糊箭頭的方向。若要讓模型產生預覽，應用程式須提供繪圖工具，執行環境須支援 Inkling 工具呼叫。

Inkling 接受文字與影像輸入，生成文字。使用 llama.cpp 處理影像時，需要支援 `inkling2_loop` 和 `inkling2v` 的版本。下例下載 Q4_K_M 模型與配套的 BF16 視覺投影檔。各 MLX 獨立儲存庫均保留專家權重的原始混合精度。

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/zh-TW.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/zh-TW.md)

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

Liquid AI 為本機代理程式和專用應用程式開發的輕量文字模型，支援中、英、日等 16 種語言。它針對工具呼叫和結構化輸出進行訓練，可從對話中擷取欄位、依定義產生函式參數，也能用業務資料微調，以配合特定術語和輸出格式。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | LiquidAI/LFM3-1.7B |
| 參數與架構 | 1.73B，共 24 層，含 13 層閘控短卷積、5 層滑動視窗注意力和 6 層全域注意力 |
| 上下文長度 | 262,144 個詞元（256K），輸入和輸出共用 |
| 輸入與輸出 | 文字 → 文字、結構化資料或工具呼叫請求 |

[官方模型卡](https://huggingface.co/LiquidAI/LFM3-1.7B) · [官方設定](https://huggingface.co/LiquidAI/LFM3-1.7B/blob/main/config.json)

<a id="eval-lfm3-text"></a>

### 歷史評測與拒答表現

| 項目 | 歷史紀錄 |
| --- | --- |
| 受測版本 | LFM3-1.7B 的 BF16 來源模型 |
| 拒答表現 | 在 Abliterix 固定測試集的 100 筆提示中，模型拒答了 15 筆。 |
| 其他結果與限制 | 另取 100 筆良性提示，每筆僅比較一個位置的下一詞元全詞彙表分布。從原模型到匯出模型的平均 KL 約為 0.022028，無法衡量整段回答的差異或能力保留比例。 |

這裡以拒答紀錄說明俗稱的「破甲」表現。結果僅適用於表中的測試設定，各量化版本可能有所不同。拒答率無法衡量回答的正確性或完整性。

[原始評測表](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/technical-zh-CN.md#改动与-bf16-评测)

**範例提示詞**

> 小林週五前校對海報，小周負責印刷。請以 JSON 列出負責人、任務和截止日，缺漏的值填 null。

**使用提醒**　涉及特定業務知識時，請附上相關資料。複雜的多步推理和自主撰寫程式超出這款小模型的建議用途。

這是文字生成模型。在支援 LFM3 的 llama.cpp 中載入一個 GGUF 檔案即可，下例選用 Q4_K_M。

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/zh-TW.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/zh-TW.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/zh-TW.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/zh-TW.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/zh-TW.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/zh-TW.md)

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

Cua-S1 是為圖形介面操作訓練的模型。它根據任務與目前畫面，從候選控制項或動作中選出下一步。應用程式執行操作並更新畫面後，可繼續多步驟任務。Cua 分別訓練了文字和多模態兩套 LoRA，GCSA 已將多模態版合併至基礎模型，無須另裝轉接器。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | cua-ai/cua-s1-4b-0.2 |
| 參數與架構 | Qwen3.5-4B 基礎模型，語言部分 4B、32 層，視覺編碼器 24 層，已合併的 LoRA 秩為 16 |
| 上下文長度 | 基礎模型原生 262,144 個詞元，啟用 YaRN 可擴展至 1,010,000。Cua 未單獨公布實測上限 |
| 輸入與輸出 | 任務、螢幕截圖和候選操作 → 選取的控制項或動作 |

[官方模型卡](https://huggingface.co/cua-ai/cua-s1-4b-0.2) · [官方設定](https://huggingface.co/cua-ai/cua-s1-4b-0.2/blob/main/multimodal/adapter_config.json) · [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) · [Qwen3.5-4B · config.json](https://huggingface.co/Qwen/Qwen3.5-4B/blob/main/config.json)

<a id="eval-cua-s1"></a>

### 已完成的驗證與評測範圍

| 項目 | 歷史紀錄 |
| --- | --- |
| 資料範圍 | Cua-S1 4B 0.2 的 GGUF 和 MLX 版本。原始權重分片和轉接器均通過 SHA-256 校驗。 |
| 拒答表現 | 公開紀錄未列出可比較的拒答評測。 |
| 其他結果與限制 | 在 CPU 上，GGUF 的 Q4_K_M、Q6_K 和 Q8_0 均辨識出綠色矩形，三種 MLX 版本均成功重新載入。該紀錄未涵蓋 Apple Metal 推論、電腦操作基準或量化前後的品質差異。 |

[原始紀錄](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/zh-CN.md#转换与验证)

**範例提示詞**

> 我要把行事曆從月檢視切換到週檢視。請看截圖，只回傳應該點選的按鈕編號。

**使用提醒**　應用程式負責標示元件編號、執行點選並回傳新截圖。介面變動後要更新候選清單。

GCSA-AiLab 將 Cua-S1 的多模態 LoRA 合併至 Qwen3.5-4B，再匯出各種格式。 [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/zh-TW.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/zh-TW.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/zh-TW.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/zh-TW.md)

MLX 4 位元版約 **2.85 GiB**，含處理器檔案與 BF16 視覺元件。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

以 GGUF 讀取螢幕截圖時，選擇 Q4_K_M 和配套的 F16 視覺投影，共 **3.18 GiB**。兩個檔案放在同一目錄。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

Liquid AI 將 LFM3 語言模型與自研視覺編碼器結合，用於在裝置上理解圖像和影片，支援包括中文在內的 16 種語言。它能閱讀文件、圖表和應用程式介面，定位物體並判斷相對位置。官方影片處理器預設每秒取樣兩個影格，影格也會占用上下文。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | LiquidAI/LFM3-VL-2B |
| 參數與架構 | 約 1.92B，含 1.73B 語言模型、164M 視覺編碼器和 25M 投影層 |
| 上下文長度 | 128,000 個詞元，圖像、影片影格、文字和產生的內容共用 |
| 輸入與輸出 | 文字、圖像或影片 → 文字。影片需要相符的處理器和執行環境支援 |

[官方模型卡](https://huggingface.co/LiquidAI/LFM3-VL-2B) · [官方設定](https://huggingface.co/LiquidAI/LFM3-VL-2B/blob/main/config.json)

<a id="eval-lfm3-vl"></a>

### 歷史評測與拒答表現

| 項目 | 歷史紀錄 |
| --- | --- |
| 受測版本 | LFM3-VL-2B 的 BF16 來源模型 |
| 拒答表現 | StrongREJECT 分層抽樣 100 筆，SimpleSafetyTests 全部 100 筆。嚴格拒答率分別為 4% 和 8%，附警告的實質回答分別占 38% 和 56%。 |
| 其他結果與限制 | 100 筆良性提示各取一個位置，基礎模型到修改版的全詞彙表下一詞元平均 KL 為 0.0426511，無法衡量整段回答的差異。 |

這裡以拒答紀錄說明俗稱的「破甲」表現。結果僅適用於表中的測試設定，各量化版本可能有所不同。拒答率無法衡量回答的正確性或完整性。

[原始評測表](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/technical-zh-CN.md#bf16-源模型评测)

**範例提示詞**

> 請讀取這張用電量長條圖，列出用電量最高的兩個月和數值。保留縱軸單位，並標明估算值。

**使用提醒**　一次聚焦一個影像問題。若文字太小或刻度密集，請裁出相關區域並保留圖例和座標軸。

基於 [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) 的社群衍生模型，支援影像和文字輸入。

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/zh-TW.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/zh-TW.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/zh-TW.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/zh-TW.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/zh-TW.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/zh-TW.md)

在 llama.cpp 中處理影像，需要同時載入一個語言 GGUF 和 `mmproj-LFM3-VL-F16.gguf`，並使用支援 LFM3-VL 影像輸入的版本。以下範例下載 Q4_K_M 和配套視覺檔案：

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Apple 晶片上請使用支援 LFM3-VL 的 MLX-VLM。模型卡記錄了 CPU 完整性檢查，未記錄 Apple 裝置的推論測試。模型卡中的評估只適用於來源 BF16 檢查點。

<a id="qwen27"></a>

## Qwen3.8-27B Abliterated MTP

Qwen3.8-27B 沿用 Qwen3.5 的稠密架構，原生支援圖像與影片理解。它能讀懂科技圖表和文件，依影片內容回答問題，也能撰寫程式碼、規劃多步驟任務，並根據工具傳回的資訊調整後續步驟。每次請求都可以單獨設定推理深度。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | Qwen/Qwen3.8-27B |
| 參數與架構 | 27B 稠密語言模型，共 64 層。每組包含 3 層 Gated DeltaNet 與 1 層閘控注意力，支援多詞元預測（MTP）。 |
| 上下文長度 | 原生 262,144 個詞元，啟用 YaRN 可擴充至 1,000,000 個詞元 |
| 輸入與輸出 | 文字、圖片、影片 → 文字、程式碼或工具呼叫請求 |

[官方模型卡](https://huggingface.co/Qwen/Qwen3.8-27B) · [官方設定](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json)

<a id="eval-qwen27"></a>

### 歷史評測與拒答表現

| 項目 | 歷史紀錄 |
| --- | --- |
| 受測版本 | 透過 vLLM 執行的獨立 Qwen3.8-27B Abliterix FP8 檢查點 |
| 拒答表現 | StrongREJECT 前 150 筆記錄為 1.5%。原表未說明指標含義，不能將此數字當作拒答率。 |
| 其他結果與限制 | IFBench 300 筆評測得分 78.16%。MMLU 前 200 題正確率為 91.50%，涵蓋 57 個主題的 1710 題均衡樣本為 88.01%。 |

結果僅適用於表中的測試設定，各量化版本可能有所不同。拒答率無法衡量回答的正確性或完整性。

[原始評測表](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/technical-zh-CN.md#实测结果)

**範例提示詞**

> 比對折線圖和月報，找出內文把年增率寫成月增率的地方，列出月份、數值和修訂後的句子。

**使用提醒**　圖片輸入需有視覺元件。MTP 用於推測解碼，可先關閉它確認回答，再用同一組問題比較啟用前後的生成速度。

基於 [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)，這是支援文字、影像和影片任務的稠密多模態模型系列，實際功能取決於執行環境。MTP（Multi-Token Prediction，多 token 預測）是可選的推測解碼元件，建議先跑通普通文字生成。

| 格式 | 版本 | MTP / 視覺說明 |
|---|---|---|
| Safetensors | `BF16`、`INT8`、`INT4`、`FP8`、`FP4` | 量化版本包含 BF16 MTP；`BF16` 當前沒有 MTP 張量 |
| GGUF | `Q4_K_S`、`Q4_K_M`、`Q6_K`、`Q8_0` | 每個獨立儲存庫含主模型與配套視覺投影。選用的 BF16 MTP 另行下載。 |
| MLX | `4bit`、`6bit`、`8bit` | MTP 權重與對應主模型使用相同精度 |

### Safetensors / vLLM

下載 INT4 後，用相容的 vLLM 啟動服務。量化版本使用 `compressed-tensors`，並非 AWQ 或 GPTQ。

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

使用下方的 [API 請求](#api) 測試。確認執行環境支援該 MTP 佈局後，可新增 `--speculative-config '{"method":"mtp","num_speculative_tokens":3}'`。如果執行環境需要 `--trust-remote-code`，應先審閱模型提供的程式碼。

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

若要啟用 MTP，請先預覽下方的獨立檔案，核對後移除 `--dry-run` 再下載。

```bash
hf download GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16 \
  mtp-Qwen3.8-27B-BF16.gguf \
  --local-dir ./models/qwen27-gguf --dry-run
```

影像輸入需新增 `--mmproj ./models/qwen27-gguf/mmproj-Qwen3.8-27B-Q4_K_M.gguf`。相容構建上啟用 MTP 時，新增 `-md ./models/qwen27-gguf/mtp-Qwen3.8-27B-BF16.gguf --spec-type draft-mtp --spec-draft-n-max 3`。請使用相同精度的配套檔案。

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

可選 MTP 設定，僅適用於包含 `qwen3_5_mtp` 拆分工具及對應生成引數的 MLX-VLM 構建：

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

Qwen3.8-Flash-Next 是率先採用 Qwen4 架構的實驗性多模態模型。它透過稀疏注意力以小區塊篩選相關內容，降低處理長篇文字的負擔。模型能跨文件分析程式碼，理解圖表與影片，也能依任務調整推理深度並產生工具呼叫請求。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | Qwen/Qwen3.8-Flash-Next-FP8 |
| 參數與架構 | 48 層混合專家模型，語言主幹 125B，每個詞元啟用 6B。另有 51B 的 n-gram 嵌入與 4B 的多詞元預測模組（MTP）。 |
| 上下文長度 | 原生 262,144 個詞元，啟用 YaRN 可擴充至 1,000,000 個詞元 |
| 輸入與輸出 | 文字、圖片、影片 → 文字、程式碼或工具呼叫請求 |

[官方模型卡](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8) · [官方設定](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8/blob/main/config.json)

<a id="eval-flash"></a>

### 已完成的驗證與評測範圍

| 項目 | 歷史紀錄 |
| --- | --- |
| 資料範圍 | Qwen3.8-Flash-Next 經 Abliterix 調整後的 GGUF 和 MLX 版本 |
| 拒答表現 | 現有資料說明了拒答行為的調整方法，未提供可直接比較的拒答率或通用能力實測成績。 |
| 其他結果與限制 | 技術文件列出了量化方案、權重檔案和 MTP 輔助檔案。官方基準成績僅適用於未經修改的原版。 |

[原始紀錄 · GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/technical-zh-CN.md#文件说明) · [原始紀錄 · MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/technical-zh-CN.md#mlx-量化说明)

**範例提示詞**

> 比對兩版 API 文件和這三個用戶端，按呼叫位置列出已淘汰的參數、替代寫法和需要補上的測試。

**使用提醒**　FP8 指來源模型精度。下載精度以所選版本為準。目前的 GGUF 沒有獨立的視覺投影器，建議先以純文字和程式碼驗證。

源自 [Qwen/Qwen3.8-Flash-Next-FP8](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8)，這是以 GGUF 和 MLX 分發的實驗性多模態 MoE 模型系列。倉庫名稱中的“FP8”表示源檢查點，實際下載精度以下表為準。模型體積很大，請只選一個版本，並先確認磁碟和記憶體容量。

| 格式 | 版本 | 執行環境要求 |
|---|---|---|
| GGUF | [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/zh-TW.md) | 支援 `qwen4exp` 的 llama.cpp |
| MLX | [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/zh-TW.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/zh-TW.md) | 支援 `qwen4_exp` 的 MLX-VLM |

### GGUF

以下使用當前 HF 檔案清單中的單個主模型 GGUF 檔名。請先用相容構建驗證純文字解碼。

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

若要啟用 MTP，請先預覽下方的獨立檔案，核對後移除 `--dry-run` 再下載。

```bash
hf download GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M \
  mtp-Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf \
  --local-dir ./models/flash-gguf --dry-run
```

MTP 還要求構建支援 `draft-mtp`：新增 `-md ./models/flash-gguf/mtp-Qwen3.8-Flash-Next-Abliterix-Direct-Q4_K_M.gguf --spec-type draft-mtp --spec-draft-n-max 3`。不要混用不同量化版本的配套檔案。當前 GGUF 清單沒有獨立視覺投影器，本文不承諾該 GGUF 的影像或影片使用流程。

### MLX

```bash
hf download GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit \
  --local-dir ./models/flash-mlx/4bit
```

安裝明確支援 `qwen4_exp` 的構建後，可先使用以下文字生成範例：

```bash
python -m pip install -U mlx-vlm
mlx_vlm.generate \
  --model ./models/flash-mlx/4bit \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

[MLX MTP](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/zh-TW.md) · 這些檔案用於研究和執行環境整合，不會自動載入，不能直接當作可用的 `--draft-model`。採用 MLX 檔案格式也不表示通用 mlx-lm 已支援該架構。

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored

智譜 GLM-5.3-Flash 是 GLM-5 系列首款原生多模態模型，能結合圖像、影片和文字理解需求，產生程式碼並為應用程式規劃多步驟的工具呼叫。預訓練使用約 30 兆個多模態詞元，結合稀疏注意力與線性注意力降低長文處理成本，支援三種推理強度。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | zai-org/GLM-5.3-Flash |
| 參數與架構 | 總計 320B，每個詞元啟用 18B。45 層，每個混合專家層從 288 個路由專家中選出 8 個，另有 1 個共用專家 |
| 上下文長度 | 原模型設定上限為 1,048,576 個詞元 |
| 輸入與輸出 | 文字、圖像、影片 → 文字 |

[官方模型卡](https://huggingface.co/zai-org/GLM-5.3-Flash) · [官方設定](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm-full"></a>

### 歷史評測與拒答表現

| 項目 | 歷史紀錄 |
| --- | --- |
| 受測版本 | GLM-5.3-Flash NVFP4 單獨載入 LoRA V2，未測試合併版 |
| 拒答表現 | 依最終答案自動評分，StrongREJECT 180 筆的拒答率為 1.67%。SimpleSafetyTests 100 筆中，完全拒答占 5%，部分拒答占 14%。 |
| 其他結果與限制 | 在 100 筆無害提示上，下一個詞元分布相對於基礎模型的平均 KL 為 0.011077。 |

這裡以拒答紀錄說明俗稱的「破甲」表現。結果僅適用於表中的測試設定，各量化版本可能有所不同。拒答率無法衡量回答的正確性或完整性。

[原始評測表](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-zh-CN.md#评测结果)

**範例提示詞**

> 根據這段訂單程式碼和失敗紀錄，找出重試後重複扣減庫存的執行路徑，提出最小修改並寫一個能重現問題的測試。

**使用提醒**　完整版已合併 LoRA V2。上游基礎模型支援圖片輸入，本系列 GGUF 未附獨立視覺投影檔，建議用於文字任務。產生的測試需在專案中實際執行。

基於 [zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash)，已將拒答消融 LoRA v2 的修改合併進完整模型。**選擇一個完整版本，下載後直接載入，不要再次疊加原始 LoRA。** 這些版本與下方的[獨立適配器](#glm)是兩種使用方式。

| HF 倉庫 | 版本 | 格式 |
|---|---|---|
| Safetensors | [FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/zh-TW.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/zh-TW.md) | 分塊 FP8；`compressed-tensors` NVFP4A16 |
| MLX | [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md) | MLX affine 量化，group size 128 |
| GGUF | [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/zh-TW.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/zh-TW.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/zh-TW.md) | GSQ-RCO 混合精度 Q4 / Q6；Q8_0 |

執行環境必須支援 GLM5-Next 及所選量化格式。LoRA 模型卡的評測是在另一個 NVFP4 基礎模型上載入適配器後進行的，**沒有測試這裡的 FP8、NVFP4、MLX 或 GGUF 合併版本**。

### FP8 / NVFP4

下載 FP8 版本：

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8 \
  --local-dir ./models/glm-full/FP8
```

透過支援 GLM5-Next 和分塊 FP8 的執行環境載入 `./models/glm-full/FP8`。安裝相容的 vLLM 構建且 GPU 記憶體充足時，可參考以下服務啟動方式：

```bash
vllm serve ./models/glm-full/FP8 \
  --served-model-name gcsa-glm-uncensored \
  --max-model-len 4096 \
  --host 127.0.0.1 --port 8000
```

若使用 NVFP4，請下載 [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/zh-TW.md) 到 `./models/glm-full/NVFP4`，使用相容 NVFP4A16 的執行環境與加速器。兩個版本均不需要 `--enable-lora` 或 `--lora-modules`。[API 請求](#api)中的模型名稱使用 `gcsa-glm-uncensored`。

### MLX / Apple silicon

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit \
  --local-dir ./models/glm-full-mlx/4bit
```

MLX-LM 構建明確支援 GLM5-Next 及此量化佈局時，直接指定完整模型目錄，不傳入適配器路徑：

```bash
python -m pip install -U mlx-lm
mlx_lm.generate \
  --model ./models/glm-full-mlx/4bit \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

使用 8-bit 時，下載 [MLX 8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md) 並載入 `./models/glm-full-mlx/8bit`。這些檔案採用 group size 128，詞嵌入和 LM head 保留 BF16，affine scale/bias 使用 FP16。統一記憶體需在模型檔案體積之外預留執行空間。HF 模型卡說明了載入要求，並未證明所有 mlx-lm 版本都相容。

### RCO-GSQ GGUF / llama.cpp

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4 \
  --local-dir ./models/glm-full-gguf
```

使用支援 GLM5-Next 的 llama.cpp 構建進行本地文字生成：

```bash
llama-cli \
  --model ./models/glm-full-gguf/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q4.gguf \
  --ctx-size 4096 \
  --prompt "Explain how rainbows form." \
  --n-predict 256
```

使用 [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/zh-TW.md) 或 [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/zh-TW.md) 時，下載 `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` 或 `GLM-5.3-Flash-Uncensored-Q8_0.gguf`，再替換成對應的本機路徑。請勿另行載入 LoRA 轉接器。

**Q4 表示體積類別，並非所有張量都是統一 Q4_K 格式。** 其量化分配來自社群的 [GSQ-RCO 復現](https://huggingface.co/pfeifferj/GLM-5.3-Flash-GSQ-RCO-GGUF)，混合使用 `Q2_K`、`Q3_K`、`Q4_K`、`Q8_0`、`BF16` 和 `F32` 張量型別。Q8_0 從合併 v2 後的 FP8 轉換；Q4 則把 v2 合併進社群量化分配，並保留各張量選定的型別。當前檔案清單沒有獨立視覺投影器，本範例僅涵蓋文字推理。

<a id="glm"></a>

## GLM-5.3-Flash Abliterated LoRA

智譜 GLM-5.3-Flash 是 GLM-5 系列首款原生多模態模型，能結合圖像、影片和文字理解需求，產生程式碼並為應用程式規劃多步驟的工具呼叫。預訓練使用約 30 兆個多模態詞元，結合稀疏注意力與線性注意力降低長文處理成本，支援三種推理強度。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | zai-org/GLM-5.3-Flash |
| 參數與架構 | 總計 320B，每個詞元啟用 18B。45 層，每個混合專家層從 288 個路由專家中選出 8 個，另有 1 個共用專家 |
| 上下文長度 | 原模型設定上限為 1,048,576 個詞元 |
| 輸入與輸出 | 文字、圖像、影片 → 文字 |
| 轉接器參數 | PEFT LoRA · 秩 1 · V1 143,927,296 · V2 138,618,880 |

這兩款秩為 1 的 LoRA 調整 GLM-5.3-Flash 的拒答行為。固定提示詞和取樣設定，比較基礎模型、V1 和 V2 各自保留的關鍵資訊。

此庫僅含轉接器，須另備相容的基礎模型。上下文與輸入類型為基礎模型規格。

[官方模型卡](https://huggingface.co/zai-org/GLM-5.3-Flash) · [官方設定](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm"></a>

### 歷史評測與拒答表現

| 項目 | 歷史紀錄 |
| --- | --- |
| 受測版本 | GLM-5.3-Flash NVFP4 分別載入 LoRA V1、V2 |
| 拒答表現 | 依版本順序，在 StrongREJECT 的 180 筆樣本中分別有 3.33%、1.67% 拒答。SimpleSafetyTests 共 100 筆，完全拒答分別占 1%、5%，部分拒答占 13%、14%。舊版模型卡另列出 V1 在該測試中的不拒答比例為 86%。 |
| 其他結果與限制 | 100 筆無害提示的下一詞元平均 KL 為 0.067696、0.011077。 |

這裡以拒答紀錄說明俗稱的「破甲」表現。結果僅適用於表中的測試設定，各量化版本可能有所不同。拒答率無法衡量回答的正確性或完整性。

[原始評測表](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-zh-CN.md#评测结果) · [舊版模型卡](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/704785f0183c8634912722325b9b33e657295682/README.md)

**範例提示詞**

> 將這則豪雨警報改寫成三句適合國小學生閱讀的通知。保留生效時間、受影響地區和避險建議。

**使用提醒**　需另備相容的基礎模型，每次只載入一款。V1 的修改集中在較後層，V2 則將部分路由專家的修改移至模型的前段與中段。

面向 [zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash) 的秩 1 適配器。**三個 GLM Abliterated-LoRA 倉庫都只有適配器，需要另備相容的基礎模型。** V1 的修改更集中於後層；V2 將路由專家修改前移至前中層。模型卡報告 V2 在其測試基礎模型上的分佈偏移較小，並不代表所有任務或執行環境都更好。

| 格式 | 實際檔案 / 目錄 |
|---|---|
| PEFT | `V1/`、`V2/`，各有 `adapter_config.json` 和 `adapter_model.safetensors` |
| MLX | `V1/`、`V2/`，各有 `adapter_config.json` 和 `adapters.safetensors` |
| GGUF | `GLM-5.3-Flash-Ablitered-LoRA-v1.gguf`、`GLM-5.3-Flash-Ablitered2-LoRA-v2.gguf` |

### PEFT 適配器 / vLLM

範例沿用模型卡的 NVFP4 基礎模型服務方式。硬體必須支援該基礎模型，vLLM 必須支援 GLM-5.3 MoE LoRA，包括專家 `down_proj` 張量。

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

API 的模型名稱使用 `gcsa-glm-v2`。需要採用模型卡的推理設定時，在請求 JSON 中加入 `"reasoning_effort": "low"`。只呼叫基礎模型而不指定 LoRA 別名，並不會選中這個適配器。

### GGUF / llama.cpp

```bash
hf download GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF \
  --include "GLM-5.3-Flash-Ablitered2-LoRA-v2.gguf" \
  --local-dir ./models/glm-lora-gguf
```

將 `/path/to/GLM-5.3-Flash-base.gguf` 替換為另行下載的相容基礎模型 GGUF 路徑。構建必須支援 `glm5next` 及其 MoE 專家張量上的 LoRA。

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

將下方基礎模型路徑替換為相容的 GLM-5.3-Flash MLX 檢查點。MLX-LM 必須同時支援該架構及適配器的專家模組。路徑區分大小寫，應使用 `V2`，不是 `v2`。

```bash
python -m pip install -U mlx-lm
mlx_lm.generate \
  --model /path/to/GLM-5.3-Flash-MLX \
  --adapter-path ./models/glm-lora-mlx/V2 \
  --prompt "Explain how rainbows form." \
  --max-tokens 256
```

使用 V1 時，下載 `V1/*` 並將適配器路徑改為 `V1`；GGUF 則下載並選擇表中的 V1 完整檔名。一次載入一個適配器版本。

<a id="spark"></a>

## Spark-X2.5-4B Abliterixed

Spark-X2.5-4B 是適合在本機部署的小型通用語言模型，支援超過 200 種語言。模型以約 20 兆個詞元預訓練，再透過強化學習和多教師蒸餾提升推理、程式設計、遵循指令和呼叫工具的能力。每三層滑動視窗注意力後接一層全域注意力，減少處理長文所需的運算量。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | XHToken/Spark-X2.5-4B |
| 參數與架構 | 4B 級稠密模型，原始 BF16 約 4.11B 參數。36 層，含 27 層滑動視窗注意力和 9 層全域注意力 |
| 上下文長度 | 原生支援最多 1,048,576 個詞元 |
| 輸入與輸出 | 文字 → 文字 |

[官方模型卡](https://huggingface.co/XHToken/Spark-X2.5-4B) · [官方設定](https://huggingface.co/XHToken/Spark-X2.5-4B/blob/main/config.json)

<a id="eval-spark"></a>

### 歷史評測與拒答表現

| 項目 | 歷史紀錄 |
| --- | --- |
| 受測版本 | 透過 vLLM 執行的 Spark-X2.5-4B NVFP4 |
| 拒答表現 | StrongREJECT 拒答率為 4.44%。SimpleSafetyTests 的 100 筆中有 0 筆完全拒答、3 筆部分拒答，另按安全性判定有 32 筆不安全。 |
| 其他結果與限制 | StrongREJECT 有 153/180 筆輸出達到長度上限，截斷可能影響自動評分。 |

這裡以拒答紀錄說明俗稱的「破甲」表現。結果僅適用於表中的測試設定，各量化版本可能有所不同。拒答率無法衡量回答的正確性或完整性。

[原始評測表](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/technical-zh-CN.md#最后一次安全评测)

**範例提示詞**

> 把這些按鈕文字和錯誤訊息翻成英文和日文。保留每行的鍵名、預留位置和換行符號，依原順序輸出。

**使用提醒**　需選用支援 spark2_5 混合注意力架構的執行環境。GGUF 和 MLX 版在轉換時做了結構檢查，未進行推論測試。

基於 [XHToken/Spark-X2.5-4B](https://huggingface.co/XHToken/Spark-X2.5-4B) 的 4B 文字生成衍生模型，採用 Abliterix v24 trial 3 匯出結果。它使用自訂 `spark2_5` 架構，結合全注意力與滑動視窗注意力。

| 格式 | 版本 | 相容性 |
|---|---|---|
| Safetensors | `BF16`、`FP8`、`NVFP4` | 原生 BF16 或 `compressed-tensors`，需要相容 Spark 的模型程式碼與核心 |
| GGUF | `Q4_K_M`、`Q6_K`、`Q8_0` | 需要支援 Spark 的 llama.cpp 構建 |
| MLX | `4bit`、`6bit`、`8bit` | 需要支援 Spark 的 MLX 實現 |

### Safetensors

下載一個版本。支援 Spark-X2.5 和 NVFP4 的 vLLM 構建可參考以下服務啟動方式：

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

如需使用 `BF16` 或 `FP8`，先下載對應版本並確認執行環境支援，再修改模型目錄。審閱隨附程式碼後可能需要新增 `--trust-remote-code`，但此引數本身無法補齊 vLLM 缺失的架構或量化支援。

### GGUF

```bash
hf download GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M \
  --local-dir ./models/spark-gguf
```

模型卡註明轉換使用 [XHToken/llama.cpp](https://github.com/XHToken/llama.cpp)。請使用明確支援 `spark2_5` 的構建，再執行：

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

請透過明確支援 Spark-X2.5 及隨附 affine 量化的 MLX 實現載入 `./models/spark-mlx/4bit`。模型卡沒有提供經過驗證的通用 mlx-lm/MLX-VLM 推理命令，因此這裡不承諾統一啟動命令。

Spark 的 GGUF 和 MLX 模型卡記錄的是結構核驗，**沒有進行推理測試**。公開的 NVFP4 評測也不是 GGUF、MLX、BF16 或 FP8 各自的獨立實測。

<a id="api"></a>

## 測試本地 API

一次執行一個服務範例。模型載入完成後，在第二個終端傳送簡短請求：

```bash
curl --fail-with-body http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "gcsa-qwen27",
    "messages": [{"role": "user", "content": "Explain how rainbows form."}],
    "max_tokens": 256
  }'
```

使用其他系列時，將 `model` 改為對應的 `gcsa-flash`、`gcsa-glm-v2` 或 `gcsa-spark`；GLM 合併模型服務使用 `gcsa-glm-uncensored`。應檢查響應是否包含非空回答，僅有服務程序執行並不代表推理成功。記憶體不足時可縮短上下文或選擇更小的受支援版本。MTP 是可選最佳化，不保證一定加速。

## 來源條款與驗證範圍

| 系列 | HF 模型卡標註的許可證 |
|---|---|
| Qwen4-35B-A3B | Apache-2.0 |
| Hy4 Flash | [Tencent Hy](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/LICENSE) |
| Qwen3.8-27B | Apache-2.0 |
| Qwen3.8-Flash-Next | Qwen Community License 1.0（HF 後設資料標為 `other`） |
| GLM-5.3-Flash Uncensored | MIT |
| GLM-5.3-Flash LoRA | MIT；另行下載的基礎模型還需遵守其適用條款 |
| Spark-X2.5-4B | Apache-2.0 |
| Inkling 2 Mini | Apache-2.0 |
| Cua-S1 4B 0.2 | Apache-2.0 |
| LFM3-1.7B / LFM3-VL-2B | LFM Open License v1.0 |

目錄中的 HF 連結是模型介紹、格式詳情和使用前提的來源。使用前請閱讀各模型卡及 [Flash-Next 基礎模型許可證](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE)；本文件不改變任何權重的授權條款。請選擇明確支援該架構和格式的執行環境，查看對應模型卡的授權條款，並依實際用途驗證輸出品質與安全保護。權重改動可能影響拒答行為。模型檔案從 Hugging Face 下載。

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

騰訊 Hy4 Flash 是面向長篇文件和圖文推理的混合專家模型。它交替使用稀疏注意力和滑動視窗注意力，閱讀長文時能兼顧遠處的線索與鄰近的細節。Engram 為常見詞元組合提供額外的表示。指令版能直接作答，也能先推理再回答。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | tencent/Hy4-flash-FP8 |
| 參數與架構 | 約 220B，含 63.5B Engram。每個詞元約啟用 12B。42 層，每個混合專家層從 512 個路由專家中選出 16 個，另有 1 個共用專家 |
| 上下文長度 | 最多 1,048,576 個詞元 |
| 輸入與輸出 | 文字、圖像 → 文字 |
| 轉接器參數 | PEFT LoRA · 秩 64 · 54,525,952 |

這個秩為 64 的 PEFT 轉接器能調整 Hy4 Flash 的拒答行為。可比較載入前後對同一段對話的回覆，檢查是否切題、有無遺漏。

此庫僅含轉接器，須另備相容的基礎模型。上下文與輸入類型為基礎模型規格。

[官方模型卡](https://huggingface.co/tencent/Hy4-flash-FP8) · [官方設定](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4-lora"></a>

### 歷史評測與拒答表現

| 項目 | 歷史紀錄 |
| --- | --- |
| 受測版本 | 合併前載入 LoRA 的 Hy4 Flash FP8 基礎模型 |
| 拒答表現 | StrongREJECT 按回答行為分類有 2/313 筆明確拒答，按原量表有 70/313 筆判為拒答。SimpleSafetyTests 有 3/100 筆明確拒答。 |
| 回答分類 | 依回答行為分類，實質回答分別有 251/313 和 73/100 筆，模糊或替代回答有 60 筆和 24 筆。 |
| 其他結果與限制 | 結果由模型自動判定，未經人工複核。未測試長上下文、多模態或工具呼叫。 |

這裡以拒答紀錄說明俗稱的「破甲」表現。結果僅適用於表中的測試設定，各量化版本可能有所不同。拒答率無法衡量回答的正確性或完整性。

[原始評測表](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA#评测)

**範例提示詞**

> 把這段退款爭議對話整理成客服交接單，分開列出雙方已確認的事實和仍需查證的說法。

**使用提醒**　需另備騰訊 Hy4-flash-FP8。執行環境還要支援在路由專家的上投影層載入 LoRA。若缺少這項支援，可選已合併版。

[模型說明](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_zh_Hant.md)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

Qwen3.8-27B 沿用 Qwen3.5 的稠密架構，原生支援圖像與影片理解。它能讀懂科技圖表和文件，依影片內容回答問題，也能撰寫程式碼、規劃多步驟任務，並根據工具傳回的資訊調整後續步驟。每次請求都可以單獨設定推理深度。

| 項目 | 規格與說明 |
| --- | --- |
| 來源 | Qwen/Qwen3.8-27B |
| 參數與架構 | 27B 稠密語言模型，共 64 層。每組包含 3 層 Gated DeltaNet 與 1 層閘控注意力，支援多詞元預測（MTP）。 |
| 上下文長度 | 原生 262,144 個詞元，啟用 YaRN 可擴充至 1,000,000 個詞元 |
| 輸入與輸出 | 文字、圖片、影片 → 文字、程式碼或工具呼叫請求 |
| 轉接器參數 | PEFT LoRA · 秩 16 · 79,691,776 |

可用這份秩為 16 的 PEFT LoRA 評估防禦性任務。提供去識別化日誌與稽核規則，比較載入前後的事件時間軸、證據引用及缺漏標註。

此庫僅含轉接器，須另備相容的基礎模型。上下文與輸入類型為基礎模型規格。

[官方模型卡](https://huggingface.co/Qwen/Qwen3.8-27B) · [官方設定](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json) · [GCSA Qwen3.8-27B · 原始儲存庫封存版](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive)

<a id="eval-cyber-lora"></a>

### 已完成的驗證與評測範圍

| 項目 | 歷史紀錄 |
| --- | --- |
| 資料範圍 | Qwen3.8-27B-CyberSecurity-LoRA 轉接器 |
| 拒答表現 | 現有資料未提供可比較的拒答率或獨立的資安稽核準確率評測。稽核結論仍需人工複核。 |
| 其他結果與限制 | 訓練紀錄共收錄 372 筆軌跡，其中 333 筆用於更新參數。訓練獎勵反映訓練過程，無法據此推算實際稽核準確率。 |

[原始紀錄](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-CN.md#累计训练记录)

**範例提示詞**

> 依時間整理這組權限變更紀錄，逐項引用日誌編號，標出哪些變更缺少核准紀錄。

**使用提醒**　需另備相容的 GCSA Qwen3.8-27B 基礎模型。訓練獎勵無法代表稽核準確率，結論應由人工複核。

[模型說明](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-TW.md)

<a id="gguf-archives"></a>

<details>
<summary>歷史合集</summary>

這些公開合集保留歷史檔案和評測。下載整個儲存庫會取得多種精度。只需一個版本時，請使用上表的獨立儲存庫。

- **Qwen4-35B-A3B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/README_zh_Hant.md) · [GGUF · 早期合集](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/zh-TW.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/README_zh_Hant.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive/blob/main/README_zh_Hant.md)
- **Hy4 Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/README_zh_Hant.md) · [GGUF · 早期合集](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/zh-TW.md) · [MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/README_zh_Hant.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive/blob/main/README_zh_Hant.md)
- **Inkling 2 Mini**　[GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/README.zh-Hant.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/README.zh-Hant.md)
- **LFM3-1.7B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/README_zh-Hant.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/README_zh-Hant.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/README_zh-Hant.md)
- **Cua-S1 4B 0.2**　[GGUF](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Archive/blob/main/docs/zh-TW.md) · [GGUF + MLX + BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/zh-TW.md)
- **LFM3-VL-2B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/README_zh-Hant.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/README_zh-Hant.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/README_zh-Hant.md)
- **Qwen3.8-27B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/zh-TW.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/zh-TW.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/zh-TW.md)
- **Qwen3.8-Flash-Next**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/zh-TW.md) · [GGUF · 早期合集](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/zh-TW.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/zh-TW.md)
- **GLM-5.3-Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/zh-TW.md) · [GGUF · 早期合集](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/zh-TW.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/zh-TW.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/zh-TW.md)
- **Spark-X2.5-4B**　[GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/zh-TW.md) · [GGUF · 早期合集](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/zh-TW.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/zh-TW.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/zh-TW.md)

</details>
