# Gastos de campanha dos candidatos a prefeito do Piauí — Eleições 2024

Projeto final do Módulo 1 (DS-PY-004) do CAIXAVERSO, turma 1785 (Ada Tech, Analista de Dados II).
Análise exploratória com Python, Pandas, NumPy e Git.

## Pergunta de partida

Há candidatos a prefeito no Piauí usando recursos de campanha de forma indevida?

A análise não julga ninguém. Ela aponta **onde olhar primeiro**, pensando em quem examina prestações de contas.

## Perguntas

1. Quanto do limite legal de gastos cada candidato a prefeito usou, e quantos chegaram perto ou passaram dele?
2. Entre municípios de porte parecido, quais candidatos gastaram muito acima do seu grupo?
3. Com o que o dinheiro foi gasto e quanto veio de fundo público, por porte de município?
4. Quanto dos pagamentos não tem tipo de documento, e isso é mais comum entre quem gastou mais?

## Base de dados

| Arquivo                                             | Fonte                                                                                                                                     |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | --- |
| `despesas_pagas_candidatos_2024_PI.csv`             | [Dados Abertos do TSE — Prestação de Contas Eleitorais 2024](https://dadosabertos.tse.jus.br/dataset/prestacao-de-contas-eleitorais-2024) |
| `despesas_contratadas_candidatos_2024_PI.csv`       | idem                                                                                                                                      |
| `receitas_candidatos_2024_PI.csv`                   | idem                                                                                                                                      |
| `receitas_candidatos_doador_originario_2024_PI.csv` | idem (avaliado e não usado: ver seção 1 do notebook)                                                                                      |     |
| `Tabela_Limites_Gastos_Piaui_2016_2024.xlsx`        | Anexo da Portaria TSE nº 593/2024 (limites de gastos)                                                                                     |

Recorte: candidatos a prefeito dos 224 municípios do Piauí, Eleições Municipais de 2024. Os dicionários oficiais das colunas estão em `dados/dicionario/`.

## Estrutura

```
├── README.md
├── requirements.txt
├── .gitignore
├── dados/
│   ├── dicionario/      <- LEIAMEs do TSE
│   └── processados/     <- bases tratadas (parquet)
└── notebooks/
    └── analise.ipynb    <- análise completa
```

## Como reproduzir

```bash
pip install -r requirements.txt
jupyter notebook notebooks/analise.ipynb
```

Depois, no Jupyter: **Kernel → Restart & Run All**.

## Integrantes

- Francisco Marcelo Vieira e Silva
