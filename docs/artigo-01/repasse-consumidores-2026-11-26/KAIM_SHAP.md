# Artigo 05 · pacote SHAP para Kaim

**Estado em 17/12/2026:** o pacote está pronto e verificado, e o DeepExplainer foi **validado para o checkpoint global** em um ensaio pequeno de compatibilidade (seção 4a): aditividade habilitada e satisfeita, 81 atribuições finitas por fluxo. Isso mostra que o método funciona com esta CNN; **não avalia a qualidade nem a estabilidade das explicações** e não cobre os checkpoints locais.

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

Isto é uma **validação de compatibilidade do método**, não uma análise de importância de features. O hash SHA-256 dos 500 registros do CSV do background, em ordem crescente (int64 little-endian), é `45179853905f4e3b921b873267d1922ed488325954a1546f3b19bb949d59525d`. A lista de registros, o lote e os arrays ficam no acervo local.

Invólucro usado (o checkpoint carregado com `weights_only=True`, `CNN1D` do pacote):

```python
class Logit(nn.Module):                      # logit de DDoS antes da sigmoide
    def __init__(self, base): super().__init__(); self.base = base
    def forward(self, x): return self.base(x)[0].unsqueeze(1)   # forma [N, 1]
modelo.eval()                                 # gradientes habilitados
explicador = shap.DeepExplainer(Logit(modelo).eval(), background_normalizado)   # 500 x 81, float32
atribuicoes = explicador.shap_values(lote_normalizado, check_additivity=True)    # 8 x 81
```

## 4a. Resultado do ensaio de 17/12/2026 — **validado para o checkpoint global**

| Item | Resultado |
| --- | --- |
| Alvo e modelo | Logit de DDoS, checkpoint global `37db7d4f…400f3`, CPU, modo de avaliação, gradientes habilitados |
| Background e lote | 500 BENIGN do treino final (seed 23) e 8 fluxos do treino final (4 BENIGN e 4 DDoS) fora do background; conferidos como pertencentes ao treino final, disjuntos entre si e com interseção zero com a reserva (22 verificações, sem reabrir o CSV de sexta) |
| Atribuições | 81 finitas em cada um dos 8 fluxos |
| Valor esperado | −13,909295 (a média dos logits do background, calculada à parte, é −13,909295) |
| Aditividade | `check_additivity=True` satisfeita. Resíduo `logit − (valor esperado + soma das atribuições)` com módulo máximo de **5,0e-6** (5,2e-6 no recálculo independente em float64; logits de −13,90 a −9,30 nos BENIGN e de 4,79 a 5,95 nos DDoS) |
| Repetição | Segundo processo: atribuições idênticas bit a bit |
| Avisos | Apenas um `DeprecationWarning` do NumPy (`__array_wrap__`). Nenhum aviso de operador não suportado |
| Tempo | 0,16 s no explicador; 6,4 s no comando completo |
| Ambiente | Python 3.14.4, PyTorch 2.12.1+cpu, NumPy 2.3.5, **SHAP 0.54.1** (PyPI), SciPy 1.18.1, pandas 3.1.2, scikit-learn 1.10.0. Venv novo, separado do ambiente de reprodução do Artigo 01. Torch e NumPy como no lock de inferência do pacote; sem desvio de Python |

Limites: oito fluxos e um background; resultado de compatibilidade, não de qualidade das explicações. A aditividade confirma consistência numérica do DeepExplainer com este modelo, não que as atribuições sejam a melhor explicação. Os cinco checkpoints locais não foram explicados.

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

- Definir o protocolo da análise SHAP do artigo (tamanho do lote, agregação das atribuições, uso dos modelos locais). Isto está fora do ensaio de compatibilidade.
- Os scripts do ensaio (seleção do background, explicador e conferências) e a lista exata de pacotes ficam no acervo local de Willian e **não estão no ZIP**. Peça-os a Willian se quiser repetir o ensaio.
- Confirmar o recebimento do ZIP e a permissão de circulação.

Fonte: relatórios locais do Artigo 05 de 17/12/2026 (preparação, 22:24:01 BRT, e validação com SHAP, registrado na mesma pasta `secfednet-local/artigo-05/execucoes/2026-12-17/`) e o [inventário](ACERVO_CANAIS.csv). Os relatórios não são versionados.
