# 📊 Top 20 Empresas por Lucro Líquido | DFP CVM 2021–2025

Projeto de análise de dados de ponta a ponta: **tratamento em Python (Google Colab) → modelo dimensional em esquema estrela → dashboard interativo em Power BI**, com as 20 companhias abertas de maior lucro líquido acumulado entre 2021 e 2025.

# Análise Financeira de Companhias Abertas

## Dashboard – Visão Geral

![Dashboard Geral]("C:\Users\Marce\OneDrive\Pictures\Visão_Executiva.png")

## Rentabilidade e eficiência

![Rentabilidade e eficiência]("C:\Users\Marce\OneDrive\Pictures\rentabilidade.png")

## Balanço e endividamento

![Balanço e endividamento]("C:\Users\Marce\OneDrive\Pictures\balanco_endividamento.png")

## Fluxo de caixa e qualidade do lucro

![Fluxo de caixa e qualidade do lucro]("C:\Users\Marce\OneDrive\Pictures\Fluxo_caixa.png")

## Detalhe das demonstrações

![Detalhe das demonstrações]("C:\Users\Marce\OneDrive\Pictures\Demonstracoes.png")

## Perfil da empresa

![Perfil da empresa]("C:\Users\Marce\OneDrive\Pictures\Perfil_empresa.png")

---

## 🎯 Visão geral

As Demonstrações Financeiras Padronizadas (DFP) publicadas pela CVM chegam em arquivos grandes, com duplicidades, reapresentações, escalas monetárias diferentes e planos de contas distintos entre bancos e empresas comuns. Este projeto transforma esse material bruto em um modelo analítico confiável e em um dashboard para apoiar decisões.

**Perguntas que o projeto responde**

1. Quanto o grupo das 20 maiores lucrou e quão concentrado é esse resultado?
2. Quem combina margem alta e retorno alto sobre o patrimônio (ROE)?
3. O retorno é consistente ao longo dos anos ou depende de um ano bom?
4. Quanto do ativo é financiado por capital próprio e quanto por terceiros?
5. As empresas conseguem honrar compromissos de curto prazo?
6. O lucro contábil vira caixa operacional?
7. O que há por trás dos números-resumo, conta por conta?

| Item | Detalhe |
|---|---|
| Período | 2021 a 2025 |
| Escopo | Demonstrações **individuais** (`ind`) |
| Arquivos de entrada | 20 (DRE, BPA, BPP e DFC_MI × 5 anos) |
| Volume bruto | ≈ 1,8 milhão de linhas |
| Critério de ranking | Soma do lucro líquido (conta `3.11`) de 2021 a 2025 |
| Empresas no modelo final | 20 |
| Ferramentas | Python, Pandas, Google Colab, Power BI, DAX |

---

## 🖥 Dashboard

O relatório tem **6 páginas** com tema escuro, navegação por botões (*Página Anterior* / *Próxima Página*) e segmentações de **Ano**, **Empresa** e **Tipo de empresa**.

### 1. Visão Executiva

![Dashboard Geral]("C:\Users\Marce\OneDrive\Pictures\Visão_Executiva.png")

Resposta rápida a "quanto lucrou, quem lidera e quão concentrado está".

- Cards de Lucro Líquido, Receita, ROE e Margem Líquida
- Texto dinâmico do líder (`Texto Líder`) e `Participação Top 3 %`
- Colunas de lucro por ano com linha de crescimento YoY
- Barras de lucro por empresa
- Treemap com a participação de cada empresa no lucro do Top 20

### 2. Rentabilidade e eficiência

![Rentabilidade e eficiência]("C:\Users\Marce\OneDrive\Pictures\rentabilidade.png")

- Margem bruta por empresa (somente não financeiras)
- Matriz **ROE empresa × ano** com escala de cores (vermelho para ROE negativo, verde para ROE alto)
- Tabela **DuPont**: Margem Líquida × Giro do Ativo × Alavancagem = ROE
- Dispersão Margem Líquida × ROE, com tamanho pelo Ativo Total

### 3. Balanço e endividamento

![Balanço e endividamento]("C:\Users\Marce\OneDrive\Pictures\balanco_endividamento.png")

- Endividamento Geral por empresa, com linha de mediana
- Colunas empilhadas: Patrimônio Líquido + Capital de Terceiros (soma = Ativo Total)
- Liquidez Corrente com semáforo (< 1,0 atenção; 1,0 a 1,5 adequada; ≥ 1,5 confortável)
- Dívida Líquida / PL (apenas não financeiras)
- Evolução do Endividamento Geral de 2021 a 2025

### 4. Fluxo de caixa e qualidade do lucro

![Fluxo de caixa e qualidade do lucro]("C:\Users\Marce\OneDrive\Pictures\Fluxo_caixa.png")

- Cards de FCO, Lucro, Conversão de Caixa (FCO/Lucro), Fluxo Livre Aproximado e nº de empresas com FCO < Lucro
- Cascata FCO → FCI → FCF → Variação de Caixa (por empresa selecionada)
- Comparativo Lucro × FCO por empresa
- Conversão de Caixa com cores por faixa (< 0,7 vermelho; 0,7 a 1,0 laranja; ≥ 1,0 verde)

