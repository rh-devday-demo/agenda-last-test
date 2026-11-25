# agenda-last-test

Agenda application for Developer Day Vienna

Created from the Developer Hub golden path *Application on OpenShift (agent-ready)*.

| | |
|---|---|
| Develop | [Open in Dev Spaces](https://devspaces.apps.aro.cluster.8z6sv.uksouth.aroapp-hcp.io/#https://github.com/rh-devday-demo/agenda-last-test?ai-provider=opencodeai/opencode) |
| Build | Pipelines as Code → `agenda-last-test-ci` (`.tekton/push.yaml`) |
| Deploy | Argo CD `agenda-last-test-gitops/agenda-last-test` → `agenda-last-test-dev` (`deploy/`) |
| Owner | `group:default/team-devday` |

See [AGENTS.md](AGENTS.md) for conventions, the delivery workflow and how to verify a deployment.
