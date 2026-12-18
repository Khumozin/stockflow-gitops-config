# stockflow-gitops-config

Kubernetes manifests for [StockFlow](https://github.com/khumozin/stockflow), applied by Argo CD. Plain YAML, no Helm or Kustomize. The application code and its CI live in the `stockflow` repository; this repository only says what runs in the cluster.

```text
application.yaml      Argo CD Application (apply once, by hand)
dev/
  namespace.yaml      Namespace + cert-manager Certificate        (sync-wave 0)
  web.yaml            ServiceAccount, ConfigMap (config.json), Deployment, Service
  bff.yaml            ServiceAccount, ConfigMap, Deployment, Service
  inventory.yaml      ServiceAccount, ConfigMap, Deployment, Service
  payment.yaml        ServiceAccount, ConfigMap, Deployment, Service
  ingress.yaml        Ingress                                     (sync-wave 1)
```

## What it deploys

| Workload | Image | Secrets from Vault |
| --- | --- | --- |
| `stockflow-web` | `khumo/stockflow-web` | none |
| `stockflow-bff` | `khumo/stockflow-bff` | `Internal.SigningKey` |
| `stockflow-inventory` | `khumo/stockflow-inventory` | AWS keys, `Internal.SigningKey` |
| `stockflow-payment` | `khumo/stockflow-payment` | AWS keys, `Internal.SigningKey`, Stitch credentials and beneficiary account |

All four images carry the **same version tag** (`v1.0.0` style), never `latest`. One release is one tag for everything, and a rollback is reverting one commit here.

Traffic: `https://stockflow.khumo.cloud` serves `/api` from the BFF, `/webhooks/stitch` from the Payment service and everything else from the web app. Inventory and Payment have no other external route.

## Before the first sync

1. **Create the AWS resources with Terraform** (`infrastructure/terraform` in the stockflow repository, see its README). It creates the Cognito pool, groups, app client and domain, the four DynamoDB tables, the images bucket and one IAM user per service. Keep the default `web_origins` (`https://stockflow.khumo.cloud`) so the Cognito callback and logout URLs and the bucket CORS are already right.
2. **Fill in the Cognito values from `terraform output`.** Each `REPLACE-ME` in this repository maps to one output. They are public values, so they belong in Git.

   | Where | Value | Terraform output |
   | --- | --- | --- |
   | `dev/web.yaml` | `COGNITO_DOMAIN` | `cognito_domain` |
   | `dev/web.yaml` | `COGNITO_CLIENT_ID` | `cognito_client_id` |
   | `dev/bff.yaml` | `Cognito__UserPoolId` | `cognito_user_pool_id` |
   | `dev/bff.yaml` | `Cognito__ClientId` | `cognito_client_id` |

   `S3__BucketName` in `dev/inventory.yaml` should equal the `images_bucket` output (it is `stockflow-product-images` unless you changed it). Also create the first user and add them to a group (commands in the Terraform README); nobody can sign in until you do.
3. **Set up Vault** (below).
4. **Make sure images exist.** `v1.0.0` is a placeholder for the first release. Pods stay in `ImagePullBackOff` until the stockflow release workflow has published that tag, or until you change the tag to one that exists.
5. Check the cluster has an ingress class (or add `ingressClassName` to `dev/ingress.yaml`), cert-manager and the `cloudflare-clusterissuer` ClusterIssuer, the Vault agent injector, and a Cloudflare DNS record for `stockflow.khumo.cloud`.
6. Apply the Application once: `kubectl apply -f application.yaml`.

## Vault setup

The services read their secrets from `/vault/secrets/appsettings.Secrets.json`, rendered by the Vault agent injector from the pod annotations. Each service has its own KV path, policy, Kubernetes auth role and ServiceAccount, so a compromised pod can read only its own secrets.

Assumes KV v2 at `secret/` and the Kubernetes auth method enabled at `auth/kubernetes`.

```sh
# Policies: one per service, read-only on its own path.
for svc in bff inventory payment; do
  vault policy write stockflow-$svc - <<EOF
path "secret/data/stockflow/$svc" { capabilities = ["read"] }
EOF

  vault write auth/kubernetes/role/stockflow-$svc-role \
    bound_service_account_names=stockflow-$svc-sa \
    bound_service_account_namespaces=stockflow \
    policies=stockflow-$svc \
    ttl=1h
done
```

Store the secrets. Terraform deliberately does not create IAM access keys (they would be written to its state file), so create one per service now and put it straight into Vault. Never commit real values or paste them into shell history on a shared machine.

```sh
aws iam create-access-key --user-name stockflow-inventory   # also: stockflow-payment
```

```sh
# One signing key for all three, at least 32 characters. Generate it once.
KEY=$(openssl rand -base64 48)

vault kv put secret/stockflow/bff       signingKey="$KEY"

vault kv put secret/stockflow/inventory signingKey="$KEY" \
  accessKeyId=<stockflow-inventory IAM access key id> secretAccessKey=<its secret key>

vault kv put secret/stockflow/payment   signingKey="$KEY" \
  accessKeyId=<stockflow-payment IAM access key id> secretAccessKey=<its secret key> \
  stitchClientId="" stitchClientSecret="" stitchWebhookSecret="" \
  beneficiaryName="" beneficiaryBankId="" beneficiaryAccountNumber=""
```

- The Payment template reads every key above, so each must exist even when empty. With `Payments__Provider: "Mock"` the Stitch and beneficiary values can stay empty; the Mock provider ignores them.
- To change the signing key, update all three entries to the same new value and restart the three deployments.
- The templates are in the `vault.hashicorp.com/agent-inject-template-appsettings.Secrets.json` annotation of each Deployment. If you add a key to Vault, add it to the template too.

## Releasing and rolling back

The image tag appears once per Deployment. To set version `1.4.0` by hand (same command the workflow runs, checked with yq v4):

```sh
for svc in web bff inventory payment; do
  yq -i '(select(.kind == "Deployment") | .spec.template.spec.containers[0].image) = "khumo/stockflow-'"$svc"':v1.4.0"' dev/$svc.yaml
done
git commit -am "chore(release): stockflow v1.4.0" && git push
```

Argo CD syncs from `main` (automated, with self-heal and prune). **Rollback** is `git revert` of that commit. The stockflow release workflow's `update-gitops` job does exactly this after each release, using a `GITOPS_TOKEN` secret (a token with Contents read and write on this repository). Do it by hand only to deploy something that was not released.

## Switching payments to Stitch

Only after the Stitch provider has been checked against a Stitch sandbox (`docs/payments.md` in the stockflow repository explains what is unverified):

1. Put the real values in `secret/stockflow/payment`.
2. Set `Payments__Provider: "Stitch"` in `dev/payment.yaml` and commit. With Stitch selected and any setting missing, the service refuses to start and names what is missing, so a half-configured switch is visible immediately.
3. Point the Stitch webhook at `https://stockflow.khumo.cloud/webhooks/stitch`.

## Notes

- One replica per workload; there is no autoscaling.
- Probes use `httpGet` on `/health/live` and `/health/ready` (`/health` for nginx). The .NET images have no shell.
- Containers run as non-root with all capabilities dropped. Resource requests and limits are small and should be adjusted after watching real usage.
