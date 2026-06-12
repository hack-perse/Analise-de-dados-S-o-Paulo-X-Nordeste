# 📊 Análise de Eficiência Alocativa: Relação entre Investimento Público e Desempenho Educacional (SP vs. Nordeste)

> **Uma investigação quantitativa e comparativa sobre a função de produção educacional, retornos marginais decrescentes e o isolamento do efeito socioeconômico na educação básica brasileira.**

---

## 📝 Visão Geral do Projeto

Este repositório armazena o ecossistema de análise de dados, scripts de tratamento estatístico e a modelagem econométrica desenvolvida para investigar o impacto real dos gastos públicos na qualidade da educação básica brasileira. O projeto estabelece um contraponto analítico entre o estado de **São Paulo** (que detém o maior orçamento absoluto e a maior rede de ensino da América Latina) e três estados de destaque na região Nordeste: **Ceará, Pernambuco e Piauí**.

Utilizando técnicas avançadas de Ciência de Dados, Engenharia de Dados e Análise Multivariada, o projeto desafia a premissa puramente linear de que o volume de recursos financeiros dita de forma determinística a proficiência dos estudantes. O objetivo central é mapear as **tecnologias de gestão pedagógica** e as **arquiteturas administrativas** que transformam insumos orçamentários (*inputs*) em resultados educacionais efetivos (*outputs*).

---

## 🚀 Motivação: Por que esta análise é importante?



1. **A Desmistificação do Gasto Absoluto:** Estados com restrições fiscais severas e históricos de vulnerabilidade social estão conseguindo superar metas nacionais e, muitas vezes, entregar proficiências superiores às de redes com orçamentos *per capita* robustos. Esta análise fornece evidências estatísticas para entender que "quanto se gasta" é menos importante do que "como se gasta".
2. **Identificação de Benchmarks Replicáveis:** Identificar empiricamente os acertos de engenharia institucional — como o modelo de colaboração e incentivo fiscal do **Ceará** (PAIC), a universalização do Ensino Médio em Tempo Integral em **Pernambuco** e o foco em avaliações diagnósticas e olimpíadas do conhecimento no **Piauí** — cria um portfólio de políticas públicas baseadas em evidências (*evidence-based policy*) que podem ser exportadas para outras redes, incluindo a de São Paulo.
3. **Justiça Social e Equidade Regional:** A educação é o motor primário do desenvolvimento endógeno e da formação de capital humano. Ao analisar a eficiência dos gastos, este projeto joga luz sobre como as políticas educacionais podem atuar como mecanismos deliberados para quebrar o ciclo de causalidade circular acumulativa da pobreza e reduzir as desigualdades regionais históricas do país.

---

## 🎯 Objetivos do Projeto

### Objetivo Geral
* Avaliar a eficiência alocativa dos recursos financeiros destinados à educação básica nos estados de São Paulo, Ceará, Pernambuco e Piauí, correlacionando os insumos orçamentários liquidados com os indicadores de qualidade pedagógica e rendimento escolar.

### Objetivos Específicos
* **Calcular o Investimento Real Per Capita:** Normalizar os dados financeiros para extrair o valor líquido gasto por aluno/ano nas subfunções de Ensino Fundamental (`12.361`) e Ensino Médio (`12.362`).
* **Modelar a Curva de Retornos Decrescentes:** Identificar o ponto de inflexão e saturação onde o aporte de capital deixa de gerar incrementos lineares na proficiência do Sistema de Avaliação da Educação Básica (SAEB).
* **Isolar o Impacto Socioeconômico ("Efeito Berço"):** Agrupar as instituições de ensino em clusters equivalentes de vulnerabilidade socioeconômica, garantindo que a comparação da eficiência da gestão seja metodologicamente justa e isolada do background familiar.
* **Analisar a Dinâmica do Fluxo Escolar:** Mensurar o impacto financeiro e pedagógico da retenção e da evasão escolar como variáveis de distorção do Índice de Desenvolvimento da Educação Básica (IDEB).

---

## 🗃️ Bases de Dados e Fontes Utilizadas

A robustez técnica deste projeto apoia-se na extração, tratamento e cruzamento de múltiplas bases de dados abertas da internet, cobrindo dimensões orçamentárias, pedagógicas, demográficas e socioeconômicas:

