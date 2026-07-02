# Workloads

Templates para cargas de trabalho no Kubernetes.

| Arquivo | Descrição |
|---------|-----------|
| `deployment.yaml` | Deployment com rolling update, probes e resource limits |
| `statefulset.yaml` | StatefulSet com volumeClaimTemplates |
| `daemonset.yaml` | DaemonSet para agentes em todos os nodes |
| `job.yaml` | Job one-shot com TTL |
| `cronjob.yaml` | CronJob agendado |
| `headless-service.yaml` | Service headless para StatefulSets |
