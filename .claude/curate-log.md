# curate log

## 2026-12-06 - dad0a1f

reviewed: a4cd26c..dad0a1f (1 commit; no commits in the 3 months before this run, so reviewed the latest)
- companions: revise-claude-md skipped (curate was the first task); dream not listed; claude-md-improver skipped (repo has no CLAUDE.md and nothing to promote into one)
- memories: none existed
- repo docs: README.md - described a custom container that no longer exists; now describes stock nginx + mounted config and lists the scripts
- repo docs: deploy/README.md - assumptions 2 and 4 were copied from maw-www (db deploy steps, "gateway is deployed elsewhere"); replaced with gateway-accurate scope and control-node inputs; noted prepare-control-env.sh and deploy.sh
- repo docs: deploy/maw-gateway-playbook.yml - header comment said it deploys www.mikeandwan.us
- repo docs: .claude/curate.md - created with the mirror-pair drift checks
- follow-up (same day, at user request): fixed deploy.sh become-password path, logs.sh.j2 unit name, and validate-config.sh now uses keep-id:uid=1654 / --user 1654:0 like kube.yml.j2; user fixed the subuid comment