| Base de Dados / Fonte | Instituição Provedora | Tipo de Informação / Variáveis Extraídas | Impacto no Projeto |
| :--- | :--- | :--- | :--- |
| **FINBRA / SICONFI** | Tesouro Nacional (STN) | Dados contábeis e fiscais; Despesas liquidadas especificamente na Função 12 (Educação) e subfunções `12.361` (Fundamental) e `12.362` (Médio). | Fornece a métrica base de **Insumo Financeiro (Input)** para o cálculo do gasto por estado. |
| **IDEB** | INEP / MEC | Índice sintético bianual que combina as taxas de aprovação escolar com as notas médias de proficiência. | Atua como a principal métrica de **Resultado Final (Output)** da qualidade da rede. |
| **SAEB / Prova Brasil** | INEP / MEC | Microdados de proficiência padronizada em Língua Portuguesa e Matemática para ciclos avaliados. | Permite analisar o aprendizado real purificado das taxas de aprovação de fluxo. |
| **Censo Escolar** | INEP / MEC | Microdados de matrículas por etapa, infraestrutura das escolas, conectividade e perfil/titulação do corpo docente. | Utilizado como o denominador para calcular o gasto *per capita* e mapear insumos físicos. |
| **PNAD Contínua (PNADC)** | IBGE | Dados de rendimento domiciliar per capita, taxa de analfabetismo, frequência escolar e características socioeconômicas das famílias. | Permite contextualizar macroeconomicamente as regiões e validar as taxas de atendimento escolar fora do censo stricto sensu. |
| **CAGED** | Ministério do Trabalho e Emprego (MTE) | Registro de admissões e desligamentos formais de emprego, nível de escolaridade do trabalhador inserido no mercado local. | Utilizado em análises complementares para avaliar o retorno econômico do capital humano formado e o custo de oportunidade do jovem que evade para o mercado. |
| **QEdu** | Portal Iede / Meritt | Dados tratados e consolidados de proficiência, aprendizado adequado e questionários socioeconômicos contextuais. | Atua como camada de validação cruzada para garantir a consistência dos microdados agregados pelo pipeline. |

---

## 🛠️ Abordagem Metodológica e Técnicas de Análise de Dados

O projeto adota um pipeline rigoroso de Ciência de Dados estruturado em ambiente Python:

```
[Extração via APIs/Microdados] 
       │
       ▼
[Engenharia de Recursos / Criação do Gasto Per Capita (FINBRA + Censo)]
       │
       ▼
[Clustering K-Means via Inse (Isolamento Socioeconômico)]
       │
       ▼
[Modelagem de Regressão Não Linear / Curva de Retornos Decrescentes]
       │
       ▼
[Visualização e Data Storytelling (Apresentação HTML/Dashboard)]
```

### Principais Técnicas Aplicadas:
* **Normalização Orçamentária:** Filtragem estrita por **Despesas Liquidadas** (recurso efetivamente entregue e transformado em serviço) para evitar o viés de dotações orçamentárias apenas planejadas ou empenhadas sem execução.
* **Clustering via Algoritmo K-Means:** Utilização do Índice Socioeconômico (Inse) do INEP para agrupar escolas e municípios em clusters homogêneos. A análise de eficiência de custos (gasto vs. nota) é feita estritamente *dentro* de cada cluster, neutralizando o "efeito renda".
* **Regressão Logística e Polinomial:** Ajuste de curvas não lineares para mapear graficamente a elasticidade do gasto educacional, identificando o exato ponto de inflexão a partir do qual novos investimentos geram retornos marginais decrescentes na proficiência.
* **Análise Longitudinal de Séries Temporais:** Avaliação histórica das taxas de abandono e evasão para isolar o impacto temporal antes/depois de grandes marcos regulatórios e programas massivos (como a expansão do Ensino Integral - PEI em SP e as Escolas de Referência em PE).

---

## 👥 Contribuição e Estrutura Acadêmica

Este projeto foi desenvolvido como parte de um trabalho de conclusão de curso/tese voltado para a análise de políticas públicas baseadas em dados. 

* **Tratamento de Dados:** Python 3.x (`pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`)
* **Interface Visual/Apresentação:** Slides interativos e responsivos codificados diretamente em HTML5/CSS3.

---
⭐ *Este projeto defende que a eficiência alocativa e a governança pedagógica são as verdadeiras chaves para transformar a realidade da escola pública brasileira.*
