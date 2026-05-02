---
name: troubleshoot
description: >-
  Use this skill when a developer reports a deployment problem on the
  platform — ArgoCD app stuck OutOfSync or Degraded, sealed secret won't
  decrypt, pods CrashLooping, ingress returning 404 / cert-manager hasn't
  minted a cert, custom domain not resolving, restore Job failing,
  alerts not reaching Slack, service can't reach another namespace, RWO
  PVC blocking a multi-replica rollout. Maps each symptom to the
  underlying cause and the fix.
---

# Troubleshoot

Stub — content pending.

## Outline (symptom → cause → fix)

- **"Sealed secret can't be decrypted."** Almost always scope mismatch.
  Re-seal with the correct namespace + name; see `seal-secret` skill
  failure-modes section.
- **"ArgoCD app stuck OutOfSync."** Hard-refresh the app
  (`argocd app get argocd/<app> --grpc-web --hard-refresh`); if a
  resource is genuinely orphaned, a sync with `--prune` is required.
- **"Pod stuck Pending."** Check `kubectl describe pod` — usually one of:
  PVC not bound (RWO + replicas > 1), node selector mismatch, image
  pull error.
- **"Custom domain returns 404 / no cert."** CNAME chain not resolving
  yet, or CNAME pointing at a cluster-specific name instead of
  `*.global.<env>.<org>.ingress.sh`. See `custom-domain` skill.
- **"Service can't reach another namespace."** Default Cilium ingress is
  same-cluster allow-all; cross-namespace is blocked unless `allowFrom`
  / `allowTo` is set on one side. See `convention-cheatsheet` §5.
- **"Restore Job failed."** `dbServer.restoreFrom` requires the source
  db to exist *now* and be the same type. Check the operator's
  CR / events.
- **"Alerts not in Slack."** Channel exists? Alertmanager webhook
  installed? Both must be true; the blueprint can't create either.
- **"Multi-replica deployment fails after adding a volume."** PVCs are
  RWO; `replicas` must be `1` when `mountVolumes` is set.
- **"Image pull errors after a tag bump."** Tag never pushed, or pushed
  to the wrong registry, or `latest` was reused (ArgoCD doesn't see
  re-pushes of mutable tags — restart manually or use immutable tags).
- **"`pathsExist` failing."** The render chart adds an init container
  that probes paths; missing files in the image are surfaced as init
  failures.
