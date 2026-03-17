# GCP

## People

Org admins - Michal Kubis a Pari z porty; Miroslav Kolařík

## Big tasks

Založit dedikovanou gcp organizaci

Vytvořit systém user groups / admins / infra / engineers / analysts

Vytvořit Folder strucutre

Automatizovat s Terraformem

Billing Killswitch

Monitoring & alerting

## Domains

- aegis.land

- windstorm.cz

## Folder admins group

Name: databy-admin@databy.cz

| **Role Title**       | **Purpose**          | **Key Permission**                 |
| -------------------- | -------------------- | ---------------------------------- |
| **Folder Admin**     | Manage the hierarchy | `folders.update`, `folders.delete` |
| **Folder IAM Admin** | Manage access        | `folders.setIamPolicy`             |
| **Project Creator**  | Resource expansion   | `resourcemanager.projects.create`  |
| **Org Policy Admin** | Enforcement          | `orgpolicy.policy.set`             |
| **Network Admin**    | Connectivity         | compute.networks.update            |

## First steps

- Vytvořit Folder Databy
- Vytvořit usergroup [databy-admin@databy.cz](mailto:databy-admin@databy.cz)
- Přidat nás do této groupy
- Přidat [databy-admin@databy.cz](mailto:databy-admin@databy.cz) jako principal do Folderu s rolemi:
  - Folder Admin
  - Folder IAM Admin
  - Project Creator
  - Org Policy Admin
  - Network Admin
- Vytvořit projekt ageis-shared-infra-host
- Vytvořit v něm DNS zony pro nové domény
- Přenastavit NS záznamy na tyto GOOGLE DNS##

## 

## Shared infra project detail

### **Network Planning (The "Paperwork")**

1. **IP Address Schema:** Reserve a `/28` range for every **VPC Access Connector** (if not using Direct Egress) and a dedicated subnet for **Private Service Connect** endpoints. Ensure no overlap with your on-prem or other cloud environments.

2. **Naming Convention:** Decide how subdomains map to projects. *Example: `[service-name].[project-env].[domain1.com]`.*

### **API Enablement**

You must enable these APIs in the **Host Project**:

- `compute.googleapis.com` (VPC/Networking)

- `dns.googleapis.com` (Cloud DNS)

- `servicenetworking.googleapis.com` (For private service access)

And in the **Service Projects**:

- `run.googleapis.com` (Cloud Run)

- `vpcaccess.googleapis.com` (If using VPC Connectors)

### **IAM Roles & Permissions**

- **Shared VPC Admin:** Required at the **Organization** or **Folder** level to associate Service Projects with the Host Project.

- **DNS Administrator:** Granted to the CI/CD service account in the Host Project.

- **Network User:** Granted to the Cloud Run service accounts in the Service Projects so they can "use" the subnets in the Host Project.

### **Domain Ownership**

- **Verification:** Ensure you have access to the Domain Registrar for `domain1.com` and `domain2.net`. You will need to point the **NS (Name Server) records** at the registrar to the four Google Cloud Name Servers provided once the public zone is created.

## The "Hidden" Complexity: Split-Horizon DNS

Since you have "hundreds of subdomains," you must decide on your **Resolution Policy**:

- **Public-only:** Simplest. All subdomains point to the Load Balancer IP.

- **Split-Horizon:** If `internal.api.domain1.com` must resolve to a private IP, you **must** create a Private Zone with the *exact same name* as the Public Zone. Cloud DNS will check the Private Zone first. If it finds the zone but not the specific record, it will **not** failover to the public one.

## Aegis projekty

### Project structure notes

projekt pro sdílenou síťovou konfiguraci projektu Aegis, kde budou VPC, DNS a PCS.  
nemám ještě najeté naming conventions, ale něco jako ageis-shared-infra-host  
a pak nejspíš ještě další projekty pro:  
aegis-shared-cicd-mgmt (that is where terraform lives)  
aegis-app-windstorm (to by mohlo být kodové označení pro tu master template celého projektu)  
a pak bychom generovali další projekty podle zákazníků ve formě:  
aegis-app-c-customersname (-c jako customer prefix)  
tohle bychom časem ještě rozpracovali, ted bychom měli vytvořit halvně ten jeden projekt jako ageis-shared-infra-host

# Data processing

- audit procesů

- dokumentace

- deploy do cloudu a failsafem na on-premu

- otevřít diskusi nad Dagstrem, nebo jej začít paralelně testovat

- revidovat architekturu airflow

- revidovat dbt

- investovat do rozvoje znalostí a modern data stacku

- zaměřit se na ignorované části, data governance, data security, data observability

- forward facing komunikace (aby nám CEO Porty nepsal, že nám padá pipeline)

## Identifikace stakeholderů

## Execusion summary existujících klientů

- název

- obrat

- spend v proficio

- dodané projekty

- vertikála

- data maturity

- tech stack

- challenges

## Produktivizace interních služeb - FAB portfolio

- marko

- custom dwh

- ??? nevím, research nutný

## Aegis components

- deliverables: reports, ai ready data, better trusted web data

- sgtm

- dwh

- mart api layer

### Aegis packages

GTM conf

SGTM deploy

SGTM conf

Bring your own domain

Load Balancer and Gateway

BigQuery config

dbt config

dbt deploy

dbt MCP server

BigQuery data processing

MCP toolbox for Databases - BigQuery

Orchestration and lineage - Dagster

MCP server with Dagster [mcp-server-dagster · PyPI](https://pypi.org/project/mcp-server-dagster/)

Semantic Layer API and MCP

Dashboard Metabase

MCP Metabase - https://github.com/imlewc/metabase-server

Agentic API
