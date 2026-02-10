# 📊 AdventureWorks – Power BI Analytics Project

Este repositório apresenta um projeto completo de **Business Intelligence com Power BI**, desenvolvido a partir do dataset AdventureWorks, com foco em **análise de vendas, rentabilidade, devoluções e performance ao longo do tempo**.

O projeto foi estruturado seguindo **boas práticas de modelagem tabular**, documentação de medidas DAX e organização voltada para uso profissional e portfólio.

---

## 🎯 Objetivo do Projeto

Construir um dashboard analítico que permita:

- Monitorar **volume de vendas, pedidos e clientes**
- Avaliar **receita, custo e lucro**
- Analisar **taxa de devolução** por categoria
- Comparar **performance atual vs metas**
- Aplicar **Time Intelligence** (YTD, MoM, rolling windows)
- Simular **cenários de ajuste de preço** e impacto financeiro

O foco é apoiar **tomada de decisão baseada em dados**, com métricas claras e reutilizáveis.

---

## Visão Geral dos Dashboards

O relatório é composto por quatro visões analíticas principais, cada uma projetada para responder a perguntas específicas de negócio e apoiar a tomada de decisão.

### Dashboard Executivo
![Dashboard Executivo](screenshots/exec_dashboard.png)

KPIs de alto nível focados na performance geral, incluindo receita, lucro, pedidos, taxa de devolução e acompanhamento do progresso em relação às metas. Desenvolvido para liderança e decisões rápidas.

### Detalhe de Clientes
![Detalhe de Clientes](screenshots/customer_detail.png)

Análise em nível de cliente, permitindo aprofundamento no comportamento individual, contribuição de receita, volume de pedidos e lucratividade.

### Detalhe de Produtos
![Detalhe de Produtos](screenshots/product_detail.png)

Análise de desempenho por produto e categoria, incluindo volume de vendas, receita, devoluções e margem, com comparações em relação a médias e metas.

### Análise Geográfica
![Análise Geográfica](screenshots/map.png)

Visualização geográfica que destaca a distribuição de vendas e performance por região, apoiando análises de mercado e estratégias de expansão.

---

## Questões de Negócio Respondidas

Este projeto foi desenvolvido a partir de **perguntas de negócio**, e não apenas de visualizações.  
Cada dashboard e cada medida DAX foram construídos para ajudar os stakeholders a entender **o que está acontecendo, por que está acontecendo e quais ações podem ser tomadas**.

A análise busca responder, entre outras, às seguintes questões:

- Como **receita, lucro e volume de pedidos** evoluem ao longo do tempo?
- Estamos **atingindo as metas de receita, pedidos e lucro**? Onde estão os desvios?
- Quais **produtos e categorias** geram maior receita e lucratividade?
- Quais produtos ou categorias apresentam **maiores taxas de devolução**, indicando possíveis problemas de qualidade ou logística?
- Como a performance varia entre **regiões e mercados**?
- Quem são os **clientes mais valiosos** e quão concentrada está a receita?
- Como o desempenho atual se compara a **períodos anteriores** (mês anterior, YTD, janelas móveis)?
- Qual é o **impacto financeiro de ajustes de preço** na receita e no lucro?

Ao responder a essas perguntas, o dashboard apoia tanto a **tomada de decisão estratégica** (visão executiva) quanto a **análise operacional** (detalhes por cliente, produto e região).

---

## 🧱 Modelagem de Dados

O modelo segue uma estrutura em **estrela (Star Schema)**, composta por:

- **Fato de Vendas** (`Sales Data`)
- **Fato de Devoluções** (`Returns Data`)
- **Dimensões**:
  - Calendário
  - Produtos
  - Categorias
  - Clientes

Além disso, o projeto utiliza uma **tabela dedicada de medidas (`Measures`)**, prática recomendada para projetos Power BI de médio e grande porte.

---

## 🧮 Medidas DAX

Todas as medidas DAX do projeto estão **documentadas e organizadas** no arquivo:

📄 [`dax/measures.md`](dax/measures.md)

As medidas cobrem os seguintes grupos:

- 📦 Volume & Operações (quantidade, pedidos, clientes)
- 🔄 Devoluções e qualidade
- 💰 Receita, custo e lucro
- ⏱ Time Intelligence (YTD, mês anterior, rolling windows)
- 🎯 Metas e gaps de performance
- 🧪 Simulação de preços
- 📊 Métricas globais (% do total)

Foram utilizadas boas práticas de DAX, como:
- Uso consistente de `DIVIDE`
- Encadeamento de medidas
- Separação entre métricas base e analíticas
- Funções de inteligência temporal (`DATESYTD`, `DATEADD`, `DATESINPERIOD`)

---

## 📈 Principais KPIs

Alguns dos indicadores analisados no dashboard:

- Total Revenue
- Total Profit
- Profit Margin
- Total Orders
- Total Customers
- Return Rate
- Revenue vs Target
- Profit vs Target
- Rolling Revenue (10 dias)
- Rolling Profit (90 dias)
- Impacto de ajuste de preço em receita e lucro

---

## 🛠️ Ferramentas Utilizadas

- **Power BI Desktop**
- **DAX (Data Analysis Expressions)**
- **Tabular Editor** (organização e exportação de medidas)
- **Git & GitHub** (versionamento e documentação)

---

## 📂 Estrutura do Repositório

```text
├── AdventureWorks Report.pbix
├── README.md
└── dax
    └── measures.md
```

---

## 👤 Autor

**Yago Lopes**  
Python Developer | Data Analytics | Business Intelligence

- Power BI
- Python
- SQL
- Data Analysis
- Analytics Engineering


