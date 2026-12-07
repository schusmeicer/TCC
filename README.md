# TCC — Previsão de Ferrugem em Café Arábica com Machine Learning

Trabalho de Conclusão de Curso (TCC) em Ciência da Computação pela Faculdade Impacta, desenvolvido em 2024.

O objetivo do projeto foi desenvolver e avaliar modelos de Machine Learning para prever a presença de ferrugem — doença conhecida que afeta plantas de café arábica — a partir de características extraídas de fotos das folhas.

## Equipe

Este projeto foi feito em equipe — o trabalho é de todos nós:

- **Weslley Schunemann** — https://github.com/schusmeicer
- **Israel Ribeiro** — https://github.com/Israhribeiro
- **Erik** — https://github.com/erikomis
- **Guilherme Costa** — https://github.com/GuilhermeCostta

## O que foi feito

1. **Extração de características das fotos** — leitura e processamento das imagens das folhas com OpenCV.
2. **Bases utilizadas** — três bases de imagens e características: JMuBEN2, RUST e RoleCole.
3. **Pré-processamento** — remoção de colunas identificadoras e de duplicados, tratamento da variável alvo e balanceamento das classes com `RandomUnderSampler`.
4. **Normalização** — escalonamento de todas as variáveis entre 0 e 1 com `MinMaxScaler` (valores de máximo/mínimo salvos para aplicar o modelo depois).
5. **Seleção de variáveis** — ANOVA (`f_classif`) para manter só as variáveis com boa diversidade e sem viés.
6. **Modelagem** — separação treino/teste e busca de hiperparâmetros com `GridSearchCV` sobre um `MLPClassifier` (rede neural multilayer perceptron).

## Resultado

O melhor modelo (MLP, após Grid Search) alcançou **79% de acurácia** na base de teste. O modelo final foi salvo em `modelo.joblib` (não versionado aqui).

## Tecnologias utilizadas

- **Linguagem:** Python
- **Manipulação de dados:** Pandas & NumPy
- **Modelagem e avaliação:** Scikit-learn (MLPClassifier, GridSearchCV, ANOVA)
- **Balanceamento de classes:** imbalanced-learn (`RandomUnderSampler`)
- **Visualização:** Matplotlib & Seaborn
- **Leitura das imagens:** OpenCV
- **Ambiente de desenvolvimento:** Google Colab

## Dados

Os códigos usam bases extraídas da web:

- https://data.mendeley.com/datasets/tgv3zb82nd/1
- https://data.mendeley.com/datasets/c5yvn32dzg/2

Existem outras bases utilizadas cujos links foram perdidos — assim que forem recuperados, serão adicionados aqui.

## Estrutura

- `TCC.ipynb` — notebook completo: extração de características, pré-processamento, seleção de variáveis, modelagem com Grid Search e avaliação do MLP.
- `README.md` — este arquivo.

## Como reproduzir

Abra `TCC.ipynb` no Google Colab (ou Jupyter) e execute as células em ordem. As bases de dados precisam ser baixadas dos links acima e colocadas nos caminhos indicados no notebook.

## Observações

Este não é um projeto que, na época, foi pensado para publicar no Git — hoje vemos que deveria ter sido. Ele representa um dos primeiros projetos práticos da equipe na área de dados e está aqui como registro do trabalho feito.
