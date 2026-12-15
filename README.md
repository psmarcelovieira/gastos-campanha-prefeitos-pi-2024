# Gastos de campanha dos candidatos a prefeito do Piauí — Eleições 2024

Projeto final do Módulo 1 (DS-PY-004) do CAIXAVERSO, turma 1785 (Ada Tech, Analista de Dados II).
Análise exploratória com Python, Pandas, NumPy e Git.

## Pergunta de partida

Há candidatos a prefeito no Piauí usando recursos de campanha de forma indevida?

A análise não julga ninguém. Ela aponta **onde olhar primeiro**, pensando numa equipe que examina prestações de contas eleitorais.

## Perguntas

1. Quanto do limite legal de gastos cada candidato a prefeito usou, e quantos chegaram perto ou passaram dele?
2. Entre municípios de porte parecido, quais candidatos gastaram muito acima do seu grupo?
3. Com o que o dinheiro foi gasto e quanto veio de fundo público, por porte de município?
4. Quanto dos pagamentos não tem tipo de documento, e isso é mais comum entre quem gastou mais?

## Principais achados

1. **3 candidatos passaram do limite legal de gastos e 48 usaram mais de 80% dele.** Dois dos três só aparecem quando se somam as doações estimáveis (bens e serviços doados), como manda a Resolução TSE nº 23.607/2019, art. 5º.
2. **5 candidatos de municípios pequenos concentraram a campanha em poucos pagamentos grandes**, com valor médio por pagamento de 3 a 5 vezes o dos pares.
3. **81% do valor pago veio de fundo público.** Publicidade é o maior gasto em todos os portes; nos municípios pequenos, advogado e contador levam quase 30%.
4. **16% dos pagamentos não informam o tipo de documento, mas valem só 1,7% do total** e são todos tarifas bancárias, impostos ou repasses. Não é falta de comprovação.
5. **73% do valor foi pago nos últimos 30 dias de campanha e 19% depois da eleição.**

O resultado prático é uma **lista de prioridade com 55 dos 495 candidatos** (11%) para quem examina as contas começar.
Nenhum desses sinais é prova de irregularidade: as limitações estão na seção 5 do notebook.

## Base de dados

| Arquivo | Fonte |
|---|---|
| `despesas_pagas_candidatos_2024_PI.csv` | [Dados Abertos do TSE: Prestação de Contas Eleitorais 2024](https://dadosabertos.tse.jus.br/dataset/prestacao-de-contas-eleitorais-2024) |
| `despesas_contratadas_candidatos_2024_PI.csv` | idem |
| `receitas_candidatos_2024_PI.csv` | idem |
| `receitas_candidatos_doador_originario_2024_PI.csv` | idem (avaliado e não usado: ver seção 1 do notebook) |
| `Tabela_Limites_Gastos_Piaui_2016_2024.xlsx` | Anexo da Portaria TSE nº 593/2024 (limites de gastos) |

**Recorte:** os 495 candidatos a prefeito dos 224 municípios do Piauí nas Eleições Municipais de 2024 (13.333 pagamentos). Arquivos gerados pelo TSE em 09/12/2026.

Os dicionários oficiais das colunas (LEIAME) estão em `dados/dicionario/`.

## Como a análise foi feita

| Seção do notebook | O que tem |
|---|---|
| 1. Base e perguntas | fonte, recorte, dicionário das colunas, perguntas |
| 2. Diagnóstico | dimensões, tipos, memória, faltantes (`#NULO`), duplicados, categorias inconsistentes, valores inválidos, outliers por IQR dentro do tipo de gasto |
| 3. Limpeza | padronização, conversão de tipos, comparação de 3 estratégias para faltantes, colunas derivadas (`map`, `apply`, `np.where`, `np.select`, `cut`, `qcut`), merges conferidos, gravação em parquet |
| 4. Análise | as 4 perguntas, com `groupby`, `merge`, `pivot_table`, 5 gráficos e z-score vetorizado em NumPy |
| 5. Conclusões | lista de prioridade, achados, limitações e próximos passos |

Decisões principais:

* **Nenhum pagamento foi removido.** Vazios, datas suspeitas e outliers foram marcados, não apagados. Cada decisão está justificada no notebook.
* **Outliers avaliados no grupo certo:** dentro do tipo de gasto (seção 2) e dentro do porte do município (P2), nunca na coluna inteira.
* **Parquet como formato de saída:** preserva os tipos (datas, categorias, códigos como texto), ocupa cerca de 1/5 do CSV e lê mais rápido. A comparação está na seção 3.9.

## Estrutura

```
├── README.md
├── requirements.txt
├── .gitignore
├── dados/
│   ├── *.csv, *.xlsx      <- dados originais do TSE
│   ├── dicionario/        <- LEIAMEs do TSE
│   └── processados/       <- bases tratadas em parquet (geradas pelo notebook)
└── notebooks/
    └── analise.ipynb      <- análise completa, executada
```

## Como reproduzir

Requer Python 3.10 ou mais recente.

```bash
git clone https://github.com/psmarcelovieira/gastos-campanha-prefeitos-pi-2024.git
cd gastos-campanha-prefeitos-pi-2024
pip install -r requirements.txt
jupyter notebook notebooks/analise.ipynb
```

No Jupyter: **Kernel → Restart & Run All**. O notebook lê os dados de `dados/` e grava os parquets em `dados/processados/`.

## Integrantes

- Marcelo Vieira

Grupo original: Fábio, Francisco e Juscelino, que não participaram da entrega.
