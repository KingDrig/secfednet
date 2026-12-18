# Artigo 05 · pacote SHAP para Kaim

**Estado em 17/12/2026:** o pacote está pronto e verificado. A validação do DeepExplainer **segue pendente**: o pacote `shap` não está instalado no ambiente do projeto e a instalação aguarda autorização separada. A **aditividade ainda não foi medida**. Não há resultado de explicação neste repasse.

## 1. O ZIP e como recebê-lo

| Item | Valor |
| --- | --- |
| Arquivo | `secfednet-shap-fedavg3.zip` |
| Tamanho | 1.414.041 bytes, 35 arquivos |
| SHA-256 | `9eac2d389dbbc6e7e4eec030507b896fe51be4f634d0f6c0b8903a079b5bab92` (igual ao [inventário](ACERVO_CANAIS.csv), linha `ZIP-SHAP`) |
| Canal | Willian coordena o repasse pelo canal autorizado, separado do Git. O inventário marca o ZIP como "revisar permissão", por conter pesos e índices de linhas: confirme o recebimento e a permissão com Willian. |

O ZIP não está neste repositório. Ao recebê-lo:

```bash
sha256sum -- secfednet-shap-fedavg3.zip      # compare com o hash acima
mkdir pacote-shap && python3 -m zipfile -e secfednet-shap-fedavg3.zip pacote-shap
cd pacote-shap && sha256sum -c SHA256SUMS --quiet
```

`validar_pacote.py`, dentro do ZIP, refaz as conferências sem dataset (ambiente PyTorch conforme `requirements.lock`; instruções no README interno).

## 2. Sequência de leitura dos arquivos internos

1. `README.md`: uso, comandos e a ordem de recuperação dos dados.
2. `contrato.json`: ordem literal das 81 features, normalização, classes e limiar.
3. `INDICES.md`: significado dos índices, filtros do treino e como recuperar as features.
4. `PROVENIENCIA.json`: origem, hashes e arquivos reaproveitados do Artigo 01.

## 3. Modelo de referência

CNN-1D **binária BENIGN × DDoS**, FedAvg de **três rodadas**, cinco clientes, Adam lr 0,001, **81 features** do CICIDS2017 corrigido, 254.074 fluxos no treino final (203.880 BENIGN e 50.194 DDoS). O pacote tem **um checkpoint global**, `modelos/global_zip.pt`, SHA-256 `37db7d4f6d0123786cc4ed5227d670edb1344c07089e8ff6910c6446e57400f3`, e **cinco locais regenerados** da rodada 3. Os locais e os índices foram regenerados em 25/11/2026, porque o original só guardava contagens. A reprodução recompôs o global byte a byte e as mesmas métricas. O cliente 2 não tem DDoS no treino.

## 4. Protocolo proposto para o ensaio

| Elemento | Definição |
| --- | --- |
| Modelo | Checkpoint global, em modo de avaliação, CPU, com gradientes habilitados. |
| Alvo | **Logit de DDoS antes da sigmoide**. `CNN1D.forward` devolve a tupla (logit, embedding), então o explicador precisa de um invólucro que retorne só o logit. |
| Entrada | Valores brutos normalizados **uma única vez** com a média e o desvio do checkpoint (float64, depois float32). |
| Background | **500 fluxos BENIGN do treino final**, sorteados sem reposição com **seed 23** (`numpy.random.default_rng(23)`, a partir das posições BENIGN em ordem crescente). |
| Explicar | Um lote pequeno do treino final, fora do background. |
| Teste de sexta | **Reservado**: não usar como background, não materializar e não rodar inferência sobre ele. |
| Verificação | Aditividade habilitada; registrar por fluxo logit, valor esperado e resíduo, além das versões de Python, PyTorch e SHAP. |

Isto é uma **validação de compatibilidade do método**, não uma análise de importância de features. No ensaio de preparação de 17/12/2026, a seleção do background foi verificada e se repetiu idêntica; o hash SHA-256 dos 500 registros do CSV, em ordem crescente (int64 little-endian), é `45179853905f4e3b921b873267d1922ed488325954a1546f3b19bb949d59525d`. A lista de registros e os arrays ficam no acervo local. O resultado dessa validação continua **pendente**.

## 5. Base de dados exigida

O contrato exige o **CICIDS2017 corrigido (CNS2022)**, com 81 features, e **não** o CSV de 78 features de Gabriel.

| Item | Valor |
| --- | --- |
| ZIP | `CICIDS2017_improved.zip`, 343.549.013 bytes, SHA-256 `97fdb91d339e2d8cf5627f981b831e5e7e400b981c58181c451a38fd03c48883` |
| Membro | `friday.csv`, SHA-256 dos bytes descompactados `ebd499e6f23bd59f9cb81bec28178491b02b925fa5640a24215c9437d79482d0`, 91 colunas |
| Fonte | Distribuição dos autores: `https://intrusion-detection.distrinet-research.be/CNS2022/Datasets/CICIDS2017_improved.zip` |

O dataset não está no pacote nem neste repositório. Para obtê-lo, peça a Willian a cópia local verificada ou baixe da fonte dos autores e confira os dois hashes antes de usar. O `friday.csv` contém também as linhas do teste reservado; use só os registros do treino final listados em `indices_particao.npz`.

## 6. O que fica fora do Git

ZIPs, checkpoints, dados, índices por fluxo, arrays, logs brutos e as saídas do ensaio permanecem no acervo local e circulam apenas pelo canal de Willian. Esta página registra hashes e regras, sem esses conteúdos.

## 7. Pendências

- Autorização para instalar `shap` em ambiente separado e rodar o DeepExplainer. A disponibilidade de wheels do `shap` e de suas dependências para Python 3.14.4 com PyTorch 2.12.1+cpu não foi verificada.
- Medir a aditividade e registrar avisos de operadores, resíduos e tempo.
- Decidir depois explicador, alvo ou background alternativos, se a checagem falhar.
- Confirmar o recebimento do ZIP e a permissão de circulação.

Fonte: relatório local do Artigo 05 de 17/12/2026 às 22:24:01 BRT, `RELATORIO_2026-12-17_22-24-01_BRT_validacao_shap_deepexplainer.md`, em `secfednet-local/artigo-05/execucoes/2026-12-17/`, e o [inventário](ACERVO_CANAIS.csv). O relatório não é versionado.
