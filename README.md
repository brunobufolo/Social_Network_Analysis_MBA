# 🧠 Social Network Analysis (SNA) – MBA USP/ESALQ
Este repositório tem como objetivo explorar pontos de estudos da matéria "Social Network Analysis" realizada em meu MBA

![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)
![igraph](https://img.shields.io/badge/igraph-Library-orange)
![Gephi](https://img.shields.io/badge/Gephi-Network%20Visualization-lightgrey)

Este repositório reúne códigos e materiais desenvolvidos durante as aulas de **Social Network Analysis (SNA)** do MBA em **Data Science & Analytics (USP/ESALQ)**.  

O objetivo é explorar **teoria de grafos, métricas de centralidade e algoritmos de detecção de comunidades**, utilizando tanto **Python (igraph)** quanto o **Gephi** para análise e visualização de redes.

---

## 📚 Conteúdo do Projeto

- **Aula 1 – Fundamentos de SNA**
  - O que é SNA e suas aplicações.
  - Estrutura de grafos (nós, arestas, pesos, direcionamento).
  - Métricas de centralidade:
    - Degree (grau)
    - Closeness
    - Betweenness
    - Clustering Coefficient
  - Estatísticas gerais da rede (densidade, raio, diâmetro, excentricidade).
  - Exercícios manuais.

- **Aula 2 – Comunidades e Detecção**
  - Definição de comunidades e modularidade.
  - Exploração no software Gephi para visualização dos modelos criados manualmente.
  - Algoritmos implementados:
    - Louvain
    - Walktrap
    - Fast Greedy
    - Edge Betweenness
    - Label Propagation
    - Spin Glass
  - Aplicação no dataset clássico **Karate Club**.
  - Comparação entre métodos: modularidade, número de comunidades e estatísticas de tamanho.
  - Extração de métricas por comunidade.

---

## 📂 Estrutura do Repositório
├── data/
│ └── karate.csv # Dataset Karate Club
│
├── 1_SNA_conhecendo_codigos_Python.py # Grafos básicos + métricas
├── 2_SNA_exemplo_comunidades_base_Karate.py # Algoritmos de comunidade
├── 3_SNA_exemplo_comunidades_base_karate.py # Métricas por comunidade
│
└── README.md


---

## 📊 Principais Métricas Utilizadas

- **Degree (grau):** quantas conexões diretas um nó possui.  
- **Closeness:** proximidade média de um nó em relação a todos os outros.  
- **Betweenness:** quantas vezes um nó aparece nos caminhos mais curtos.  
- **Clustering Coefficient:** coesão local dos vizinhos de um nó.  
- **Excentricidade, raio e diâmetro:** alcance e dispersão da rede.  

---

## 🔎 Aplicações Reais do SNA

- **Marketing & Vendas:** identificar influenciadores, campanhas virais, segmentação por comunidades.  
- **Telecom & Finanças:** detecção de churn, análise de risco, prevenção de fraudes.  
- **Saúde:** redes de contágio, colaboração científica, interação entre proteínas.  
- **Supply Chain:** análise de gargalos e nós críticos em cadeias logísticas.  

---

## 🛠️ Tecnologias

- **Python:** igraph, pandas, numpy, matplotlib  
- **Gephi:** software livre para visualização de redes  

---

## 🚀 Exemplos Incluídos

1. Construção e visualização de grafos simples no Python.  
2. Detecção de comunidades no **Karate Club Dataset** com diferentes algoritmos.  
3. Comparação entre modularidade e número de comunidades.  
4. Dataframes consolidados com métricas de rede (geral e por comunidade).  

---

## 📌 Referências

- Newman, M. E. J. *Networks: An Introduction*. Oxford University Press, 2010.  
- Pinheiro, C. A. R. *Social Network Analysis in Telecommunications*. Wiley, 2011.  
- Documentação oficial [igraph](https://igraph.org/python/).  
- Software livre [Gephi](https://gephi.org/).  

---

✍️ Autor: **Bruno Bufolo**  
📅 MBA Data Science & Analytics – USP/ESALQ

