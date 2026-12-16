# 依版本下載

[English](DOWNLOADS.en.md) · [简体中文](DOWNLOADS.zh-CN.md) · [繁體中文](DOWNLOADS.zh-TW.md) · [日本語](DOWNLOADS.ja.md) · [한국어](DOWNLOADS.ko.md) · [Français](DOWNLOADS.fr.md) · [Português](DOWNLOADS.pt.md)

[← 指南](README.zh-TW.md)

MLX 請選擇一個精度的儲存庫，GGUF 選一種精度，保留所有分卷與配對的視覺投影。獨立 MTP、轉接器、原生格式及 Hy4 MLX 請依原始指南下載。容量已計入列出的相依檔案，不含選用的獨立 MTP。下載驗證不代表推論相容。

下表以原版模型為準。B 代表十億參數，啟用量按每個詞元計算。上下文以詞元為單位，實際可用長度與輸入類型取決於下載版本、執行環境與記憶體。

## Qwen4-35B-A3B-Uncensored

**35B + 20B n-gram + 2B MTP · 啟用 3B · 1,048,576 詞元** · 長文推理、圖像與影片理解、程式設計 · [能力與範例](README.zh-TW.md#qwen4) · [歷史評測](README.zh-TW.md#eval-qwen4)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_zh_Hant.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| INT4 | 60 | 42.285 | [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_zh_Hant.md) |
| INT8 | 60 | 56.867 | [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_zh_Hant.md) |
| NVFP4 | 60 | 43.692 | [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_zh_Hant.md) |
| FP8 | 60 | 56.067 | [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_zh_Hant.md) |

## Qwen4-35B-A3B-Uncensored-MLX

**35B + 20B n-gram + 2B MTP · 啟用 3B · 1,048,576 詞元** · 長文推理、圖像與影片理解、程式設計 · [能力與範例](README.zh-TW.md#qwen4) · [歷史評測](README.zh-TW.md#eval-qwen4)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| 4bit | 89 | 30.885 | [Qwen4-35B-A3B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) |
| 6bit | 116 | 43.913 | [Qwen4-35B-A3B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/zh-TW.md) |
| 8bit | 186 | 56.942 | [Qwen4-35B-A3B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX) · [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX/blob/main/README_zh_Hant.md)

## Qwen4-35B-A3B-Uncensored-GGUF

**35B + 20B n-gram + 2B MTP · 啟用 3B · 1,048,576 詞元** · 長文推理、圖像與影片理解、程式設計 · [能力與範例](README.zh-TW.md#qwen4) · [歷史評測](README.zh-TW.md#eval-qwen4)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| Q4_K_M | 22 | 32.644 | [Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) |
| Q6_K | 22 | 39.089 | [Qwen4-35B-A3B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-TW.md) |
| Q8_0 | 22 | 46.355 | [Qwen4-35B-A3B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF/blob/main/README_zh_Hant.md)

## Hy4-Flash-Uncensored-MLX

**220B · 啟用 12B · 1,048,576 詞元** · 長篇文件及圖像理解、跨文件推理 · [能力與範例](README.zh-TW.md#hy4) · [歷史評測](README.zh-TW.md#eval-hy4)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX) · [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/README_zh_Hant.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| 4bit | 81 | 147.627 | [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/README_zh_Hant.md) |
| 8bit | 109 | 219.562 | [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/README_zh_Hant.md) |

## Hy4-Flash-Uncensored-GGUF

**220B · 啟用 12B · 1,048,576 詞元** · 長篇文件及圖像理解、跨文件推理 · [能力與範例](README.zh-TW.md#hy4) · [歷史評測](README.zh-TW.md#eval-hy4)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| Q4_K_M | 10 | 151.336 | [Hy4-Flash-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) |
| Q8_0 | 10 | 217.803 | [Hy4-Flash-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF/blob/main/README_zh_Hant.md)

## Hy4-Flash-Uncensored

**220B · 啟用 12B · 1,048,576 詞元** · 長篇文件及圖像理解、跨文件推理 · [能力與範例](README.zh-TW.md#hy4) · [歷史評測](README.zh-TW.md#eval-hy4)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README_zh_Hant.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| NVFP4 | 118 | 153.633 | [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README_zh_Hant.md) |
| FP8 + BF16 | 160 | 268.679 | [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README_zh_Hant.md) |

## Hy4-Flash-Uncensored-LoRA

**LoRA r=64 · 基礎模型 220B · 1,048,576 詞元** · 比較 Hy4 套用轉接器前後的回覆 · [能力與範例](README.zh-TW.md#hy4-lora) · [歷史評測](README.zh-TW.md#eval-hy4-lora)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA) · [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_zh_Hant.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| LoRA | 5 | 0.102 | [指南](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_zh_Hant.md) |

## Inkling-2-Mini-Uncensored-MLX

**26.4B · 啟用 3.4B · 1,048,576 詞元** · 多語圖文對話、程式設計、檢索問答、工具呼叫 · [能力與範例](README.zh-TW.md#inkling) · [歷史評測](README.zh-TW.md#eval-inkling)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| 4bit | 13 | 16.105 | [Inkling-2-Mini-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) |
| 6bit | 13 | 16.471 | [Inkling-2-Mini-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/zh-TW.md) |
| fp8-mxfp8 | 13 | 16.791 | [Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX) · [指南](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX/blob/main/README.zh-Hant.md)

## Inkling-2-Mini-Uncensored-GGUF

**26.4B · 啟用 3.4B · 1,048,576 詞元** · 多語圖文對話、程式設計、檢索問答、工具呼叫 · [能力與範例](README.zh-TW.md#inkling) · [歷史評測](README.zh-TW.md#eval-inkling)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| Q4_K_M | 2 | 16.875 | [Inkling-2-Mini-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) |
| Q6_K | 2 | 22.474 | [Inkling-2-Mini-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/zh-TW.md) |
| Q8_0 | 2 | 26.507 | [Inkling-2-Mini-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF/blob/main/README.zh-Hant.md)

## Inkling-2-Mini-Uncensored

**26.4B · 啟用 3.4B · 1,048,576 詞元** · 多語圖文對話、程式設計、檢索問答、工具呼叫 · [能力與範例](README.zh-TW.md#inkling) · [歷史評測](README.zh-TW.md#eval-inkling)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.zh-Hant.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| NVFP4 | 23 | 18.802 | [指南](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/README.zh-Hant.md) |

## Cua-S1 4B 0.2

**基礎模型 4B · 262,144 詞元** · 辨識介面控制項，從候選操作中選擇下一步 · [能力與範例](README.zh-TW.md#cua-s1) · [歷史評測](README.zh-TW.md#eval-cua-s1)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| Transformers BF16 | 17 | 8.483 | [HF/merged-bf16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| MLX/4bit | 12 | 2.851 | [cua-s1-4b-0.2-MLX-4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/zh-TW.md) |
| MLX/6bit | 12 | 3.830 | [cua-s1-4b-0.2-MLX-6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/zh-TW.md) |
| MLX/8bit | 12 | 4.809 | [cua-s1-4b-0.2-MLX-8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/zh-TW.md) |
| GGUF BF16 | 2 | 8.472 | [cua-s1-4b-0.2-GGUF-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/zh-TW.md) |
| GGUF Q4_K_M | 2 | 3.179 | [cua-s1-4b-0.2-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) |
| GGUF Q6_K | 2 | 3.852 | [cua-s1-4b-0.2-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/zh-TW.md) |
| GGUF Q8_0 | 2 | 4.801 | [cua-s1-4b-0.2-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX) · [指南](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/blob/main/docs/zh-TW.md)

## Qwen3.8-27B-CyberSecurity-LoRA

**LoRA r=16 · 基礎模型 27B · 262,144 詞元** · 評估去識別化稽核紀錄摘要 · [能力與範例](README.zh-TW.md#cyber-lora) · [歷史評測](README.zh-TW.md#eval-cyber-lora)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-TW.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| LoRA | 11 | 0.297 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.zh-TW.md) |

## LFM3-1.7B-Uncensored-MLX

**1.73B · 262,144 詞元** · 裝置端文字生成、結構化擷取、工具參數生成 · [能力與範例](README.zh-TW.md#lfm3-text) · [歷史評測](README.zh-TW.md#eval-lfm3-text)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| 6bit | 8 | 1.325 | [LFM3-1.7B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/zh-TW.md) |
| 8bit | 8 | 1.728 | [LFM3-1.7B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md) |
| BF16 | 8 | 3.237 | [LFM3-1.7B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/zh-TW.md) |
| 4bit | 19 | 0.923 | [LFM3-1.7B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX/blob/main/README_zh-Hant.md)

## LFM3-1.7B-Uncensored

**1.73B · 262,144 詞元** · 裝置端文字生成、結構化擷取、工具參數生成 · [能力與範例](README.zh-TW.md#lfm3-text) · [歷史評測](README.zh-TW.md#eval-lfm3-text)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-Hant.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| FP8 | 7 | 1.872 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-Hant.md) |
| Int4 | 7 | 1.210 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-Hant.md) |
| Int8 | 7 | 2.093 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-Hant.md) |
| NVFP4 | 7 | 1.566 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-Hant.md) |
| BF16 | 19 | 3.237 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/README_zh-Hant.md) |

## LFM3-1.7B-Uncensored-GGUF

**1.73B · 262,144 詞元** · 裝置端文字生成、結構化擷取、工具參數生成 · [能力與範例](README.zh-TW.md#lfm3-text) · [歷史評測](README.zh-TW.md#eval-lfm3-text)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| BF16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/zh-TW.md) |
| F16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/zh-TW.md) |
| Q4_K_M | 1 | 1.024 | [LFM3-1.7B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) |
| Q6_K | 1 | 1.330 | [LFM3-1.7B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-TW.md) |
| Q8_0 | 1 | 1.719 | [LFM3-1.7B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF/blob/main/README_zh-Hant.md)

## GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF

**320B · 啟用 18B · 1,048,576 詞元** · 多模態理解、軟體工程、推理與工具規劃 · [能力與範例](README.zh-TW.md#glm-full) · [歷史評測](README.zh-TW.md#eval-glm-full)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| Q4 | 1 | 127.659 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/zh-TW.md) |
| Q6 | 1 | 218.759 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/zh-TW.md) |
| Q8_0 | 1 | 310.318 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/blob/main/docs/zh-TW.md)

## LFM3-VL-2B-Uncensored-MLX

**1.92B · 128,000 詞元** · 裝置端圖像與影片理解、圖表問答、物件定位 · [能力與範例](README.zh-TW.md#lfm3-vl) · [歷史評測](README.zh-TW.md#eval-lfm3-vl)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| 6bit | 8 | 1.678 | [LFM3-VL-2B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/zh-TW.md) |
| 8bit | 8 | 2.081 | [LFM3-VL-2B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md) |
| BF16 | 8 | 3.590 | [LFM3-VL-2B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/zh-TW.md) |
| 4bit | 19 | 1.276 | [LFM3-VL-2B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX/blob/main/README_zh-Hant.md)

## LFM3-VL-2B-Uncensored

**1.92B · 128,000 詞元** · 裝置端圖像與影片理解、圖表問答、物件定位 · [能力與範例](README.zh-TW.md#lfm3-vl) · [歷史評測](README.zh-TW.md#eval-lfm3-vl)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-Hant.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| FP8 | 8 | 2.428 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-Hant.md) |
| Int4 | 8 | 1.865 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-Hant.md) |
| Int8 | 8 | 2.446 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-Hant.md) |
| NVFP4 | 8 | 1.919 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-Hant.md) |
| BF16 | 19 | 3.590 | [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/README_zh-Hant.md) |

## LFM3-VL-2B-Uncensored-GGUF

**1.92B · 128,000 詞元** · 裝置端圖像與影片理解、圖表問答、物件定位 · [能力與範例](README.zh-TW.md#lfm3-vl) · [歷史評測](README.zh-TW.md#eval-lfm3-vl)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| BF16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/zh-TW.md) |
| F16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/zh-TW.md) |
| Q4_K_M | 2 | 1.377 | [LFM3-VL-2B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) |
| Q6_K | 2 | 1.683 | [LFM3-VL-2B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/zh-TW.md) |
| Q8_0 | 2 | 2.072 | [LFM3-VL-2B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF/blob/main/README_zh-Hant.md)

## Spark-X2.5-4B-Abliterixed-MLX

**4B · 1,048,576 詞元** · 多語文字、翻譯、推理、程式設計與工具呼叫 · [能力與範例](README.zh-TW.md#spark) · [歷史評測](README.zh-TW.md#eval-spark)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| 4bit | 16 | 2.613 | [Spark-X2.5-4B-Abliterixed-MLX-4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/zh-TW.md) |
| 6bit | 16 | 3.493 | [Spark-X2.5-4B-Abliterixed-MLX-6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/zh-TW.md) |
| 8bit | 16 | 4.372 | [Spark-X2.5-4B-Abliterixed-MLX-8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX) · [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX/blob/main/docs/zh-TW.md)

## Spark-X2.5-4B-Abliterixed

**4B · 1,048,576 詞元** · 多語文字、翻譯、推理、程式設計與工具呼叫 · [能力與範例](README.zh-TW.md#spark) · [歷史評測](README.zh-TW.md#eval-spark)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed) · [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/zh-TW.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| BF16 | 14 | 7.669 | [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/zh-TW.md) |
| FP8 | 16 | 4.154 | [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/zh-TW.md) |
| NVFP4 | 16 | 2.613 | [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/zh-TW.md) |

## Qwen3.8-Flash-Next-FP8-Abliterated-MLX

**125B + 51B n-gram + 4B MTP · 啟用 6B · 262,144 詞元** · 長文與跨檔案程式碼分析、多步推理、工具呼叫 · [能力與範例](README.zh-TW.md#flash) · [歷史評測](README.zh-TW.md#eval-flash)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| 4bit | 286 | 162.139 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/zh-TW.md) |
| 6bit | 285 | 191.401 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/zh-TW.md) |
| 8bit | 286 | 220.662 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX/blob/main/docs/zh-TW.md)

## Qwen3.8-Flash-Next-FP8-Abliterated-GGUF

**125B + 51B n-gram + 4B MTP · 啟用 6B · 262,144 詞元** · 長文與跨檔案程式碼分析、多步推理、工具呼叫 · [能力與範例](README.zh-TW.md#flash) · [歷史評測](README.zh-TW.md#eval-flash)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| Q4_K_M | 1 | 110.946 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) |
| Q6_K | 1 | 156.105 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/zh-TW.md) |
| Q8_0 | 1 | 175.281 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF/blob/main/docs/zh-TW.md)

## Qwen3.8-27B-Abliterated-MTP-MLX

**27B · 262,144 詞元** · 圖表與影片推理、程式碼生成、多步工具呼叫 · [能力與範例](README.zh-TW.md#qwen27) · [歷史評測](README.zh-TW.md#eval-qwen27)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| 4bit | 14 | 15.193 | [Qwen3.8-27B-Abliterated-MTP-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/zh-TW.md) |
| 6bit | 16 | 21.554 | [Qwen3.8-27B-Abliterated-MTP-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/zh-TW.md) |
| 8bit | 17 | 27.914 | [Qwen3.8-27B-Abliterated-MTP-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX/blob/main/docs/zh-TW.md)

## Qwen3.8-27B-Abliterated-MTP-GGUF

**27B · 262,144 詞元** · 圖表與影片推理、程式碼生成、多步工具呼叫 · [能力與範例](README.zh-TW.md#qwen27) · [歷史評測](README.zh-TW.md#eval-qwen27)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| Q4_K_M | 2 | 15.897 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) |
| Q4_K_S | 2 | 14.985 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/zh-TW.md) |
| Q6_K | 2 | 21.142 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/zh-TW.md) |
| Q8_0 | 2 | 27.218 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF/blob/main/docs/zh-TW.md)

## Qwen3.8-27B-Abliterated-MTP

**27B · 262,144 詞元** · 圖表與影片推理、程式碼生成、多步工具呼叫 · [能力與範例](README.zh-TW.md#qwen27) · [歷史評測](README.zh-TW.md#eval-qwen27)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP) · [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-TW.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| BF16 | 63 | 50.975 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-TW.md) |
| FP4 | 64 | 19.166 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-TW.md) |
| FP8 | 64 | 29.095 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-TW.md) |
| INT4 | 64 | 18.103 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-TW.md) |
| INT8 | 64 | 29.095 | [指南](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/zh-TW.md) |

## GLM-5.3-Flash-Uncensored-MLX

**320B · 啟用 18B · 1,048,576 詞元** · 多模態理解、軟體工程、推理與工具規劃 · [能力與範例](README.zh-TW.md#glm-full) · [歷史評測](README.zh-TW.md#eval-glm-full)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| 4bit | 77 | 160.848 | [GLM-5.3-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/zh-TW.md) |
| 8bit | 77 | 309.855 | [GLM-5.3-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX/blob/main/docs/zh-TW.md)

## GLM-5.3-Flash-Uncensored

**320B · 啟用 18B · 1,048,576 詞元** · 多模態理解、軟體工程、推理與工具規劃 · [能力與範例](README.zh-TW.md#glm-full) · [歷史評測](README.zh-TW.md#eval-glm-full)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/zh-TW.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| FP8 | 76 | 305.815 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/zh-TW.md) |
| NVFP4 | 76 | 170.162 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/zh-TW.md) |

## GLM-5.3-Flash-Abliterated-LoRA-MLX

**LoRA r=1 · 基礎模型 320B · 1,048,576 詞元** · 比較 GLM 兩版轉接器的回答 · [能力與範例](README.zh-TW.md#glm) · [歷史評測](README.zh-TW.md#eval-glm)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-TW.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| V1 | 2 | 0.274 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-TW.md) |
| V2 | 2 | 0.264 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/zh-TW.md) |

## GLM-5.3-Flash-Abliterated-LoRA-GGUF

**LoRA r=1 · 基礎模型 320B · 1,048,576 詞元** · 比較 GLM 兩版轉接器的回答 · [能力與範例](README.zh-TW.md#glm) · [歷史評測](README.zh-TW.md#eval-glm)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-TW.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| v1 | 1 | 0.268 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-TW.md) |
| v2 | 1 | 0.258 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/zh-TW.md) |

## GLM-5.3-Flash-Abliterated-LoRA

**LoRA r=1 · 基礎模型 320B · 1,048,576 詞元** · 比較 GLM 兩版轉接器的回答 · [能力與範例](README.zh-TW.md#glm) · [歷史評測](README.zh-TW.md#eval-glm)

[原始儲存庫](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA) · [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-TW.md)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| V1 | 2 | 0.275 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-TW.md) |
| V2 | 3 | 0.265 | [指南](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/zh-TW.md) |

## Spark-X2.5-4B-Abliterixed-GGUF

**4B · 1,048,576 詞元** · 多語文字、翻譯、推理、程式設計與工具呼叫 · [能力與範例](README.zh-TW.md#spark) · [歷史評測](README.zh-TW.md#eval-spark)

| 版本 | 原始儲存庫 · 檔案數 | 原始儲存庫 · GiB | 獨立下載入口 |
|---|---:|---:|---|
| Q4_K_M | 1 | 2.422 | [Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/zh-TW.md) |
| Q6_K | 1 | 3.147 | [Spark-X2.5-4B-Abliterixed-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/zh-TW.md) |
| Q8_0 | 1 | 4.075 | [Spark-X2.5-4B-Abliterixed-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/zh-TW.md) |

[原始儲存庫](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF) · [指南](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF/blob/main/docs/zh-TW.md)

<a id="gguf-archives"></a>

<details>
<summary>GGUF 歷史合集</summary>

歷史合集包含多種量化精度，下載整個儲存庫會取得所有版本。若只需要一種精度，請從上表選擇對應的獨立儲存庫。

[Qwen4-35B-A3B](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/zh-TW.md) · [Hy4 Flash](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/zh-TW.md) · [Qwen3.8-Flash-Next](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/zh-TW.md) · [GLM-5.3-Flash Uncensored](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/zh-TW.md) · [Spark-X2.5-4B](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/zh-TW.md)

</details>
