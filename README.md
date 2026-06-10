# Otimização de Receita em E-commerce: Priorização de Hipóteses e Análise de Testes A/B

## Descrição do Projeto
Este projeto foi desenvolvido com foco em Data-Driven Decision Making e Growth Analytics para uma grande loja online. O desafio consistiu em implementar um processo científico de duas etapas para alavancar o faturamento da empresa: primeiro, priorizar de forma analítica e estruturada uma lista de hipóteses de crescimento que gerassem impacto real na receita; segundo, analisar minuciosamente os resultados de um Teste A/B, aplicando testes estatísticos rigorosos e filtragem de anomalias para determinar se o teste deveria ser encerrado ou estendido, mitigando riscos de falsos positivos e perdas de faturamento.

---

##  Tecnologias e Ferramentas Utilizadas
* **Linguagem:** Python
* **Análise e Manipulação de Dados:** Pandas e NumPy
* **Análise Estatística e Testes de Hipóteses:** SciPy (Módulo Stats) e Math
* **Visualização de Dados:** Matplotlib e Seaborn
* **Ambiente de Desenvolvimento:** Jupyter Notebook

---

## Pipeline de Dados e Metodologia

### 1. Priorização de Hipóteses de Negócios
* Avaliação de hipóteses de crescimento de receita utilizando os frameworks analíticos **ICE** (*Impact, Confidence, Ease*) e **RICE** (*Reach, Impact, Confidence, Ease*).
* Modelagem de pontuação matemática para ranqueamento das prioridades.
* Análise comparativa demonstrando como a introdução do fator de alcance (*Reach*) altera drasticamente a priorização estratégica das tarefas, maximizando o ROI das implementações da equipe de produto.

### 2. Engenharia de Atributos & Dados Cumulativos
* Limpeza e saneamento de dados de pedidos e visitas diárias por grupo experimental (A e B).
* Construção de matrizes de dados consolidadas para cálculo de métricas acumuladas (receita cumulativa, número cumulativo de pedidos e ticket médio acumulado) ao longo do tempo.
* Cálculo da taxa de conversão diária acumulada para monitorar a estabilização e a tendência de comportamento de cada grupo.

### 3. Análise de Anomalias (Detecção de Outliers)
* Investigação de ruídos operacionais causados por ordens de compra anômalas (compras gigantes de varejo ou usuários fora do padrão).
* Construção de gráficos de dispersão para avaliar o número de pedidos por usuário e o valor de receita por pedido.
* Aplicação de **cálculos percentílicos
