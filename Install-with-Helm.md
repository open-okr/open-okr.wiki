# Install with Helm

Use this when you already run Kubernetes. The chart deploys the application only. You bring PostgreSQL, ingress, certificates and backups.

## Install

```sh
kubectl create namespace openokr
kubectl -n openokr create secret generic openokr-database \
  --from-literal=database-url='postgres://user:password@host:5432/openokr'
helm install openokr oci://ghcr.io/open-okr/charts/openokr \
  --version 0.10.0 --namespace openokr \
  --set database.existingSecret=openokr-database \
  --set ingress.enabled=true \
  --set ingress.hosts[0].host=okr.example.com \
  --set ingress.hosts[0].paths[0].path=/ \
  --set ingress.hosts[0].paths[0].pathType=Prefix
```

## Read before you install

- The database role must not be a superuser and must not have BYPASSRLS, or row-level security does not apply.
- pgvector is optional. Only a superuser can create the extension.
- More than one replica needs an S3-compatible bucket or a ReadWriteMany volume. ReadWriteOnce with several replicas is refused.
- Nodes must run cgroup v2.
- Back up the generated Secret. The chart keeps it across upgrades but cannot recover it:
  `kubectl -n openokr get secret openokr-secrets -o yaml > openokr-secrets-backup.yaml`
- With `worker.enabled=true`, the scheduler and outbox relay run on separate worker pods.
- Backups are off by default. `backup.enabled=true` adds a CronJob.

Read the setup code with:
`kubectl -n <namespace> get secret <release>-openokr-secrets -o jsonpath='{.data.setup-code}' | base64 -d`

## Full details

- [deploy/helm/README.md](https://github.com/open-okr/open-okr/blob/main/deploy/helm/README.md)
- [docs/install/kubernetes.md](https://github.com/open-okr/open-okr/blob/main/docs/install/kubernetes.md)
- [deploy/helm/values.yaml](https://github.com/open-okr/open-okr/blob/main/deploy/helm/values.yaml)
