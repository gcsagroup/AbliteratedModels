# バージョン別ダウンロード

[English](DOWNLOADS.en.md) · [简体中文](DOWNLOADS.zh-CN.md) · [繁體中文](DOWNLOADS.zh-TW.md) · [日本語](DOWNLOADS.ja.md) · [한국어](DOWNLOADS.ko.md) · [Français](DOWNLOADS.fr.md) · [Português](DOWNLOADS.pt.md)

[← ガイド](README.ja.md)

必要な精度を一つ選んでください。ファイル数と容量はモデルと依存ファイルの概算で、説明文、マニフェスト、別配布の任意の MTP は含みません。GGUF は全分割ファイルと対応する視覚プロジェクターを保存してください。LoRA には対応するベースモデルが必要です。ダウンロード確認だけでは推論の互換性は保証できません。 [オプションの MTP 部品](#mtp)

表は元のモデルの仕様です。1B は 10 億パラメータで、活性化数は 1 トークンあたりの値です。実際に扱えるトークン数と入力形式は、ファイル、実行環境、メモリによって異なります。

<a id="qwen4-35b-a3b-uncensored"></a>

## Qwen4-35B-A3B · Safetensors

**35B + 20B n-gram + 2B MTP · 活性化 3B · 1,048,576 トークン** · 長文推論、画像・動画理解、コーディング · [用途と入力例](README.ja.md#qwen4) · [評価記録](README.ja.md#eval-qwen4)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| INT4 | 51 | 42.285 | [Qwen4-35B-A3B-Uncensored-INT4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT4/blob/main/docs/ja.md) |
| INT8 | 51 | 56.867 | [Qwen4-35B-A3B-Uncensored-INT8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT8/blob/main/docs/ja.md) |
| NVFP4 | 51 | 43.692 | [Qwen4-35B-A3B-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-NVFP4/blob/main/docs/ja.md) |
| FP8 | 51 | 56.067 | [Qwen4-35B-A3B-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-FP8/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive/blob/main/docs/ja.md)

<a id="qwen4-35b-a3b-uncensored-mlx"></a>

## Qwen4-35B-A3B · MLX

**35B + 20B n-gram + 2B MTP · 活性化 3B · 1,048,576 トークン** · 長文推論、画像・動画理解、コーディング · [用途と入力例](README.ja.md#qwen4) · [評価記録](README.ja.md#eval-qwen4)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 85 | 30.885 | [Qwen4-35B-A3B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ja.md) |
| 6bit | 112 | 43.913 | [Qwen4-35B-A3B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/ja.md) |
| 8bit | 182 | 56.942 | [Qwen4-35B-A3B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/docs/ja.md)

<a id="qwen4-35b-a3b-uncensored-gguf"></a>

## Qwen4-35B-A3B · GGUF

**35B + 20B n-gram + 2B MTP · 活性化 3B · 1,048,576 トークン** · 長文推論、画像・動画理解、コーディング · [用途と入力例](README.ja.md#qwen4) · [評価記録](README.ja.md#eval-qwen4)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4_K_M | 22 | 32.644 | [Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q6_K | 22 | 39.089 | [Qwen4-35B-A3B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 22 | 46.355 | [Qwen4-35B-A3B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/docs/ja.md)

<a id="hy4-flash-uncensored-mlx"></a>

## Hy4 Flash · MLX

**220B · 活性化 12B · 1,048,576 トークン** · 画像理解と長い文書をまたぐ推論 · [用途と入力例](README.ja.md#hy4) · [評価記録](README.ja.md#eval-hy4)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 79 | 147.627 | [Hy4-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-4bit/blob/main/docs/ja.md) |
| 8bit | 107 | 219.562 | [Hy4-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-8bit/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/docs/ja.md)

<a id="hy4-flash-uncensored-gguf"></a>

## Hy4 Flash · GGUF

**220B · 活性化 12B · 1,048,576 トークン** · 画像理解と長い文書をまたぐ推論 · [用途と入力例](README.ja.md#hy4) · [評価記録](README.ja.md#eval-hy4)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4_K_M | 10 | 151.336 | [Hy4-Flash-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q8_0 | 10 | 217.803 | [Hy4-Flash-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/docs/ja.md)

<a id="hy4-flash-uncensored"></a>

## Hy4 Flash · Safetensors

**220B · 活性化 12B · 1,048,576 トークン** · 画像理解と長い文書をまたぐ推論 · [用途と入力例](README.ja.md#hy4) · [評価記録](README.ja.md#eval-hy4)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| NVFP4 | 116 | 153.633 | [Hy4-Flash-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-NVFP4/blob/main/docs/ja.md) |
| FP8 + BF16 | 155 | 268.679 | [Hy4-Flash-Uncensored-FP8-BF16](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-FP8-BF16/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive/blob/main/docs/ja.md)

## Hy4-Flash-Uncensored-LoRA

**LoRA r=64 · ベース 220B · 1,048,576 トークン** · Hy4 への適用前後で応答を比較 · [用途と入力例](README.ja.md#hy4-lora) · [評価記録](README.ja.md#eval-hy4-lora)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| LoRA | 2 | 0.102 | [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA) · [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ja.md)

<a id="inkling-2-mini-uncensored-mlx"></a>

## Inkling 2 Mini · MLX

**26.4B · 活性化 3.4B · 1,048,576 トークン** · 多言語の画像対話、コーディング、検索回答、ツール呼び出し · [用途と入力例](README.ja.md#inkling) · [評価記録](README.ja.md#eval-inkling)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 13 | 16.105 | [Inkling-2-Mini-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/ja.md) |
| 6bit | 13 | 16.471 | [Inkling-2-Mini-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/ja.md) |
| fp8-mxfp8 | 13 | 16.791 | [Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/docs/ja.md)

<a id="inkling-2-mini-uncensored-gguf"></a>

## Inkling 2 Mini · GGUF

**26.4B · 活性化 3.4B · 1,048,576 トークン** · 多言語の画像対話、コーディング、検索回答、ツール呼び出し · [用途と入力例](README.ja.md#inkling) · [評価記録](README.ja.md#eval-inkling)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4_K_M | 2 | 16.875 | [Inkling-2-Mini-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q6_K | 2 | 22.474 | [Inkling-2-Mini-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 2 | 26.507 | [Inkling-2-Mini-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/docs/ja.md)

## Inkling-2-Mini-Uncensored

**26.4B · 活性化 3.4B · 1,048,576 トークン** · 多言語の画像対話、コーディング、検索回答、ツール呼び出し · [用途と入力例](README.ja.md#inkling) · [評価記録](README.ja.md#eval-inkling)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| NVFP4 | 11 | 18.802 | [Inkling-2-Mini-Uncensored](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored) · [ガイド](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ja.md)

## Cua-S1 4B 0.2

**ベース 4B · 262,144 トークン** · 画面要素を特定し、候補から次の操作を選択 · [用途と入力例](README.ja.md#cua-s1) · [評価記録](README.ja.md#eval-cua-s1)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Transformers BF16 | 14 | 8.483 | [cua-s1-4b-0.2-Transformers-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/ja.md) |
| MLX/4bit | 11 | 2.851 | [cua-s1-4b-0.2-MLX-4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ja.md) |
| MLX/6bit | 11 | 3.830 | [cua-s1-4b-0.2-MLX-6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ja.md) |
| MLX/8bit | 11 | 4.809 | [cua-s1-4b-0.2-MLX-8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ja.md) |
| GGUF BF16 | 2 | 8.472 | [cua-s1-4b-0.2-GGUF-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ja.md) |
| GGUF Q4_K_M | 2 | 3.179 | [cua-s1-4b-0.2-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| GGUF Q6_K | 2 | 3.852 | [cua-s1-4b-0.2-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ja.md) |
| GGUF Q8_0 | 2 | 4.801 | [cua-s1-4b-0.2-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/ja.md)

## Qwen3.8-27B-CyberSecurity-LoRA

**LoRA r=16 · ベース 27B · 262,144 トークン** · 匿名化した監査ログの要約を評価 · [用途と入力例](README.ja.md#cyber-lora) · [評価記録](README.ja.md#eval-cyber-lora)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| LoRA | 2 | 0.297 | [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ja.md)

<a id="lfm3-17b-uncensored-mlx"></a>

## LFM3-1.7B · MLX

**1.73B · 262,144 トークン** · 端末上での文章生成、情報抽出、関数呼び出し · [用途と入力例](README.ja.md#lfm3-text) · [評価記録](README.ja.md#eval-lfm3-text)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 6bit | 7 | 1.325 | [LFM3-1.7B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/ja.md) |
| 8bit | 7 | 1.728 | [LFM3-1.7B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/ja.md) |
| BF16 | 7 | 3.237 | [LFM3-1.7B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/ja.md) |
| 4bit | 7 | 0.923 | [LFM3-1.7B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/docs/ja.md)

<a id="lfm3-17b-uncensored"></a>

## LFM3-1.7B · Safetensors

**1.73B · 262,144 トークン** · 端末上での文章生成、情報抽出、関数呼び出し · [用途と入力例](README.ja.md#lfm3-text) · [評価記録](README.ja.md#eval-lfm3-text)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| FP8 | 6 | 1.872 | [LFM3-1.7B-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/ja.md) |
| Int4 | 6 | 1.210 | [LFM3-1.7B-Uncensored-INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/ja.md) |
| Int8 | 6 | 2.093 | [LFM3-1.7B-Uncensored-INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/ja.md) |
| NVFP4 | 6 | 1.566 | [LFM3-1.7B-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/ja.md) |
| BF16 | 7 | 3.237 | [LFM3-1.7B-Uncensored-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/ja.md)

<a id="lfm3-17b-uncensored-gguf"></a>

## LFM3-1.7B · GGUF

**1.73B · 262,144 トークン** · 端末上での文章生成、情報抽出、関数呼び出し · [用途と入力例](README.ja.md#lfm3-text) · [評価記録](README.ja.md#eval-lfm3-text)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| BF16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/ja.md) |
| F16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/ja.md) |
| Q4_K_M | 1 | 1.024 | [LFM3-1.7B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q6_K | 1 | 1.330 | [LFM3-1.7B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 1 | 1.719 | [LFM3-1.7B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/docs/ja.md)

<a id="glm-53-flash-uncensored-rco-gsq-gguf"></a>

## GLM-5.3-Flash · RCO-GSQ GGUF

**320B · 活性化 18B · 1,048,576 トークン** · マルチモーダル推論、ソフトウェア開発、ツール利用の計画 · [用途と入力例](README.ja.md#glm-full) · [評価記録](README.ja.md#eval-glm-full)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4 | 1 | 127.659 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ja.md) |
| Q6 | 1 | 218.759 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ja.md) |
| Q8_0 | 1 | 310.318 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/ja.md)

<a id="lfm3-vl-2b-uncensored-mlx"></a>

## LFM3-VL-2B · MLX

**1.92B · 128,000 トークン** · 端末上の画像・動画理解、図表の読み取り、物体の位置特定 · [用途と入力例](README.ja.md#lfm3-vl) · [評価記録](README.ja.md#eval-lfm3-vl)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 6bit | 7 | 1.678 | [LFM3-VL-2B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/ja.md) |
| 8bit | 7 | 2.081 | [LFM3-VL-2B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/ja.md) |
| BF16 | 7 | 3.590 | [LFM3-VL-2B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/ja.md) |
| 4bit | 7 | 1.276 | [LFM3-VL-2B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/docs/ja.md)

<a id="lfm3-vl-2b-uncensored"></a>

## LFM3-VL-2B · Safetensors

**1.92B · 128,000 トークン** · 端末上の画像・動画理解、図表の読み取り、物体の位置特定 · [用途と入力例](README.ja.md#lfm3-vl) · [評価記録](README.ja.md#eval-lfm3-vl)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| FP8 | 7 | 2.428 | [LFM3-VL-2B-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/ja.md) |
| Int4 | 7 | 1.865 | [LFM3-VL-2B-Uncensored-INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/ja.md) |
| Int8 | 7 | 2.446 | [LFM3-VL-2B-Uncensored-INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/ja.md) |
| NVFP4 | 7 | 1.919 | [LFM3-VL-2B-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/ja.md) |
| BF16 | 7 | 3.590 | [LFM3-VL-2B-Uncensored-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/ja.md)

<a id="lfm3-vl-2b-uncensored-gguf"></a>

## LFM3-VL-2B · GGUF

**1.92B · 128,000 トークン** · 端末上の画像・動画理解、図表の読み取り、物体の位置特定 · [用途と入力例](README.ja.md#lfm3-vl) · [評価記録](README.ja.md#eval-lfm3-vl)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| BF16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/ja.md) |
| F16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/ja.md) |
| Q4_K_M | 2 | 1.377 | [LFM3-VL-2B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q6_K | 2 | 1.683 | [LFM3-VL-2B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 2 | 2.072 | [LFM3-VL-2B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/docs/ja.md)

<a id="spark-x25-4b-abliterixed-mlx"></a>

## Spark-X2.5-4B · MLX

**4B · 1,048,576 トークン** · 多言語テキスト、翻訳、推論、コーディング、ツール呼び出し · [用途と入力例](README.ja.md#spark) · [評価記録](README.ja.md#eval-spark)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 9 | 2.613 | [Spark-X2.5-4B-Abliterixed-MLX-4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/ja.md) |
| 6bit | 9 | 3.492 | [Spark-X2.5-4B-Abliterixed-MLX-6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/ja.md) |
| 8bit | 9 | 4.372 | [Spark-X2.5-4B-Abliterixed-MLX-8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/ja.md)

<a id="spark-x25-4b-abliterixed"></a>

## Spark-X2.5-4B · Safetensors

**4B · 1,048,576 トークン** · 多言語テキスト、翻訳、推論、コーディング、ツール呼び出し · [用途と入力例](README.ja.md#spark) · [評価記録](README.ja.md#eval-spark)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| BF16 | 8 | 7.669 | [Spark-X2.5-4B-Abliterixed-BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/ja.md) |
| FP8 | 9 | 4.154 | [Spark-X2.5-4B-Abliterixed-FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/ja.md) |
| NVFP4 | 9 | 2.613 | [Spark-X2.5-4B-Abliterixed-NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/ja.md)

<a id="qwen38-flash-next-fp8-abliterated-mlx"></a>

## Qwen3.8-Flash-Next · MLX

**125B + 51B n-gram + 4B MTP · 活性化 6B · 262,144 トークン** · 長文・複数ファイルのコード解析、多段階推論、ツール呼び出し · [用途と入力例](README.ja.md#flash) · [評価記録](README.ja.md#eval-flash)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 285 | 162.139 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/ja.md) |
| 6bit | 285 | 191.401 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/ja.md) |
| 8bit | 285 | 220.662 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/ja.md)

<a id="qwen38-flash-next-fp8-abliterated-gguf"></a>

## Qwen3.8-Flash-Next · GGUF

**125B + 51B n-gram + 4B MTP · 活性化 6B · 262,144 トークン** · 長文・複数ファイルのコード解析、多段階推論、ツール呼び出し · [用途と入力例](README.ja.md#flash) · [評価記録](README.ja.md#eval-flash)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4_K_M | 1 | 110.946 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q6_K | 1 | 156.105 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 1 | 175.281 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/ja.md)

<a id="qwen38-27b-abliterated-mtp-mlx"></a>

## Qwen3.8-27B · MLX

**27B · 262,144 トークン** · 図表・動画の推論、コード生成、複数段階のツール利用 · [用途と入力例](README.ja.md#qwen27) · [評価記録](README.ja.md#eval-qwen27)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 13 | 15.193 | [Qwen3.8-27B-Abliterated-MTP-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/ja.md) |
| 6bit | 15 | 21.554 | [Qwen3.8-27B-Abliterated-MTP-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/ja.md) |
| 8bit | 16 | 27.914 | [Qwen3.8-27B-Abliterated-MTP-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/ja.md)

<a id="qwen38-27b-abliterated-mtp-gguf"></a>

## Qwen3.8-27B · GGUF

**27B · 262,144 トークン** · 図表・動画の推論、コード生成、複数段階のツール利用 · [用途と入力例](README.ja.md#qwen27) · [評価記録](README.ja.md#eval-qwen27)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4_K_M | 2 | 15.897 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q4_K_S | 2 | 14.985 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/ja.md) |
| Q6_K | 2 | 21.142 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 2 | 27.218 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/ja.md)

<a id="qwen38-27b-abliterated-mtp"></a>

## Qwen3.8-27B · Safetensors

**27B · 262,144 トークン** · 図表・動画の推論、コード生成、複数段階のツール利用 · [用途と入力例](README.ja.md#qwen27) · [評価記録](README.ja.md#eval-qwen27)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| BF16 | 63 | 50.975 | [Qwen3.8-27B-Abliterated-MTP-BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-BF16/blob/main/docs/ja.md) |
| FP4 | 64 | 19.166 | [Qwen3.8-27B-Abliterated-MTP-FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/ja.md) |
| FP8 | 64 | 29.095 | [Qwen3.8-27B-Abliterated-MTP-FP8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP8/blob/main/docs/ja.md) |
| INT4 | 64 | 18.103 | [Qwen3.8-27B-Abliterated-MTP-INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/ja.md) |
| INT8 | 64 | 29.095 | [Qwen3.8-27B-Abliterated-MTP-INT8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT8/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/ja.md)

<a id="glm-53-flash-uncensored-mlx"></a>

## GLM-5.3-Flash · MLX

**320B · 活性化 18B · 1,048,576 トークン** · マルチモーダル推論、ソフトウェア開発、ツール利用の計画 · [用途と入力例](README.ja.md#glm-full) · [評価記録](README.ja.md#eval-glm-full)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 70 | 160.848 | [GLM-5.3-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/ja.md) |
| 8bit | 70 | 309.855 | [GLM-5.3-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/ja.md)

<a id="glm-53-flash-uncensored"></a>

## GLM-5.3-Flash · Safetensors

**320B · 活性化 18B · 1,048,576 トークン** · マルチモーダル推論、ソフトウェア開発、ツール利用の計画 · [用途と入力例](README.ja.md#glm-full) · [評価記録](README.ja.md#eval-glm-full)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| FP8 | 70 | 305.815 | [GLM-5.3-Flash-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/ja.md) |
| NVFP4 | 70 | 170.162 | [GLM-5.3-Flash-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/ja.md)

## GLM-5.3-Flash-Abliterated-LoRA-MLX

**LoRA r=1 · ベース 320B · 1,048,576 トークン** · GLM のアダプター 2 種を比較 · [用途と入力例](README.ja.md#glm) · [評価記録](README.ja.md#eval-glm)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| V1 | 2 | 0.274 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ja.md) |
| V2 | 2 | 0.264 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX) · [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ja.md)

## GLM-5.3-Flash-Abliterated-LoRA-GGUF

**LoRA r=1 · ベース 320B · 1,048,576 トークン** · GLM のアダプター 2 種を比較 · [用途と入力例](README.ja.md#glm) · [評価記録](README.ja.md#eval-glm)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| v1 | 1 | 0.268 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ja.md) |
| v2 | 1 | 0.258 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF) · [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ja.md)

## GLM-5.3-Flash-Abliterated-LoRA

**LoRA r=1 · ベース 320B · 1,048,576 トークン** · GLM のアダプター 2 種を比較 · [用途と入力例](README.ja.md#glm) · [評価記録](README.ja.md#eval-glm)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| V1 | 2 | 0.275 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ja.md) |
| V2 | 3 | 0.265 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA) · [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ja.md)

<a id="spark-x25-4b-abliterixed-gguf"></a>

## Spark-X2.5-4B · GGUF

**4B · 1,048,576 トークン** · 多言語テキスト、翻訳、推論、コーディング、ツール呼び出し · [用途と入力例](README.ja.md#spark) · [評価記録](README.ja.md#eval-spark)

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4_K_M | 1 | 2.422 | [Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q6_K | 1 | 3.147 | [Spark-X2.5-4B-Abliterixed-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 1 | 4.075 | [Spark-X2.5-4B-Abliterixed-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のアーカイブ](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive) · [ガイド](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/ja.md)

<a id="mtp"></a>

## オプションの MTP 部品

MTP は対応する主モデルと組み合わせて投機的デコードに使います。Flash-Next GGUF は主モデルと同じ精度を選んでください。MLX の 14 分割ファイルとインデックスは元の精度を保った統合研究用で、直接 `--draft-model` に指定できません。Qwen3.8-27B GGUF の 4 版は同じ BF16 MTP を使います。

| バージョン | ファイル数 | GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Qwen4-35B-A3B · GGUF Q8_0 | 1 | 1.880 | [Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0/blob/main/docs/ja.md) |
| Qwen3.8-27B · GGUF BF16 | 1 | 5.538 | [Qwen3.8-27B-Abliterated-MTP-GGUF-BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16/blob/main/docs/ja.md) |
| Qwen3.8-Flash-Next · GGUF Q4_K_M | 1 | 2.597 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M/blob/main/docs/ja.md) |
| Qwen3.8-Flash-Next · GGUF Q6_K | 1 | 3.175 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K/blob/main/docs/ja.md) |
| Qwen3.8-Flash-Next · GGUF Q8_0 | 1 | 3.858 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0/blob/main/docs/ja.md) |
| Qwen3.8-Flash-Next · MLX | 15 | 2.513 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/ja.md) |

<a id="gguf-archives"></a>

<details>
<summary>過去のモデル一式</summary>

公開アーカイブには過去のファイルと評価結果を保存しています。すべてダウンロードすると複数の精度のファイルが含まれます。一つだけ必要な場合は上の表から専用リポジトリを選んでください。

- **Qwen4-35B-A3B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/docs/ja.md) · [GGUF · 旧版](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive/blob/main/docs/ja.md)
- **Hy4 Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/docs/ja.md) · [GGUF · 旧版](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive/blob/main/docs/ja.md)
- **Inkling 2 Mini**　[GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/docs/ja.md)
- **LFM3-1.7B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/ja.md)
- **Cua-S1 4B 0.2**　[GGUF](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Archive/blob/main/docs/ja.md) · [GGUF + MLX + BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/ja.md)
- **LFM3-VL-2B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/ja.md)
- **Qwen3.8-27B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/ja.md)
- **Qwen3.8-Flash-Next**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/ja.md) · [GGUF · 旧版](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/ja.md)
- **GLM-5.3-Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/ja.md) · [GGUF · 旧版](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/ja.md)
- **Spark-X2.5-4B**　[GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/ja.md) · [GGUF · 旧版](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/ja.md)

</details>
