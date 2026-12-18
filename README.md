# Fundamentos de IA e Análise de Dados (SENAI)

Exercícios e estudos de caso que fiz no curso **Fundamentos de Inteligência Artificial e Análise de Dados** do SENAI São Paulo (nov–dez/2026).

O repositório tem três partes: tratamento e análise de dados em **Python** com apoio de **IA generativa**, gráficos com **Matplotlib/Seaborn** e fórmulas no **Excel**.

> Todos os dados são **fictícios** e foram fornecidos como material do curso.

---

## 1. Tratamento e análise de vendas com IA generativa
📓 [`notebooks/01_tratamento_e_analise_de_vendas_com_ia.ipynb`](notebooks/01_tratamento_e_analise_de_vendas_com_ia.ipynb)

Uma base de **200 mil pedidos** de uma rede de lojas de informática, com vários problemas de qualidade: linhas vazias, duplicados, UF escrita de 29 jeitos diferentes, datas como texto e entregas registradas antes da compra.

**Como eu fiz:**
1. **Diagnóstico** da base antes de mexer em qualquer coisa.
2. **Ficha técnica**: uma descrição da estrutura da base, **sem nenhum dado real**, usada como prompt para a IA gerar o código de tratamento. É o jeito responsável de usar IA pública com dados da empresa (LGPD).
3. **Tratamento em 6 etapas**, cada uma com a sua validação.
4. **Análise** de 6 perguntas de negócio, com tabelas, gráficos e recomendações.

**Principais achados:**

| Achado | Recomendação |
|---|---|
| Novembro (Black Friday) fatura ~60% a mais que outubro | Planejar estoque e logística a partir de setembro |
| ~18% dos pedidos da Bahia não são entregues (contra 3–5% nos outros estados) | Investigar transportadora e cadastro de endereços na BA |
| A webcam aparece em só 1,8% dos pedidos de SP, contra mais de 20% em MG/PR | Piloto de kit home office e treinamento da equipe de SP |

![Faturamento mensal](imagens/faturamento_mensal.png)
![Mix de produtos por estado](imagens/mix_produtos_uf.png)
![Webcams vendidas por vendedor](imagens/webcam_por_vendedor.png)

---

## 2. Gráficos com Matplotlib e Seaborn
📓 [`notebooks/02_graficos_matplotlib_seaborn.ipynb`](notebooks/02_graficos_matplotlib_seaborn.ipynb)

Gráficos de barras, pizza e swarmplot a partir da planilha de funcionários, com formatação em reais e cores definidas por código (o gráfico se adapta se entrar um cargo novo).

![Salários por cargo](imagens/salarios_por_cargo.png)
![Salários por cargo e nível](imagens/salarios_swarmplot.png)

---

## 3. Fórmulas no Excel
📊 [`excel/lista_funcionarios.xlsx`](excel/lista_funcionarios.xlsx) (o GitHub não mostra planilhas no navegador; é preciso baixar o arquivo)

Uma lista de funcionários com colunas calculadas por fórmula e uma aba de indicadores.

- **Aba Funcionarios**: as colunas com cabeçalho colorido são calculadas
  - Nome completo: `PRI.MAIÚSCULA` + `CONCAT`
  - Idade e tempo de casa (anos, meses e dias): `DATADIF` + `HOJE`
  - Estado a partir da filial: `SES` (com tratamento para filial desconhecida)
- **Aba Análise**: `CONT.NÚM`, `CONT.SE`, `SOMASE`, `MÉDIA`, `MAIOR`, `MENOR`, `MÁXIMO` e `MÍNIMO`

![Aba Funcionarios](imagens/excel_funcionarios.png)

<img src="imagens/excel_analise.png" alt="Aba Análise" width="380">

---

## Estrutura

```
├── dados/
│   └── vendas_2025.csv          # base bruta (200 mil linhas, com problemas)
├── excel/
│   └── lista_funcionarios.xlsx
├── imagens/                     # gráficos e prints usados neste README
├── notebooks/
│   ├── 01_tratamento_e_analise_de_vendas_com_ia.ipynb
│   └── 02_graficos_matplotlib_seaborn.ipynb
└── requirements.txt
```

## Como rodar

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

O notebook 01 gera a base tratada em `dados/vendas_2025_tratada.csv`. Ela não fica no repositório, porque pode ser recriada a qualquer momento rodando o notebook.

## Ferramentas
Python (pandas, NumPy, Matplotlib, Seaborn) · Jupyter / Google Colab · Excel · IA generativa para geração de código

---

**Nicolas B Fernandes** · [nicolasfernandes.dev](https://nicolasfernandes.dev)
