# Redis StatefulSet

Stack completo com StatefulSet, Headless Service e PersistentVolumeClaims.

## Aplicar

```bash
kubectl apply -f examples/redis-statefulset/
```

## Verificar

```bash
kubectl get statefulset,pvc,pods -l app=redis-demo
kubectl exec -it redis-demo-0 -- redis-cli ping
# Resposta esperada: PONG
```

## Remover

```bash
kubectl delete -f examples/redis-statefulset/
```

**Nota:** PVCs podem persistir após delete dependendo da StorageClass.
