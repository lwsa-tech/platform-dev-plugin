---
name: seal-secret
description: >-
  Use this skill when a developer asks to seal a secret value, encrypt
  credentials for a blueprint, embed an API key / DB password / TLS cert in
  the GitOps repo, or fix a "no key could decrypt secret" error after
  copying a sealed value between clusters or namespaces. The skill drives
  the landing zone's POST /api/orgs/{org}/envs/{env}/seal endpoint (server
  side, plaintext never persisted) or the offline kubeseal CLI as a
  fallback.
---

# Seal a Secret

Sealed Secrets is the only secret-storage mechanism in scope on the
platform. Plaintext never lives in Git or in a values file — only the
sealed (encrypted) form does, and only the cluster's sealed-secrets
controller can decrypt it.

## Key facts

- **One key pair per cluster.** A value sealed for cluster A cannot be
  decrypted in cluster B.
- **Cert is per env**, not per cluster (the env's active cluster owns the
  cert; standby/recovery clusters mint nothing).
- **Default scope is `strict`** — sealed values are bound to a specific
  Secret name *and* namespace. Renaming or moving the Secret breaks
  decryption.

## Primary path: landing zone (server-side seal)

The fastest, most foolproof path. The landing zone backend holds every
env's cert in memory and seals locally — zero round-trip to the cluster.
Plaintext is never persisted; only an audit log line with operator email,
namespace, name, key list, and scope.

### Browser

Landing zone → "Selar segredos" chapter. Fill Org / Ambiente / Projeto
(the namespace) / Nome do Secret, add KEY and value rows under Dados, and
click Selar. The form always seals with `strict` scope; use the endpoint
or `kubeseal` for another scope. The result panel shows the sealed values
plus a paste-ready blueprint snippet:

```yaml
secrets:
  - name: my-api-keys
    namespace: my-app        # must match the project namespace
    data:
      STRIPE_KEY: AgB...
      SENDGRID_KEY: AgC...
```

### REST

```
POST https://landing-zone.platform.lwsa.tech/api/orgs/{org}/envs/{env}/seal
Authorization: Bearer <oauth-token>
Content-Type: application/json

{
  "namespace": "my-app",
  "name": "my-api-keys",
  "scope": "strict",
  "data": {
    "STRIPE_KEY": "sk_live_...",
    "SENDGRID_KEY": "SG..."
  }
}
```

Response:

```json
{
  "sealed": {
    "STRIPE_KEY": "AgB...",
    "SENDGRID_KEY": "AgC..."
  },
  "snippet": "- name: my-api-keys\n  namespace: my-app\n  data:\n    STRIPE_KEY: ...\n    SENDGRID_KEY: ..."
}
```

### MCP

If the `platform-mcp` server is loaded in your Claude session, call:

```
seal_secret(org="<org>", env="<env>", namespace="<ns>",
            name="<secret-name>", scope="strict",
            data={ "KEY": "value", ... })
```

The MCP tool wraps the same backend handler — same audit-log entry, same
result shape.

## Fallback: offline kubeseal

When the landing zone is unreachable, you can seal locally with the env's
cert:

```bash
# 1. Get the cert. Two sources:
#    (a) Landing zone "Sua organização" chapter → "Cert sealed-secrets do
#        ambiente" (copy / download)
#    (b) Operator-only (requires the platform-internal platform-infra repo):
#        cd <platform-infra checkout>/<org>
#        terragrunt output -json config | jq -r '.envs.<env>.sealed_secrets.cert_pem' > /tmp/seal-cert.pem

# 2. Seal a single value
echo -n "<plaintext>" | kubeseal \
  --cert /tmp/seal-cert.pem \
  --raw \
  --scope strict \
  --namespace <namespace> \
  --name <secret-name>
```

The output is the same `AgB...` ciphertext you'd get from the server-side
endpoint.

## Embedding sealed values in a blueprint

```yaml
# my-app/dev/blueprint.yaml
secrets:
  - name: my-api-keys              # K8s Secret name in the namespace
    namespace: my-app              # must match the project namespace
    data:
      STRIPE_KEY: AgB...
      SENDGRID_KEY: AgC...

services:
  - name: api
    image: my-org/api:1.0.0
    plan: small
    envVarsFrom:
      secrets:
        - name: my-api-keys        # references the Secret above
          mappings:                 # optional rename
            STRIPE_KEY: STRIPE_KEY
            SENDGRID_KEY: SENDGRID_KEY
```

After push + ArgoCD sync, the Secret materialises in the namespace, and
the env vars are injected into the api service's container.

## Common failure modes

### "no key could decrypt secret"
Ninety percent of the time this is **scope mismatch**. Check the
SealedSecret YAML rendered into the cluster; the `metadata.name` and
`metadata.namespace` must match exactly the values you passed when
sealing. If you copied a sealed value from another project and the names
differ, re-seal with the correct namespace + name.

The other ten percent: the Secret was sealed for a different cluster
(e.g. you sealed against `dev` cert and pushed to `prod` env). Re-seal
against the correct env's cert.

### Sealed value works in dev, fails in prod
By design. Re-seal for prod with prod's cert. Two ciphertexts in two
blueprints; that is the platform's isolation boundary.

### Want the Secret available across multiple namespaces
Use `--scope namespace-wide` (rename allowed within the namespace) or
`--scope cluster-wide` (works in any namespace). Cluster-wide is rarely
the right answer — almost always you want per-namespace sealed values.

### Rotating a value
Re-seal with the new plaintext under the same name + namespace, replace
the ciphertext in the blueprint, push. The sealed-secrets controller
overwrites the K8s Secret atomically; the consuming workload picks up
the new value on its next pod restart.

## See also

- `convention-cheatsheet` — sealed secrets section.
- `troubleshoot` skill — sealed-secret namespace mismatch.
- The `reseal` skill in the platform-internal `platform-modules` repo
  (operator-only) — bulk re-seal patterns when rotating cluster keys.
