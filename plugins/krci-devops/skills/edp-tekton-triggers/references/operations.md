# Tekton Triggers Operations

EventListener resources, webhook setup, verification and troubleshooting. `<gitserver>` is the name of the GitServer resource (`kubectl get gitservers -n <namespace>`).

## EventListener Resources

| Resource | Name |
|----------|------|
| EventListener | `edp-<gitserver>` |
| Service and Deployment (created by Tekton) | `el-edp-<gitserver>`, port 8080 |
| Ingress, HTTPRoute or OpenShift Route | `event-listener-<gitserver>` |
| Host | `el-<gitserver>-<namespace>.<dnsWildCard>` |
| ServiceAccount of the EventListener pod | `tekton-triggers-sa-<namespace>` |

Two sources create them:

- **Chart**: `charts/pipelines-library/templates/resources/gitservers/`, one set per entry in the `gitServers` value (empty by default). Each needs the provider in `global.gitProviders`. The EventListener also needs `eventListener.enabled`. The Ingress and HTTPRoute need `global.platform: kubernetes` and `eventListener.ingress.enabled` or `eventListener.httproute.enabled`. The OpenShift Route (`templates/resources/route-eventlistener.yaml`) needs `global.platform: openshift` and `eventListener.ingress.enabled`.
- **codebase-operator**: for each GitServer, if they do not exist. It creates nothing when `spec.webhookUrl` or `spec.tektonDisabled` is set.

## Webhook Setup

For GitHub, GitLab and BitBucket, codebase-operator creates the webhook when it reconciles a Codebase. It signs with key `secretString` of the GitServer secret and generates that key if it is missing. The URL is `GitServer.spec.webhookUrl` if set, else the EventListener host.

Manual setup, when the operator cannot create webhooks:

1. Get the host: `kubectl get ingress event-listener-<gitserver> -n <namespace>` (or `httproute`, `route`).
2. Create the webhook with that URL and the value of `secretString` from `ci-<provider>`. The `token` key of the same secret is the API token, not the webhook secret.
3. Select the events in the Webhook Settings section of `vcs-<provider>.md`. For Gerrit, that section has the whole setup.

## Verify a Chart Change

```bash
helm dependency update charts/pipelines-library
helm template charts/pipelines-library -s templates/triggers/<vcs>/trigger-<type>.yaml
make test-chart
```

An EventListener renders only when `gitServers` is set in the values.

On a cluster, after a test PR, MR or change:

```bash
kubectl logs -n <namespace> -l eventlistener=edp-<gitserver>
kubectl logs -n <namespace> deploy/tekton-interceptor
kubectl get pipelineruns -n <namespace> -l triggers.tekton.dev/trigger=<vcs>-<type>
```

## Troubleshooting

The EventListener answers `202 Accepted` even when an interceptor rejects the event. A successful delivery in the VCS does not prove that a Trigger fired.

### Webhook Fires, No PipelineRun

Check in this order:

1. **Interceptor log** (`deploy/tekton-interceptor`). It gives the reason for a skip or failure:
   - No Codebase has a `spec.gitUrlPath` that matches the repository path.
   - No CodebaseBranch of that Codebase has a `spec.branchName` equal to the target branch.
   - A comment does not have `/recheck` or `/ok-to-test`.
   - The `token` in the GitServer secret is missing or rejected (GitHub and BitBucket: the interceptor calls the provider API).
   - The 3-second limit for the whole event passed, provider API calls included.
2. **No line for the event in the interceptor log**: an earlier stage stopped it (signature, `eventTypes`, CEL). The EventListener logs this at debug level only. Set `loglevel.eventlistener: debug` in ConfigMap `config-logging-triggers` of the namespace.
3. **Error in the EventListener log**: an interceptor, binding or template did not resolve, or the PipelineRun was rejected.
4. **PipelineRun exists but does not start**: with `pipelines.queue.pendingPipelineRun: true` a review run stays `Pending` until a PipelineRunQueue starts it.

### Signature Validation Fails

The Trigger reads `ci-<provider>`. The webhook is signed with the secret in `GitServer.spec.nameSshKeySecret`. The two must hold the same `secretString`. They can differ when a GitServer uses another secret name, for example a second GitServer of the same provider.

### 401 or 403 on Delivery

The EventListener does not return these for a bad signature. Check the Ingress, gateway or proxy in front of it.

### Wrong Pipeline

1. `CodebaseBranch.spec.pipelines.<type>` holds the expected name. codebase-operator fills only missing keys and does not change existing ones.
2. The binding sets `pipelineName` from `extensions.pipelines.<type>`, and the TriggerTemplate uses `$(tt.params.pipelineName)`.

### Two PipelineRuns per Event

Two Triggers accept the same event, or one Trigger is both in `spec.triggers` of the EventListener and selected by its label.
