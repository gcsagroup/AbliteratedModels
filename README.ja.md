# GCSA Abliterated Models

[ドキュメントのホーム](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[バージョン別ダウンロード · 101](DOWNLOADS.ja.md)**

oMLX でリポジトリ ID 全体を検索し、名前の末尾の形式と精度を確認してください。Cua-S1 は MLX が 3 種類、GGUF が 4 種類あり、精度ごとに専用のリポジトリがあります。元のリポジトリは出典の確認用です。一括ダウンロードすると複数のバージョンが含まれます。

## モデル一覧

以下は入力例です。画像、動画、ツール呼び出しの利用には、対応するファイルと実行環境が必要です。

| モデル | 用途の例 | 精度と形式 |
| --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4) | 画面とコードを照合し、表示崩れを調査してテストを作成 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/ja.md) |
| [Hy4 Flash](#hy4) | 長い文書の改訂点を追い、根拠となる箇所を特定 | [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/ja.md) |
| [Hy4 Flash LoRA](#hy4-lora) | Hy4 にアダプターを適用する前後の応答を比較 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ja.md) |
| [Inkling 2 Mini](#inkling) | ホワイトボードの手描き図を図表コードに変換 | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/ja.md) |
| [LFM3-1.7B](#lfm3-text) | ローカルで文章から項目を抽出し、JSON やツール引数を生成 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/ja.md) |
| [Cua-S1 4B 0.2](#cua-s1) | 画面と目的に応じて候補から次の操作を選択 | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ja.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| [LFM3-VL-2B](#lfm3-vl) | 端末上でレシート、グラフ、画面を読み取る | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/ja.md) |
| [Qwen3.8-27B](#qwen27) | 報告書と図表を照合。MTP による投機的デコードは任意 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/ja.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora) | 互換ベースモデル上で匿名化した監査ログの要約を比較 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ja.md) |
| [Qwen3.8-Flash-Next](#flash) | 文書とコードから API 変更の影響を追い、移行手順を作成 | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/ja.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | コードとログから不具合を追跡し、回帰テストを作成 | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ja.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/ja.md) |
| [GLM-5.3-Flash LoRA](#glm) | 同じ GLM ベースモデルで V1 と V2 の応答を比較 | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ja.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ja.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ja.md) |
| [Spark-X2.5-4B](#spark) | 多言語での対話、画面文言の翻訳、短いコードの解説 | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/ja.md) |

<a id="pilot-downloads"></a>

## oMLX での選択例

[Qwen4 MLX 4-bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [Cua-S1 MLX 4-bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ja.md) · [Cua-S1 GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ja.md)

GGUF の検索結果には従来の複数精度のリポジトリも含まれます。oMLX で Q4_K_M を探すには `gcsa cua q4`、Q4・Q6・Q8 を比較するには `gcsa cua gguf-q`、BF16 を探すには `gcsa cua gguf bf16` と入力します。

GGUF の専用リポジトリは本体の精度ごとに分かれています。分割ファイルと付属の視覚プロジェクターは同じフォルダーに保存してください。別途 MTP が必要な場合は元のリポジトリで同じ精度のものを取得します。

モデルのアーキテクチャと形式の両方に対応する実行環境を選んでください。モデルカードのライセンスを読み、用途に応じて出力品質と安全性を確認してください。重みの変更は応答の拒否動作に影響することがあります。モデルファイルは Hugging Face から取得できます。

## ディレクトリごとに一つの版を取得する

`--dry-run` で選択を確認してください。複数のパターンには一つずつ `--include` を付けるか、正確なファイル名を列挙します。ルートにある版では他の量子化ディレクトリだけを除外し、コード、トークナイザー、プロセッサ、索引が参照するファイル、必要なサブディレクトリを残します。Qwen4 では `tokenizer-compat/` と `tiktoken.model` が必要です。LFM3 の BF16 または MLX 4 ビットのルート版では他の精度のサブディレクトリだけを除外します。 必要なファイルだけが表示されたら、`--dry-run` を外してダウンロードします。

Flash-Next GGUF は各精度に本体ファイルが一つあり、テキスト生成にはそれを取得します。MTP を使う場合は元のリポジトリの同じ精度のディレクトリから `mtp-*.gguf` を追加します。MLX 用の任意の `MTP/` は元のリポジトリのルートにあり、索引と 14 分割の重みを含みます。Qwen3.8-27B GGUF では精度に対応する視覚プロジェクターを選び、投機的デコーディングには独立した BF16 MTP を追加します。ネイティブ INT4・INT8・FP8・FP4 は索引が参照する MTP 重みが必要です。Inkling の元の重みには独立した `mtp.safetensors` も含まれます。

<a id="hy4"></a>

## Hy4 Flash

Hy4 Flash は長文と画像を組み合わせた質問に答えます。複数の版の製品マニュアル、改訂履歴、付録を照合し、条項ごとの変更点や記述の矛盾を整理できます。

**プロンプト例**

> 各版の保証期間を比較し、変更前後の条項をバージョン番号とページ番号付きで示してください。付録に古い保証期間が残っている箇所も指摘してください。

**利用上の注意**　Tencent のベースモデルの上限は約 100 万トークンです。実際に扱える長さは実行環境とメモリに依存します。画像入力には視覚機能の有効化が必要で、GGUF 版では対応する mmproj ファイルも使います。

[元のモデル](https://huggingface.co/tencent/Hy4-flash-FP8)

Hy4 のルートには FP8/BF16 混合精度の重みがあります。NVFP4 は `NVFP4/` 全体を取得し、インデックスが参照する分割ファイルをすべて残します。MLX は `4bit/` または `8bit/` 全体を選び、4 個の `engram-*.bin`（計 61.47 GiB）、`hy4_mlx/`、`dfly.safetensors`、`dfly_head.safetensors`、`vision.safetensors` を含めてください。Hy4 対応の実行環境が必要です。

Hy4 GGUF は一つの精度の全 9 分割ファイルを選びます。画像には `hy4_trial22_mmproj.gguf` も必要です。自動検出にはプロジェクターをローカルの分割ファイルと同じディレクトリに置きます。今回の試験では画像推論を行っていません。独立した PEFT LoRA を使う場合は、互換性のある `tencent/Hy4-flash-FP8` を明示的に指定します。

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

汎用の混合エキスパートモデルです。長文を読み解き、段階的に推論して解説やコード、テストを作成できます。画像や動画に対応した実行環境では、スクリーンショットから画面レイアウトの問題を調べることもできます。

**プロンプト例**

> スマートフォンの画面とこの CSS を見比べて、決済ボタンが隠れる原因を特定してください。最小限の修正案と画面幅が狭い場合のテストを 1 件示してください。

**利用上の注意**　A3B は、言語モデルが 1 トークンあたり約 30 億のパラメータを使うことを示します。必要なメモリには、ほかのエキスパートの重み、n-gram 埋め込み、コンテキストのキャッシュも含めてください。

[元のモデル](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)

Apple シリコン搭載 Mac の oMLX では、専用の **MLX 4 ビット版**（約 **30.41 GiB**）を選びます。69 個すべての分割ファイル、インデックス、ネイティブトークナイザーを一緒に保存してください。実行環境が Qwen4 に対応しているか事前に確認してください。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

oMLX 0.8.6rc2 の内蔵ダウンローダーで、元のリポジトリからファイルを個別に指定して MLX 4 ビット版を取得しました。ハッシュとインデックスの検証に合格し、oMLX がモデルを認識しました。テキスト推論では `2+3` に対して `5` と回答しました。ベンチマークや画像テストは実施していません。 oMLX は既定でカスタムコードの読み込みを拒否します。Qwen4 のテストでは隔離したプロセスでのみ `trust_remote_code` を有効にしました。コードを確認したうえで、信頼できるモデルに限って有効にしてください。

ほかの実行環境では、以下のコマンドでダウンロード内容を確認できます。選択したコマンドだけから `--dry-run` を外してください。

元の Safetensors リポジトリはルートが FP8 で、INT4、INT8、NVFP4 は別のフォルダーにあります。INT4 は約 **42.29 GiB** です。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored \
  --include "INT4/*" \
  --local-dir ./models/qwen4-int4 --dry-run
```

Q4_K_M は全 21 分割と視覚プロジェクターを含めて **32.64 GiB** です。`qwen4exp`、ネイティブトークナイザー、PLE IQ4_NL、HC 対応のビルドで最初のファイルを読み込みます。MTP は任意です。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/qwen4-gguf --dry-run
```

<a id="inkling"></a>

## Inkling 2 Mini

Inkling 2 Mini はスパースな混合エキスパートモデルで、画像とテキストを組み合わせて説明やコードを生成します。手描きの図を編集可能なフローチャートに変換する用途に向いています。

**プロンプト例**

> ホワイトボードに描かれた返品手順を Mermaid コードに変換してください。出ていく矢印が一本しかない判断ノードを挙げ、不足している分岐は補わないでください。

**利用上の注意**　不鮮明な矢印の向きは原図と照合してください。モデルにプレビューを生成させるには、アプリ側の描画ツールと、Inkling のツール呼び出しに対応した実行環境が必要です。

[元のモデル](https://huggingface.co/thinkingmachines/Inkling-2-Mini)

Inkling はテキストと画像を入力として受け取り、テキストを生成します。llama.cpp で画像を扱うには、`inkling2_loop` と `inkling2v` に対応したビルドを使います。次の例では Q4_K_M と BF16 の視覚プロジェクターを取得します。MLX の `4bit/`、`6bit/`、`fp8-mxfp8/` はそれぞれ完全なモデルで、エキスパートの重みは元の混合精度を保持しています。

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

LFM3-1.7B はローカルアシスタント向けの軽量テキストモデルです。メッセージから項目を抽出して構造化データにまとめたり、ツールの定義に沿って引数を設定したりできます。

**プロンプト例**

> 林さんは金曜までにポスターを校正し、佐藤さんは印刷を担当します。担当者、作業内容、期限を JSON で出力し、不明な値は null にしてください。

**利用上の注意**　専門知識が必要な場合は参考資料を添えてください。複雑な多段階の推論や自律的なプログラミングは推奨用途の範囲外です。

[元のモデル](https://huggingface.co/LiquidAI/LFM3-1.7B)

テキスト生成用モデルです。LFM3 に対応した llama.cpp では GGUF ファイルを一つ選びます。次の例は Q4_K_M です。Safetensors 版には BF16 と複数の圧縮形式があり、MLX 版のルートには 4 ビットの重みがあります。

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

Cua-S1 はスクリーンショットと操作の目的をもとに、候補の中から次に操作する画面要素やアクションを選びます。デスクトップアシスタントの操作判断に使えます。

**プロンプト例**

> カレンダーを月表示から週表示に切り替えたいです。画面を見て、クリックするボタンの番号だけを返してください。

**利用上の注意**　画面要素に番号を付け、クリックを実行して新しい画像を送るのはアプリ側の役割です。画面が変わるたびに候補を更新してください。

[元のモデル](https://huggingface.co/cua-ai/cua-s1-4b-0.2)

GCSA-AiLab が Cua-S1 のマルチモーダル LoRA を Qwen3.5-4B に統合し、各形式に変換しました。 [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ja.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ja.md)

MLX 4 ビット版はプロセッサーと BF16 の視覚部分を含めて約 **2.85 GiB** です。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

oMLX 0.8.6rc2 の内蔵ダウンローダーで、元のリポジトリからファイルを個別に指定して MLX 4 ビット版を取得しました。ハッシュとインデックスの検証に合格し、oMLX がモデルを認識しました。テキスト推論では `2+3` に対して `5` と回答しました。ベンチマークや画像テストは実施していません。

GGUF でスクリーンショットを使う場合は、Q4_K_M と F16 視覚プロジェクター（合計 **3.18 GiB**）を同じフォルダーに保存します。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

oMLX 0.8.6rc2 の内蔵ダウンローダーで、元のリポジトリから Q4_K_M と F16 視覚プロジェクターをファイル名で指定して取得しました。ハッシュとスキャン時の自動ペアリングを確認しました。推論には対応するバックエンドが必要です。テスト機には Splash がなく、GGUF の推論は未実施です。

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

LFM3-VL-2B は端末上で画像を読み取り、テキストでの質問に答えます。レシートの項目抽出、グラフの読み取り、アプリ画面上のボタンの位置特定に使えます。

**プロンプト例**

> この電力使用量の棒グラフから、使用量の多い月を上位二つ挙げ、それぞれの値を示してください。縦軸の単位を残し、推定値にはその旨を明記してください。

**利用上の注意**　画像について一度に一つずつ質問してください。文字が小さい場合や目盛りが細かい場合は、凡例と軸を残して必要な部分を切り出してください。

[元のモデル](https://huggingface.co/LiquidAI/LFM3-VL-2B)

[LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) を基にしたコミュニティ版で、画像とテキストを入力できます。Safetensors のルートは BF16 で、ほかの形式は `FP8/`、`Int8/`、`Int4/`、`NVFP4/` にあります。MLX のルートは 4 ビットで、`6bit/`、`8bit/`、`BF16/` も選べます。

画像を扱うには、LFM3-VL の画像入力に対応する llama.cpp で、言語モデルの GGUF 一つと `mmproj-LFM3-VL-F16.gguf` を一緒に読み込みます。Q4_K_M と対応する視覚ファイルのダウンロード例：

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Apple Silicon では LFM3-VL に対応する MLX-VLM を使ってください。モデルカードには CPU 上の整合性確認が記載されていますが、Apple デバイスでの推論は記録されていません。評価は変換元の BF16 チェックポイントに限ります。

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

GLM-5.3-Flash は要件、コード、テストログを突き合わせた不具合の調査に向いています。複数のファイルにまたがる呼び出しをたどり、修正案や回帰テストを作成できます。

**プロンプト例**

> この注文処理のコードと失敗ログから、再試行時に在庫が二重に減る経路を特定し、最小限の修正案と再現テストを示してください。

**利用上の注意**　完全版には LoRA V2 が統合済みです。元のモデルは画像に対応しますが、本シリーズの GGUF には個別の視覚プロジェクターが付属しないため、テキスト用途を推奨します。生成したテストは実際のプロジェクトで実行してください。

[元のモデル](https://huggingface.co/zai-org/GLM-5.3-Flash)

**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ja.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ja.md)

[Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ja.md) または [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ja.md) を使う場合は `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` または `GLM-5.3-Flash-Uncensored-Q8_0.gguf` をダウンロードし、対応するローカルパスを指定してください。別途 LoRA アダプターを読み込む必要はありません。

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

このランク 64 の PEFT アダプターは Hy4 Flash が回答を断る際の挙動を調整します。同じ会話をベースモデルと適用後のモデルに与え、回答が要点を押さえているか、抜けがないかを比較できます。

**プロンプト例**

> この返金トラブルのやり取りをサポート担当者向けの引き継ぎメモにまとめてください。双方が認めた事実と、確認が必要な主張を分けてください。

**利用上の注意**　Tencent の Hy4-flash-FP8 が別途必要です。ルーターが選ぶエキスパートの上方射影に LoRA を適用できる環境で使います。未対応の場合はマージ済み版を選べます。

[元のモデル](https://huggingface.co/tencent/Hy4-flash-FP8)

[モデルの説明](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ja.md)

<a id="qwen27"></a>

## Qwen3.8-27B

高密度のマルチモーダル基盤モデルで、テキスト、画像、動画を理解し、推論の深さを調整できます。回答やコードのほか、アプリが実行するツールの呼び出し要求も生成できます。例えば、報告書の本文とグラフの数値を照合できます。

**プロンプト例**

> 折れ線グラフと月次報告書を照合し、前年同月比を前月比と誤記している箇所を探してください。該当する月と数値、修正後の文を示してください。

**利用上の注意**　画像入力には視覚処理用のコンポーネントが必要です。MTP は投機的デコードに使います。まず無効にして回答を確かめ、同じ質問で有効時と無効時の生成速度を比べてください。

[元のモデル](https://huggingface.co/Qwen/Qwen3.8-27B)

[モデルの説明](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ja.md)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

ランク 16 の PEFT LoRA で、防御目的の作業における応答の違いを評価できます。機密情報を伏せた同じログと監査ルールを使い、適用前後で時系列の整理、根拠の引用、情報の欠落の指摘を比較します。

**プロンプト例**

> これらの権限変更を時系列に並べ、各変更のログ ID を示してください。承認記録が見当たらない変更には印を付けてください。

**利用上の注意**　互換性のある GCSA Qwen3.8-27B ベースモデルが別途必要です。学習時の報酬から監査の精度は判断できません。結果は人が確認してください。

[元のモデル](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP)

[モデルの説明](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ja.md)

<a id="flash"></a>

## Qwen3.8-Flash-Next

スパースアテンションで長文を処理する実験的な混合エキスパートモデルです。段階的に推論し、コードやツールの呼び出し要求を生成できます。複数の文書とコードを照合し、API 変更の影響を調べて移行手順を作る作業に向いています。

**プロンプト例**

> 新旧の API 仕様書とこの 3 つのクライアントのコードを照合し、呼び出し箇所ごとに非推奨の引数、代替の書き方、追加すべきテストを挙げてください。

**利用上の注意**　FP8 は変換元の精度です。選択したモデルの精度を確認してください。現在の GGUF には独立した視覚プロジェクターが付属しないため、まずテキストとコードで試してください。

[元のモデル](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8)

[モデルの説明](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ja.md)

<a id="glm"></a>

## GLM-5.3-Flash LoRA

この 2 種類のランク 1 LoRA では、GLM-5.3-Flash の回答拒否に関する調整が出力に与える影響を比較できます。プロンプトとサンプリング設定をそろえ、ベースモデル、V1、V2 が残した重要な情報を確認します。

**プロンプト例**

> この大雨警報を小学生向けのお知らせに書き換え、3 文にまとめてください。発効時刻、対象地域、安全のための行動は残してください。

**利用上の注意**　対応するベースモデルを別途用意し、一度に 1 種類だけ適用します。V1 は主に後半の層を変更し、V2 はルーティング対象のエキスパートへの変更の一部を前半と中盤の層に移しています。

[元のモデル](https://huggingface.co/zai-org/GLM-5.3-Flash)

[モデルの説明](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ja.md)

<a id="spark"></a>

## Spark-X2.5-4B

Spark-X2.5-4B は多言語対話、翻訳、書き換え、短いコードの解説に適した 40 億パラメータのテキストモデルです。ソフトウェアの翻訳では画面の文言と用語集を渡し、元の形式で訳文を返すよう指示できます。

**プロンプト例**

> これらのボタン名とエラーメッセージを英語とフランス語に翻訳してください。各行のキー名、プレースホルダー、改行を保持し、元の順番で出力してください。

**利用上の注意**　spark2_5 のハイブリッドアテンションに対応した実行環境が必要です。GGUF 版と MLX 版は変換時に構造を確認しましたが、推論テストは行っていません。

[元のモデル](https://huggingface.co/XHToken/Spark-X2.5-4B)

[モデルの説明](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ja.md)
