# Exradius on a cloud: Terraform

Terraform for an [Exradius](https://github.com/exradius/exradius) installation on a managed
Kubernetes service. Each folder is one root module:

| folder | cloud | makes |
|---|---|---|
| `aws/` | Amazon EKS | a VPC, the cluster, ECR, an S3 bucket, RDS for PostgreSQL, Amazon MQ for RabbitMQ, optional EFS, Pod Identity |
| `gcp/` | Google GKE | a VPC, a zonal GKE Standard cluster, Artifact Registry, a Cloud Storage bucket, Cloud SQL for PostgreSQL, IAM grants through Workload Identity |
| `azure/` | Azure AKS | a resource group and VNet, the cluster, two container registries, a storage account, Azure Database for PostgreSQL, federated identities |

Every cluster has a system node pool and a tainted run pool, and keeps the images of builds
apart from the Exradius images. On GKE and AKS RabbitMQ runs in the cluster (`bootstrap.sh`
installs its operator). Every module also reserves a static address for the panel's load
balancer and writes `values-generated.yaml`, the account's part of the chart's values. `terraform apply` costs
money and is yours to run.

## Install

```bash
cd aws && terraform init && terraform apply -var 'allowed_cidrs=["<your address>/32"]'
```

```bash
./bootstrap.sh aws
```

`bootstrap.sh` adds what the cluster needs before the chart: the kubeconfig context, Traefik
on the reserved address, the namespace `exradius` and its Secrets. Then, in a checkout of
`exradius/exradius`, push the images (`terraform output push_command`) and install the chart
with the cloud's values file (`charts/exradius/values-eks.yaml`, `-gke`, `-aks`) followed by
`values-generated.yaml`. The header of each `main.tf` has the commands.

The optional `vault` variable points the install at a Vault the organisation already runs;
the output `vault_kubernetes_auth` says what Vault's admin configures for the cluster.

## Check without an account

```bash
cd aws && terraform init -backend=false && terraform validate && terraform test
```

```bash
cd aws && tflint --init && tflint
```

The tests plan and apply against mocked providers.
