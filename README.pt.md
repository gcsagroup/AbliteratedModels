# GCSA Abliterated Models

[Página inicial da documentação](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[Baixar por versão · 101](DOWNLOADS.pt.md)**

No oMLX, pesquise o identificador completo do repositório e confirme o formato e a precisão no fim do nome. O Cua-S1 tem três repositórios MLX e quatro GGUF. Use as coleções originais como referência. A transferência integral inclui várias versões.

## Escolher um modelo

| Modelo | Apresentação | Precisão e formato |
| --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4) | Modelo integrado a partir de Qwen4-35B-A3B-FP8 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/pt.md) |
| [Hy4 Flash](#hy4) | Modelo Tencent Hy4 Flash com adaptador integrado | [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/pt.md)<br>[PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/pt.md) |
| [Inkling 2 Mini](#inkling) | Modelo com mistura esparsa de especialistas, para texto e imagens | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/pt.md) |
| [LFM3-1.7B](#lfm3-text) | Modelo de geração de texto com 1,7 mil milhões de parâmetros | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/pt.md) |
| [Cua-S1 4B 0.2](#cua-s1) | Qwen3.5-4B com o adaptador multimodal do Cua-S1 incorporado | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/pt.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| [LFM3-VL-2B](#lfm3-vl) | Imagens e texto como entrada | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/pt.md) |
| Qwen3.8-27B | Modelo de visão e linguagem de 27B; MTP opcional | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/pt.md) |
| Qwen3.8-27B CyberSecurity LoRA | Adaptador PEFT para uma base Qwen3.8-27B compatível | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.pt.md) |
| Qwen3.8-Flash-Next | Derivado experimental do modelo multimodal MoE em FP8 | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/pt.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | Modelo completo com LoRA v2 incorporado | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/pt.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/pt.md) |
| GLM-5.3-Flash LoRA | Adaptadores de posto 1; requer uma base compatível | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/pt.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/pt.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/pt.md) |
| Spark-X2.5-4B | Geração de texto de 4B com arquitetura personalizada | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/pt.md) |

<a id="pilot-downloads"></a>

## Exemplos para oMLX

