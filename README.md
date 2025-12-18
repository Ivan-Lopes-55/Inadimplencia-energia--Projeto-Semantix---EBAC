# Projeto: Previsão de Inadimplência em Contas de Energia Elétrica

## 📌 Objetivo
Este projeto tem como objetivo analisar dados relacionados ao consumo de energia elétrica e indicadores socioeconômicos para identificar padrões e prever inadimplência. A solução busca apoiar concessionárias na tomada de decisão, reduzindo perdas financeiras e promovendo políticas de cobrança mais eficientes.

---

## 📖 Sumário
1. Descrição do Problema
2. Justificativa do Uso de Dados
3. Fontes de Dados
4. Metodologia
5. Análise Exploratória (EDA)
6. Insights e Conclusões
7. Visualizações
8. Como Executar o Projeto
9. Estrutura do Repositório

---

## Descrição do Problema
A inadimplência no pagamento de contas de energia elétrica é um desafio que impacta diretamente a saúde financeira das concessionárias e pode levar ao aumento das tarifas para todos os consumidores. Este projeto busca compreender os fatores que influenciam a inadimplência e propor soluções baseadas em dados.

---

## Justificativa do Uso de Dados
A análise de dados permite:
- Identificar padrões históricos de inadimplência.
- Correlacionar variáveis socioeconômicas e consumo.
- Criar modelos preditivos para segmentar clientes por risco.

Esses insights ajudam a direcionar campanhas de negociação e melhorar a eficiência operacional.

---

## Fontes de Dados
- **ANEEL**: Indicadores de consumo e inadimplência por região.  
  Tipo: Estruturado (CSV).  
  Acesso: https://dados.aneel.gov.br

- **IBGE**: Dados socioeconômicos (renda, desemprego, população).  
  Tipo: Estruturado.  
  Acesso: https://www.ibge.gov.br

- **Open Data Brasil**: Indicadores econômicos e sociais.  
  Tipo: Estruturado.  
  Acesso: https://dados.gov.br

---

## Metodologia
1. Coleta de Dados: Download de datasets públicos.
2. Limpeza e Pré-processamento: Tratamento de valores nulos, padronização.
3. Análise Exploratória (EDA): Estatísticas descritivas, correlações.
4. Visualização: Dashboards no Looker Studio.
5. Documentação: Relatório com insights e conclusões.

---

## Análise Exploratória (EDA)
- Distribuição do consumo por região.
- Correlação entre renda média e inadimplência.
- Identificação de variáveis mais relevantes.

Ferramentas utilizadas: Python (pandas, matplotlib, seaborn).

---

## Insights e Conclusões
- Municípios com maior taxa de desemprego apresentam inadimplência até 30% maior.
- Clientes com consumo elevado e baixa renda são mais propensos a atrasos.
- Sugestão: campanhas de negociação direcionadas para regiões críticas.

---

## Visualizações
Dashboard criado no Looker Studio com:
- Mapa de inadimplência por região.
- Gráficos de correlação renda vs inadimplência.
- Tendência histórica.

🔗 Link para o Dashboard: https://lookerstudio.google.com/reporting/d9b48d7c-1f88-4544-8bee-3cc2276a5d8c

---

