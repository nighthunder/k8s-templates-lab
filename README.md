# k8s-templates-lab

Portfólio de templates Kubernetes reutilizáveis — snippets organizados por categoria para deploy, networking, storage, segurança e observabilidade.

## Estrutura

```
k8s-templates-lab/
├── templates/          # Templates individuais por recurso
│   ├── workloads/
│   ├── networking/
│   ├── storage/
│   ├── config/
│   ├── autoscaling/
│   ├── security/
│   └── observability/
└── examples/           # Stacks completos prontos para aplicar
    ├── nginx-stack/
    └── redis-statefulset/
```

## Templates

| Categoria | Recursos |
|-----------|----------|
| **Workloads** | Deployment, StatefulSet, DaemonSet, Job, CronJob |
| **Networking** | Service (ClusterIP, NodePort, LoadBalancer), Ingress, NetworkPolicy |
| **Storage** | PersistentVolume, PersistentVolumeClaim, StorageClass |
| **Config** | ConfigMap, Secret |
| **Autoscaling** | HorizontalPodAutoscaler |
| **Security** | ServiceAccount, Role/RoleBinding, Pod Security Context |
| **Observability** | Probes, Resource Limits |

## Como usar

1. Escolha o template em `templates/` ou um exemplo completo em `examples/`.
2. Copie e adapte os valores (`metadata.name`, `namespace`, imagens, etc.).
3. Aplique com kubectl:

```bash
kubectl apply -f templates/workloads/deployment.yaml
kubectl apply -f examples/nginx-stack/
```

## Pré-requisitos

- Cluster Kubernetes (local: minikube, kind, k3s — ou cloud: EKS, GKE, AKS)
- [kubectl](https://kubernetes.io/docs/tasks/tools/) configurado

## Convenções

- Labels padrão: `app`, `version`, `component`
- Namespaces de exemplo: `default` (substitua conforme necessário)
- Placeholders marcados com comentários `# TODO:` para facilitar customização

## Licença

MIT
