# fiap-mecanica-infra-dbs

Infraestrutura do banco de dados gerenciado da Oficina Mecânica (Tech Challenge, Fase 4): **Amazon RDS for PostgreSQL**
provisionado com Terraform.

**APIs:** [collection Postman](https://github.com/FIAP-Mechanics/fiap-mecanica-k8s-infra/blob/main/postman/mecanica.postman_collection.json) · [OpenAPI da Lambda](https://github.com/FIAP-Mechanics/fiap-mecanica-lambda/blob/main/openapi.yaml).

| Repositório | Papel |
|---|---|
| [fiap-mecanica-k8s-infra](https://github.com/FIAP-Mechanics/fiap-mecanica-k8s-infra) | VPC, EKS, dashboards e alertas |
| **fiap-mecanica-infra-dbs** (este) | RDS PostgreSQL gerenciado |
| [fiap-mecanica-lambda](https://github.com/FIAP-Mechanics/fiap-mecanica-lambda) | Function serverless de autenticação por CPF |
| [fiap-mecanica-atendimento](https://github.com/FIAP-Mechanics/fiap-mecanica-atendimento) | Ordem de serviço e orquestração da saga (PostgreSQL) |
| [fiap-mecanica-pagamento](https://github.com/FIAP-Mechanics/fiap-mecanica-pagamento) | Orçamento, Mercado Pago e estorno (PostgreSQL) |
| [fiap-mecanica-execucao](https://github.com/FIAP-Mechanics/fiap-mecanica-execucao) | Fila, diagnóstico, reparo e estoque (MongoDB) |
| [fiap-mecanica-cadastro](https://github.com/FIAP-Mechanics/fiap-mecanica-cadastro) | Clientes, veículos, serviços, funcionários e login (PostgreSQL) |

## O que este repositório provisiona

Uma instância RDS PostgreSQL por ambiente (`homologacao` e `producao`), nas subnets **privadas** da VPC criada em
`fiap-mecanica-k8s-infra` (lida pelo state remoto), com `storage_encrypted`, sem acesso público e com um security group que só aceita
a porta 5432 vindo dos nós do EKS. A regra de entrada da Lambda é criada no repositório dela, a partir do output
`db_security_group_id`.

Os bancos lógicos de cada microsserviço, os usuários e a view `v_cliente_autenticacao` **não** são criados aqui: como o RDS é privado,
Jobs no cluster (`rds-bootstrap` e `auth-cpf-db-init`) os criam no workflow `Plataforma` do `fiap-mecanica-k8s-infra`. O schema vem do Hibernate de cada serviço.

Outputs consumidos pelos outros repositórios: `db_host`, `db_port`, `db_security_group_id`.

## Tecnologias

Terraform (>= 1.10, provider `aws ~> 5.80`), Amazon RDS for PostgreSQL 16, S3 para state (`use_lockfile`), GitHub Actions.

## Diagrama da arquitetura

```mermaid
flowchart LR
    subgraph vpc["VPC (fiap-mecanica-k8s-infra)"]
        subgraph priv["Subnets privadas"]
            nodes["Nós do EKS<br/>(microsserviços)"]
            lambda["Lambda auth-cpf"]
            rds[("RDS PostgreSQL 16<br/>criptografado, sem acesso público")]
        end
    end
    nodes -- "5432 (SG do RDS)" --> rds
    lambda -- "5432 (regra criada no repo da Lambda)" --> rds
    s3[("S3: infra-k8s/ambiente.tfstate")] -. "vpc_id, subnets, SG dos nós" .-> tf[Terraform deste repo]
    tf --> rds
    tf -. "db_host, db_port, db_security_group_id<br/>em infra-db/ambiente.tfstate" .-> s3
```

## Como executar

Pré-requisitos: Terraform >= 1.10, credenciais AWS do Learner Lab e o ambiente de `fiap-mecanica-k8s-infra` já aplicado.
Defina `TF_VAR_master_password` no ambiente antes de executar o Terraform.

```bash
terraform init \
  -backend-config="bucket=<bucket>" -backend-config="key=infra-db/homologacao.tfstate" \
  -backend-config="region=us-east-1" -backend-config="use_lockfile=true"
terraform apply -var-file=envs/homologacao.tfvars \
  -var="state_bucket=<bucket>"
```

Validação sem credenciais: `terraform fmt -check && terraform init -backend=false && terraform validate`.

## CI/CD e deploy

- `ci.yml`: em pull request para `main` ou `homologacao`, roda `fmt -check`, `init -backend=false` e `validate`.
- `deploy.yml`: push em `homologacao` aplica a **homologação**; push em `main` aplica **produção** (Environment `producao` com aprovação).
- Em `Settings > Environments > homologacao` ou `producao`, configure os secrets `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`,
  `AWS_SESSION_TOKEN` e `DATABASE_PASSWORD`, e a variable `TF_STATE_BUCKET`. `AWS_REGION` é opcional e usa `us-east-1` por padrão.
  A senha deve coincidir com `DATABASE_PASSWORD` no mesmo Environment do `fiap-mecanica-k8s-infra`.

Regras do repositório: `main` e `homologacao` protegidas (sem commit direto, pull request obrigatório). O usuário
`soat-architecture` tem acesso de leitura.

### Ordem de provisionamento

fiap-mecanica-k8s-infra → **fiap-mecanica-infra-dbs** → fiap-mecanica-lambda → fiap-mecanica. Destruição na ordem inversa
(`aws-lab-down.sh` do `fiap-mecanica-k8s-infra`). Este repositório depende do state `infra-k8s/<ambiente>.tfstate`.

Limitações aceitas no laboratório: sem Multi-AZ, `skip_final_snapshot` ligado e retenção de backup de 1 dia só em produção.

## Dockerfile

Não aplicável: este repositório contém apenas Terraform, sem imagem própria.

## Deploys ativos

| Ambiente | Instância RDS | Endpoint |
|---|---|---|
| Homologação | Não confirmado | Privado: output `db_host` |
| Produção | Não confirmado | Privado: output `db_host` |

Consulte os [deploys no GitHub Actions](https://github.com/FIAP-Mechanics/fiap-mecanica-infra-dbs/actions/workflows/deploy.yml).
