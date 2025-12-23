# HTML Page Deployment on Kubernetes

Create a ConfigMap that will be mounted in the deployment at the nginx `/usr/share/nginx/html` directory.

## Commands

This command is for creating and editing the HTML content of the ConfigMap:

```bash
kubectl create configmap html-content \
  --from-file=index.html \
  --dry-run=client -o yaml \
  -n your-namespace | kubectl label --local -f - test=html-deployment-test -o yaml | kubectl apply -f -
```

Apply the Kubernetes resources:

```bash
kubectl apply -f deployment.yaml -f service.yaml -f ingress.yaml -n your-namespace
```

## Important Note

⚠️ **Restart pods after editing the ConfigMap:**

```bash
kubectl rollout restart deployment html-deployment -n production
```

## Cleanup

To delete all resources when you finish testing, use the common label:

```bash
# Delete all resources with the test label
kubectl delete all,configmap,ingress -l test=html-deployment-test -n your-namespace

# Alternative: Delete each resource type individually
kubectl delete deployment,service,ingress,configmap -l test=html-deployment-test -n your-namespace
```
