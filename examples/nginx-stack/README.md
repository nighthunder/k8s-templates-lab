# Nginx Stack

Stack completo com Deployment, Service ClusterIP, ConfigMap e Ingress.

## Aplicar

```bash
kubectl apply -f examples/nginx-stack/
```

## Verificar

```bash
kubectl get all -l app=nginx-demo
kubectl port-forward svc/nginx-service 8080:80
# Acesse http://localhost:8080
```

## Remover

```bash
kubectl delete -f examples/nginx-stack/
```
