# wordpress-k3s

GitOps Helm chart for running `locketuf.se` and `malinyoga.se` (WordPress + WooCommerce) with a single shared MariaDB instance on Hetzner k3s, deployed via Argo CD.

## Layout
- `deploy/charts/wordpress-k3s/`: Helm chart (shared MariaDB + per-site WordPress Deployments, PVCs, Services, Ingresses)
- `deploy/argocd/application.yaml`: Argo CD Application manifest

## Secrets (not stored in git)
Create the `wordpress-db-secrets` Secret in the `wordpress` namespace before syncing:
- `mariadb-root-password`
- `locketuf-db-password`
- `locketuf-table-prefix`
- `malinyoga-db-password`
- `malinyoga-table-prefix`

## Cutover to live domains
Update `sites.locketuf.hosts` and `sites.malinyoga.hosts` in `deploy/charts/wordpress-k3s/values-prod.yaml`, commit and push, then run `wp search-replace` in each pod to switch URLs from staging to live domains.
