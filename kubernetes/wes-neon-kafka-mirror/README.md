# WES NEON Kafka Mirror

```
export LAN_IP=$(ip -4 -br addr show lan0 | awk '{print $3}' | cut -d/ -f1)
kubectl kustomize wes-neon-kafka-mirror | envsubst | kubectl apply -f -
```
