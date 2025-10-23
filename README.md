# Segmentação de Clientes com K-Means 🛍️

## 🎯 Objetivo do Projeto
O principal objetivo deste projeto é aplicar o algoritmo de *clustering* **K-Means** para realizar uma **segmentação de clientes** de um *Mall* (shopping center). A partir dessa análise, buscamos identificar perfis de consumo distintos para orientar estratégias de marketing mais eficazes e personalizadas.

O projeto consolida conhecimentos em:
* Exploração e tratamento de dados.
* Determinação do número ideal de *clusters* (Método do Cotovelo e Métrica da Silhueta).
* Implementação e avaliação do modelo K-Means.
* Interpretação estratégica dos resultados para o negócio.

## 💾 Dataset
O projeto utiliza o dataset **`Mall_Customers.csv`**, que contém informações sobre clientes, incluindo:
* `CustomerID`
* `Gender` (Gênero)
* `Age` (Idade)
* `Annual Income (k$)` (Renda Anual em milhares de dólares)
* `Spending Score (1-100)` (Pontuação de Gastos, atribuída pelo *mall* com base no comportamento do cliente)

## 🛠️ Tecnologias e Bibliotecas
* **Linguagem:** Python
* **Ambiente:** Jupyter Notebook
* **Bibliotecas Principais:**
    * `pandas`: Manipulação e análise de dados.
    * `numpy`: Computação numérica.
    * `matplotlib` e `seaborn`: Visualização de dados.
    * `scikit-learn`: Implementação do algoritmo K-Means, `StandardScaler` e métricas (`Silhouette Score`).
    * `plotly`: Criação de visualizações interativas em 3D.

## ⚙️ Estrutura e Etapas do Projeto

O desenvolvimento seguiu as seguintes etapas principais, detalhadas no notebook `Profissao_Cientista_de_Dados_M33_A1_Pratique.ipynb`:

### 1. Exploração de Dados
* Análise da estrutura do *dataset* (`df.info()`, `df.describe()`).
* Verificação da ausência de valores nulos.
* Análise estatística e de distribuição das variáveis.

### 2. Tratamento e Pré-processamento
* **Codificação** da variável categórica `Gender` (Gênero) em formato numérico.
* **Padronização (`StandardScaler`)** das variáveis numéricas (`Age`, `Annual Income`, `Spending Score`) para garantir que todas tenham o mesmo peso no algoritmo K-Means.

### 3. Modelagem com K-Means
* Determinação do número ótimo de *clusters* (`k`) utilizando:
    * **Método do Cotovelo (Elbow Method)**
    * **Métrica da Silhueta (Silhouette Score)**
* Definição de **`k=5`** como o número ideal de segmentos.
* Treinamento final do modelo K-Means e atribuição das etiquetas de *cluster* ao *dataset*.

### 4. Análise e Interpretação Estratégica
Esta é a fase mais crucial, onde os resultados são traduzidos em *insights* de negócio. Foram identificados 5 segmentos de clientes, cada um com um perfil e estratégia de marketing recomendada:

| Segmento | Perfil Principal | Estratégia de Marketing Sugerida |
| :--- | :--- | :--- |
| **0** | Alvo ('Target') | Programas de fidelidade e ofertas exclusivas. |
| **1** | Conservadores | Foco em valor a longo prazo e segurança. |
| **2** | Moderados | Abordagem equilibrada, promoções casuais. |
| **3** | Alto Valor | Justificar o preço com exclusividade e serviço premium. |
| **4** | Jovens Impulsivos | Vendas *flash*, produtos de tendência e parcelamento. |
