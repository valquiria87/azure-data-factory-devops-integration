# Azure Data Factory and Azure DevOps Integration

[![Azure](https://img.shields.io/badge/Microsoft%20Azure-Cloud-0078D4?logo=microsoftazure)](https://azure.microsoft.com/)
[![Azure Data Factory](https://img.shields.io/badge/Azure%20Data%20Factory-ADF-0078D4)](https://learn.microsoft.com/azure/data-factory/)
[![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-Version%20Control-0078D7?logo=azuredevops)](https://azure.microsoft.com/products/devops/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/valquiria87/azure-data-factory-devops-integration)

A practical Cloud Computing and DevOps project focused on integrating **Azure Data Factory (ADF)** with **Azure DevOps**, using Git for version control, traceability, and artifact organization.

The project demonstrates the configuration of an integrated development environment, the creation of a pipeline in ADF Studio, and the versioning of that artifact in Azure Repos.

## 1. Objectives

- Provision an Azure Data Factory instance.
- Create an Azure DevOps organization and project.
- Prepare a repository in Azure Repos.
- Configure Git integration in Azure Data Factory Studio.
- Create a validation pipeline.
- Verify version control and change history.
- Organize technical evidence and document the implementation process.

## 2. Technologies and Services

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud computing platform |
| Azure Data Factory | Pipeline authoring and management environment |
| Azure DevOps | Project organization and management |
| Azure Repos | Git repository for ADF artifacts |
| Git | Version control |
| GitHub | Public documentation and portfolio repository |

## 3. Solution Architecture

The architecture uses GitHub as the public project presentation repository and Azure Repos as the Git repository integrated with Azure Data Factory.

```mermaid id="ivbkq6"
flowchart TD
    A[GitHub - Project Repository] -->|Initial import| B[Azure DevOps - Azure Repos]
    B <--> |Git integration| C[Azure Data Factory Studio]
    C --> D[Pipeline pl_validation_git_integration]
    D --> B
    B --> E[Commit History]
```

**Workflow note:** the GitHub repository was initially imported into Azure Repos. Continuous automatic synchronization between the two repositories was not configured. The pipeline artifact was subsequently included in GitHub for documentation and reference.

## 4. Implementation

### Step 1 — GitHub Repository Creation

A public repository was created to store the project documentation, structure, and implementation evidence.

![GitHub repository created](evidencias/01-planejamento/01-github-repository-created.png)

*Figure 1 — Creation of the public GitHub repository.*

![Initial GitHub commit](evidencias/01-planejamento/02-github-initial-commit.png)

*Figure 2 — Repository initialization and first commit.*

### Step 2 — Azure Data Factory Provisioning

An Azure Data Factory instance was provisioned with the following configuration:

- **Name:** `adf-devops-integration-2026`
- **Resource Group:** `rg-adf-devops-integration`
- **Region:** East US
- **Version:** V2

![Data Factory deployment](evidencias/02-azure-data-factory/02-data-factory-deployment-complete.png)

*Figure 3 — Azure Data Factory resource deployment.*

### Step 3 — Azure DevOps Organization and Project

An existing Azure DevOps organization was used, and the following project was created:

`Azure-Data-Factory-DevOps-Integration`

![Azure DevOps organization](evidencias/03-azure-devops/03-azure-devops-organization-access.png)

*Figure 4 — Access to the Azure DevOps organization.*

![Azure DevOps project](evidencias/03-azure-devops/04-azure-devops-project-created.png)

*Figure 5 — Project created in Azure DevOps.*

### Step 4 — Azure Repos Preparation and Git Integration

The GitHub repository was initially imported into Azure Repos.

Git integration was then configured in Azure Data Factory Studio using:

- **Repository type:** Azure DevOps Git
- **Project:** `Azure-Data-Factory-DevOps-Integration`
- **Repository:** `Azure-Data-Factory-DevOps-Integration`
- **Collaboration branch:** `main`
- **Root folder:** `/`

![GitHub imported into Azure Repos](evidencias/04-integracao-git/05-azure-repos-imported-github.png)

*Figure 6 — Repository imported into Azure Repos.*

![ADF Git configuration](evidencias/04-integracao-git/08-adf-git-configuration.png)

*Figure 7 — Git integration configuration in Azure Data Factory Studio.*

### Step 5 — Pipeline Creation and Versioning

The following pipeline was created:

`pl_validation_git_integration`

The artifact was saved in the ADF development environment, and its versioning was verified in Azure Repos.

![Versioned pipeline](evidencias/05-versionamento/06-pipeline-versioned-in-azure-repos.png)

*Figure 8 — Pipeline artifact registered in Azure Repos.*

![Pipeline in ADF Studio](evidencias/05-versionamento/09-adf-pipeline-authoring.png)

*Figure 9 — Pipeline opened in the ADF Studio authoring environment.*

The corresponding JSON file is available at:

[`pipeline/pl_validation_git_integration.json`](pipeline/pl_validation_git_integration.json)

**Functional limitation:** the pipeline contains its definition and identification, but no activities are configured. Its purpose in this implementation was to demonstrate the creation and versioning of an ADF artifact, not to execute a data processing workflow.

### Step 6 — Commit History Verification

The Azure Repos change history was reviewed to verify the recorded version control operations.

![Commit history](evidencias/05-versionamento/07-azure-devops-commit-history.png)

*Figure 10 — Commit history in Azure DevOps.*

## 5. Results

At the end of the implementation, the following items were verified:

- Public GitHub repository created and updated.
- Azure Data Factory instance provisioned.
- Azure DevOps organization and project available.
- Repository imported into Azure Repos.
- Git integration configured in ADF Studio.
- Pipeline created and versioned.
- Commit history reviewed.
- Documentation and evidence organized.

## 6. Implementation Status

| Resource or Activity | Status |
|---|---|
| ADF provisioning | Completed |
| Git integration configuration | Completed |
| Pipeline creation | Completed |
| Versioning in Azure Repos | Confirmed |
| JSON inclusion in GitHub | Completed |
| Commit history review | Completed |
| Pipeline operational validation | Not performed |
| Pipeline publishing | Not performed |
| Pipeline execution | Not performed |
| Automated CI/CD | Not implemented |

The distinction between versioning, publishing, and execution is important: this project demonstrates source control integration, but does not implement an automated deployment pipeline.

## 7. Lessons Learned and Insights

The implementation covered important concepts related to Cloud integration and software engineering:

- **Artifact versioning:** using Git to track changes made in the Azure Data Factory authoring environment.
- **Service integration:** configuring communication between Azure Data Factory and Azure DevOps.
- **Traceability:** reviewing commit history to identify recorded changes.
- **Environment organization:** separating the public presentation repository from the repository integrated with the development environment.
- **Governance:** documenting configurations, technical decisions, and implementation limitations.

## 8. Future Improvements

Potential future enhancements include:

1. Adding real activities to the pipeline, with data sources and destinations.
2. Validating and executing the pipeline in a controlled environment.
3. Publishing ADF artifacts.
4. Implementing a branch strategy and Pull Request reviews.
5. Implementing CI/CD with Azure Pipelines.
6. Separating development, staging, and production environments.
7. Parameterizing configurations and implementing secure secret management.

These enhancements are outside the scope of the current implementation.

## 9. Azure Costs and Resources

The project was developed with a focus on controlled Azure resource usage.

During the Cost Management review, no costs were displayed for the `rg-adf-devops-integration` resource group.

This reflects the result observed at the time of the review and does not guarantee zero future costs. Azure resources and operations may incur charges depending on usage and subscription conditions.

The Data Factory instance and its resource group were retained for project documentation and evaluation.

## 10. Repository Structure

```text id="7f0ci4"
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

## 11. Official References

- [Azure Data Factory — Microsoft Documentation](https://learn.microsoft.com/azure/data-factory/)
- [Source Control in Azure Data Factory](https://learn.microsoft.com/azure/data-factory/source-control)
- [Azure Repos — Microsoft Documentation](https://learn.microsoft.com/azure/devops/repos/)
- [Azure Pipelines — Microsoft Documentation](https://learn.microsoft.com/azure/devops/pipelines/)

## 12. Repository

**GitHub:** [valquiria87/azure-data-factory-devops-integration](https://github.com/valquiria87/azure-data-factory-devops-integration)

**Status:** Completed within the scope of Git integration and documented version control.

---

*Educational project developed to demonstrate integration concepts involving Azure Data Factory, Azure DevOps, and Git.*