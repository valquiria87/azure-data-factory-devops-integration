# Integração Azure Data Factory e Azure DevOps

[![Azure](https://img.shields.io/badge/Microsoft%20Azure-Cloud-0078D4?logo=microsoftazure)](https://azure.microsoft.com/)
[![Azure Data Factory](https://img.shields.io/badge/Azure%20Data%20Factory-ADF-0078D4)](https://learn.microsoft.com/azure/data-factory/)
[![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-Version%20Control-0078D7?logo=azuredevops)](https://azure.microsoft.com/products/devops/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/valquiria87/azure-data-factory-devops-integration)

Projeto prático desenvolvido como parte dos estudos de Cloud Computing e DevOps, com foco na integração do **Azure Data Factory (ADF)** ao **Azure DevOps**, utilizando Git para controle de versão, rastreabilidade e organização dos artefatos.

O projeto demonstra a configuração de um ambiente de desenvolvimento integrado, a criação de um pipeline no ADF Studio e o versionamento desse artefato no Azure Repos.

## 1. Objetivos

- Provisionar uma instância do Azure Data Factory.
- Criar uma organização e um projeto no Azure DevOps.
- Preparar um repositório no Azure Repos.
- Configurar a integração Git no Azure Data Factory Studio.
- Criar um pipeline de validação.
- Verificar o versionamento e o histórico de alterações.
- Organizar evidências técnicas e documentar o processo.

## 2. Tecnologias e serviços

| Tecnologia | Finalidade |
|---|---|
| Microsoft Azure | Plataforma de Cloud Computing |
| Azure Data Factory | Ambiente de criação e gerenciamento de pipelines |
| Azure DevOps | Organização e gerenciamento do projeto |
| Azure Repos | Repositório Git para versionamento dos artefatos do ADF |
| Git | Controle de versão |
| GitHub | Repositório público de documentação e portfólio |

## 3. Arquitetura da solução

A arquitetura utiliza o GitHub como repositório público de apresentação do projeto e o Azure Repos como repositório de versionamento integrado ao Azure Data Factory.

```mermaid
flowchart TD
    A[GitHub - Repositório do projeto] -->|Importação inicial| B[Azure DevOps - Azure Repos]
    B <--> |Integração Git| C[Azure Data Factory Studio]
    C --> D[Pipeline pl_validation_git_integration]
    D --> B
    B --> E[Histórico de commits]
```

**Observação sobre o fluxo:** a importação do GitHub para o Azure Repos foi realizada inicialmente. Não foi configurada sincronização automática contínua entre os dois repositórios. O artefato do pipeline foi posteriormente incluído também no GitHub para documentação e consulta.

## 4. Implementação

### Etapa 1 — Criação do repositório GitHub

Foi criado um repositório público para armazenar a documentação, a estrutura do projeto e as evidências da implementação.

![Repositório GitHub criado](evidencias/01-planejamento/01-github-repository-created.png)

*Figura 1 — Criação do repositório público no GitHub.*

![Commit inicial do GitHub](evidencias/01-planejamento/02-github-initial-commit.png)

*Figura 2 — Inicialização do repositório e primeiro commit.*

### Etapa 2 — Provisionamento do Azure Data Factory

Foi provisionada a instância do Azure Data Factory:

- **Nome:** `adf-devops-integration-2026`
- **Resource Group:** `rg-adf-devops-integration`
- **Região:** East US
- **Versão:** V2

![Implantação do Data Factory](evidencias/02-azure-data-factory/02-data-factory-deployment-complete.png)

*Figura 3 — Implantação do recurso Azure Data Factory.*

### Etapa 3 — Organização no Azure DevOps

Foi utilizada uma organização existente do Azure DevOps e criado o projeto:

`Azure-Data-Factory-DevOps-Integration`

![Organização Azure DevOps](evidencias/03-azure-devops/03-azure-devops-organization-access.png)

*Figura 4 — Acesso à organização Azure DevOps.*

![Projeto Azure DevOps](evidencias/03-azure-devops/04-azure-devops-project-created.png)

*Figura 5 — Projeto criado no Azure DevOps.*

### Etapa 4 — Preparação do Azure Repos e integração Git

O repositório GitHub foi importado inicialmente para o Azure Repos.

Em seguida, a integração Git foi configurada no Azure Data Factory Studio, utilizando:

- **Tipo de repositório:** Azure DevOps Git
- **Projeto:** `Azure-Data-Factory-DevOps-Integration`
- **Repositório:** `Azure-Data-Factory-DevOps-Integration`
- **Branch de colaboração:** `main`
- **Pasta raiz:** `/`

![Importação do GitHub para Azure Repos](evidencias/04-integracao-git/05-azure-repos-imported-github.png)

*Figura 6 — Repositório importado para o Azure Repos.*

![Configuração Git no ADF](evidencias/04-integracao-git/08-adf-git-configuration.png)

*Figura 7 — Configuração da integração Git no Azure Data Factory Studio.*

### Etapa 5 — Criação e versionamento do pipeline

Foi criado o pipeline:

`pl_validation_git_integration`

O artefato foi salvo no ambiente de desenvolvimento do ADF e seu versionamento foi verificado no Azure Repos.

![Pipeline versionado](evidencias/05-versionamento/06-pipeline-versioned-in-azure-repos.png)

*Figura 8 — Artefato do pipeline registrado no Azure Repos.*

![Pipeline no ADF Studio](evidencias/05-versionamento/09-adf-pipeline-authoring.png)

*Figura 9 — Pipeline aberto no ambiente de autoria do ADF Studio.*

O arquivo JSON correspondente está disponível em:

[`pipeline/pl_validation_git_integration.json`](pipeline/pl_validation_git_integration.json)

**Limitação funcional:** o pipeline contém sua definição e identificação, mas não possui atividades configuradas. Seu objetivo nesta implementação foi demonstrar a criação e o versionamento de um artefato do ADF, não executar um fluxo de processamento de dados.

### Etapa 6 — Verificação do histórico de commits

Foi consultado o histórico de alterações do Azure Repos para verificar o registro das operações de versionamento.

![Histórico de commits](evidencias/05-versionamento/07-azure-devops-commit-history.png)

*Figura 10 — Histórico de commits no Azure DevOps.*

## 5. Resultado alcançado

Ao final da implementação, foram verificados:

- Repositório público criado e atualizado no GitHub.
- Instância do Azure Data Factory provisionada.
- Organização e projeto disponíveis no Azure DevOps.
- Repositório importado para o Azure Repos.
- Integração Git configurada no ADF Studio.
- Pipeline criado e versionado.
- Histórico de commits consultado.
- Documentação e evidências organizadas.

## 6. Estados da implementação

| Recurso ou atividade | Situação |
|---|---|
| Provisionamento do ADF | Concluído |
| Configuração da integração Git | Concluída |
| Criação do pipeline | Concluída |
| Versionamento no Azure Repos | Confirmado |
| Inclusão do JSON no GitHub | Concluída |
| Verificação do histórico de commits | Concluída |
| Validação operacional do pipeline | Não realizada |
| Publicação do pipeline | Não realizada |
| Execução do pipeline | Não realizada |
| CI/CD automatizado | Não implementado |

A distinção entre versionamento, publicação e execução é importante: o projeto demonstra a integração de controle de versão, mas não implementa uma esteira de implantação automatizada.

## 7. Aprendizados e insights

Durante o desenvolvimento, foram trabalhados conceitos importantes de integração entre serviços de Cloud e ferramentas de engenharia de software:

- **Versionamento de artefatos:** utilização do Git para acompanhar alterações realizadas no ambiente de autoria do Azure Data Factory.
- **Integração de serviços:** configuração da comunicação entre Azure Data Factory e Azure DevOps.
- **Rastreabilidade:** consulta ao histórico de commits para identificar alterações registradas.
- **Organização de ambientes:** separação entre o repositório público de apresentação e o repositório integrado ao ambiente de desenvolvimento.
- **Governança:** importância de documentar configurações, decisões e limitações técnicas.

## 8. Possibilidades de evolução

Como próximos incrementos, a solução poderia receber:

1. Criação de atividades reais no pipeline, com fontes e destinos de dados.
2. Validação e execução controlada do pipeline.
3. Publicação dos artefatos do ADF.
4. Estratégia de branches e revisão por Pull Requests.
5. Implementação de CI/CD com Azure Pipelines.
6. Separação de ambientes de desenvolvimento, homologação e produção.
7. Parametrização e gerenciamento seguro de configurações.

Essas melhorias não fazem parte do escopo implementado nesta versão.

## 9. Custos e recursos Azure

O projeto foi desenvolvido priorizando o uso controlado dos recursos Azure.

Na consulta realizada ao Cost Management, não foram apresentados custos para o Resource Group `rg-adf-devops-integration`.

Isso representa o resultado observado naquele momento, não uma garantia de custo zero futuro. Recursos e operações do Azure podem gerar cobranças conforme utilização e condições da assinatura.

O Data Factory e seu Resource Group foram mantidos disponíveis para documentação e avaliação do projeto.

## 10. Estrutura do repositório

```text
azure-data-factory-devops-integration/
│
├── evidencias/
│   ├── 01-planejamento/
│   ├── 02-azure-data-factory/
│   ├── 03-azure-devops/
│   ├── 04-integracao-git/
│   ├── 05-versionamento/
│   └── 06-validacao-final/
│
├── pipeline/
│   └── pl_validation_git_integration.json
│
├── README.md
├── README.pt-BR.md
└── .gitignore
```

## 11. Referências oficiais

- [Azure Data Factory — Documentação Microsoft](https://learn.microsoft.com/azure/data-factory/)
- [Controle de código-fonte no Azure Data Factory](https://learn.microsoft.com/azure/data-factory/source-control)
- [Azure Repos — Documentação Microsoft](https://learn.microsoft.com/azure/devops/repos/)
- [Azure Pipelines — Documentação Microsoft](https://learn.microsoft.com/azure/devops/pipelines/)

## 12. Repositório

**GitHub:** [valquiria87/azure-data-factory-devops-integration](https://github.com/valquiria87/azure-data-factory-devops-integration)

**Status:** Concluído no escopo de integração Git e versionamento documentado.

---

*Projeto educacional desenvolvido para demonstrar conceitos de integração entre Azure Data Factory, Azure DevOps e Git.*