# Notes for Deployment

To deploy the application, an ansible playbook is provided to easily deploy this site to
one or more nodes. It makes a couple of key assumptions:

1. Remote OS is Linux and has SSH running that can be accessed from the machine where the scripts run.
2. This playbook only runs the gateway (a podman pod, managed as a user-scoped quadlet under a
   service account) plus its certbot renewal timer. The apps it proxies to (www, media, photos)
   are deployed separately and reached via `host.containers.internal`.
3. Trying to keep this simple for now - I went crazy building out an advanced playbook last time, but there are so many steps and I don't need to run often, so I rather not run it and don't want to revamp it for the new solution.
4. Inputs come from the control node, under `~/maw-gateway/<env>/`:
    1. `ansible/vars.yml` - extra vars passed to the playbook
    2. `certs/dhparam2048.pem`, plus for staging the `maw-*.crt` / `maw-*.key` / `maw-ca.crt`
       files (prod certificates come from certbot instead; the playbook generates
       `scripts/certbot-init.sh` on the host for the initial issuance)

Run `./deploy.sh` from this directory; it prompts for the environment.

## nginx Configuration

The gateway runs the stock `nginx:alpine` image - there is no custom image to build. The
playbook assembles the environment-specific config under `~/maw-gateway/nginx-conf` on the
target host, and the pod mounts that directory read-only at `/etc/nginx/maw`. Config changes
therefore ship by re-running this playbook rather than by pushing a new image.

Certificate renewals are picked up by an `ExecStartPost` hook on `certbot-renew.service`,
which sends `SIGHUP` to the gateway container after each renewal run.

To check config changes before deploying, run `./validate-config.sh [staging | prod]` from
the root of the repo.

## Control Node Setup

`./prepare-control-env.sh` performs steps 3-6 below in one go.

1. Make sure python/pip are installed
2. `cd deploy/` within project
3. Setup a python environment for ansible in the deploy dir: `python -m venv .venv`
4. Enter the environment: `source .venv/bin/activate`
5. If you want to exit that environment, just run `deactivate`
6. Install Ansible
    1. `pip install ansible`
    2. `pip install passlib`
    3. to upgrade: `pip install --upgrade ansible`

## Managed Node Setup

1. Python needs to be installed (note: ansible is agentless, so that does not need to be installed on managed nodes)
