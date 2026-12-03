# Perfis Socioeconômicos dos Municípios do Nordeste

Projeto final de IMD3003 – Aprendizado de Máquina Não-Supervisionado (UFRN, 2026.2).

## Problema

Que perfis socioeconômicos aparecem entre os 1.794 municípios do Nordeste, a partir de indicadores de demografia, educação, urbanização, saneamento e economia? Esses perfis coincidem com a divisão oficial em estados (UF) e regiões intermediárias?

## Dataset

Os dados vêm das APIs públicas do IBGE e são baixados pelo próprio notebook:
- **SIDRA:** Censo 2022 (tabelas 4714, 9515, 9543, 10062, 9923 e 6805) e PIB dos Municípios (tabela 5938; PIB de 2022 e valor adicionado por setor de 2021);
- **Localidades:** nome, UF e região intermediária de cada município.

Uma cópia dos dados brutos fica em [`dados/municipios_nordeste.csv`](dados/municipios_nordeste.csv), com 1.794 municípios e 15 indicadores.

**Pré-processamento:**
- os ausentes de esgoto viram 0, porque no SIDRA o símbolo `-` significa zero;
- o PIB vira PIB per capita, e o valor adicionado vira a participação (%) de cada setor;
- população, densidade e PIB per capita passam por log;
- tudo é padronizado com `StandardScaler`, resultando em 14 atributos.

UF e região intermediária não entram no ajuste: são usadas só na avaliação externa.

## Métodos

- **Redução de dimensionalidade:** PCA, para entender e visualizar os dados. O clustering roda sobre os 14 atributos padronizados.
- **Clustering:**
  - **K-Means** (baseado em centroides): $K$ de 2 a 10 e 10 sementes;
  - **DBSCAN** (baseado em densidade): `eps` pelo gráfico de k-distância e grade de `eps` × `min_samples`.
- **Métricas internas:** silhouette, Davies-Bouldin e DBCV.
- **Avaliação externa:** ARI contra UF e região intermediária.

## Resultados Principais

- **Não há grupos naturais bem separados.** A projeção do PCA é uma única nuvem, a silhouette é baixa (0,16 com $K=6$), o DBSCAN encontra um único cluster em todas as configurações e o DBCV do K-Means é negativo (−0,52).
- **O K-Means com $K=6$ resume essa transição gradual em seis perfis**, estáveis entre sementes com `n_init=10` (ARI ≥ 0,89):

  | Cluster | Perfil | Municípios |
  |---|---|---|
  | 0 | Industrial | 107 |
  | 1 | Pequenos e envelhecidos | 509 |
  | 2 | Rural pobre sem saneamento | 447 |
  | 3 | Agropecuário | 118 |
  | 4 | Cidades médias de serviços | 464 |
  | 5 | Capitais e polos regionais | 149 |

- **O DBSCAN aponta 34 atípicos** (1,9%). São municípios pequenos com economia dominada por uma única atividade: refinaria, gás, parques eólicos, hidrelétrica ou soja.
- **Os perfis não coincidem com a divisão oficial.** O ARI é 0,06 contra a UF e 0,03 contra a região intermediária. A UF só altera a proporção de cada perfil.

**Limitações:**
- renda e Gini do Censo 2022 não são divulgados por município, e o PIB per capita mede produção, não renda;
- o valor adicionado por setor é de 2021;
- sem fronteiras naturais, os limites entre os perfis dependem dos atributos e de $K$.

## Como Executar

O notebook precisa de internet para baixar os dados do IBGE.

**No Google Colab:** abra [`projeto_final.ipynb`](projeto_final.ipynb) e execute todas as células. A primeira célula instala o `hdbscan`.

**Localmente** (Python 3.10+):

```bash
pip install numpy pandas matplotlib scikit-learn hdbscan jupyter
jupyter notebook projeto_final.ipynb
```

## Estrutura

```
├── README.md
├── projeto_final.ipynb   # relatório técnico executável
├── slides.pdf            # apresentação
└── dados/
    └── municipios_nordeste.csv
```
