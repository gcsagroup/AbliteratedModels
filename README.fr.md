# GCSA Abliterated Models

[Accueil de la documentation](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[Télécharger par version · 101](DOWNLOADS.fr.md)**

Dans oMLX, recherchez l’identifiant complet du dépôt et vérifiez le format et la précision à la fin du nom. Cua-S1 dispose de trois dépôts MLX et de quatre dépôts GGUF. Les dépôts d’origine servent de référence. Leur téléchargement intégral récupère plusieurs versions.

## Choisir un modèle

| Modèle | Présentation | Précision et format |
| --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4) | Modèle fusionné issu de Qwen4-35B-A3B-FP8 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/fr.md) |
| [Hy4 Flash](#hy4) | Modèle Tencent Hy4 Flash avec adaptateur intégré | [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/fr.md)<br>[PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/fr.md) |
| [Inkling 2 Mini](#inkling) | Modèle à mélange d’experts parcimonieux, pour le texte et les images | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/fr.md) |
| [LFM3-1.7B](#lfm3-text) | Modèle de génération de texte de 1,7 milliard de paramètres | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/fr.md) |
| [Cua-S1 4B 0.2](#cua-s1) | Qwen3.5-4B avec l’adaptateur multimodal de Cua-S1 intégré | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/fr.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| [LFM3-VL-2B](#lfm3-vl) | Images et texte en entrée | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/fr.md) |
| Qwen3.8-27B | Modèle vision-langage 27B ; MTP facultatif | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/fr.md) |
| Qwen3.8-27B CyberSecurity LoRA | Adaptateur PEFT pour une base Qwen3.8-27B compatible | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.fr.md) |
| Qwen3.8-Flash-Next | Dérivé expérimental du modèle multimodal MoE en FP8 | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/fr.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | Modèle complet avec LoRA v2 fusionné | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/fr.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/fr.md) |
| GLM-5.3-Flash LoRA | Adaptateurs de rang 1 ; base compatible requise | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/fr.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/fr.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/fr.md) |
| Spark-X2.5-4B | Génération de texte 4B avec architecture personnalisée | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/fr.md) |

<a id="pilot-downloads"></a>

## Exemples pour oMLX

