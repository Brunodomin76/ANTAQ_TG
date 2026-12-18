<div align="center">

# ⚓ ANTAQ_TG

### Análise da Eficiência Operacional em Portos Brasileiros

*Como dados públicos da ANTAQ, Python e Análise Envoltória de Dados (DEA) revelam quais terminais movimentam soja com mais eficiência no Brasil*

<br>

[![Artigo](https://img.shields.io/badge/Artigo-Revista%20Ci%C3%AAncias%20Exatas-1f4e8c?style=for-the-badge&logo=readthedocs&logoColor=white)](https://periodicos.unitau.br/exatas/article/view/3908/2409)
[![DOI](https://img.shields.io/badge/DOI-10.69609%2F1516--2893.2024.v30.n2.a3908-0a7bbb?style=for-the-badge)](https://doi.org/10.69609/1516-2893.2024.v30.n2.a3908)
[![CIMATECH 2024](https://img.shields.io/badge/CIMATECH-2024-e07a1f?style=for-the-badge)](https://periodicos.unitau.br/exatas/article/view/3908)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Dados abertos](https://img.shields.io/badge/Dados-ANTAQ-2e8b57?style=flat-square)

<br>

**FATEC São José dos Campos · Tecnologia em Logística**

</div>

---

## 📑 Sumário

1. [Em uma frase](#-em-uma-frase)
2. [Por que isso importa?](#-por-que-isso-importa)
3. [Conceitos em 2 minutos](#-conceitos-em-2-minutos)
4. [Como o projeto funciona](#%EF%B8%8F-como-o-projeto-funciona)
5. [Estrutura do repositório](#-estrutura-do-reposit%C3%B3rio)
6. [Passo a passo para executar](#-passo-a-passo-para-executar)
7. [Resultados](#-resultados)
8. [Autores](#-autores)
9. [Como citar](#-como-citar)

---

## 💡 Em uma frase

> Baixamos os dados de **todas as atracações e cargas** dos portos brasileiros, cruzamos as duas bases com Python e usamos o método **DEA** para responder:
> **_quais terminais de soja tiram mais resultado da infraestrutura que têm?_**

---

## 🌎 Por que isso importa?

<table>
<tr>
<td width="33%" align="center">

### 🚢
**Portos lentos encarecem tudo**

Cada hora de espera de um navio vira custo — e esse custo chega ao preço final do produto exportado.

</td>
<td width="33%" align="center">

### 🌱
**A soja é estratégica**

É um dos principais produtos de exportação do Brasil e depende diretamente da eficiência portuária.

</td>
<td width="33%" align="center">

### 📊
**Medir é o primeiro passo**

Sem indicadores comparáveis, não dá para saber onde estão os gargalos nem onde investir.

</td>
</tr>
</table>

---

## 🎓 Conceitos em 2 minutos

<details open>
<summary><b>🧮 O que é DEA (Análise Envoltória de Dados)?</b></summary>

<br>

É um método que compara **unidades parecidas** (aqui, terminais portuários) e mede o quanto cada uma consegue **transformar recursos em resultados**.

```mermaid
flowchart LR
    I["🏗️ <b>INPUT</b><br/>Berços utilizados"] --> D(("⚓ Terminal<br/>(DMU)"))
    D --> O1["📦 <b>OUTPUT</b><br/>Toneladas movimentadas"]
    D --> O2["🚢 <b>OUTPUT</b><br/>Número de atracações"]

    style I fill:#fde2e2,stroke:#c0392b,color:#000
    style D fill:#dbe9f6,stroke:#1f4e8c,color:#000
    style O1 fill:#dff3e4,stroke:#2e8b57,color:#000
    style O2 fill:#dff3e4,stroke:#2e8b57,color:#000
```

- Quem produz **mais com menos** fica na **fronteira de eficiência** e recebe nota **100%**.
- Os demais recebem uma nota proporcional à distância até essa fronteira.
- **Vantagem:** considera várias entradas e saídas ao mesmo tempo, sem precisar definir pesos manualmente.

</details>

<details>
<summary><b>📖 Glossário rápido</b></summary>

<br>

| Termo | Significado |
|---|---|
| **ANTAQ** | Agência Nacional de Transportes Aquaviários — publica os dados abertos usados aqui |
| **Atracação** | Cada vez que um navio para em um berço para operar |
| **Berço** | Local do cais onde o navio encosta para carregar/descarregar |
| **DMU** | *Decision Making Unit* — a unidade avaliada pela DEA (aqui, o terminal) |
| **Prancha** | Velocidade de operação: toneladas movimentadas ÷ horas de operação (t/h) |
| **Granel sólido** | Carga sem embalagem, como soja, milho e minério |
| **`1201`** | Código da mercadoria **soja** na base da ANTAQ |

</details>

<details>
<summary><b>⏱️ A vida de um navio no porto</b></summary>

<br>

A ANTAQ registra cinco momentos de cada atracação. Os intervalos entre eles viram os indicadores calculados pelo projeto:

```mermaid
flowchart LR
    A([🛳️ Chegada]) -- "⏳ Espera_Atracação" --> B([⚓ Atracação])
    B -- "⏳ Espera_Operação" --> C([▶️ Início da operação])
    C -- "⚙️ Operação" --> D([⏹️ Fim da operação])
    D -- "⏳ Espera_Desatracação" --> E([🚀 Desatracação])
```

> 💡 **Prancha (t/h)** = peso bruto da carga ÷ tempo de `Operação`. Quanto maior, mais rápido o terminal trabalha.

</details>

---

## ⚙️ Como o projeto funciona

```mermaid
flowchart TD
    subgraph S1["1️⃣ Coleta"]
        A1[("🌐 Portal ANTAQ<br/>Estatístico Aquaviário")]
        A2["📄 Atracacao.txt<br/><i>quando, onde, quanto tempo</i>"]
        A3["📄 Carga.txt<br/><i>o quê, quanto, para onde</i>"]
        A1 --> A2
        A1 --> A3
    end

    subgraph S2["2️⃣ Tratamento — Python"]
        B1["🔗 Cruzamento pelo <b>IDAtracacao</b>"]
        B2["🧹 Limpeza e cálculo<br/>de indicadores"]
        B1 --> B2
    end

    subgraph S3["3️⃣ Análise"]
        C1["📊 Power BI<br/>dashboards"]
        C2["🧮 R<br/>modelo DEA"]
    end

    A2 --> B1
    A3 --> B1
    B2 -- "v1 · CSV consolidado" --> C1
    B2 -- "v2 · ranking por terminal" --> C2
    C2 --> R["🏆 Ranking de eficiência"]

    style S1 fill:#eef5fc,stroke:#1f4e8c
    style S2 fill:#fff6e5,stroke:#e07a1f
    style S3 fill:#eaf7ee,stroke:#2e8b57
    style R fill:#fff3b0,stroke:#b8860b,color:#000
```

### 🔗 Como as duas bases se conectam

```mermaid
erDiagram
    ATRACACAO ||--o{ CARGA : "IDAtracacao"
    ATRACACAO {
        int IDAtracacao PK
        string IDBerco
        datetime Data_Chegada
        datetime Data_Atracacao
        datetime Data_Inicio_Operacao
        datetime Data_Termino_Operacao
        datetime Data_Desatracacao
    }
    CARGA {
        int IDAtracacao FK
        string CDMercadoria
        string Origem
        float VLPesoCargaBruta
        string Natureza_da_Carga
        string Sentido
    }
```

Uma atracação pode ter **várias cargas**. O campo `IDAtracacao` é a "chave" que liga o navio ao que ele carregou.

---

## 📂 Estrutura do repositório

```
ANTAQ_TG/
├── 📁 v1_Data Analysis - ANTAQ/
│   └── 🐍 ANTAQ.py              → análise geral + CSV para o Power BI
│
├── 📁 v2_ANTAQ - Movement Analysis/
│   ├── 🐍 Main.py               → escolhe o ano, baixa e extrai os dados
│   └── 🐍 Data_Process.py       → filtra soja e monta o ranking para a DEA
│
└── 📘 README.md
```

<table>
<tr>
<th width="50%">🔵 Versão 1 — Visão geral</th>
<th width="50%">🟢 Versão 2 — Foco na DEA</th>
</tr>
<tr>
<td valign="top">

**Objetivo:** gerar a base dos dashboards.

**O que faz:**
1. Lê atracações e cargas de um ano
2. Remove registros sem datas
3. Calcula os 4 tempos do navio no porto
4. Calcula a prancha (t/h)
5. Exporta `<ano>ANTAQ.csv`

**Arquivo de entrada:** CSV baixado manualmente

</td>
<td valign="top">

**Objetivo:** gerar a entrada do modelo DEA.

**O que faz:**
1. Pergunta o ano (2010 → atual)
2. Baixa e descompacta os dados da ANTAQ
3. Filtra apenas **soja** (`1201`)
4. Agrupa por terminal de origem
5. Exporta `Rank de <ano>.csv`

**Arquivo de entrada:** baixado automaticamente ✨

</td>
</tr>
</table>

### 📋 O que sai de cada versão

<details>
<summary><b>v1 → <code>&lt;ano&gt;ANTAQ.csv</code></b></summary>

<br>

| Coluna | Descrição | Unidade |
|---|---|---|
| `Espera_Atracação` | Chegada → Atracação | horas |
| `Espera_Operação` | Atracação → Início da operação | horas |
| `Operação` | Início → Término da operação | horas |
| `Espera_Desatracação` | Término da operação → Desatracação | horas |
| `t/h` | Prancha operacional | toneladas/hora |
| `VLPesoCargaBruta` | Peso bruto da carga | toneladas |
| `Complexo Portuário`, `Terminal`, `Natureza da Carga`, `Sentido`, `Mes`, `Ano`... | Dimensões para filtros no Power BI | — |

</details>

<details>
<summary><b>v2 → <code>Rank de &lt;ano&gt;.csv</code></b></summary>

<br>

| Coluna | Papel na DEA | Descrição |
|---|---|---|
| `Origem` | 🏷️ DMU | Código do terminal (ex.: `BRRO013`) |
| `IDBerco_Qtd` | 🔴 Input | Quantidade de berços distintos utilizados |
| `VLPesoCargaBruta_Total` | 🟢 Output | Total de soja movimentada (t) |
| `Atracacao_Qtd` | 🟢 Output | Quantidade de atracações |

> O modelo DEA foi executado em **R** a partir desse arquivo (o script R não está neste repositório).

</details>

---

## 🚀 Passo a passo para executar

### 1. Prepare o ambiente

```bash
git clone https://github.com/Brunodomin76/ANTAQ_TG.git
cd ANTAQ_TG
pip install pandas numpy requests
```

### 2. Escolha a versão

<details open>
<summary><b>🟢 Versão 2 (recomendada — baixa os dados sozinha)</b></summary>

<br>

```bash
cd "v2_ANTAQ - Movement Analysis"
python Main.py
```

O programa vai perguntar o ano:

```text
Selecione um ano entre 2010 e o ano atual:
...
Digite o ano selecionado: 2023
Baixando https://web3.antaq.gov.br/ea/txt/2023Carga.zip para tmp/file1.zip...
Extraindo arquivos TXT de tmp/file1.zip...
...
Ranking de Origens:
...
Ranking salvo em: .../Rank de 2023.csv
```

> 💾 Os arquivos baixados ficam em `tmp/`. Se você rodar de novo para um ano anterior ao atual, eles são reaproveitados — sem novo download.

</details>

<details>
<summary><b>🔵 Versão 1 (dados baixados manualmente)</b></summary>

<br>

1. Acesse o [Estatístico Aquaviário da ANTAQ](https://web3.antaq.gov.br/ea/sense/download.html) e baixe **Atracação** e **Carga** do ano desejado.
2. Salve como `<ano>atracacao.csv` e `<ano>carga.csv` (ex.: `2015atracacao.csv`).
3. Abra `ANTAQ.py` e ajuste as duas linhas do topo:

   ```python
   ANTAQ = "C:/caminho/para/seus/arquivos/"
   ANO = "2015"
   ```

4. Execute:

   ```bash
   python "v1_Data Analysis - ANTAQ/ANTAQ.py"
   ```

5. Importe o `<ano>ANTAQ.csv` gerado no Power BI (separador `;`, decimal `,`).

</details>

---

## 🏆 Resultados

### Eficiência DEA dos terminais de soja

```mermaid
xychart-beta
    title "Eficiência DEA por terminal (%)"
    x-axis ["BRRO013", "BRSFS", "BRBA007", "BRIQI", "BRES001", "BRPA043", "BRAM014", "BRPNG", "BRPA038", "BRSP004", "BRMS011"]
    y-axis "Eficiência (%)" 0 --> 100
    bar [100, 100, 87.37, 86.56, 82.13, 79.18, 66.99, 60.22, 50.16, 42.04, 32.37]
```

| | Terminal | Porto | Eficiência |
|:---:|---|---|---:|
| 🥇 | **BRRO013** | Porto Velho (RO) | **100,00%** |
| 🥇 | **BRSFS** | São Francisco do Sul (SC) | **100,00%** |
| 🥈 | BRBA007 | Salvador (BA) | 87,37% |
| 🥉 | BRIQI | Itaqui (MA) | 86,56% |
| | BRAM014 | Manaus (AM) | 66,99% |
| | BRPNG | Paranaguá (PR) | 60,22% |
| | BRPA038 | Belém (PA) | 50,16% |
| | BRSP004 | Santos (SP) | 42,04% |
| 🔻 | BRMS011 | Corumbá (MS) | 32,37% |

<sub>Fonte: Pinto et al. (2024), Figura 5. Lista parcial — veja o ranking completo no artigo.</sub>

### 🔍 Destaques

| 📦 Maior carga atracada | ⚡ Maiores pranchas médias | 🧭 Leitura dos resultados |
|---|---|---|
| **Itaqui** — 23,27 mi t<br>Itaguaí — 5,97 mi t<br>Santos — 5,72 mi t | **Manaus**, **Porto Velho** e **Itaqui**, com predomínio de granel sólido | Terminais 100% eficientes servem de **referência**; os de nota baixa indicam onde há **espaço para melhorias** de infraestrutura e processos |

> 📄 Gráficos, dashboards e discussão completa estão no [artigo publicado](https://periodicos.unitau.br/exatas/article/view/3908/2409).

---

## 🗄️ Fonte dos dados

Dados abertos da **ANTAQ — Estatístico Aquaviário**: <https://web3.antaq.gov.br/ea/sense/download.html>

Os arquivos de dados não são versionados aqui (são grandes — mais de 3 milhões de linhas por ano). A versão 2 faz o download automaticamente.

---

## 👥 Autores

<table>
<tr>
<td align="center">🎓<br><b>Bruno Domingues Pinto</b></td>
<td align="center">🎓<br><b>Larissa Roque Aleixo Clemente</b></td>
<td align="center">🎓<br><b>Pâmela Gomes de Oliveira</b></td>
</tr>
<tr>
<td align="center">🎓<br><b>Pedro Vinicius Souza Lobato</b></td>
<td align="center">🎓<br><b>Sandy Januário da Mata</b></td>
<td align="center">👨‍🏫<br><b>Prof. Marcus Vinicius do Nascimento</b><br><sub>Orientador</sub></td>
</tr>
</table>

<div align="center"><sub>FATEC São José dos Campos — Prof. Jessen Vidal</sub></div>

---

## 📚 Como citar

> Pinto, B. D., Clemente, L. R. A., Oliveira, P. G. de, Lobato, P. V. S., Mata, S. J. da, & Nascimento, M. V. do. (2024). Análise da eficiência operacional em portos brasileiros. *Revista Ciências Exatas, 30*(2). https://doi.org/10.69609/1516-2893.2024.v30.n2.a3908

<details>
<summary><b>BibTeX</b></summary>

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

</details>

---

<div align="center">

⚓ *Feito com dados abertos, Python e muito café na FATEC São José dos Campos.*

⭐ Se este trabalho foi útil, deixe uma estrela no repositório!

</div>
