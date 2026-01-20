# Dashboard de Marketing – Análise de Clientes e Campanhas

Projeto de análise exploratória em **Power BI** usando um conjunto de dados de marketing para entender o perfil dos clientes, o comportamento de compra e o desempenho de campanhas.

## 🎯 Objetivo

- Explorar e visualizar dados de marketing em um dashboard interativo.  
- Identificar padrões de **perfil de cliente**, **canais de compra** e **adesão às campanhas**.  
- Praticar modelagem, DAX e boas práticas de apresentação de insights em Power BI.

---

## 🗂️ Estrutura do relatório

O arquivo `.pbix` está organizado em três páginas principais:

### 1. Sobre o Cliente – Perfil

<img width="1185" height="653" alt="Captura de tela 2026-01-20 193855" src="https://github.com/user-attachments/assets/b66ede4c-2399-4be5-bcba-71bd0aeacd66" />

Principais elementos:

- Cards com:
  - Total de clientes  
  - Média de salário anual  
  - Totais de compras por canal (loja, web, catálogo)
- Gráficos de barras:
  - Clientes por **Escolaridade**  
  - Clientes por **Estado civil**
- Histograma:
  - Distribuição de clientes por **Idade**

**Insights principais (descritivos):**

- Maior concentração de clientes com **curso superior** e estado civil **solteiro**.  
- Faixa etária dominante entre **40 e 50 anos**, indicando um público de meia‑idade com potencial de renda estável.

---

### 2. Comportamento do Cliente – Compras

<img width="1187" height="651" alt="Captura de tela 2026-01-20 193901" src="https://github.com/user-attachments/assets/33e1c618-4c09-4866-b546-da4d7b275c49" />

Principais elementos:

- Gráficos de colunas e pizza/donut:
  - Comparação dos canais de compra: **loja física**, **web** e **catálogo**.  
- Gráfico de dispersão:
  - Relação entre **salário anual** e **total gasto**.
- Segmentações (slicers):
  - País, estado civil, escolaridade.

**Insights principais (descritivos e hipóteses):**

- As compras tendem a se concentrar na **loja física**, sugerindo preferência pela experiência presencial (ambiente/atendimento), embora seriam necessários dados qualitativos para confirmar essa hipótese.
- Há um volume relevante de compras com desconto, mas o grande número de compras sem desconto sugere que o desconto é um **apoio**, não o único gatilho de compra.  
- A receita é mais elevada entre clientes **sem filhos em casa**, indicando que campanhas focadas em estilo de vida adulto podem ter maior aderência do que campanhas centradas em produtos infantis ou familiares. 
- A maioria dos clientes é dos **Estados Unidos**, apontando esse país como mercado prioritário e potencial alvo para expansão de lojas físicas.

---

### 3. Campanhas – Desempenho

<img width="1192" height="654" alt="Captura de tela 2026-01-20 193905" src="https://github.com/user-attachments/assets/4711a57e-04c5-4b88-bb5e-3496c5928dfd" />

Principais elementos:

- Indicador de **adesão geral às campanhas**.  
- Gráfico de linha / cascata (progressão da adesão por campanha).  
- Matriz detalhando:
  - Resultado de compra por campanha  
  - Cruzamento com país, escolaridade, estado civil, etc.

**Insights principais (descritivos e hipóteses):**

- As **quatro primeiras campanhas** apresentam taxa de adesão **próxima de 7%**, indicando um desempenho relativamente estável entre elas.  
- A **quinta campanha** mostra uma **queda acentuada** na adesão, o que aponta possível problema na estratégia, segmentação, oferta ou canal utilizado.  
- São necessários **mais dados de contexto** (tipo de campanha, investimento, comunicação, período, base de clientes impactada) para:
  - Entender a causa da queda na quinta campanha.  
  - Avaliar se uma taxa de ~7% está dentro do esperado para o negócio, já que o valor de referência de resposta variam por setor e canal.

---

## 🧰 Tecnologias e recursos

- **Power BI Desktop**  
- Modelagem simples com:
  - Tabela de fatos de marketing  
  - Tabela auxiliar de campanhas (para análise de adesão por campanha)
- **DAX**:
  - Medidas de total de gastos, contagem de clientes, adesão por campanha e percentuais.
- Visuais:
  - Cartões, colunas, pizza/donut, dispersão, histograma, matriz, gráfico de linha/cascata.

---

## 📁 Arquivos do repositório

- `dashboard-marketing.pbix` – arquivo principal do relatório em Power BI.  
- `dados_marketing.csv` (CSV/Excel) – base de dados utilizada no relatório.  
- `README.md` – documentação do projeto (este arquivo).

---

## ▶️ Como executar

1. Baixe o arquivo `.pbix` e o arquivo de dados do repositório.  
2. Abra o `.pbix` no **Power BI Desktop** (versão mais recente).  
3. Caso necessário, atualize o caminho das fontes de dados em **Transformar dados** → **Origem**.  
4. Navegue pelas abas **Sobre o Cliente**, **Comportamento do Cliente** e **Campanhas** para explorar o dashboard.

---

## 🔍 Possíveis extensões

Ideias de evolução do projeto:

- Calcular e comparar **taxas de conversão** com e sem desconto.  
- Criar segmentações adicionais por **faixa de renda** e **faixa etária**.  
- Incluir análise de **ticket médio** por canal de compra e por campanha.  

