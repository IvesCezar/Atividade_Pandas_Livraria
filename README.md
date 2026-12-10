# Análise de Vendas da Livraria 📚

Projeto de análise exploratória de dados (EDA) utilizando **Python**, **Pandas** e **Matplotlib** para extrair métricas comerciais e insights a partir do histórico de vendas de uma livraria.

---

## 📊 Principais Métricas e Resultados

A partir de uma base com **50 registros de vendas** distribuídos entre os meses de **Setembro, Outubro e Novembro**, a análise revelou os seguintes indicadores:

* **Faturamento Total:** R$ 3.335,80
* **Ticket Médio Geral:** R$ 66,72
* **Mês de Maior Faturamento:** Novembro (R$ 1.297,70)
* **Gênero Mais Vendido (Volume):** Mangá (29 unidades), seguido por Fantasia (26 unidades)
* **Livro Campeão de Faturamento:** *Jujutsu Kaisen vol. 1* (R$ 732,90)
* **Canal com Maior Volume de Pedidos:** Loja física (20 vendas) e Site (19 vendas)
* **Canal com Maior Ticket Médio:** App (R$ 77,08)[cite: 1]

---

## 🛠️ Funcionalidades do Código

O notebook realiza as seguintes etapas de processamento e análise:

1. **Leitura e Inspeção:** Carregamento da base `livros.csv` e verificação dimensional (`shape` e `head`).
2. **Engenharia de Atributos:** Criação da coluna `total` (`quantidade * preco`).
3. **Indicadores Gerais:** Cálculo de faturamento bruto, contagem total de vendas e ticket médio.
4. **Filtros e Segmentações:**
   * Desempenho exclusivo do canal **Site** (19 vendas / R$ 1.211,20).
   * Volume de vendas de **Mangá** no mês de **Novembro** (10 vendas).
   * Ranking de livros mais vendidos no **App** (liderado por *Harry Potter e a Pedra Filosofal* com 7 unidades).
5. **Agrupamentos (`groupby`):** Análise de desempenho por gênero literário, título do livro, mês e canal de venda.
6. **Exportação de Dados:** Geração automática do arquivo `resumo_genero.csv` contendo o faturamento consolidado por gênero.
7. **Visualização:** Gráfico de barras exibindo a evolução do faturamento mensal[cite: 1].

---

## 📁 Estrutura de Arquivos

```text
├── analise_livraria.ipynb   # Notebook principal com as análises e visualizações
├── livros.csv               # Base de dados original (entrada)
└── resumo_genero.csv        # Relatório consolidado gerado pelo script (saída)
