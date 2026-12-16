# GCSA Abliterated Models

[Accueil de la documentation](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[Télécharger par version · 101](DOWNLOADS.fr.md)**

Dans oMLX, recherchez l’identifiant complet du dépôt et vérifiez le format et la précision à la fin du nom. Cua-S1 dispose de trois dépôts MLX et de quatre dépôts GGUF. Les dépôts d’origine servent de référence. Leur téléchargement intégral récupère plusieurs versions.

## Choisir un modèle

Les consignes proposées sont des exemples. La prise en charge des images, des vidéos et des outils dépend des fichiers de la variante choisie et du moteur utilisé.

| Modèle | Exemples de tâches | Précision et format |
| --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4) | Diagnostiquer un défaut d’interface à partir du code et de captures, puis rédiger des tests | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/fr.md) |
| [Hy4 Flash](#hy4) | Retrouver les modifications et les passages concernés dans de longs documents | [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/fr.md) |
| [Hy4 Flash LoRA](#hy4-lora) | Comparer les réponses de Hy4 avec et sans adaptateur | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/fr.md) |
| [Inkling 2 Mini](#inkling) | Convertir un croquis en code de diagramme | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/fr.md) |
| [LFM3-1.7B](#lfm3-text) | Extraire localement des champs et produire du JSON ou des arguments d’outils | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/fr.md) |
| [Cua-S1 4B 0.2](#cua-s1) | Choisir la prochaine action parmi les options d’une capture d’écran | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/fr.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| [LFM3-VL-2B](#lfm3-vl) | Lire des reçus, graphiques et captures sur l’appareil | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/fr.md) |
| [Qwen3.8-27B](#qwen27) | Vérifier la cohérence des rapports et graphiques, avec décodage MTP en option | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/fr.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora) | Comparer des résumés de journaux anonymisés sur une base compatible | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.fr.md) |
| [Qwen3.8-Flash-Next](#flash) | Suivre les changements d’API dans la documentation et le code pour préparer une migration | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/fr.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | Repérer les erreurs à partir du code et des journaux et créer des tests de régression | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/fr.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/fr.md) |
| [GLM-5.3-Flash LoRA](#glm) | Comparer les réponses de V1 et V2 sur la même base GLM | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/fr.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/fr.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/fr.md) |
| [Spark-X2.5-4B](#spark) | Dialoguer en plusieurs langues, traduire une interface et expliquer de courts extraits de code | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/fr.md) |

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

Hy4 Flash répond à des questions sur de longs documents et des images. Il peut comparer plusieurs éditions d’un manuel, l’historique des révisions et les annexes pour relever les modifications et les incohérences clause par clause.

**Exemple de consigne**

> Compare la durée de garantie selon les éditions. Cite les anciennes et les nouvelles clauses avec les numéros de version et de page. Signale les passages des annexes qui indiquent encore l’ancienne durée.

**Conseil d’utilisation** Tencent annonce une fenêtre de contexte d’un million de tokens pour le modèle de base. La longueur utilisable dépend du moteur et de la mémoire. La lecture d’images nécessite la prise en charge de la vision et, en GGUF, le fichier mmproj correspondant.

[Modèle source](https://huggingface.co/tencent/Hy4-flash-FP8)

La racine du dépôt Hy4 contient les poids mixtes FP8/BF16. Pour NVFP4, prenez tout `NVFP4/`, y compris les fragments référencés par l’index. Pour MLX, choisissez tout `4bit/` ou `8bit/` avec les quatre fichiers `engram-*.bin` (61,47 GiB au total), `hy4_mlx/`, `dfly.safetensors`, `dfly_head.safetensors` et `vision.safetensors`. Utilisez un moteur compatible avec Hy4.

Pour Hy4 GGUF, prenez les neuf fragments d’une précision. Pour les images, ajoutez `hy4_trial22_mmproj.gguf` et placez ce projecteur à côté des fragments pour la détection automatique. Le pilote n’a pas testé l’inférence sur images. L’adaptateur PEFT indépendant exige de sélectionner explicitement une base `tencent/Hy4-flash-FP8` compatible.

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

Ce modèle généraliste à mélange d’experts peut raisonner sur de longs textes et produire des explications, du code et des tests. Si le moteur prend en charge la vision, il peut aussi interpréter des images et des vidéos, par exemple pour repérer un défaut de mise en page sur une capture d’écran.

**Exemple de consigne**

> Compare cette capture d’écran mobile au CSS. Pourquoi le bouton de paiement est-il masqué ? Propose une correction minimale et un test pour les écrans étroits.

**Conseil d’utilisation** A3B indique que le modèle de langage active environ 3 milliards de paramètres par token. Prévoyez aussi de la mémoire pour les poids des autres experts, les plongements de n-grammes et le cache de contexte.

[Modèle source](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)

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

Inkling 2 Mini repose sur un mélange d’experts à activation sélective. Il combine images et texte pour produire des explications ou du code, par exemple pour transformer un croquis en diagramme modifiable.

**Exemple de consigne**

> Transcris la procédure de retour dessinée au tableau en code Mermaid. Liste les points de décision qui n’ont qu’une flèche sortante. N’ajoute pas les branches manquantes.

**Conseil d’utilisation** Vérifiez le sens des flèches floues sur l’original. Pour que le modèle génère un aperçu, l’application doit fournir un outil de rendu et le moteur doit prendre en charge les appels d’outils d’Inkling.

[Modèle source](https://huggingface.co/thinkingmachines/Inkling-2-Mini)

Inkling produit du texte à partir de texte ou d’images. Pour les images dans llama.cpp, utilisez une version compatible avec `inkling2_loop` et `inkling2v`. L’exemple télécharge le modèle Q4_K_M et son projecteur visuel BF16. Les répertoires MLX `4bit/`, `6bit/` et `fp8-mxfp8/` contiennent chacun un modèle complet dont les poids des experts conservent leurs précisions mixtes d’origine.

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

LFM3-1.7B est un modèle de texte compact pour les assistants locaux. Il peut extraire des champs de messages, produire des données structurées et renseigner les arguments d’un outil à partir de sa définition.

**Exemple de consigne**

> Camille relira l’affiche d’ici vendredi. Sam s’occupera de l’impression. Donne la liste au format JSON avec le responsable, la tâche et l’échéance. Utilise null pour les valeurs manquantes.

**Conseil d’utilisation** Joignez les documents de référence pour les questions spécialisées. Les raisonnements complexes en plusieurs étapes et la programmation autonome dépassent les usages recommandés pour ce petit modèle.

[Modèle source](https://huggingface.co/LiquidAI/LFM3-1.7B)

Ce modèle génère du texte. Chargez un seul fichier GGUF avec une version de llama.cpp compatible avec LFM3. L’exemple sélectionne Q4_K_M. Le dépôt Safetensors propose aussi BF16 et plusieurs formats compressés. Les poids MLX 4 bits se trouvent à la racine du dépôt MLX.

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

À partir d’une capture d’écran et d’un objectif, Cua-S1 choisit un élément ou une action dans une liste de possibilités. Il peut ainsi guider un assistant de bureau dans une interface.

**Exemple de consigne**

> Je veux passer de la vue mensuelle à la vue hebdomadaire du calendrier. Regarde la capture et indique uniquement le numéro du bouton à cliquer.

**Conseil d’utilisation** L’application hôte numérote les éléments, effectue le clic et renvoie une nouvelle capture. Actualisez la liste des choix à chaque changement de l’interface.

[Modèle source](https://huggingface.co/cua-ai/cua-s1-4b-0.2)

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

LFM3-VL-2B répond sur votre appareil à des questions sur des images. Il peut extraire des champs d’un reçu, lire des graphiques ou repérer un bouton sur une capture d’écran.

**Exemple de consigne**

> Lis ce diagramme en barres de la consommation électrique. Donne les deux mois où la consommation est la plus élevée et les valeurs correspondantes. Garde l’unité de l’axe vertical et signale les estimations.

**Conseil d’utilisation** Posez une question visuelle précise à la fois. Si le texte est petit ou les graduations serrées, recadrez l’image sur la zone utile en gardant la légende et les axes visibles.

[Modèle source](https://huggingface.co/LiquidAI/LFM3-VL-2B)

Dérivé communautaire de [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B), il accepte des images et du texte. Le dépôt Safetensors fournit le BF16 à la racine et les autres formats dans `FP8/`, `Int8/`, `Int4/` et `NVFP4/`. Le dépôt MLX fournit les poids 4 bits à la racine, ainsi que `6bit/`, `8bit/` et `BF16/`.

Pour traiter des images, chargez un GGUF du modèle de langage et `mmproj-LFM3-VL-F16.gguf` avec une version de llama.cpp qui prend en charge les images pour LFM3-VL. Exemple pour télécharger les deux fichiers avec Q4_K_M :

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Sur Apple Silicon, utilisez un MLX-VLM compatible avec LFM3-VL. La fiche indique des vérifications d’intégrité sur CPU, sans essai d’inférence sur appareil Apple. Les résultats d’évaluation portent sur le point de contrôle BF16 source.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

GLM-5.3-Flash peut croiser le cahier des charges, le code et les journaux de tests pour diagnostiquer un défaut. Il peut suivre les appels entre fichiers, proposer un correctif et rédiger un test de non-régression.

**Exemple de consigne**

> À partir de ce code de gestion des commandes et du journal d’échec, explique pourquoi une nouvelle tentative déduit deux fois le stock. Propose une correction minimale et écris un test qui reproduit le problème.

**Conseil d’utilisation** Le modèle complet intègre déjà LoRA V2. Le modèle d’origine accepte les images, mais ces versions GGUF sont livrées sans projecteur visuel distinct. Privilégiez le texte et exécutez les tests générés dans votre projet.

[Modèle source](https://huggingface.co/zai-org/GLM-5.3-Flash)

**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/fr.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/fr.md)

Pour [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/fr.md) ou [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/fr.md), téléchargez `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` ou `GLM-5.3-Flash-Uncensored-Q8_0.gguf` et indiquez son chemin local. Ne chargez pas d’adaptateur LoRA séparé.

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

Cet adaptateur PEFT de rang 64 modifie le comportement de refus de Hy4 Flash. Soumettez la même conversation au modèle de base puis au modèle adapté pour comparer la pertinence des réponses et repérer les omissions.

**Exemple de consigne**

> Prépare une note de passation pour le service client à partir de ce litige sur un remboursement. Distingue les faits admis par les deux parties des affirmations à vérifier.

**Conseil d’utilisation** Il faut obtenir séparément Hy4-flash-FP8 de Tencent. Le moteur doit gérer LoRA sur les projections ascendantes des experts sélectionnés par le routeur. À défaut, utilisez la version fusionnée.

[Modèle source](https://huggingface.co/tencent/Hy4-flash-FP8)

[Guide du modèle](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/fr.md)

<a id="qwen27"></a>

## Qwen3.8-27B

Le modèle de base multimodal dense comprend le texte, les images et la vidéo. Vous pouvez régler l’effort de raisonnement. Le modèle produit des réponses, du code ou des appels d’outils à exécuter par l’application. Il peut par exemple vérifier les chiffres d’un rapport à l’aide de ses graphiques.

**Exemple de consigne**

> Compare la courbe au rapport mensuel. Où le texte présente-t-il une variation sur un an comme une variation sur un mois ? Indique le mois, le chiffre et la phrase corrigée.

**Conseil d’utilisation** Les images nécessitent les composants de vision. Le module MTP sert au décodage spéculatif. Vérifiez d’abord les réponses sans MTP, puis comparez la vitesse de génération avec et sans MTP sur les mêmes questions.

[Modèle source](https://huggingface.co/Qwen/Qwen3.8-27B)

[Guide du modèle](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/fr.md)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

Cet adaptateur PEFT LoRA de rang 16 permet de comparer les réponses sur des tâches défensives. Soumettez les mêmes journaux anonymisés et règles d’audit au modèle avec et sans l’adaptateur. Comparez la chronologie, les sources citées et les informations manquantes signalées.

**Exemple de consigne**

> Classe ces changements de droits par ordre chronologique. Cite l’identifiant de chaque entrée du journal et signale les changements sans trace d’approbation.

**Conseil d’utilisation** Prévoyez séparément un modèle de base GCSA Qwen3.8-27B compatible. Les récompenses d’entraînement ne mesurent pas la précision de l’audit. Faites vérifier les conclusions par une personne.

[Modèle source](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP)

[Guide du modèle](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.fr.md)

<a id="flash"></a>

## Qwen3.8-Flash-Next

Ce modèle expérimental à mélange d’experts traite de longs textes grâce à une attention parcimonieuse. Il peut raisonner par étapes, écrire du code et proposer des appels d’outils. Il peut par exemple comparer plusieurs documents au code pour évaluer l’impact d’un changement d’API et préparer une migration.

**Exemple de consigne**

> Compare les deux versions de la documentation de l’API au code de ces trois clients. Pour chaque site d’appel, indique les paramètres obsolètes, leurs remplaçants et les tests à ajouter.

**Conseil d’utilisation** FP8 désigne la précision du modèle source. Vérifiez celle de la variante choisie. La version GGUF actuelle ne fournit pas de projecteur visuel séparé. Commencez par du texte et du code.

[Modèle source](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8)

[Guide du modèle](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/fr.md)

<a id="glm"></a>

## GLM-5.3-Flash LoRA

Ces deux LoRA de rang 1 permettent d’étudier les réponses de GLM-5.3-Flash après modification de son comportement de refus. Gardez la même consigne et les mêmes paramètres d’échantillonnage pour comparer les détails retenus par le modèle de base, V1 et V2.

**Exemple de consigne**

> Reformule cette alerte aux fortes pluies en trois phrases pour des élèves du primaire. Conserve l’heure de début, les zones touchées et les consignes de sécurité.

**Conseil d’utilisation** Utilisez un modèle de base compatible obtenu séparément et chargez un seul adaptateur à la fois. V1 cible surtout les dernières couches. V2 déplace certaines modifications des experts routés vers les premières couches et les couches intermédiaires.

[Modèle source](https://huggingface.co/zai-org/GLM-5.3-Flash)

[Guide du modèle](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/fr.md)

<a id="spark"></a>

## Spark-X2.5-4B

Spark-X2.5-4B est un modèle de texte de 4 milliards de paramètres adapté au dialogue multilingue, à la traduction, à la reformulation et à l’explication de courts extraits de code. Pour localiser un logiciel, fournissez les textes de l’interface et un glossaire en précisant le format à conserver.

**Exemple de consigne**

> Traduis ces libellés de boutons et ces messages d’erreur en anglais et en japonais. Conserve les clés, les variables et les sauts de ligne dans l’ordre d’origine.

**Conseil d’utilisation** Le moteur doit prendre en charge l’architecture à attention hybride spark2_5. La structure des versions GGUF et MLX a été vérifiée lors de la conversion, sans test d’inférence.

[Modèle source](https://huggingface.co/XHToken/Spark-X2.5-4B)

[Guide du modèle](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/fr.md)
