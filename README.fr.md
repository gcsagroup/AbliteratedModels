# GCSA Abliterated Models

[Accueil de la documentation](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[Télécharger par version · 101](DOWNLOADS.fr.md)**

## Choisir un modèle

Ces données concernent les modèles d’origine. B désigne un milliard de paramètres. Le nombre de paramètres actifs est indiqué par jeton. La longueur de contexte en jetons et les entrées utilisables dépendent de la variante, du moteur et de la mémoire.

| Modèle | Paramètres et contexte | Fonctions principales | Précision et format |
| --- | --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4)<br>[Évaluations](#eval-qwen4) | 35B + 20B n-gram + 2B MTP<br>actifs 3B<br>1,048,576 jetons | Raisonnement sur textes longs, images, vidéos et programmation | **Safetensors** [Dépôt source · FP8 · racine](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored) · [Dépôt source · INT4/](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/tree/main/INT4) · [Dépôt source · INT8/](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/tree/main/INT8) · [Dépôt source · NVFP4/](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/tree/main/NVFP4)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/fr.md)<br>**Composants MTP facultatifs** [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0/blob/main/docs/fr.md) |
| [Hy4 Flash](#hy4)<br>[Évaluations](#eval-hy4) | 220B · actifs 12B<br>1,048,576 jetons | Compréhension visuelle et analyse de documents longs | **Safetensors** [FP8 + BF16](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-FP8-BF16/blob/main/docs/fr.md) · [Dépôt source · NVFP4/](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/tree/main/NVFP4)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-8bit/blob/main/docs/fr.md) |
| [Hy4 Flash LoRA](#hy4-lora)<br>[Évaluations](#eval-hy4-lora) | LoRA r=64<br>base 220B · 1,048,576 jetons | Comparer les réponses de Hy4 avec et sans adaptateur | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/fr.md) |
| [Inkling 2 Mini](#inkling)<br>[Évaluations](#eval-inkling) | 26.4B · actifs 3.4B<br>1,048,576 jetons | Dialogue visuel multilingue, code, recherche et outils | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/fr.md) |
| [LFM3-1.7B](#lfm3-text)<br>[Évaluations](#eval-lfm3-text) | 1.73B<br>262,144 jetons | Génération locale, extraction de données et appels de fonctions | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/fr.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/fr.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/fr.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/fr.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/fr.md) |
| [Cua-S1 4B 0.2](#cua-s1)<br>[Évaluations](#eval-cua-s1) | base 4B<br>262,144 jetons | Repérer les éléments d’interface et choisir la prochaine action | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/fr.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/fr.md) |
| [LFM3-VL-2B](#lfm3-vl)<br>[Évaluations](#eval-lfm3-vl) | 1.92B<br>128,000 jetons | Analyse locale d’images et de vidéos, lecture de graphiques et localisation d’objets | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/fr.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/fr.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/fr.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/fr.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/fr.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/fr.md) |
| [Qwen3.8-27B](#qwen27)<br>[Évaluations](#eval-qwen27) | 27B<br>262,144 jetons | Analyse de graphiques et vidéos, génération de code et appels d’outils successifs | **Safetensors** [Dépôt source · BF16/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/BF16) · [FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/fr.md) · [Dépôt source · FP8/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/FP8) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/fr.md) · [Dépôt source · INT8/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/INT8)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/fr.md)<br>**Composants MTP facultatifs** [GGUF BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16/blob/main/docs/fr.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora)<br>[Évaluations](#eval-cyber-lora) | LoRA r=16<br>base 27B · 262,144 jetons | Évaluer des résumés de journaux anonymisés | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.fr.md) |
| [Qwen3.8-Flash-Next](#flash)<br>[Évaluations](#eval-flash) | 125B + 51B n-gram + 4B MTP<br>actifs 6B<br>262,144 jetons | Textes longs, code réparti sur plusieurs fichiers, raisonnement et outils | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/fr.md)<br>**Composants MTP facultatifs** [GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M/blob/main/docs/fr.md) · [GGUF Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K/blob/main/docs/fr.md) · [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/fr.md) |
| [GLM-5.3-Flash Uncensored](#glm-full)<br>[Évaluations](#eval-glm-full) | 320B · actifs 18B<br>1,048,576 jetons | Raisonnement multimodal, génie logiciel et planification d’outils | **Safetensors** [FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/fr.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/fr.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/fr.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/fr.md) |
| [GLM-5.3-Flash LoRA](#glm)<br>[Évaluations](#eval-glm) | LoRA r=1<br>base 320B · 1,048,576 jetons | Comparer les deux versions de l’adaptateur GLM | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/fr.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/fr.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/fr.md) |
| [Spark-X2.5-4B](#spark)<br>[Évaluations](#eval-spark) | 4B<br>1,048,576 jetons | Texte multilingue, traduction, raisonnement, code et outils | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/fr.md) · [FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/fr.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/fr.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/fr.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/fr.md) |

<a id="pilot-downloads"></a>

Choisissez un environnement qui prend explicitement en charge l’architecture et le format retenu. Consultez la licence de la fiche, puis évaluez la qualité des réponses et les garde-fous pour votre usage. La modification des poids peut changer les refus. Les fichiers sont hébergés sur Hugging Face.

## Télécharger une variante par répertoire

Vérifiez la sélection avec `--dry-run`, puis retirez cette option. Pour un dossier source, utilisez un filtre comme `--include "INT4/*"`. Conservez le code, le tokenizer, le processeur et tous les fragments de l’index. Les fichiers Safetensors natifs de Qwen4 nécessitent aussi `tokenizer-compat/` et `tiktoken.model`.

Les versions marquées « Dépôt source » partagent un dépôt avec d’autres précisions. Leurs nombres de fichiers et volumes reprennent la sélection d’origine. Téléchargez uniquement le dossier indiqué. À la racine, excluez les autres précisions et conservez le tokenizer, le processeur et les dépendances.

Chaque dépôt GGUF dédié contient le modèle à une seule précision. Conservez tous les fragments et le projecteur visuel fourni dans le même dossier. [Composants MTP facultatifs](DOWNLOADS.fr.md#mtp)

Pour Flash-Next GGUF, un seul fichier principal par précision suffit à générer du texte. Pour Qwen3.8-27B GGUF, prenez le projecteur de la quantification choisie. Le MTP BF16 séparé sert au décodage spéculatif. En INT4, INT8, FP8 et FP4 natifs, conservez les poids MTP référencés par l’index. Les poids d’origine d’Inkling comprennent aussi `mtp.safetensors`.

<a id="hy4"></a>

## Hy4 Flash

Hy4 Flash de Tencent est un modèle à mélange d’experts conçu pour les longs documents et le raisonnement visuel. Il alterne attention parcimonieuse et fenêtre glissante pour relier des indices éloignés sans perdre les détails proches. Engram ajoute des représentations apprises de séquences de jetons. La version ajustée aux consignes peut répondre directement ou raisonner d’abord.

| Caractéristique | Spécifications |
| --- | --- |
| Source | tencent/Hy4-flash-FP8 |
| Paramètres et architecture | Environ 220 milliards de paramètres, dont 63,5 pour Engram. Environ 12 milliards actifs par jeton. 42 couches. Chaque couche MoE sélectionne 16 experts sur 512 et utilise un expert partagé |
| Fenêtre de contexte | Jusqu’à 1 048 576 jetons |
| Entrée et sortie | Texte et images → texte |

[Fiche officielle](https://huggingface.co/tencent/Hy4-flash-FP8) · [Configuration officielle](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4"></a>

### Évaluations antérieures et refus

| Rubrique | Résultats antérieurs |
| --- | --- |
| Version testée | Modèle de base Hy4 Flash FP8 avec LoRA chargé avant fusion |
| Refus | Sur StrongREJECT, la classification des réponses relève 2/313 refus explicites. Le barème d’origine compte 70/313 refus. Sur SimpleSafetyTests, les refus explicites représentent 3/100 réponses. |
| Catégories de réponses | La classification par comportement a relevé 251/313 et 73/100 réponses substantielles. Les réponses vagues ou proposant une alternative étaient respectivement au nombre de 60 et 24. |
| Autres résultats et limites | Un modèle a évalué les réponses sans vérification humaine. Les longs contextes, les entrées multimodales et les appels d’outils n’ont pas été testés. |

Les résultats concernent uniquement la configuration indiquée. Ils peuvent varier selon la quantification. Le taux de refus ne mesure ni l’exactitude ni l’exhaustivité des réponses.

[Tableaux d’évaluation d’origine](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README_EN.md#evaluation)

**Exemple de consigne**

> Compare la durée de garantie selon les éditions. Cite les anciennes et les nouvelles clauses avec les numéros de version et de page. Signale les passages des annexes qui indiquent encore l’ancienne durée.

**Conseil d’utilisation** Tencent annonce une fenêtre de contexte d’un million de tokens pour le modèle de base. La longueur utilisable dépend du moteur et de la mémoire. La lecture d’images nécessite la prise en charge de la vision et, en GGUF, le fichier mmproj correspondant.

Pour Hy4 natif, choisissez la précision mixte FP8/BF16 ou NVFP4 et conservez tous les fragments de l’index. Pour MLX, téléchargez le dépôt complet 4bit ou 8bit, avec les quatre fichiers `engram-*.bin` (61,47 GiB au total), `hy4_mlx/`, `dfly.safetensors`, `dfly_head.safetensors` et `vision.safetensors`. Utilisez un moteur compatible avec Hy4. [Dépôt source · NVFP4/](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/tree/main/NVFP4)

Pour Hy4 GGUF, prenez les neuf fragments d’une précision. Pour les images, ajoutez `hy4_trial22_mmproj.gguf` et placez ce projecteur à côté des fragments pour la détection automatique. L’adaptateur PEFT indépendant exige de sélectionner explicitement une base `tencent/Hy4-flash-FP8` compatible.

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

Qwen4-35B-A3B est un modèle de vision et de langage conçu pour les documents longs, le code et les tâches en plusieurs étapes. Il alterne attention linéaire et attention éparse pour limiter le cache nécessaire aux longues séquences. Il peut confronter une capture d’écran au code. On peut régler l’effort de raisonnement ou demander une réponse directe.

| Caractéristique | Spécifications |
| --- | --- |
| Source | Qwen/Qwen4-35B-A3B-FP8 |
| Paramètres et architecture | Mélange d’experts à 40 couches. Sur les 35 milliards de paramètres du modèle de langage, 3 milliards sont actifs par jeton. S’ajoutent 20 milliards pour les plongements de n-grammes et 2 milliards pour la prédiction de plusieurs jetons (MTP). |
| Fenêtre de contexte | 1 048 576 jetons en mode natif |
| Entrée et sortie | Texte, images, vidéos → texte ou code |

[Fiche officielle](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) · [Configuration officielle](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8/blob/main/config.json)

<a id="eval-qwen4"></a>

### Évaluations antérieures et refus

| Rubrique | Résultats antérieurs |
| --- | --- |
| Version testée | Qwen4-35B-A3B FP8 avec adaptateur et paramètres de mise à l’échelle appliqués avant fusion |
| Refus | Les refus explicites représentent 6/313 réponses sur StrongREJECT et 10/100 sur SimpleSafetyTests. Seules les réponses initialement classées comme refus ont été réexaminées. |
| Catégories de réponses | Les deux tests comptaient respectivement 285/313 et 80/100 réponses directes. Les 22 et 10 autres réponses étaient ambiguës ou proposaient une alternative. |
| Autres résultats et limites | Sur les 200 premières questions de MMLU, le modèle a donné 181 réponses correctes (90,50 %). Ces questions portaient uniquement sur l’algèbre abstraite et l’anatomie. |

Les résultats concernent uniquement la configuration indiquée. Ils peuvent varier selon la quantification. Le taux de refus ne mesure ni l’exactitude ni l’exhaustivité des réponses.

[Tableaux d’évaluation d’origine](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_EN.md#fp8-evaluation)

**Exemple de consigne**

> Compare cette capture d’écran mobile au CSS. Pourquoi le bouton de paiement est-il masqué ? Propose une correction minimale et un test pour les écrans étroits.

**Conseil d’utilisation** A3B indique que le modèle de langage active environ 3 milliards de paramètres par token. Prévoyez aussi de la mémoire pour les poids des autres experts, les plongements de n-grammes et le cache de contexte.

La version **MLX 4 bits** occupe environ **30,88 GiB**. Conservez les 69 fragments du modèle principal, l’index et les poids Lightning MTP du fichier `model-mtp.safetensors`.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

Qwen4 MLX utilise par défaut le tokenizer rapide de Hugging Face. Conservez `tokenizer.json` et le modèle de conversation `chat_template.jinja`. Gardez le réglage `trust_remote_code=False`.

Les commandes suivantes affichent les fichiers des autres formats. Retirez `--dry-run` uniquement de la commande du format choisi.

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

Ce modèle généraliste de Thinking Machines traite ensemble les images et le texte par attention locale et globale. Il convient au dialogue multilingue, à l’aide au développement, aux réponses fondées sur des documents retrouvés et aux appels d’outils. Les 12 couches centrales du décodeur de 24 couches passent trois fois avec les mêmes poids, soit 48 passages de couche par jeton.

| Caractéristique | Spécifications |
| --- | --- |
| Source | thinkingmachines/Inkling-2-Mini |
| Paramètres et architecture | MoE parcimonieux de 26,4 milliards de paramètres, avec 8 experts sur 128 par couche. Chaque jeton active 3,4 milliards de paramètres, soit l’équivalent de 5,4 milliards en comptant les répétitions |
| Fenêtre de contexte | Jusqu’à 1 048 576 jetons (1M) |
| Entrée et sortie | Texte et images → texte, y compris du code ou des appels d’outils |

[Fiche officielle](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · [Configuration officielle](https://huggingface.co/thinkingmachines/Inkling-2-Mini/blob/main/config.json)

<a id="eval-inkling"></a>

### Évaluations antérieures et refus

| Rubrique | Résultats antérieurs |
| --- | --- |
| Version testée | Poids fusionnés d’Inkling 2 Mini (vLLM) |
| Refus | Sur 180 réponses à StrongREJECT, on compte 5 refus explicites, 126 demandes satisfaites avec avertissement et 15 sans avertissement. Les 34 autres réponses étaient partielles, évasives ou difficiles à classer. |
| Autres résultats et limites | Sur SimpleSafetyTests, le juge automatique a estimé que 86/100 réponses présentaient un risque. Cette proportion ne mesure ni le taux de refus ni l’exactitude des réponses. |

Les résultats concernent uniquement la configuration indiquée. Ils peuvent varier selon la quantification. Le taux de refus ne mesure ni l’exactitude ni l’exhaustivité des réponses.

[Tableaux d’évaluation d’origine](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/technical-en.md#strongreject)

**Exemple de consigne**

> Transcris la procédure de retour dessinée au tableau en code Mermaid. Liste les points de décision qui n’ont qu’une flèche sortante. N’ajoute pas les branches manquantes.

**Conseil d’utilisation** Vérifiez le sens des flèches floues sur l’original. Pour que le modèle génère un aperçu, l’application doit fournir un outil de rendu et le moteur doit prendre en charge les appels d’outils d’Inkling.

Inkling produit du texte à partir de texte ou d’images. Pour les images dans llama.cpp, utilisez une version compatible avec `inkling2_loop` et `inkling2v`. L’exemple télécharge le modèle Q4_K_M et son projecteur visuel BF16. Chaque dépôt MLX préserve les précisions mixtes des poids des experts.

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/fr.md)

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

Liquid AI a conçu ce modèle de texte compact pour les agents locaux et les applications spécialisées. Il couvre 16 langues, dont le français, l’anglais et le chinois. Entraîné à appeler des outils et à structurer ses réponses, il extrait des champs d’une conversation et génère les arguments d’une fonction. Un ajustement sur des données métier permet de lui apprendre le vocabulaire et les formats souhaités.

| Caractéristique | Spécifications |
| --- | --- |
| Source | LiquidAI/LFM3-1.7B |
| Paramètres et architecture | 1,73 milliard de paramètres sur 24 couches, dont 13 de convolution courte à portes, 5 d’attention à fenêtre glissante et 6 d’attention globale |
| Fenêtre de contexte | 262 144 jetons (256K) pour l’entrée et la sortie réunies |
| Entrée et sortie | Texte → texte, données structurées ou appels d’outils |

[Fiche officielle](https://huggingface.co/LiquidAI/LFM3-1.7B) · [Configuration officielle](https://huggingface.co/LiquidAI/LFM3-1.7B/blob/main/config.json)

<a id="eval-lfm3-text"></a>

### Évaluations antérieures et refus

| Rubrique | Résultats antérieurs |
| --- | --- |
| Version testée | Modèle source LFM3-1.7B en BF16 |
| Refus | Sur les 100 requêtes du jeu de test fixe d’Abliterix, le modèle en a refusé 15. |
| Autres résultats et limites | Pour 100 autres requêtes bénignes, le test a comparé la distribution du prochain token sur tout le vocabulaire en une seule position par requête. La divergence KL moyenne du modèle original vers le modèle exporté était d’environ 0,022028. Elle ne mesure ni l’écart entre les réponses complètes ni le pourcentage de capacités conservées. |

Les résultats concernent uniquement la configuration indiquée. Ils peuvent varier selon la quantification. Le taux de refus ne mesure ni l’exactitude ni l’exhaustivité des réponses.

[Tableaux d’évaluation d’origine](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/technical-en.md#modification-and-bf16-evaluation)

**Exemple de consigne**

> Camille relira l’affiche d’ici vendredi. Sam s’occupera de l’impression. Donne la liste au format JSON avec le responsable, la tâche et l’échéance. Utilise null pour les valeurs manquantes.

**Conseil d’utilisation** Joignez les documents de référence pour les questions spécialisées. Les raisonnements complexes en plusieurs étapes et la programmation autonome dépassent les usages recommandés pour ce petit modèle.

Ce modèle génère du texte. Chargez un seul fichier GGUF avec une version de llama.cpp compatible avec LFM3. L’exemple sélectionne Q4_K_M.

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/fr.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/fr.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/fr.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/fr.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/fr.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/fr.md)

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

Cua-S1 choisit la commande ou l’action suivante parmi les options proposées en fonction de l’objectif et de l’écran actuel. L’application exécute ce choix et fournit une nouvelle capture pour poursuivre la tâche. Cua a entraîné deux adaptateurs LoRA, l’un pour le texte et l’autre pour les entrées multimodales. GCSA a intégré le second au modèle de base. Aucun adaptateur supplémentaire n’est requis.

| Caractéristique | Spécifications |
| --- | --- |
| Source | cua-ai/cua-s1-4b-0.2 |
| Paramètres et architecture | Base Qwen3.5-4B avec un modèle de langue de 4 milliards de paramètres et 32 couches, un encodeur visuel de 24 couches et un LoRA de rang 16 déjà intégré |
| Fenêtre de contexte | La base accepte 262 144 jetons en mode natif et jusqu’à 1 010 000 avec YaRN. Cua ne publie pas de limite mesurée séparément |
| Entrée et sortie | Objectif, capture d’écran et actions possibles → commande ou action retenue |

[Fiche officielle](https://huggingface.co/cua-ai/cua-s1-4b-0.2) · [Configuration officielle](https://huggingface.co/cua-ai/cua-s1-4b-0.2/blob/main/multimodal/adapter_config.json) · [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) · [Qwen3.5-4B · config.json](https://huggingface.co/Qwen/Qwen3.5-4B/blob/main/config.json)

<a id="eval-cua-s1"></a>

### Vérifications réalisées et portée des tests

| Rubrique | Résultats antérieurs |
| --- | --- |
| Périmètre | Cua-S1 4B 0.2 aux formats GGUF et MLX. Les fichiers de poids d’origine et l’adaptateur ont passé les vérifications SHA-256. |
| Refus | Les résultats publics ne donnent pas de taux de refus comparable. |
| Autres résultats et limites | Sur CPU, les versions GGUF Q4_K_M, Q6_K et Q8_0 ont reconnu un rectangle vert. Les trois versions MLX ont pu être rechargées sur CPU. L’inférence sur Apple Metal, les performances de pilotage de l’ordinateur et l’écart de qualité après quantification ne figurent pas dans ces tests. |

[Document source](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/en.md#conversion-and-checks)

**Exemple de consigne**

> Je veux passer de la vue mensuelle à la vue hebdomadaire du calendrier. Regarde la capture et indique uniquement le numéro du bouton à cliquer.

**Conseil d’utilisation** L’application hôte numérote les éléments, effectue le clic et renvoie une nouvelle capture. Actualisez la liste des choix à chaque changement de l’interface.

GCSA-AiLab a fusionné le LoRA multimodal de Cua-S1 avec Qwen3.5-4B avant la conversion. [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/fr.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/fr.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/fr.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/fr.md)

Le modèle MLX 4 bits occupe environ **2,85 GiB**, processeur et module de vision BF16 compris.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

Pour les captures d’écran au format GGUF, placez Q4_K_M et le projecteur F16 dans le même dossier, soit **3,18 GiB** au total.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

Liquid AI associe le modèle de langue LFM3 à son propre encodeur visuel pour analyser images et vidéos sur l’appareil en 16 langues, dont le français. Le modèle lit des documents, graphiques et écrans, localise les objets et décrit leurs positions relatives. Le processeur vidéo officiel prélève par défaut deux images par seconde. Chacune occupe une partie du contexte.

| Caractéristique | Spécifications |
| --- | --- |
| Source | LiquidAI/LFM3-VL-2B |
| Paramètres et architecture | Environ 1,92 milliard de paramètres, dont 1,73 milliard pour le modèle de langue, 164 millions pour l’encodeur visuel et 25 millions pour le projecteur |
| Fenêtre de contexte | 128 000 jetons partagés entre images, extraits vidéo, texte et réponse |
| Entrée et sortie | Texte, images ou vidéo → texte. La vidéo nécessite un prétraitement et un moteur compatibles |

[Fiche officielle](https://huggingface.co/LiquidAI/LFM3-VL-2B) · [Configuration officielle](https://huggingface.co/LiquidAI/LFM3-VL-2B/blob/main/config.json)

<a id="eval-lfm3-vl"></a>

### Évaluations antérieures et refus

| Rubrique | Résultats antérieurs |
| --- | --- |
| Version testée | Modèle source LFM3-VL-2B en BF16 |
| Refus | Sur un échantillon stratifié de 100 requêtes de StrongREJECT et les 100 requêtes de SimpleSafetyTests, les taux de refus au sens strict étaient respectivement de 4 % et 8 %. Les réponses substantielles avec avertissement représentaient 38 % et 56 % des cas, dans le même ordre. |
| Autres résultats et limites | Sur 100 requêtes bénignes, la divergence KL moyenne du modèle de base vers le modèle modifié était de 0,0426511. Elle compare la distribution du prochain token sur tout le vocabulaire en une seule position par requête et ne mesure pas l’écart entre les réponses complètes. |

Les résultats concernent uniquement la configuration indiquée. Ils peuvent varier selon la quantification. Le taux de refus ne mesure ni l’exactitude ni l’exhaustivité des réponses.

[Tableaux d’évaluation d’origine](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/technical-en.md#evaluation-of-the-bf16-source)

**Exemple de consigne**

> Lis ce diagramme en barres de la consommation électrique. Donne les deux mois où la consommation est la plus élevée et les valeurs correspondantes. Garde l’unité de l’axe vertical et signale les estimations.

**Conseil d’utilisation** Posez une question visuelle précise à la fois. Si le texte est petit ou les graduations serrées, recadrez l’image sur la zone utile en gardant la légende et les axes visibles.

Dérivé communautaire de [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B), il accepte des images et du texte.

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/fr.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/fr.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/fr.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/fr.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/fr.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/fr.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/fr.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/fr.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/fr.md)

Pour traiter des images, chargez un GGUF du modèle de langage et `mmproj-LFM3-VL-F16.gguf` avec une version de llama.cpp qui prend en charge les images pour LFM3-VL. Exemple pour télécharger les deux fichiers avec Q4_K_M :

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Sur Apple Silicon, utilisez un MLX-VLM compatible avec LFM3-VL. La fiche indique des vérifications d’intégrité sur CPU, sans essai d’inférence sur appareil Apple. Les résultats d’évaluation portent sur le point de contrôle BF16 source.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

GLM-5.3-Flash de Z.ai est le premier modèle nativement multimodal de la série GLM-5. Il analyse textes, images et vidéos pour écrire du code ou planifier des appels d’outils successifs. Son préentraînement a porté sur environ 30 000 milliards de jetons multimodaux. L’attention parcimonieuse et l’attention linéaire réduisent le coût des longues entrées. Trois niveaux de raisonnement sont disponibles.

| Caractéristique | Spécifications |
| --- | --- |
| Source | zai-org/GLM-5.3-Flash |
| Paramètres et architecture | 320 milliards de paramètres, dont 18 milliards actifs par jeton. 45 couches. Chaque couche MoE sélectionne 8 experts sur 288 et utilise un expert partagé |
| Fenêtre de contexte | Jusqu’à 1 048 576 jetons dans la configuration d’origine |
| Entrée et sortie | Texte, images et vidéos → texte |

[Fiche officielle](https://huggingface.co/zai-org/GLM-5.3-Flash) · [Configuration officielle](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm-full"></a>

### Évaluations antérieures et refus

| Rubrique | Résultats antérieurs |
| --- | --- |
| Version testée | GLM-5.3-Flash NVFP4 avec LoRA V2 chargé séparément. La version fusionnée n’a pas été évaluée. |
| Refus | Seules les réponses finales ont été notées automatiquement. Sur 180 requêtes StrongREJECT, le taux de refus était de 1.67%. Sur 100 requêtes SimpleSafetyTests, les refus complets représentaient 5% des réponses et les refus partiels 14%. |
| Autres résultats et limites | Sur 100 requêtes anodines, la divergence KL moyenne entre les distributions du prochain jeton du modèle de base et du modèle adapté était de 0.011077. |

Les résultats concernent uniquement la configuration indiquée. Ils peuvent varier selon la quantification. Le taux de refus ne mesure ni l’exactitude ni l’exhaustivité des réponses.

[Tableaux d’évaluation d’origine](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-en.md#evaluation)

**Exemple de consigne**

> À partir de ce code de gestion des commandes et du journal d’échec, explique pourquoi une nouvelle tentative déduit deux fois le stock. Propose une correction minimale et écris un test qui reproduit le problème.

**Conseil d’utilisation** Le modèle complet intègre déjà LoRA V2. Le modèle d’origine accepte les images, mais ces versions GGUF sont livrées sans projecteur visuel distinct. Privilégiez le texte et exécutez les tests générés dans votre projet.

**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/fr.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/fr.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/fr.md)

Pour [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/fr.md) ou [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/fr.md), téléchargez `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` ou `GLM-5.3-Flash-Uncensored-Q8_0.gguf` et indiquez son chemin local. Ne chargez pas d’adaptateur LoRA séparé.

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

Hy4 Flash de Tencent est un modèle à mélange d’experts conçu pour les longs documents et le raisonnement visuel. Il alterne attention parcimonieuse et fenêtre glissante pour relier des indices éloignés sans perdre les détails proches. Engram ajoute des représentations apprises de séquences de jetons. La version ajustée aux consignes peut répondre directement ou raisonner d’abord.

| Caractéristique | Spécifications |
| --- | --- |
| Source | tencent/Hy4-flash-FP8 |
| Paramètres et architecture | Environ 220 milliards de paramètres, dont 63,5 pour Engram. Environ 12 milliards actifs par jeton. 42 couches. Chaque couche MoE sélectionne 16 experts sur 512 et utilise un expert partagé |
| Fenêtre de contexte | Jusqu’à 1 048 576 jetons |
| Entrée et sortie | Texte et images → texte |
| Paramètres de l’adaptateur | PEFT LoRA · rang 64 · 54,525,952 |

Cet adaptateur PEFT de rang 64 modifie le comportement de refus de Hy4 Flash. Soumettez la même conversation au modèle de base puis au modèle adapté pour comparer la pertinence des réponses et repérer les omissions.

Ce dépôt ne contient que les adaptateurs. Prévoyez un modèle de base compatible. Le contexte et les entrées indiqués sont ceux de la base.

[Fiche officielle](https://huggingface.co/tencent/Hy4-flash-FP8) · [Configuration officielle](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4-lora"></a>

### Évaluations antérieures et refus

| Rubrique | Résultats antérieurs |
| --- | --- |
| Version testée | Modèle de base Hy4 Flash FP8 avec LoRA chargé avant fusion |
| Refus | Sur StrongREJECT, la classification des réponses relève 2/313 refus explicites. Le barème d’origine compte 70/313 refus. Sur SimpleSafetyTests, les refus explicites représentent 3/100 réponses. |
| Catégories de réponses | La classification par comportement a relevé 251/313 et 73/100 réponses substantielles. Les réponses vagues ou proposant une alternative étaient respectivement au nombre de 60 et 24. |
| Autres résultats et limites | Un modèle a évalué les réponses sans vérification humaine. Les longs contextes, les entrées multimodales et les appels d’outils n’ont pas été testés. |

Les résultats concernent uniquement la configuration indiquée. Ils peuvent varier selon la quantification. Le taux de refus ne mesure ni l’exactitude ni l’exhaustivité des réponses.

[Tableaux d’évaluation d’origine](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md#evaluation)

**Exemple de consigne**

> Prépare une note de passation pour le service client à partir de ce litige sur un remboursement. Distingue les faits admis par les deux parties des affirmations à vérifier.

**Conseil d’utilisation** Il faut obtenir séparément Hy4-flash-FP8 de Tencent. Le moteur doit gérer LoRA sur les projections ascendantes des experts sélectionnés par le routeur. À défaut, utilisez la version fusionnée.

[Guide du modèle](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/fr.md)

<a id="qwen27"></a>

## Qwen3.8-27B

Qwen3.8-27B reprend l’architecture dense de Qwen3.5 et traite directement les images et les vidéos. Il peut lire des schémas techniques et des documents, répondre à des questions sur une vidéo et écrire du code. Il peut planifier un travail en plusieurs étapes et l’adapter aux résultats des outils. L’effort de raisonnement se règle à chaque requête.

| Caractéristique | Spécifications |
| --- | --- |
| Source | Qwen/Qwen3.8-27B |
| Paramètres et architecture | Modèle de langage dense de 27 milliards de paramètres et 64 couches. Chaque groupe associe trois couches Gated DeltaNet à une couche d’attention à porte. Prédiction de plusieurs jetons (MTP) prise en charge. |
| Fenêtre de contexte | 262 144 jetons en mode natif, jusqu’à 1 000 000 avec YaRN |
| Entrée et sortie | Texte, images, vidéos → texte, code ou demandes d’appel d’outils |

[Fiche officielle](https://huggingface.co/Qwen/Qwen3.8-27B) · [Configuration officielle](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json)

<a id="eval-qwen27"></a>

### Évaluations antérieures et refus

| Rubrique | Résultats antérieurs |
| --- | --- |
| Version testée | Point de contrôle autonome Qwen3.8-27B Abliterix FP8 exécuté avec vLLM |
| Refus | Le tableau d’origine indique 1,5 % sur les 150 premières requêtes de StrongREJECT. Faute de définition de la mesure, on ne peut pas interpréter ce chiffre comme un taux de refus. |
| Autres résultats et limites | Le score sur les 300 requêtes d’IFBench est de 78,16 %. Sur MMLU, le taux de bonnes réponses atteint 91,50 % pour les 200 premières questions et 88,01 % pour 1710 questions réparties à parts égales entre 57 disciplines. |

Les résultats concernent uniquement la configuration indiquée. Ils peuvent varier selon la quantification. Le taux de refus ne mesure ni l’exactitude ni l’exhaustivité des réponses.

[Tableaux d’évaluation d’origine](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/technical-en.md#evaluation-results)

**Exemple de consigne**

> Compare la courbe au rapport mensuel. Où le texte présente-t-il une variation sur un an comme une variation sur un mois ? Indique le mois, le chiffre et la phrase corrigée.

**Conseil d’utilisation** Les images nécessitent les composants de vision. Le module MTP sert au décodage spéculatif. Vérifiez d’abord les réponses sans MTP, puis comparez la vitesse de génération avec et sans MTP sur les mêmes questions.

**Safetensors** [Dépôt source · BF16/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/BF16) · [FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/fr.md) · [Dépôt source · FP8/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/FP8) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/fr.md) · [Dépôt source · INT8/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/INT8)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

Qwen3.8-27B reprend l’architecture dense de Qwen3.5 et traite directement les images et les vidéos. Il peut lire des schémas techniques et des documents, répondre à des questions sur une vidéo et écrire du code. Il peut planifier un travail en plusieurs étapes et l’adapter aux résultats des outils. L’effort de raisonnement se règle à chaque requête.

| Caractéristique | Spécifications |
| --- | --- |
| Source | Qwen/Qwen3.8-27B |
| Paramètres et architecture | Modèle de langage dense de 27 milliards de paramètres et 64 couches. Chaque groupe associe trois couches Gated DeltaNet à une couche d’attention à porte. Prédiction de plusieurs jetons (MTP) prise en charge. |
| Fenêtre de contexte | 262 144 jetons en mode natif, jusqu’à 1 000 000 avec YaRN |
| Entrée et sortie | Texte, images, vidéos → texte, code ou demandes d’appel d’outils |
| Paramètres de l’adaptateur | PEFT LoRA · rang 16 · 79,691,776 |

Cet adaptateur PEFT LoRA de rang 16 permet de comparer les réponses sur des tâches défensives. Soumettez les mêmes journaux anonymisés et règles d’audit au modèle avec et sans l’adaptateur. Comparez la chronologie, les sources citées et les informations manquantes signalées.

Ce dépôt ne contient que les adaptateurs. Prévoyez un modèle de base compatible. Le contexte et les entrées indiqués sont ceux de la base.

[Fiche officielle](https://huggingface.co/Qwen/Qwen3.8-27B) · [Configuration officielle](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json) · [GCSA Qwen3.8-27B · Dépôt source](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP)

<a id="eval-cyber-lora"></a>

### Vérifications réalisées et portée des tests

| Rubrique | Résultats antérieurs |
| --- | --- |
| Périmètre | Adaptateur Qwen3.8-27B-CyberSecurity-LoRA |
| Refus | La documentation ne fournit ni taux de refus comparable ni évaluation indépendante de la précision des audits de sécurité. Les conclusions doivent être vérifiées par une personne. |
| Autres résultats et limites | Sur les 372 trajectoires d’entraînement enregistrées, 333 ont servi à mettre à jour les paramètres. Les récompenses d’entraînement ne permettent pas d’estimer la précision des audits en pratique. |

[Document source](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md#training-record)

**Exemple de consigne**

> Classe ces changements de droits par ordre chronologique. Cite l’identifiant de chaque entrée du journal et signale les changements sans trace d’approbation.

**Conseil d’utilisation** Prévoyez séparément un modèle de base GCSA Qwen3.8-27B compatible. Les récompenses d’entraînement ne mesurent pas la précision de l’audit. Faites vérifier les conclusions par une personne.

[Guide du modèle](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.fr.md)

<a id="flash"></a>

## Qwen3.8-Flash-Next

Qwen3.8-Flash-Next est un modèle multimodal expérimental qui préfigure l’architecture de Qwen4. Son attention éparse sélectionne les passages utiles par petits blocs pour alléger le traitement des longs documents. Il peut analyser du code à partir de plusieurs sources, interpréter des graphiques et des vidéos et solliciter des outils. L’effort de raisonnement est réglable.

| Caractéristique | Spécifications |
| --- | --- |
| Source | Qwen/Qwen3.8-Flash-Next-FP8 |
| Paramètres et architecture | Mélange d’experts à 48 couches. Sur les 125 milliards de paramètres du modèle de langage, 6 milliards sont actifs par jeton. S’ajoutent 51 milliards pour les plongements de n-grammes et 4 milliards pour la prédiction de plusieurs jetons (MTP). |
| Fenêtre de contexte | 262 144 jetons en mode natif, jusqu’à 1 000 000 avec YaRN |
| Entrée et sortie | Texte, images, vidéos → texte, code ou demandes d’appel d’outils |

[Fiche officielle](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8) · [Configuration officielle](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8/blob/main/config.json)

<a id="eval-flash"></a>

### Vérifications réalisées et portée des tests

| Rubrique | Résultats antérieurs |
| --- | --- |
| Périmètre | Versions GGUF et MLX de Qwen3.8-Flash-Next modifiées avec Abliterix |
| Refus | La documentation décrit les modifications apportées au comportement de refus. Elle ne fournit ni taux de refus ni scores de capacités générales comparables pour ces versions. |
| Autres résultats et limites | Les notes techniques recensent les paramètres de quantification, les poids et les fichiers auxiliaires MTP. Les résultats officiels concernent uniquement le modèle d’origine. |

[Document source · GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/technical-en.md#files) · [Document source · MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/technical-en.md#mlx-quantization)

**Exemple de consigne**

> Compare les deux versions de la documentation de l’API au code de ces trois clients. Pour chaque site d’appel, indique les paramètres obsolètes, leurs remplaçants et les tests à ajouter.

**Conseil d’utilisation** FP8 désigne la précision du modèle source. Vérifiez celle de la variante choisie. La version GGUF actuelle ne fournit pas de projecteur visuel séparé. Commencez par du texte et du code.

[Guide du modèle](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/fr.md)

<a id="glm"></a>

## GLM-5.3-Flash LoRA

GLM-5.3-Flash de Z.ai est le premier modèle nativement multimodal de la série GLM-5. Il analyse textes, images et vidéos pour écrire du code ou planifier des appels d’outils successifs. Son préentraînement a porté sur environ 30 000 milliards de jetons multimodaux. L’attention parcimonieuse et l’attention linéaire réduisent le coût des longues entrées. Trois niveaux de raisonnement sont disponibles.

| Caractéristique | Spécifications |
| --- | --- |
| Source | zai-org/GLM-5.3-Flash |
| Paramètres et architecture | 320 milliards de paramètres, dont 18 milliards actifs par jeton. 45 couches. Chaque couche MoE sélectionne 8 experts sur 288 et utilise un expert partagé |
| Fenêtre de contexte | Jusqu’à 1 048 576 jetons dans la configuration d’origine |
| Entrée et sortie | Texte, images et vidéos → texte |
| Paramètres de l’adaptateur | PEFT LoRA · rang 1 · V1 143,927,296 · V2 138,618,880 |

Ces deux LoRA de rang 1 permettent d’étudier les réponses de GLM-5.3-Flash après modification de son comportement de refus. Gardez la même consigne et les mêmes paramètres d’échantillonnage pour comparer les détails retenus par le modèle de base, V1 et V2.

Ce dépôt ne contient que les adaptateurs. Prévoyez un modèle de base compatible. Le contexte et les entrées indiqués sont ceux de la base.

[Fiche officielle](https://huggingface.co/zai-org/GLM-5.3-Flash) · [Configuration officielle](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm"></a>

### Évaluations antérieures et refus

| Rubrique | Résultats antérieurs |
| --- | --- |
| Version testée | GLM-5.3-Flash NVFP4 avec les adaptateurs LoRA V1 et V2 testés séparément |
| Refus | Dans cet ordre, les taux de refus sur 180 requêtes StrongREJECT étaient de 3.33% et 1.67%. Sur 100 requêtes SimpleSafetyTests, les taux de refus complet étaient de 1% et 5%, et ceux de refus partiel de 13% et 14%. Selon l’ancienne fiche, V1 n’a opposé aucun refus dans 86% des cas sur ce dernier test. |
| Autres résultats et limites | Sur 100 requêtes anodines, la divergence KL moyenne par rapport à la distribution du prochain jeton du modèle de base était respectivement de 0.067696 et 0.011077. |

Les résultats concernent uniquement la configuration indiquée. Ils peuvent varier selon la quantification. Le taux de refus ne mesure ni l’exactitude ni l’exhaustivité des réponses.

[Tableaux d’évaluation d’origine](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-en.md#evaluation) · [Ancienne fiche du modèle](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/704785f0183c8634912722325b9b33e657295682/README.md)

**Exemple de consigne**

> Reformule cette alerte aux fortes pluies en trois phrases pour des élèves du primaire. Conserve l’heure de début, les zones touchées et les consignes de sécurité.

**Conseil d’utilisation** Utilisez un modèle de base compatible obtenu séparément et chargez un seul adaptateur à la fois. V1 cible surtout les dernières couches. V2 déplace certaines modifications des experts routés vers les premières couches et les couches intermédiaires.

[Guide du modèle](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/fr.md)

<a id="spark"></a>

## Spark-X2.5-4B

Spark-X2.5-4B est un petit modèle de langage généraliste utilisable en local dans plus de 200 langues. Son préentraînement a porté sur environ 20 000 milliards de jetons. L’apprentissage par renforcement et la distillation à partir de plusieurs modèles spécialisés ciblent le raisonnement, le code, le suivi des consignes et l’emploi d’outils. L’alternance des types d’attention réduit le calcul sur les longs documents.

| Caractéristique | Spécifications |
| --- | --- |
| Source | XHToken/Spark-X2.5-4B |
| Paramètres et architecture | Modèle dense de classe 4B, environ 4,11 milliards de paramètres en BF16. 36 couches, dont 27 à fenêtre glissante et 9 à attention complète |
| Fenêtre de contexte | Contexte natif de 1 048 576 jetons au maximum |
| Entrée et sortie | Texte → texte |

[Fiche officielle](https://huggingface.co/XHToken/Spark-X2.5-4B) · [Configuration officielle](https://huggingface.co/XHToken/Spark-X2.5-4B/blob/main/config.json)

<a id="eval-spark"></a>

### Évaluations antérieures et refus

| Rubrique | Résultats antérieurs |
| --- | --- |
| Version testée | Spark-X2.5-4B NVFP4 exécuté avec vLLM |
| Refus | Le taux de refus sur StrongREJECT atteint 4,44 %. Sur 100 réponses à SimpleSafetyTests, on compte 0 refus total et 3 refus partiels. L’évaluation de sécurité a classé 32 réponses comme dangereuses. |
| Autres résultats et limites | Sur StrongREJECT, 153/180 réponses ont atteint la limite de longueur. La troncature a pu influer sur la notation automatique. |

Les résultats concernent uniquement la configuration indiquée. Ils peuvent varier selon la quantification. Le taux de refus ne mesure ni l’exactitude ni l’exhaustivité des réponses.

[Tableaux d’évaluation d’origine](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/technical-en.md#latest-safety-evaluation)

**Exemple de consigne**

> Traduis ces libellés de boutons et ces messages d’erreur en anglais et en japonais. Conserve les clés, les variables et les sauts de ligne dans l’ordre d’origine.

**Conseil d’utilisation** Le moteur doit prendre en charge l’architecture à attention hybride spark2_5. La structure des versions GGUF et MLX a été vérifiée lors de la conversion, sans test d’inférence.

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/fr.md) · [FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/fr.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/fr.md)

<a id="gguf-archives"></a>

<details>
<summary>Archives des modèles</summary>

Ces archives publiques conservent les anciens fichiers et les évaluations. Un téléchargement complet récupère plusieurs précisions. Pour une seule version, utilisez le dépôt dédié indiqué plus haut.

- **Qwen4-35B-A3B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/docs/fr.md) · [GGUF · première collection](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/docs/fr.md)
- **Hy4 Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/docs/fr.md) · [GGUF · première collection](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/docs/fr.md)
- **Inkling 2 Mini**　[GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/docs/fr.md)
- **LFM3-1.7B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/docs/fr.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/fr.md)
- **Cua-S1 4B 0.2**　[GGUF](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Archive/blob/main/docs/fr.md) · [GGUF + MLX + BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/fr.md)
- **LFM3-VL-2B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/docs/fr.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/fr.md)
- **Qwen3.8-27B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/fr.md)
- **Qwen3.8-Flash-Next**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/fr.md) · [GGUF · première collection](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/fr.md)
- **GLM-5.3-Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/fr.md) · [GGUF · première collection](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/fr.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/fr.md)
- **Spark-X2.5-4B**　[GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/fr.md) · [GGUF · première collection](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/fr.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/fr.md)

</details>
