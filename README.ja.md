# GCSA Abliterated Models

[ドキュメントのホーム](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

Hugging Face の公開モデル 17 件を掲載しています。形式を選ぶと日本語のモデルカードとダウンロード手順が開きます。

## モデル一覧

| モデル | 概要 | Hugging Face の使用ガイド |
| --- | --- | --- |
| [LFM3-VL-2B](#lfm3-vl) | 画像とテキストを入力可能 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ja.md) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX/blob/main/docs/ja.md) |
| Qwen3.8-27B | 27B の視覚言語モデル。MTP は任意 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ja.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX/blob/main/docs/ja.md) |
| Qwen3.8-Flash-Next | FP8 のマルチモーダル MoE から派生した実験版 | [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX/blob/main/docs/ja.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | LoRA v2 を統合済みの完全なモデル | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/ja.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX/blob/main/docs/ja.md) |
| GLM-5.3-Flash LoRA | ランク 1 のアダプター。対応ベースモデルが必要 | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ja.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ja.md) |
| Spark-X2.5-4B | 独自アーキテクチャの 4B テキスト生成モデル | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ja.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX/blob/main/docs/ja.md) |

モデルのアーキテクチャと形式の両方に対応する実行環境を選んでください。モデルカードのライセンスを読み、用途に応じて出力品質と安全性を確認してください。重みの変更は応答の拒否動作に影響することがあります。モデルファイルは Hugging Face から取得できます。

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

[LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) を基にしたコミュニティ版で、画像とテキストを入力できます。Safetensors のルートは BF16 で、ほかの形式は `FP8/`、`Int8/`、`Int4/`、`NVFP4/` にあります。MLX のルートは 4 ビットで、`6bit/`、`8bit/`、`BF16/` も選べます。

画像を扱うには、LFM3-VL の画像入力に対応する llama.cpp で、言語モデルの GGUF 一つと `mmproj-LFM3-VL-F16.gguf` を一緒に読み込みます。Q4_K_M と対応する視覚ファイルのダウンロード例：

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF \
  LFM3-VL-Q4_K_M.gguf mmproj-LFM3-VL-F16.gguf \
  --local-dir ./models/lfm3-vl-gguf
```

Apple Silicon では LFM3-VL に対応する MLX-VLM を使ってください。モデルカードには CPU 上の整合性確認が記載されていますが、Apple デバイスでの推論は記録されていません。評価は変換元の BF16 チェックポイントに限ります。

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

`Q4/` · `Q6/` · `Q8/`

[Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/tree/main/Q6) または Q8_0 を使う場合は `Q6/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` または `Q8/GLM-5.3-Flash-Uncensored-Q8_0.gguf` をダウンロードし、対応するローカルパスを指定してください。別途 LoRA アダプターを読み込む必要はありません。
