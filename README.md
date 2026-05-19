
# Análise Exploratória de Dados (EDA) - E-commerce Sales

Este projeto foi desenvolvido como parte das minhas atividades de estágio em Ciência de Dados. O objetivo principal foi realizar uma Análise Exploratória de Dados (EDA) e a limpeza de um dataset de vendas de um e-commerce fictício.

## 📋 Contexto do Desafio
O dataset original apresentava inconsistências comuns do mundo real, como valores ausentes (missing values) e dados discrepantes (outliers), que precisavam ser tratados antes de qualquer análise de negócio confiável.

## 🛠️ Tecnologias Utilizadas
- **Python 3**
- **Pandas** e **NumPy** (Manipulação e tratamento de dados)
- **Matplotlib** e **Seaborn** (Visualização de dados)
- **Jupyter Notebook / VS Code**

## 🔍 Etapas do Projeto
1. **Análise Inicial:** Identificação do formato dos dados e tipos de variáveis usando `df.info()`.
2. **Tratamento de Dados Nulos:** 
   - A coluna `Categoria` continha valores nulos que foram preenchidos como `"Não Informado"`.
   - A coluna `Valor_Total` teve seus valores nulos substituídos pela **mediana** para evitar distorções.
3. **Remoção de Outliers:** Identificação de valores discrepantes de faturamento (`9999.00`) por meio de gráficos Boxplot e remoção dos mesmos. A escolha de usar o gráfico Boxplot se deve ao fato de ser uma boa visualização de pontos onde há discrepâncias nos dados. Ele destaca rapidamente a dispersão, a assimetria, a tendência central (mediana) e a presença de valores discrepantes (outliers).

## 💡 Insights Obtidos
- **Faturamento Total (Apenas Pagos):** R$ 36.368,88
- **Ticket Médio Geral:** R$ 264,70
- **Desempenho por Categoria (Receita):**
  1. Eletrônicos: R$ 16.731,32 (Principal receita)
  2. Vestuário: R$ 8.731,50
  3. Livros: R$ 7.566,47
  4. Não Informado: R$ 3.339,59