### 5. Detalhe das demonstrações

![Detalhe das demonstrações]("C:\Users\Marce\OneDrive\Pictures\Demonstracoes.png")

Página de auditoria: qualquer número das demais páginas pode ser aberto até a conta de origem.

- Segmentações de empresa e demonstração (DRE, BPA, BPP, DFC)
- Matriz de contas × 5 anos, com contas recuadas por nível hierárquico
- Barras com as contas de maior peso (nível 2)
- Cards de conferência (Lucro Líquido, FCO, Ativo Total)

### 6. Perfil da empresa (drill-through)

![Perfil da empresa]("C:\Users\Marce\OneDrive\Pictures\Perfil_empresa.png")

Ficha técnica de uma empresa, aberta por clique direito → *Drill-through*.

- KPIs da empresa
- Lucro × ROE por ano
- Receita × Margem Líquida por ano
- Fluxo de caixa (FCO, FCI, FCF) em 5 anos
- Tabela comparativa **empresa × mediana do tipo**, com posição do ROE no ranking do tipo

---

## 🗂 Fonte de dados

- **Origem:** [Portal de Dados Abertos da CVM, DFP de companhias abertas](https://dados.cvm.gov.br/dataset/cia_aberta-doc-dfp)
- **Arquivos:** `dfp_cia_aberta_{DRE|BPA|BPP|DFC_MI}_ind_{2021..2025}`

| Coluna original | Descrição |
|---|---|
| `cnpj_cia`, `cd_cvm`, `denom_cia` | Identificação da companhia |
| `dt_refer`, `versao` | Data de referência e versão (reapresentações) |
| `ordem_exerc` | `ÚLTIMO` (exercício atual) ou `PENÚLTIMO` (anterior) |
| `dt_ini_exerc`, `dt_fim_exerc` | Período do exercício |
| `cd_conta`, `ds_conta`, `st_conta_fixa` | Conta, descrição e indicador de conta padronizada (`S`) ou customizada (`N`) |
| `moeda`, `escala_moeda`, `vl_conta` | Moeda, escala (UNIDADE ou MIL) e valor |

> Os arquivos brutos **não** são versionados (tamanho). Baixe-os no portal da CVM e envie pelo Colab.

---

## 🏗 Arquitetura

```
┌────────────────┐   ┌─────────────────────┐   ┌──────────────────────┐   ┌──────────────┐
│ 20 arquivos    │   │ 01_tratadas/        │   │ 02_powerbi/          │   │ Power BI     │
│ brutos (CVM)   │ → │ 4 CSVs + relatório  │ → │ dims + fatos (Top 20)│ → │ 6 páginas    │
│ upload no Colab│   │ de qualidade        │   │ .xlsx e .csv         │   │ + medidas DAX│
└────────────────┘   └─────────────────────┘   └──────────────────────┘   └──────────────┘
---

## 🧹 Tratamento dos dados (Python / Colab)

| Problema | Onde aparece | Tratamento |
|---|---|---|
| Duplicados exatos | Todas as tabelas | `drop_duplicates` |
| Exercício atual e anterior no mesmo arquivo | `ordem_exerc` | Mantém só `ÚLTIMO` |
| Reapresentações | `versao` | Mantém a maior versão por empresa e data |
| Escala monetária | `escala_moeda` (MIL / UNIDADE) | Converte tudo para R$ (`valor_brl`) |
| Nome e CNPJ variando | `denom_cia`, `cnpj_cia` | Nome mais recente por `cd_cvm`; CNPJ com 14 dígitos em texto |
| Encoding e texto | Acentos quebrados, espaços duplicados | Correção de *mojibake*, `strip`, normalização |
| Decimais e datas heterogêneos | `vl_conta`, `dt_*` | Conversão tolerante (`,`/`.`; `YYYY-MM-DD`/`DD/MM/YYYY`) |
| Contas customizadas | `st_conta_fixa = N` | Fora do modelo: só contas fixas têm descrição padronizada |
| Plano de contas de bancos | DRE e BP de financeiras | Classificação `tipo_empresa`; indicadores incompatíveis ficam vazios |
| Exercício não calendário | `dt_fim_exerc` fora de dezembro | O ano é sempre o de `dt_fim_exerc` |

**Saídas:** `dre_tratada.csv`, `bpa_tratada.csv`, `bpp_tratada.csv`, `dfc_mi_tratada.csv` (todas as empresas, separador `;`, decimal `,`, UTF-8 com BOM) e `relatorio_qualidade.csv` (linhas originais, duplicados, inválidos, versões antigas e linhas finais por arquivo).

---

## ⭐ Modelo dimensional (Top 20)

**Seleção:** empresas com 5 anos completos nas 4 demonstrações, ordenadas pela soma do lucro líquido (`3.11`) de 2021 a 2025; ficam as 20 primeiras.

Relacionamentos **um-para-muitos**, filtro em direção única, sem relação fato-fato.

| Tabela | Grão | Principais colunas |
|---|---|---|
| `dim_empresa` | 1 por empresa (20) | `sk_empresa`, `cd_cvm`, `cnpj`, `nome_exibicao`, `tipo_empresa`, `rank_lucro_acum` |
| `dim_calendario` | 1 por ano (5) | `ano`, `ano_texto`, `data_fim_exercicio`, `ano_anterior` |
| `dim_conta` | 1 por demonstração + conta | `sk_conta`, `demonstracao`, `cd_conta`, `ds_conta`, `conta_label`, `nivel`, `ordem_conta` |
| `fato_indicadores` | empresa × ano (100 linhas) | receita, custo, EBIT, lucro líquido, ativo, PL, empréstimos, FCO, FCI, FCF… |
| `fato_demonstracoes` | empresa × ano × conta | `sk_empresa`, `ano`, `sk_conta`, `valor_brl` |

## 🧮 Medidas DAX

| Grupo | Medidas |
|---|---|
| Base | `Lucro Líquido`, `Receita`, `Ativo Total`, `Patrimônio Líquido`, `FCO`, `FCI`, `FCF`, `Valor Conta` |
| Rentabilidade | `Margem Líquida %`, `Margem Bruta %`, `Margem EBIT %`, `ROE %`, `ROA %`, `Giro do Ativo`, `Alavancagem (Ativo/PL)` |
| Estrutura de capital | `Endividamento Geral %`, `Capital Próprio %`, `Liquidez Corrente`, `Dívida Bruta`, `Dívida Líquida`, `Dívida Líquida / PL` |
| Caixa | `Conversão de Caixa (FCO/Lucro)`, `Fluxo Livre Aprox.`, `Checagem Fluxo`, `Valor Passo` |
| Evolução | `Crescimento Lucro YoY %`, `CAGR Lucro %`, `CAGR Receita %` |
| Participação | `Participação no Lucro Top 20 %`, `Participação Top 3 %`, `Ranking Lucro`, `Texto Líder` |
| Comparação | `Mediana ROE do Tipo %`, `Posição ROE no Tipo`, `Peso no Lucro do Grupo %` |
| Controle e UX | `Ano Selecionado`, `Valor Conta Seguro`, `Título Cascata`, `Resumo Executivo`, medidas de cor |

```DAX
ROE % =
VAR pl = [Patrimônio Líquido (R$ mi)]
RETURN IF(pl > 0, DIVIDE([Lucro Líquido (R$ mi)], pl))
```

Teste de consistência (DuPont): **ROE = Margem Líquida × Giro do Ativo × Alavancagem**.

---

## ✅ Validações de qualidade

**Python**

- Chaves únicas, sem órfãos e sem nulos nas chaves estrangeiras
- 20 empresas × 5 anos em `fato_indicadores`
- Ativo Total (BPA `1`) = Passivo Total (BPP `2`)
- Lucro líquido idêntico em `fato_demonstracoes` e `fato_indicadores`

**Power BI**

- Cards conferidos com a soma de `fato_indicadores` calculada em Python
- ROE, margem e endividamento de 3 empresas iguais a `conferencia_indicadores.csv`
- DuPont fecha com o ROE
- `Capital Próprio % + Endividamento Geral % = 100%`
- `FCO + FCI + FCF ≈ Variação de Caixa` (diferença explicada pelo efeito cambial, conta `6.04`)

---

**Insights detalhados**
**Concentração extrema**
Fato: Petrobras tem 32,0% do lucro acumulado (R$ 566 bi de R$ 1,77 tri). Top 3 (Petrobras, Vale, Banco do Brasil) = 56,9%. Top 5 = 67%. Top 10 = 84%. As 10 menores somam 16%. Os 3 bancos juntos somam 17%.
  A Petrobras explica quase toda a alta de 2022 (+R$ 81 bi de +R$ 90 bi do grupo). Em 2024 ela perdeu cerca de R$ 88 bi, mais que a queda do grupo (≈ R$ 70 bi): as outras 19 empresas, somadas, subiram naquele ano.
  A queda não é só da Petrobras. Sem ela, o lucro do grupo foi de ≈ R$ 295 bi (2021) para ≈ R$ 190 bi (2025), −35%. O principal suspeito é a Vale (veja o item 4). Os valores têm margem de erro de ±5 bi pelo arredondamento dos prints.
  A identidade Margem × Giro × Alavancagem = ROE fecha em todas as linhas (dentro do arredondamento), o que valida o modelo.
      Suzano: retorno puxado por alavancagem, o que explica a volatilidade (item 4).
      JBS: margem baixa, mas o maior giro: negócio de volume.
      B3: retorno puxado por margem.
      Cemig (margem de 175%) e BB Seguridade (giro zero): lucro vem de equivalência patrimonial. O ROE de 79,6% da BB Seguridade reflete PL pequeno (provável alto payout), não eficiência operacional.

## 👤 Autor e licença

**Autor:** Marcelo Bastos de Oliveira | **LinkedIn:**  | **E-mail:** marcelo.mb816@gmail.com

Projeto educacional e de portfólio. Os dados são públicos e pertencem à **CVM**. Nada neste repositório constitui recomendação de investimento.


<sub>Fonte: CVM, Dados Abertos, DFP de companhias abertas.</sub>
