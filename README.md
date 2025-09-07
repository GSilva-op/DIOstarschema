# DIOstarschema
Este projeto consiste na criação de um modelo dimensional (star schema) a partir da tabela única Financial Sample, com o objetivo de facilitar a análise de dados de vendas, produtos e descontos.
# Modelo Dimensional para Análise de Vendas

Este projeto consiste na criação de um modelo dimensional (star schema) a partir da tabela única Financial Sample, com o objetivo de facilitar a análise de dados de vendas, produtos e descontos.

## 📊 Estrutura do Modelo

O modelo segue a arquitetura star schema com uma tabela fato central e várias tabelas de dimensão:

### Tabela Fato
- **F.Vendas**: Contém as métricas principais de vendas e chaves para relacionamento com as dimensões

### Tabelas de Dimensão
- **D.Calendário**: Dimensão temporal com hierarquias de data
- **D.Produtos**: Informações agregadas sobre produtos
- **D.Produtos_Detalhes**: Detalhes específicos de produtos
- **D.Descontos**: Informações sobre descontos aplicados
- **D.Detalhes**: Detalhes adicionais sobre vendas

## 🛠️ Processo de Construção

### Etapa 1: Análise da Fonte de Dados
- Análise da tabela única Financial Sample
- Identificação de atributos e medidas
- Definição de chaves para relacionamentos

### Etapa 2: Criação das Tabelas de Dimensão
```DAX
-- Exemplo de criação da dimensão calendário
D.Calendário = 
ADDCOLUMNS (
    CALENDAR (DATE(2013,1,1), DATE(2017,12,31)),
    "Ano", YEAR([Date]),
    "Trimestre", "Q" & QUARTER([Date]),
    "Mês", FORMAT([Date], "MMMM"),
    "Número do Mês", MONTH([Date]),
    "Dia", DAY([Date]),
    "Dia da Semana", FORMAT([Date], "DDDD")
)
Etapa 3: Desenvolvimento da Tabela Fato
Seleção de medidas e métricas de negócio

Criação de chaves para relacionamento com dimensões

Definição de hierarquias e agregações

Etapa 4: Estabelecimento de Relacionamentos
Definição de relacionamentos entre fato e dimensões

Configuração de cardinalidade e direção de filtros

Etapa 5: Criação de Medidas e Cálculos

DAX
-- Exemplo de medidas DAX
Vendas Totais = SUM(F.Vendas[Sale Price])
Unidades Vendidas = SUM(F.Vendas[Units Sold])
Média de Vendas por Produto = AVERAGE(D.Produtos[Média Valor Vendas])
Lucro Total = SUM(F.Vendas[Profit])
⚙️ Funcionalidades Implementadas
Agregações e Cálculos
Métricas de vendas (totais, médias, medianas)

Análise de desempenho por produto

Cálculo de descontos aplicados

Análise temporal de vendas

Hierarquias e Navegação
Hierarquia temporal (Ano > Trimestre > Mês > Dia)

Hierarquia de produtos (Categoria > Produto)

Segmentação por bandas de desconto

Relacionamentos e Integridade
Relacionamentos entre fato e dimensões

Integridade referencial garantida

Direção de filtros otimizada para performance

📈 Funções DAX Utilizadas
Funções de Agregação
SUM(), AVERAGE(), MIN(), MAX(), MEDIAN()

CALCULATE() para cálculos condicionais

DIVIDE() para divisão segura

Funções de Intelligence Temporal
TOTALYTD(), TOTALQTD(), TOTALMTD()

SAMEPERIODLASTYEAR()

DATESBETWEEN(), DATESYTD()

Funções de Filtro
FILTER() para aplicação de filtros contextuais

ALL(), ALLEXCEPT() para remoção de filtros

RELATED() para busca de valores em tabelas relacionadas

Funções de Tabela
ADDCOLUMNS() para adição de colunas calculadas

SUMMARIZE() para agrupamento e resumo de dados

CALENDAR() para criação de tabelas de datas

🚀 Como Utilizar
Conexão com a Fonte: Conectar ao arquivo Financial Sample

Carregamento de Dados: Carregar e transformar os dados conforme o modelo

Criação do Diagrama: Estabelecer os relacionamentos entre as tabelas

Desenvolvimento de Visualizações: Criar relatórios e dashboards baseados no modelo

📋 Próximas Melhorias
Implementar segurança em nível de linha (RLS)

Adicionar mais medidas calculadas para análise avançada

Otimizar performance com agregações

Desenvolver mais hierarquias para navegação

📝 Notas de Implementação
O modelo foi desenvolvido no Power BI Desktop

Utiliza recursos de importação para melhor performance

As relações seguem as melhores práticas de modelagem dimensional

👥 Contribuição
Contribuições são bem-vindas! Sinta-se à vontade para:

Reportar problemas

Sugerir melhorias

Enviar pull requests

Este readme fornece uma documentação abrangente sobre o processo de construção do modelo dimensional,
as funcionalidades implementadas e as funções DAX utilizadas. Ele serve como um guia para outros desenvolvedores e
também como documentação para recrutadores, mostrando suas habilidades em modelagem de dados e DAX.
