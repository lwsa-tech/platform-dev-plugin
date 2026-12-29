---
name: path-routing
description: >-
  Use this skill when a developer asks to send a path of a service's
  address to another service: "serve /api from the backend", "put the
  admin panel under /admin", "one hostname, several services", "route
  /v2 to the new version", to let only some addresses reach one path
  ("/admin only from the office", "restrict /sidekiq by IP"), or to run a second version of a service (a
  branch, a preview, a release candidate) beside the current one under a
  path of the same address. Covers writing `ingress.paths`, adding the
  target service, what the application itself must support, checking the
  result, and taking the path away again.
---

# Sending a path to another service

A service that is published (`ingress.enabled: true`) answers for every
path of its address. `ingress.paths` hands a path prefix over to another
service of the same blueprint:

```yaml
services:
  - name: web
    image: registry.example.com/shop/web:1.4.0
    plan: nano
    port: 80
    ingress:
      enabled: true
      paths:
        - path: /api          # /api and everything below it
          service: api        # a service of this blueprint
  - name: api
    image: registry.example.com/shop/api:2.1.0
    plan: micro
    port: 3000
```

- The target must be in the **same blueprint**. Its `port` is used, and
  it needs no `ingress` of its own.
- The prefix matches whole segments: `/api` takes `/api` and
  `/api/users`, not `/apix`. The longest matching prefix wins, whatever
  the order. `/` cannot be listed: it is the service itself.
- The rule covers every hostname of the service, custom ones included.
  It follows the service's `sourceRanges`, unless it has its own (next
  section).

## Limiting who may call one path

`sourceRanges` on a path entry replaces the service's list for that path,
and leaves the rest of the service as it was:

```yaml
services:
  - name: web
    image: registry.example.com/shop/web:1.4.0
    plan: nano
    port: 3000
    ingress:
      enabled: true                 # open to everybody
      paths:
        - path: /sidekiq
          service: web              # the same service may answer it
          sourceRanges:
            - 203.0.113.0/24        # everybody else gets 403
```

- **It is the entry's list that counts.** The `sourceRanges` of the
  service the path leads to guard that service's own hostnames, not this
  path. If the target also has an `ingress`, restrict both.
- **The other way round:** in a service limited by `sourceRanges`,
  `sourceRanges: [0.0.0.0/0]` on a path opens that path only.
- **Which address is compared:** on the internet side, the public address
  the caller leaves from; with `from: [datacenter]`, the caller's own
  address in the data centre. The same list applies on both sides, so a
  service published to both lists both kinds. IPv4 only.
- **Removing the list** returns the path to the service's rule at once.
  What stays until the project is synced with pruning is the filter
  object, with no effect.
- It limits addresses and does not replace a login: an administration
  page still needs its own.

**Always check it.** An environment on a platform version before `v2.9.1`
ignores the field without any message, and the path stays **open**. After
the sync, the filter has to exist:

```bash
kubectl -n <namespace> get securitypolicies.gateway.envoyproxy.io -o json \
  | jq -r '.items[].metadata.annotations["platform.lwsa.tech/path"] // empty'
# expected: the path, for example /sidekiq
```

If it does not, take the path out of service (or give it a login) and ask
the platform operator for the update. Then call it from an address that
is not on the list, on every hostname of the service: `403` under the
path, the usual answer everywhere else.

## The application must know its path

The request arrives **unchanged**: the target receives `/api/users`, not
`/users`. There is no rewrite. Before editing anything, find out from the
application's code how it learns the prefix:

