# curate checks for maw-gateway

Pairs that must stay in sync (each says so in a comment, but nothing enforces it):

- `stage-config.sh` <-> the "Stage ... nginx Config" tasks in `deploy/maw-gateway-playbook.yml`:
  same file list, same `<env>.` prefix stripping.
- `validate-config.sh` `podman run` mounts/user <-> `securityContext` / `volumeMounts` in
  `deploy/templates/kube.yml.j2`.
- `staging-start.sh` mounts <-> the paths referenced by `etc/nginx/conf.d/staging.*.conf`.
- Site list (`maw-media`, `maw-photos`, `maw-www`) in `stage-config.sh`, the playbook, and the
  cert loops in `validate-config.sh` / `deploy/templates/certbot-init.sh.j2`.
