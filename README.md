# Orçamento x Realizado 2024 — Análise de Variância Orçamentária

Projeto de portfólio em Excel, com foco em análise de variância orçamentária (budget vs actual) de uma empresa fictícia, ao longo do ano fiscal de 2024.

## Objetivo

Simular o processo de uma área de Controladoria/FP&A: comparar o orçamento planejado com o valor realmente gasto, departamento por departamento e categoria por categoria, identificar onde e quando o orçamento foi ultrapassado, e comunicar esses achados em um relatório visual claro.

## Ferramentas utilizadas

- **Excel** — modelagem de dados, fórmulas, Tabelas Dinâmicas, Campos Calculados e gráficos.
- Nenhuma ferramenta de BI foi usada neste projeto — a análise e a visualização foram construídas inteiramente dentro do Excel.

## Sobre o dataset

Os dados são **sintéticos** (gerados artificialmente), já que não existe um dataset público realista de orçamento x realizado. Para evitar números aleatórios sem sentido, o dataset foi construído com padrões de negócio propositais, para que a análise revelasse histórias reais de causa e efeito.

**Estrutura:** 12 meses × 6 departamentos × 5 categorias de despesa (360 linhas de orçamento e 360 de realizado).

**Departamentos:** Financeiro, Marketing, Operações, RH, TI, Vendas
**Categorias de despesa:** Pessoal, Serviços de Terceiros, Viagens e Eventos, Tecnologia e Software, Outros

## Metodologia

### 1. Modelo de dados

- Abas **Orçamento** e **Realizado**, com granularidade de mês × departamento × categoria.
- Aba **Base_Consolidada**, que junta as duas usando `SOMASES` (cruzando três critérios ao mesmo tempo: mês, departamento e categoria) e calcula a variância.
- Abas de apoio: **Dim_Calendario** e **Dim_Departamento** (gestor responsável, centro de custo, orçamento anual).

### 2. Cálculo de variância

```
Variação R$  = Realizado − Orçado
Variação %   = Variação R$ ÷ Orçado
Status       = Desfavorável, se Variação R$ > 0 (gastou mais do que devia)
               Favorável, se Variação R$ ≤ 0 (gastou menos ou igual ao previsto)
```

> Como se trata de **despesa**, a lógica do Status é invertida em relação a uma análise de receita: gastar mais é ruim, gastar menos é bom.

### 3. Ranking de variações (Top 10)

Construído com `ORDEM` + `CONT.SE` (para gerar um rank único, sem empates) combinado com `ÍNDICE` + `CORRESP` (para buscar os dados da linha correspondente a cada posição do ranking). Essa combinação funciona como um "PROCV melhorado", puxando múltiplas colunas a partir de uma única posição encontrada.

### 4. Percentual agregado — um erro de cálculo corrigido durante o projeto

Nas Tabelas Dinâmicas, somar a coluna de Variação % linha a linha (por exemplo, por departamento) produzia números sem sentido, como **−1020%** para RH. O erro: **percentuais não podem ser somados diretamente** quando cada um tem uma base (um "Orçado") diferente.

**Correção:** criação de um **Campo Calculado** na Tabela Dinâmica, recalculando o percentual agregado como:
```
Variação % Real = Soma de Variação R$ ÷ Soma de Orçado
```
Esse foi o maior erro técnico identificado e corrigido ao longo do desenvolvimento — vale registrar porque é um erro comum em modelos financeiros reais, não só neste projeto.

## Principais achados

### Visão geral
O orçamento anual total foi de **R$ 1.342.950,00**; o realizado foi de **R$ 1.367.800,00** — um estouro de **R$ 24.850,00 (1,85%)** no ano. Em termos absolutos, o estouro é pequeno; a análise por departamento revela de onde ele vem.

### Padrões por departamento

| Departamento | Variação R$ | Variação % | Padrão identificado |
|---|---|---|---|
| RH | **−R$ 20.630** | **−17,18%** | Único departamento que não estourou. Sub-executa o orçamento quase o ano todo. |
| Operações | +R$ 14.100 | +3,98% | Maior estouro em R$ absoluto — mas por ter o maior orçamento (R$ 360 mil/ano), não por ser o "pior" proporcionalmente. Pico sazonal em jul/ago. |
| TI | +R$ 11.360 | +3,80% | Estável na maior parte do ano, com pico pontual em jun/jul (hipótese: renovação de licenças de software). |
| Marketing | +R$ 8.630 | +4,82% | Maior variação percentual entre todos — mas concentrada em apenas 2 meses (nov/dez), com picos de até +41%. |
| Vendas | +R$ 7.930 | +3,27% | Pico em jan/fev. |
| Financeiro | +R$ 3.460 | +2,33% | Departamento mais estável/previsível do ano. |

### O achado mais importante: a economia de RH mascarou o problema real

Os cinco departamentos que estouraram o orçamento somam, juntos, **+R$ 45.480** de excesso. Isso foi parcialmente compensado pela economia de RH (−R$ 20.630), resultando no estouro líquido de R$ 24.850.

**Conclusão:** sem a economia de RH, o estouro orçamentário total do ano teria sido quase o dobro do que aparenta ser no resultado consolidado.

### Por que "pior em %" não é o mesmo que "pior em R$"

Marketing tem a pior variação percentual (+4,82% no total anual, com picos mensais de até +41%), mas Operações tem o maior estouro em reais (+R$ 14.100 contra +R$ 8.630 de Marketing). A razão: o orçamento mensal de Operações é quase o dobro do de Marketing, então mesmo um estouro percentual proporcionalmente menor representa mais dinheiro em valor absoluto. **Os dois critérios de ranking (% e R$) respondem perguntas diferentes e nenhum dos dois é "mais correto" — depende do que se quer priorizar na gestão.**

### Categoria com maior variação de despesa

**Pessoal** foi a categoria com a maior variação em R$ (+R$ 13.520 no ano). O motivo específico não pôde ser determinado com os dados disponíveis — fica como ponto de investigação adicional.

## Limitações e ressalvas

- O dataset é **sintético**: os números não vêm de uma empresa real, foram gerados com padrões propositais para fins de prática analítica.
- Não há dados de **receita ou vendas** no projeto — qualquer hipótese que relacione o estouro de Marketing em nov/dez a sazonalidade de vendas é apenas uma hipótese plausível, não uma conclusão comprovada pelos dados analisados.
- A causa raiz dos desvios (por que Pessoal estourou, por que RH sub-executou) não foi investigada a fundo — ficaria a cargo de uma análise qualitativa complementar (entrevista com gestores, por exemplo), fora do escopo deste projeto.

## Estrutura dos arquivos

| Arquivo | Conteúdo |
|---|---|
| `Orcamento_x_Realizado_2024.xlsx` | Workbook completo: dados brutos, Base_Consolidada com fórmulas, Tabelas Dinâmicas, Top 10 e o relatório final com gráficos. |
| `Relatorio_Orcamento_x_Realizado.pdf` | Página de relatório exportada em PDF, com os 5 gráficos e as análises por escrito. |
| `README.md` | Este arquivo. |