[Qwen4 MLX 4-bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [Cua-S1 MLX 4-bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/fr.md) · [Cua-S1 GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/fr.md)

Les résultats GGUF incluent les anciennes collections. Dans oMLX, recherchez `gcsa cua q4` pour Q4_K_M, `gcsa cua gguf-q` pour comparer Q4, Q6 et Q8 ou `gcsa cua gguf bf16` pour BF16.

Chaque dépôt GGUF dédié contient le modèle à une seule précision. Conservez tous les fragments et le projecteur visuel fourni dans le même dossier. Si vous utilisez un fichier MTP séparé, prenez celui de la même précision dans le dépôt d’origine.

Choisissez un environnement qui prend explicitement en charge l’architecture et le format retenu. Consultez la licence de la fiche, puis évaluez la qualité des réponses et les garde-fous pour votre usage. La modification des poids peut changer les refus. Les fichiers sont hébergés sur Hugging Face.

## Télécharger une variante par répertoire

Prévisualisez les fichiers avec `--dry-run`. Répétez `--include` pour chaque filtre ou indiquez les noms exacts des fichiers. Pour une variante à la racine, excluez seulement les autres répertoires de quantification. Conservez le code, le tokenizer, le processeur, les fragments référencés par l’index et leurs sous-répertoires. Qwen4 utilise `tokenizer-compat/` et `tiktoken.model`. Pour LFM3 BF16 ou MLX 4 bits à la racine, excluez uniquement les autres variantes. Après avoir vérifié la liste, retirez `--dry-run` pour télécharger les fichiers.

Pour Flash-Next GGUF, un seul fichier principal par précision suffit à générer du texte. Pour utiliser MTP, ajoutez le `mtp-*.gguf` correspondant du dossier de même précision dans le dépôt d’origine. Le `MTP/` facultatif de MLX se trouve à la racine du dépôt d’origine avec un index et 14 fragments. Pour Qwen3.8-27B GGUF, prenez le projecteur de la quantification choisie. Le MTP BF16 séparé sert au décodage spéculatif. En INT4, INT8, FP8 et FP4 natifs, conservez les poids MTP référencés par l’index. Les poids d’origine d’Inkling comprennent aussi `mtp.safetensors`.

<a id="hy4"></a>

## Hy4 Flash

La racine du dépôt Hy4 contient les poids mixtes FP8/BF16. Pour NVFP4, prenez tout `NVFP4/`, y compris les fragments référencés par l’index. Pour MLX, choisissez tout `4bit/` ou `8bit/` avec les quatre fichiers `engram-*.bin` (61,47 GiB au total), `hy4_mlx/`, `dfly.safetensors`, `dfly_head.safetensors` et `vision.safetensors`. Utilisez un moteur compatible avec Hy4.

Pour Hy4 GGUF, prenez les neuf fragments d’une précision. Pour les images, ajoutez `hy4_trial22_mmproj.gguf` et placez ce projecteur à côté des fragments pour la détection automatique. Le pilote n’a pas testé l’inférence sur images. L’adaptateur PEFT indépendant exige de sélectionner explicitement une base `tencent/Hy4-flash-FP8` compatible.

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

Sur Mac avec puce Apple, sélectionnez le dépôt **MLX 4 bits** dans oMLX (environ **30,41 GiB**). Conservez les 69 fragments, l’index et le tokenizer natif. Vérifiez d’abord la prise en charge de Qwen4.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

Le téléchargeur intégré à oMLX 0.8.6rc2 a récupéré la liste exacte des fichiers MLX 4 bits du dépôt d’origine. Les empreintes et l’index ont été vérifiés, puis oMLX a détecté le modèle. Le seul essai de génération a donné `5` pour `2+3`. Aucun test d’image ni benchmark n’a été réalisé. oMLX bloque par défaut le code personnalisé. Pour Qwen4, nous avons activé `trust_remote_code` uniquement dans un processus isolé. Vérifiez le code avant d’activer cette option et réservez-la aux modèles de confiance.

Pour les autres moteurs, prévisualisez le téléchargement avec les commandes suivantes. Retirez `--dry-run` uniquement de la commande retenue.

Le dépôt Safetensors d’origine contient le FP8 à la racine et les formats INT4, INT8 et NVFP4 dans des dossiers distincts. Le dossier INT4 occupe environ **42,29 GiB**.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored \
  --include "INT4/*" \
  --local-dir ./models/qwen4-int4 --dry-run
```

Le dépôt Q4_K_M contient les 21 fragments et le projecteur visuel (**32,64 GiB** au total). Chargez le premier fragment avec une version compatible avec `qwen4exp`, le tokenizer natif, PLE IQ4_NL et HC. Le MTP est facultatif.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/qwen4-gguf --dry-run
```

<a id="inkling"></a>

## Inkling 2 Mini

Inkling produit du texte à partir de texte ou d’images. Pour les images dans llama.cpp, utilisez une version compatible avec `inkling2_loop` et `inkling2v`. L’exemple télécharge le modèle Q4_K_M et son projecteur visuel BF16. Les répertoires MLX `4bit/`, `6bit/` et `fp8-mxfp8/` contiennent chacun un modèle complet dont les poids des experts conservent leurs précisions mixtes d’origine.

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

Ce modèle génère du texte. Chargez un seul fichier GGUF avec une version de llama.cpp compatible avec LFM3. L’exemple sélectionne Q4_K_M. Le dépôt Safetensors propose aussi BF16 et plusieurs formats compressés. Les poids MLX 4 bits se trouvent à la racine du dépôt MLX.

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

GCSA-AiLab a fusionné le LoRA multimodal de Cua-S1 avec Qwen3.5-4B avant la conversion. [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/fr.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/fr.md)

Le modèle MLX 4 bits occupe environ **2,85 GiB**, processeur et module de vision BF16 compris.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

Le téléchargeur intégré à oMLX 0.8.6rc2 a récupéré la liste exacte des fichiers MLX 4 bits du dépôt d’origine. Les empreintes et l’index ont été vérifiés, puis oMLX a détecté le modèle. Le seul essai de génération a donné `5` pour `2+3`. Aucun test d’image ni benchmark n’a été réalisé.

Pour les captures d’écran au format GGUF, placez Q4_K_M et le projecteur F16 dans le même dossier, soit **3,18 GiB** au total.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

Le téléchargeur d’oMLX 0.8.6rc2 a récupéré le Q4_K_M et le projecteur F16 par nom de fichier dans le dépôt d’origine. Les empreintes et l’association automatique des fichiers ont été vérifiées. L’inférence exige un moteur compatible. Faute de Splash sur la machine de test, aucune inférence GGUF n’a été effectuée.

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

Dérivé communautaire de [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B), il accepte des images et du texte. Le dépôt Safetensors fournit le BF16 à la racine et les autres formats dans `FP8/`, `Int8/`, `Int4/` et `NVFP4/`. Le dépôt MLX fournit les poids 4 bits à la racine, ainsi que `6bit/`, `8bit/` et `BF16/`.

Pour traiter des images, chargez un GGUF du modèle de langage et `mmproj-LFM3-VL-F16.gguf` avec une version de llama.cpp qui prend en charge les images pour LFM3-VL. Exemple pour télécharger les deux fichiers avec Q4_K_M :

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Sur Apple Silicon, utilisez un MLX-VLM compatible avec LFM3-VL. La fiche indique des vérifications d’intégrité sur CPU, sans essai d’inférence sur appareil Apple. Les résultats d’évaluation portent sur le point de contrôle BF16 source.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/fr.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/fr.md)

Pour [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/fr.md) ou [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/fr.md), téléchargez `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` ou `GLM-5.3-Flash-Uncensored-Q8_0.gguf` et indiquez son chemin local. Ne chargez pas d’adaptateur LoRA séparé.
