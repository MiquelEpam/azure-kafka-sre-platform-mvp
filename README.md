# azure-kafka-sre-platform-mvp

MVP reproducible para desplegar en **Azure** un **AKS** con **Apache Kafka** operado con **Strimzi**, incluyendo seguridad (TLS + ACLs), observabilidad (métricas/alertas/SLOs), automatización day-2 (Ansible) e Infra as Code (Terraform) + CI/CD (GitHub Actions).

## Requisitos
- Azure subscription con permisos para crear Resource Group, VNet y AKS
- `az` (Azure CLI) autenticado
- `kubectl`, `helm`, `terraform`

## Quickstart (alto nivel)
1. **Infra**: provisiona AKS con Terraform.
2. **Platform**: instala Strimzi y crea el cluster Kafka.
3. **Apps**: despliega un producer/consumer de ejemplo.
4. **Observability**: instala Prometheus/Grafana y aplica alertas/SLOs.

### 1) Provisionar AKS

```bash
cd infra/terraform/environments/dev
terraform init
terraform plan
terraform apply
```

### 2) Conectar `kubectl` a AKS

```bash
az aks get-credentials -g <resource_group> -n <aks_name> --overwrite-existing
kubectl get nodes
```

### 3) Instalar Strimzi + Kafka

```bash
kubectl apply -f platform/k8s/strimzi/namespace.yaml
helm repo add strimzi https://strimzi.io/charts/
helm repo update
helm upgrade --install strimzi-kafka-operator strimzi/strimzi-kafka-operator \
  -n strimzi \
  -f platform/k8s/strimzi/values.yaml

kubectl apply -f platform/k8s/kafka/
```

### 4) Desplegar apps demo

```bash
kubectl apply -f platform/k8s/apps/
```

## Documentación
- Arquitectura: `docs/architecture.md`
- Runbooks: `docs/runbooks/`
- Postmortems: `docs/postmortems/template.md`

