# 📊 Análise de Cancelamento de Clientes (Churn Analysis)

Este projeto de Análise de Dados tem como objetivo identificar os principais motivos que levam à perda de clientes (Churn) e propor soluções estratégicas baseadas em dados para aumentar a retenção.

## 🔄 Fluxo de Dados (Follow the Data Flow)

Para garantir a integridade da análise, o projeto seguiu o seguinte pipeline:

1.  **Coleta (Input):** Base de dados histórica (`cancelamentos.csv`) contendo comportamento do usuário, dados demográficos e status de contrato.
2.  **Limpeza (ETL):** Tratamento de valores nulos e inconsistências para evitar viés na análise.
3.  **Exploração (EDA):** Cálculo da taxa geral de cancelamento e segmentação por categorias.
4.  **Visualização:** Criação de gráficos interativos (Plotly) para identificar correlações visuais.
5.  **Decisão (Output):** Geração de insights acionáveis e plano de ação para a diretoria.

## 🛠️ Tecnologias Utilizadas

* **Python 3.x**
* **Pandas:** Manipulação e limpeza de grandes volumes de dados.
* **Plotly:** Criação de gráficos dinâmicos e intuitivos para visualização de padrões.
* **Jupyter Notebook:** Ambiente de desenvolvimento interativo (`inicial.ipynb`).

## 🔎 Metodologia de Análise

### 1. Saneamento de Dados
O primeiro passo foi garantir a qualidade da informação. Identificamos e removemos linhas com informações vazias que poderiam distorcer os cálculos estatísticos.

### 2. Diagnóstico Inicial
Ao analisar a base total, verificamos a proporção entre clientes ativos e cancelados. Essa métrica serviu como KPI base (linha de base) para medir a gravidade do problema.

### 3. Análise Gráfica Detalhada
Utilizando a biblioteca `plotly`, cruzamos a variável alvo (`cancelou`) com todas as outras variáveis explicativas (idade, sexo, tempo de contrato, etc.). Isso permitiu isolar visualmente os comportamentos anômalos.

---

## 🚀 Principais Insights (Padrões Identificados)

A análise revelou três **"Gatilhos de Cancelamento"** críticos. Clientes que atingem esses patamares têm praticamente 100% de chance de deixar a empresa:

### 1. O Risco do Contrato Mensal
Identificamos que **todos** os clientes do plano mensal cancelaram.
> *Evidência: O gráfico de Assinatura mostra uma taxa de retenção nula para esta modalidade.*
<img width="1178" height="450" alt="Assinatura" src="https://github.com/user-attachments/assets/253b8cae-6926-42da-a7e0-8991e688f6fc" />


### 2. Insatisfação no Suporte (Call Center)
Existe um limite claro de paciência do consumidor. Clientes que ligaram para o call center **mais de 4 vezes** cancelaram o serviço.
> *Evidência: A partir da 5ª ligação, a barra de cancelamento atinge a totalidade.*
<img width="1178" height="450" alt="Ligação" src="https://github.com/user-attachments/assets/c40d560b-30b1-4e50-8c3f-9dab58d46fee" />


### 3. Inadimplência Crítica
Atrasos no pagamento superiores a **20 dias** resultam invariavelmente em cancelamento.
> *Evidência: O gráfico de Atrasos demonstra uma ruptura total de contrato após esse período.*
<img width="1178" height="450" alt="Atrasos" src="https://github.com/user-attachments/assets/3dba72c9-64d9-4a0b-be33-baa601bb46ff" />


---

## 💡 Soluções Propostas (Plano de Ação)

Com base nos dados (Data-Driven Decisions), as seguintes ações estratégicas são recomendadas para reduzir o Churn imediatamente:

| Problema Identificado | Ação Recomendada | Impacto Esperado |
| :--- | :--- | :--- |
| **Contratos Mensais com alto Churn** | **Descontinuar o plano mensal** ou criar incentivos agressivos para migração anual. | Eliminação imediata da maior fonte de cancelamentos. |
| **Sobrecarga no Call Center** | Criar alerta no CRM: Ao atingir **3 ligações**, o caso deve ser escalado para um atendimento prioritário/especialista. | Resolver o problema do cliente antes que ele atinja o "ponto de ruptura" (5 ligações). |
| **Atrasos > 20 dias** | Implementar régua de cobrança preventiva: No **15º dia** de atraso, o sistema deve oferecer negociação facilitada ou desconto. | Recuperar o cliente antes que a dívida se torne impagável e ele abandone o serviço. |

## 📂 Como Executar o Projeto

1.  Clone este repositório.
2.  Instale as dependências:
    ```bash
    pip install pandas plotly ipykernel openpyxl nbformat
    ```
3.  Abra o arquivo `inicial.ipynb` no Jupyter ou VS Code.
4.  Execute as células sequencialmente para reproduzir a análise e gerar os gráficos.

---
*Análise desenvolvida com foco em inteligência de negócios e retenção de clientes.*
