
# Impacto da Inteligência Artificial no Mercado de Trabalho e a Chuva de Layoffs

Projeto final de parceria **EBAC / Semantix** para o curso de Análise de Dados.

## Dashboard Interativo (Looker Studio)
* **Acesse o painel completo:** [Cole aqui o link público do seu Looker Studio]
* *(Dica: também incluí as capturas de tela do painel na pasta principal deste repositório.)*

---

## 1. Coleta de Dados
* **Problema abordado:** Análise do volume, distribuição e concentração das demissões em massa (*layoffs*) no setor de tecnologia no contexto da ascensão da Inteligência Artificial e reestruturação operacional.
* **Fonte principal:** Base pública **`layoffs_data.csv`** (originalmente consolidada pelo *Layoffs.fyi* e disponibilizada via Kaggle).
* **Tipo de dados:** Estruturados (arquivo tabular `.csv`, 3.642 registros e 17 colunas após pré-processamento).
* **Método de coleta:** Download direto da plataforma Kaggle, complementado por referências conceituais do mercado (Stanford AI Index e World Economic Forum).

---

## 2. Modelagem e Análise Exploratória (EDA)
O tratamento e a exploração dos dados foram realizados utilizando **Python (Pandas, Matplotlib/Seaborn)**, **SQL (SQLite)** e **PySpark**:
* **Limpeza e padronização:** remoção de duplicatas exatas, padronização de nomes de colunas e strings em UTF-8, remoção de quebras de linha internas e conversão de tipos de dados (`date` em formato `YYYY-MM-DD` e colunas numéricas).
* **Engenharia de atributos:** criação das colunas `ano`, `mes`, `ano_mes`, identificação de *outliers* via intervalo interquartil (`flag_outlier_iqr`) e classificação do porte do evento (`porte_evento`).
* **Exportação:** geração da base higienizada **`layoffs_tratado_looker_corrigido-v2.csv`** pronta para consumo no Looker Studio.

---

## 3. Conclusões e Principais Achados
Com base nos dados analisados (período de **11/03/2020 a 05/06/2024**):
* **Volume e assimetria:** foram registrados **3.642 eventos** de layoff, somando **616.186 demissões** nos 2.389 registros com número informado. A distribuição é fortemente assimétrica: poucos cortes massivos elevam a **média para 257,93**, bem acima da **mediana de 80 demitidos por evento** (o maior corte único foi de **14.000** pessoas, na Tesla em 15/04/2024).
* **Evolução temporal:** o pico anual ocorreu em **2023**, com **263.180 demissões** distribuídas em 1.383 eventos.
* **Concentração geográfica:** os **Estados Unidos** concentram **414.013** demissões (maior fatia do total), seguidos por Índia (51.234), Alemanha (26.353), Reino Unido (19.769) e Brasil (11.323).
* **Perfil das empresas:** empresas maduras em estágio **Post-IPO** lideram o volume acumulado (**338.795** demitidos), indicando que os cortes refletem sobretudo reestruturação de custos e eficiência operacional em grandes companhias.

### Sugestões de Ação
* **Profissionais:** priorizar *upskilling* em habilidades complementares à IA (análise de dados, gestão de produto/operações e resolução de problemas complexos).
* **Empresas:** equilibrar cortes de curto prazo com programas de requalificação interna (*reskilling*) em áreas expostas à automação.
* **Instituições e políticas públicas:** direcionar capacitações rápidas aos setores e regiões com maior rotatividade observada.

---

## Arquivos do Repositório
* `layoffs_tratado_looker_corrigido-v2.csv` — Base tratada usada no dashboard.
* `relatorio_insights_etapa4.pdf` — Relatório de insights da Etapa 4.
* `[nome_do_seu_notebook.ipynb]` — Código da análise exploratória (EDA).