[Qwen4 MLX 4-bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [Cua-S1 MLX 4-bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/pt.md) · [Cua-S1 GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/pt.md)

Os resultados de GGUF também incluem as coleções antigas. No oMLX, procure `gcsa cua q4` para encontrar Q4_K_M, `gcsa cua gguf-q` para comparar Q4, Q6 e Q8 ou `gcsa cua gguf bf16` para BF16.

Cada repositório GGUF dedicado contém o modelo numa só precisão. Guarde os fragmentos e o projetor visual incluído na mesma pasta. Se precisar do ficheiro MTP separado, obtenha a versão correspondente no repositório de origem.

Escolha um ambiente de execução que suporte explicitamente a arquitetura e o formato escolhido. Consulte a licença na ficha e avalie a qualidade das respostas e as proteções para a sua utilização. As alterações aos pesos podem afetar as recusas. Os ficheiros são alojados no Hugging Face.

## Transferir uma variante por diretório

Consulte a seleção com `--dry-run`. Repita `--include` para cada padrão ou indique os nomes exatos dos ficheiros. Para uma variante na raiz, exclua apenas os outros diretórios de quantificação. Conserve o código, o tokenizador, o processador, os fragmentos referenciados no índice e os subdiretórios necessários. Qwen4 requer `tokenizer-compat/` e `tiktoken.model`. Na versão LFM3 BF16 ou MLX de 4 bits na raiz, exclua apenas os subdiretórios das restantes variantes. Quando a lista corresponder aos ficheiros pretendidos, retire `--dry-run` para iniciar a transferência.

O Flash-Next GGUF tem um ficheiro principal por precisão, suficiente para gerar texto. Para usar MTP, acrescente o `mtp-*.gguf` da mesma quantificação no repositório de origem. No MLX, o `MTP/` opcional está na raiz do repositório de origem e contém o índice e 14 fragmentos. Para Qwen3.8-27B GGUF, escolha o projetor da quantificação correspondente. O MTP BF16 separado destina-se à descodificação especulativa. Em INT4, INT8, FP8 e FP4 nativos, mantenha os pesos MTP referenciados no índice. O modelo Inkling de origem inclui também `mtp.safetensors`.

<a id="hy4"></a>

## Hy4 Flash

A raiz do repositório Hy4 contém os pesos mistos FP8/BF16. Para NVFP4, transfira `NVFP4/` por inteiro com todos os fragmentos referenciados no índice. Para MLX, escolha `4bit/` ou `8bit/` por inteiro, incluindo os quatro ficheiros `engram-*.bin` (61,47 GiB no total), `hy4_mlx/`, `dfly.safetensors`, `dfly_head.safetensors` e `vision.safetensors`. Use um motor compatível com Hy4.

Para Hy4 GGUF, transfira os nove fragmentos de uma precisão. Para imagens, inclua `hy4_trial22_mmproj.gguf` e coloque o projetor junto dos fragmentos locais para permitir a deteção automática. A inferência de imagens ficou fora do piloto. Para o adaptador PEFT separado, indique explicitamente uma base `tencent/Hy4-flash-FP8` compatível.

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

Num Mac com Apple Silicon, escolha o repositório dedicado **MLX de 4 bits** no oMLX (cerca de **30,41 GiB**). Guarde os 69 fragmentos, o índice e o tokenizador nativo. Confirme primeiro o suporte para Qwen4.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

O gestor de transferências do oMLX 0.8.6rc2 obteve os ficheiros MLX de 4 bits a partir de uma lista exata do repositório original. Verificámos os hashes e o índice, e o oMLX reconheceu o modelo. O único teste de texto devolveu `5` para `2+3`. Não realizámos testes de imagem nem de desempenho. Por predefinição, o oMLX bloqueia código personalizado. No teste do Qwen4, ativámos `trust_remote_code` apenas num processo isolado. Reveja o código antes de ativar esta opção e utilize-a apenas com modelos de confiança.

Para outros ambientes, utilize os comandos seguintes para pré-visualizar a transferência. Retire `--dry-run` apenas do comando escolhido.

O repositório Safetensors original contém FP8 na raiz e INT4, INT8 e NVFP4 em diretórios separados. O diretório INT4 ocupa cerca de **42,29 GiB**.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored \
  --include "INT4/*" \
  --local-dir ./models/qwen4-int4 --dry-run
```

O Q4_K_M inclui os 21 fragmentos e o projetor visual (**32,64 GiB** no total). Carregue o primeiro fragmento com uma versão compatível com `qwen4exp`, o tokenizador nativo, PLE IQ4_NL e HC. O MTP é opcional.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/qwen4-gguf --dry-run
```

<a id="inkling"></a>

## Inkling 2 Mini

O Inkling gera texto a partir de texto e imagens. Para usar imagens no llama.cpp, escolha uma versão compatível com `inkling2_loop` e `inkling2v`. O exemplo transfere o modelo Q4_K_M e o seu projetor visual BF16. Os diretórios MLX `4bit/`, `6bit/` e `fp8-mxfp8/` contêm modelos completos que preservam a precisão mista dos pesos originais dos especialistas.

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

Este modelo gera texto. Carregue um único ficheiro GGUF numa versão do llama.cpp compatível com LFM3. O exemplo seleciona Q4_K_M. O repositório Safetensors também contém BF16 e vários formatos comprimidos. Os pesos MLX de 4 bits estão na raiz do repositório MLX.

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

O GCSA-AiLab integrou o LoRA multimodal do Cua-S1 no Qwen3.5-4B antes da conversão. [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/pt.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/pt.md)

A versão MLX de 4 bits ocupa cerca de **2,85 GiB**, incluindo o processador e o componente visual em BF16.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

O gestor de transferências do oMLX 0.8.6rc2 obteve os ficheiros MLX de 4 bits a partir de uma lista exata do repositório original. Verificámos os hashes e o índice, e o oMLX reconheceu o modelo. O único teste de texto devolveu `5` para `2+3`. Não realizámos testes de imagem nem de desempenho.

Para utilizar capturas de ecrã com GGUF, guarde o Q4_K_M e o projetor F16 no mesmo diretório. Os dois ficheiros ocupam **3,18 GiB**.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

O gestor de transferências do oMLX 0.8.6rc2 obteve o Q4_K_M e o projetor F16 pelo nome dos ficheiros no repositório original. Os hashes e a associação automática foram verificados. A inferência requer um motor compatível. A máquina de teste não tinha o Splash, pelo que não realizámos inferência em GGUF.

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

Este derivado comunitário de [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) aceita imagens e texto. O repositório Safetensors tem BF16 na raiz e outros formatos em `FP8/`, `Int8/`, `Int4/` e `NVFP4/`. O repositório MLX tem pesos de 4 bits na raiz, com alternativas em `6bit/`, `8bit/` e `BF16/`.

Para processar imagens, carregue um GGUF do modelo de linguagem juntamente com `mmproj-LFM3-VL-F16.gguf` numa compilação do llama.cpp que suporte imagens para LFM3-VL. Exemplo para transferir os dois ficheiros com Q4_K_M:

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Em Apple Silicon, use uma versão do MLX-VLM com suporte para LFM3-VL. A ficha regista verificações de integridade em CPU, sem ensaio de inferência em equipamento Apple. A avaliação abrange apenas o checkpoint BF16 de origem.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/pt.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/pt.md)

Para [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/pt.md) ou [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/pt.md), transfira `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` ou `GLM-5.3-Flash-Uncensored-Q8_0.gguf` e indique o caminho local correspondente. Não carregue um adaptador LoRA separado.