| The application | What to do |
|---|---|
| Already declares its routes under the prefix | Nothing |
| Takes the prefix from a setting when it starts (`RAILS_RELATIVE_URL_ROOT`, `BASE_PATH`, ...) | Set it in the target's `envVars` |
| Has the prefix built into the image (common in web frontends: Vite's `base`, a build argument) | Use an image built for exactly this path. An image built for another path loads a blank page: the HTML comes, its files are not found |
| Cannot work under a prefix | Do not use a path. Give the target `ingress.enabled: true`: it gets an address of its own, `<namespace>-<service>.global.<env>.<org>.ingress.sh` |

If the target's `healthCheck.path` is under the prefix once the setting is
on, change it too: the check goes to the pod directly, and one that never
passes keeps the service without traffic.

## A second version beside the current one

To try another image of a service that already runs, without touching what
its users see, add a second service and a path that leads to it. Ask for,
or find out: the image tag, the path, and the environment. If the person
names a branch, find the tag its build pushed; do not guess it.

1. **Copy the service's entry** under another name, for example
   `web-preview`, in the same `<env>/blueprint.yaml`. Change:
   - `image`: the other version's tag.
   - The settings that carry the path (table above), and any setting that
     holds the service's own public address. Write them in the copy's `envVars`: a value
     there wins over the same name in a `configmaps` entry both share.
   - `ingress`: remove it. The path rule is enough.
   - `replicas: 1`, and no `autoscaling`, unless it is to take real load.
     It runs, and costs, until it is removed: there is no idle state.
2. **Add the path** to the current service: `{path: /preview, service:
   web-preview}`.
3. **Leave out any mark for a deploy pipeline.** Some projects have a
   pipeline that writes each new version into the blueprint, on the lines
   that carry a mark, usually a comment at the end of the `image:` line
   (such as `# auto-deploy`); the top of the file normally says so. Do not
   copy the mark to the second service, or the next build replaces the
   version being tried. Tell the person: this version changes only when
   somebody changes it here.
4. **Think about what the two versions share.** They read the same
   `configmaps`, `secrets`, databases, queues and volumes as the original,
   unless the copy names others. In particular:
   - A database migration in the new version changes the database under
     the current one.
   - A worker is a separate service. Copy it only if the new version's
     jobs need the new code: both workers then take jobs from the same
     queue, and either may run any job. Give the copy its own queue if the
     application has a setting for it.
   - Do not copy `cronjobs`: they would run twice.
   - Volumes that only one pod may mount cannot be shared by the copy.

## Commit, and check that it runs

Validate the file against the schema, show the person the diff, then
commit and push as in any other change (`images-and-registry` has the
loop). Then:

```bash
argocd app get argocd/<repo>-blueprint --grpc-web --hard-refresh
kubectl -n <namespace> rollout status deploy/<target>
curl -sS -o /dev/null -w '%{http_code}\n' https://<address>/<path>/
curl -sS -o /dev/null -w '%{http_code}\n' https://<address>/          # the current service, as before
```

A `200` is not proof for a web frontend: its server may answer every path
with the same page. Fetch one of the scripts or styles the page names, or
open it in a browser. Give the person the full address, the version that
runs there, and how it is removed.

| Symptom | Cause |
|---|---|
| The sync is refused: "has no service with that name" | `paths[].service` names something that is not in this blueprint |
| `404` from the application, under the path only | It does not know its prefix. See the table above |
| Blank page, scripts not found | The image was built for another path |
| `503` | The target has no pod that is ready: `kubectl -n <namespace> get pods`, then the `troubleshoot` skill |
| The login sends the person back to the current version | The return address is a setting, or is registered at the login provider without the path |

## Changing or removing it

- **Another version at the same path:** change the target's `image:` and
  push.
- **Remove:** delete the path rule and the target's entry in one commit,
  and push. As soon as that commit is synced, the path goes back to the
  first service. The removed service **keeps running** until the project
  is synced with pruning: run the sequence "Verified prune after a
  removal" of `convention-cheatsheet` §11, and check that the Deployment
  is gone. Anyone listed under the blueprint's `users` may run it. Between
  its check of the revision and the sync, look at what would be deleted:
  the prune takes everything that is no longer in the blueprint, not only
  this service.

  ```bash
  argocd app get argocd/<repo>-blueprint --grpc-web -o json \
    | jq -r '.status.resources[]? | select(.requiresPruning == true and .hook != true) | "\(.kind)/\(.name)"'
  # for one removed service: its Deployment, its Service and its network policy
  ```

## See also

- `author-blueprint`: every field of a service.
- `custom-domain`: hostnames of your own.
- `convention-cheatsheet` §6 (path rules) and §11 (prune).
