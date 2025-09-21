# aws-step-functions-desafio-dio
markdown # Desafio de Projeto DIO: Workflows com AWS Step Functions  Este repositório documenta a implementação de um fluxo de trabalho automatizado utilizando AWS Step Functions, como parte do desafio de projeto da Digital Innovation One (DIO). O objetivo é demonstrar a orquestração de tarefas e a automação de processos na nuvem.
markdown
## 🎯 Objetivos de Aprendizagem

*   **Aplicar conceitos:** Construção e execução de uma máquina de estado.
*   **Documentar processos:** Registro detalhado da arquitetura e da implementação.
*   **Compartilhar conhecimento:** Utilização do GitHub para exposição do projeto.
*   markdown
## 🤖 Arquitetura do Workflow

O fluxo de trabalho é uma sequência de duas tarefas orquestradas pelo AWS Step Functions.

**Diagrama do Workflow:**

![Diagrama do Workflow](images/workflow_diagram.png)

**Código JSON da Máquina de Estado:**
```json
{
  "Comment": "Um fluxo de trabalho de exemplo.",
  "StartAt": "ProcessaDados",
  "States": {
    "ProcessaDados": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:processaDados",
      "Next": "NotificaUsuario"
    },
    "NotificaUsuario": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:notificaUsuario",
      "End": true
    }
  }
}

#### **Passos para Reprodução**
Detalhe como outra pessoa pode replicar seu projeto.

```markdown
## 🛠️ Passos para Reprodução

1.  **Pré-requisitos:**
    *   Conta na AWS.
    *   Duas funções Lambda (`processaDados` e `notificaUsuario`) com as permissões e lógicas necessárias.
    *   Acesso ao AWS Step Functions.

2.  **Configuração:**
    *   No console do Step Functions, crie uma nova máquina de estado.
    *   Copie e cole o código JSON da máquina de estado. Lembre-se de substituir `REGION` e `ACCOUNT_ID` pelos valores corretos.
    *   Inicie uma nova execução e observe o fluxo de trabalho.
markdown
## 💡 Insights e Aprendizados

*   **Visualização do Workflow:** A interface visual do Step Functions é extremamente útil para entender a lógica do fluxo de trabalho.
*   **Orquestração Serveless:** Aprendi a coordenar diferentes serviços (Lambda) sem a necessidade de gerenciar servidores.
*   **Tratamento de Erros:** Entendi a importância de mecanismos de tratamento de erros para construir fluxos de trabalho robustos.

