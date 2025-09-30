#  Dashboard de Vendas — Excel

> Projeto de criação de um Dashboard de Vendas no Excel.  
> O objetivo é transformar dados brutos em **informações visuais claras e úteis**, permitindo analisar o desempenho de vendas e apoiar a tomada de decisão.

---

##  Visão Geral
A proposta deste projeto é criar um **Dashboard de Vendas** no Excel a partir de uma base de dados fornecida.  
O dashboard apresenta indicadores-chave (KPIs) de desempenho, gráficos dinâmicos e segmentações interativas, facilitando a análise de resultados.

---


## Funcionalidades do Dashboard
- Resumo de **indicadores principais** (ex.: faturamento total, quantidade de vendas, ticket médio);
- **Gráficos interativos** por:
  - Produto
  - Região
  - Período (ano/mês)
- Uso de **segmentadores** (slicers) para navegação e análise dinâmica;
- Layout organizado e visual amigável.

---

## Dados Utilizados
Os dados originais estão no arquivo **`base.xlsx`**, contendo colunas como:
- Data da Venda
- Região
- Vendedor
- Produto
- Quantidade
- Preço Unitário
- Valor Total

Esses dados foram tratados e organizados em **Tabelas do Excel** para facilitar a criação do dashboard.

---

##  Indicadores e Gráficos criados
- **KPI Faturamento Total**: `=SOMA(Tabela[Valor Total])`
- **KPI Quantidade de Vendas**: `=CONT.NÚM(Tabela[ID_Venda])`
- **Ticket Médio**: `=Faturamento Total / Quantidade de Vendas`
- **Gráfico de Vendas por Região** (colunas)
- **Gráfico de Vendas por Produto** (pizza/donut)
- **Gráfico de Vendas Mensal** (linha)

---

##  Como reproduzir o Dashboard
1. Abra o arquivo `base.xlsx` no Excel;
2. Transforme os dados em uma **Tabela** (`Ctrl + T`);
3. Insira **Tabelas Dinâmicas** para criar as análises (faturamento, quantidade, ticket médio, etc.);
4. Monte o **Dashboard** em uma nova aba, inserindo gráficos dinâmicos baseados nas tabelas;
5. Adicione **Segmentadores** (por produto, região, ano, etc.) e conecte-os aos gráficos;
6. Formate o layout para maior clareza visual.

--
