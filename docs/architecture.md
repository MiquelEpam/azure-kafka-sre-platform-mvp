## Arquitectura (MVP)

### Componentes
- **Terraform**: crea Resource Group, VNet/Subnets y AKS.
- **AKS**: cluster Kubernetes para workloads y operadores.
- **Strimzi Operator**: gestiona el lifecycle de Kafka en Kubernetes.
- **Kafka Cluster**: 3 brokers con almacenamiento persistente, TLS interno y autorización por ACL.
- **Observabilidad**: Prometheus/Grafana + alertas + SLOs.
- **Ansible**: bootstrap del entorno de operación y tareas day-2 (smoke tests/validaciones).

### Flujos
1. CI ejecuta validaciones (Terraform + manifests).
2. Terraform provisiona AKS.
3. Se instala Strimzi por Helm.
4. Se aplican CRs de Kafka (cluster, topics, users/ACLs).
5. Se despliegan apps demo (producer/consumer) con credenciales limitadas.
6. Observabilidad: reglas de alertas y SLOs.

