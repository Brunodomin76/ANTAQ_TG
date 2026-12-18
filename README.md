# ANTAQ_TG — Análise da Eficiência Operacional em Portos Brasileiros

Códigos em Python usados no Trabalho de Graduação (FATEC São José dos Campos, curso de Logística) que deu origem ao artigo:

> **Análise da Eficiência Operacional em Portos Brasileiros**
> *Analysis of Operational Efficiency in Brazilian Harbour*
> Revista Ciências Exatas, v. 30, n. 2, 2024 — Universidade de Taubaté (ISSN 1516-2893)
> Apresentado oralmente no Congresso **CIMATECH 2024** da Fatec São José dos Campos (12/12/2024).
>
> 📄 Artigo: <https://periodicos.unitau.br/exatas/article/view/3908/2409>
> 🔗 DOI: [10.69609/1516-2893.2024.v30.n2.a3908](https://doi.org/10.69609/1516-2893.2024.v30.n2.a3908)

---

## Sobre o projeto

A eficiência dos portos afeta diretamente o custo final dos produtos exportados e, por consequência, a competitividade do país. Este projeto:

1. **Coleta e integra** as bases públicas do *Estatístico Aquaviário* da ANTAQ (Agência Nacional de Transportes Aquaviários), que somam mais de 3 milhões de linhas por ano;
2. **Calcula indicadores operacionais** dos navios no porto (tempos de espera e de operação, prancha média em t/h);
3. **Prepara os dados para a Análise Envoltória de Dados (DEA)**, comparando os terminais que movimentam **soja** (mercadoria `1201`);
4. Alimenta os **dashboards em Power BI** usados na análise.

### Fluxo do trabalho

```
ANTAQ (Atracacao.txt + Carga.txt)
        │
        ▼
Python / Pandas ── limpeza, cruzamento por IDAtracacao, cálculo de indicadores
        │
        ├──► CSV para Power BI (dashboards de movimentação, esperas e prancha)
        │
        └──► Ranking por terminal (input/outputs) ──► Modelo DEA (executado em R)
```

---

## Estrutura do repositório

| Pasta / arquivo | O que faz |
|---|---|
| [`v1_Data Analysis - ANTAQ/ANTAQ.py`](v1_Data%20Analysis%20-%20ANTAQ/ANTAQ.py) | **Versão 1 – análise geral.** Lê os arquivos de atracação e carga de um ano, calcula os tempos do navio no porto e a prancha operacional e exporta um CSV consolidado para o Power BI. |
| [`v2_ANTAQ - Movement Analysis/Main.py`](v2_ANTAQ%20-%20Movement%20Analysis/Main.py) | **Versão 2 – ponto de entrada.** Pergunta o ano (2010 até o atual), baixa os `.zip` diretamente do site da ANTAQ, extrai os `.txt` para `tmp/` e chama o processamento. Reaproveita os arquivos já baixados quando o ano não é o atual. |
| [`v2_ANTAQ - Movement Analysis/Data_Process.py`](v2_ANTAQ%20-%20Movement%20Analysis/Data_Process.py) | **Versão 2 – processamento para a DEA.** Filtra a soja (`CDMercadoria == 1201`), cruza carga e atracação e gera, por terminal de origem, o ranking com as variáveis do modelo. Salva `Rank de <ano>.csv`. |

### Indicadores calculados (v1)

Todos em horas, a partir das datas de cada atracação:

| Indicador | Cálculo |
|---|---|
| `Espera_Atracação` | Data Atracação − Data Chegada |
| `Espera_Operação` | Data Início Operação − Data Atracação |
| `Operação` | Data Término Operação − Data Início Operação |
| `Espera_Desatracação` | Data Desatracação − Data Término Operação |
| `t/h` (prancha) | Peso bruto da carga ÷ tempo de operação |

### Variáveis da DEA (v2)

Cada terminal (código `Origem` da ANTAQ, ex.: `BRRO013`) é uma DMU.

| Tipo | Variável | Coluna gerada |
|---|---|---|
| Input | Quantidade de berços utilizados | `IDBerco_Qtd` |
| Output | Total de carga bruta movimentada (t) | `VLPesoCargaBruta_Total` |
| Output | Quantidade de atracações | `Atracacao_Qtd` |

O modelo DEA foi executado em **R** a partir desse CSV (o script R não faz parte deste repositório).

---

## Como executar

### Requisitos

- Python 3.9 ou superior
- Bibliotecas: `pandas`, `numpy`, `requests`

```bash
pip install pandas numpy requests
```

### Versão 2 (recomendada — baixa os dados sozinha)

```bash
cd "v2_ANTAQ - Movement Analysis"
python Main.py
```

Digite o ano desejado quando solicitado. O ranking é salvo como `Rank de <ano>.csv` na mesma pasta do script.

> ⚠️ `Main.py` importa `from data_processing import process_txt_files`, mas o arquivo se chama `Data_Process.py`. Antes de rodar, ajuste a linha para `from Data_Process import process_txt_files` (ou renomeie o arquivo).

### Versão 1

1. Baixe no [Estatístico Aquaviário da ANTAQ](https://web3.antaq.gov.br/ea/sense/download.html) os arquivos de **Atracação** e **Carga** do ano desejado e salve-os como `<ano>atracacao.csv` e `<ano>carga.csv`.
2. No início de `ANTAQ.py`, ajuste as variáveis `ANTAQ` (pasta dos arquivos) e `ANO`.
3. Execute:

```bash
python "v1_Data Analysis - ANTAQ/ANTAQ.py"
```

A saída `<ano>ANTAQ.csv` (separador `;`, decimal `,`) pode ser importada diretamente no Power BI.

---

## Principais resultados do artigo

- Entre os complexos portuários, **Itaqui** liderou a carga atracada (23,27 mi t), seguido de **Itaguaí** (5,97 mi t) e **Santos** (5,72 mi t).
- As maiores pranchas médias foram observadas em **Manaus**, **Porto Velho** e **Itaqui**, com predominância de granel sólido.
- Na DEA da movimentação de soja, **BRRO013** (Porto Velho, RO) e **BRSFS** (São Francisco do Sul, SC) atingiram **100% de eficiência**, seguidos de BRBA007 (Salvador, 87,37%) e BRIQI (Itaqui, 86,56%). No outro extremo, BRSP004 (Santos, 42,04%) e BRMS011 (Corumbá, 32,37%).

Detalhes, gráficos e discussão completos estão no [artigo](https://periodicos.unitau.br/exatas/article/view/3908/2409).

---

## Fonte dos dados

Dados públicos da **ANTAQ – Estatístico Aquaviário**: <https://web3.antaq.gov.br/ea/sense/download.html>
Os arquivos não são versionados neste repositório; a versão 2 os baixa automaticamente.

---

## Autores

- Bruno Domingues Pinto
- Larissa Roque Aleixo Clemente
- Pâmela Gomes de Oliveira
- Pedro Vinicius Souza Lobato
- Sandy Januário da Mata
- **Orientador:** Prof. Marcus Vinicius do Nascimento

FATEC São José dos Campos — Prof. Jessen Vidal

---

## Como citar

**APA**

> Pinto, B. D., Clemente, L. R. A., Oliveira, P. G. de, Lobato, P. V. S., Mata, S. J. da, & Nascimento, M. V. do. (2024). Análise da eficiência operacional em portos brasileiros. *Revista Ciências Exatas, 30*(2). https://doi.org/10.69609/1516-2893.2024.v30.n2.a3908

**BibTeX**

```bibtex
@article{pinto2024eficiencia,
  title   = {An{\'a}lise da Efici{\^e}ncia Operacional em Portos Brasileiros},
  author  = {Pinto, Bruno Domingues and Clemente, Larissa Roque Aleixo and
             Oliveira, P{\^a}mela Gomes de and Lobato, Pedro Vinicius Souza and
             Mata, Sandy Janu{\'a}rio da and Nascimento, Marcus Vinicius do},
  journal = {Revista Ci{\^e}ncias Exatas},
  volume  = {30},
  number  = {2},
  year    = {2024},
  doi     = {10.69609/1516-2893.2024.v30.n2.a3908},
  url     = {https://periodicos.unitau.br/exatas/article/view/3908}
}
```
