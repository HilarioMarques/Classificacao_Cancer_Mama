# Classificação de Câncer de Mama

Classificação de tumores como benignos (B) ou malignos (M) a partir de 30 medidas numéricas de 569 amostras.
Fonte dos dados: [Breast Cancer Dataset (Kaggle)](https://www.kaggle.com/datasets/yasserh/breast-cancer-dataset/data).

Projeto de estudo. Não serve para uso clínico.

## Resultados no conjunto de teste

Mesma divisão em todos os modelos: 25% para teste (143 amostras, 53 malignas), estratificada, `random_state=42`.
Valores copiados das saídas salvas nos notebooks de métricas (arredondados a duas casas).

| Modelo | Pré-processamento e configuração | Acurácia | Recall (M) | Precisão (M) | F1 (M) | Malignos não detectados |
|---|---|---|---|---|---|---|
| SVC | PowerTransformer, parâmetros padrão | 0,99 | **0,96** | 1,00 | 0,98 | 2 de 53 |
| XGBoost | parâmetros padrão | 0,97 | 0,92 | 1,00 | 0,96 | 4 de 53 |
| LightGBM | parâmetros padrão | 0,97 | 0,91 | 1,00 | 0,95 | 5 de 53 |
| Random Forest | parâmetros padrão | 0,94 | 0,89 | 0,94 | 0,91 | 6 de 53 |
| Árvore de Decisão | critério `entropy` | 0,93 | 0,87 | 0,94 | 0,90 | 7 de 53 |
| KNN | PowerTransformer, PCA (2 componentes), k=3 | 0,94 | 0,85 | 0,98 | 0,91 | 8 de 53 |
| Perceptron | sem escalonamento | 0,90 | 0,75 | 0,98 | 0,85 | 13 de 53 |

A métrica principal é o recall da classe maligna: um falso negativo é um tumor maligno não detectado.

### Como ler a tabela

- Cada linha é um *pipeline* completo, não só um algoritmo. O Perceptron foi treinado sem escalonamento e o KNN com apenas 2 componentes principais, então a tabela não permite concluir que um algoritmo é melhor que outro.
- O teste tem 53 casos malignos: cada erro vale cerca de 2 pontos de recall. Diferenças de 1 ou 2 casos podem ser efeito da divisão escolhida.
- Algumas escolhas (como o k do KNN) se apoiaram em buscas feitas com o conjunto completo, o que pode deixar o resultado de teste otimista.

### Validação cruzada

Os notebooks de modelagem também têm validação cruzada estratificada (5 partes). **Os números de pastas diferentes não são diretamente comparáveis:** o pré-processamento e a seleção de variáveis mudam entre os notebooks, e o `DummyClassifier` e o `mutual_info_classif` são usados sem semente fixa.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `notebooks/` | análise exploratória, seleção de variáveis e modelos lineares |
| `experimentos/knn/` | KNN |
| `experimentos/svc/` | Máquina de Vetores de Suporte |
| `experimentos/arvore-decisao/` | Árvore de Decisão, Random Forest, LightGBM e XGBoost |
| `referencias/` | dicionário de dados |

O histórico de commits de cada projeto original foi preservado.

## Como executar

Bibliotecas: pandas, numpy, matplotlib, seaborn, scipy, scikit-learn, lightgbm, xgboost, pyarrow e Jupyter (versões não registradas).

1. Baixe `breast-cancer.csv` do Kaggle e coloque em `dados/`.
2. Execute `notebooks/AnaliseExploratoria.ipynb` para gerar `dados/breast-cancer-clean.parquet`.
3. Cada experimento lê os dados da própria pasta: copie o `.parquet` para `experimentos/<nome>/dados/`.
