# maw-gateway

![CI](https://github.com/AerisG222/maw-gateway/workflows/CI/badge.svg)

nginx reverse proxy / TLS gateway for mikeandwan.us apps and apis. Runs the stock
`nginx:alpine` image with the config from `etc/nginx` mounted in - there is no custom image.

- `./validate-config.sh [staging | prod]` - `nginx -t` the config for an environment (what CI runs)
- `./staging-start.sh` - run the staging config locally
- `deploy/` - ansible playbook for real deployments; see [deploy/README.md](deploy/README.md)
