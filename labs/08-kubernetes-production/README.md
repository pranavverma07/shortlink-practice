# Lab 08: Kubernetes production patterns

## Goal

Turn the lab 07 manifests into something you would accept in a production code review:
externalized config, health probes, resource requests and limits, zero-downtime
rollouts, hardened security settings, autoscaling, disruption budgets and spreading
across nodes. Organize it with Kustomize so the same base can be deployed to kind
and, in lab 11, to EKS.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| ConfigMaps | [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) | `envFrom`, why changes do not restart Pods |
| Secrets | [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) and [Good practices for Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/) | Base64 is not encryption; who can read Secrets |
| Probes | [Liveness, readiness and startup probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) and [Configure probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) | What each probe does on failure; timing fields |
| Resources | [Resource management for Pods and containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) | Requests vs limits, CPU throttling vs OOM kill |
| QoS | [Pod Quality of Service classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) | Guaranteed, Burstable, BestEffort |
| Termination | [Pod termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination) and [Container lifecycle hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/) | The order of `preStop`, `SIGTERM`, endpoint removal and `terminationGracePeriodSeconds` |
| Rolling updates | [Deployment strategy](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy) | `maxSurge`, `maxUnavailable` |
| Security context | [Configure a security context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) | `runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation`, capabilities, seccomp |
| Pod Security | [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) and [Enforce with namespace labels](https://kubernetes.io/docs/tasks/configure-pod-container/enforce-standards-namespace-labels/) | The `restricted` profile |
| Service accounts | [Service accounts](https://kubernetes.io/docs/concepts/security/service-accounts/) | Dedicated accounts, `automountServiceAccountToken` |
| HPA | [Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) and [walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/) | The scaling formula, `behavior`, why requests are required |
| Metrics | [metrics-server](https://github.com/kubernetes-sigs/metrics-server) | Requirements and known issues on local clusters |
| Disruptions | [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) and [Configure a PDB](https://kubernetes.io/docs/tasks/run-application/configure-pdb/) | Voluntary vs involuntary disruptions |
| Spreading | [Topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) | `maxSkew`, `topologyKey`, `whenUnsatisfiable` |
| Kustomize | [Declarative management with Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) and [Kustomize reference](https://kubectl.docs.kubernetes.io/references/kustomize/) | Bases, overlays, `configMapGenerator`, `images`, patches |
| Validation | [kubeconform](https://github.com/yannh/kubeconform) | Validating rendered manifests in CI |
| Optional: ingress | [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/), [Gateway API](https://gateway-api.sigs.k8s.io/), [kind LoadBalancer](https://kind.sigs.k8s.io/docs/user/loadbalancer/) and [kind Ingress](https://kind.sigs.k8s.io/docs/user/ingress/) | Exposing the app without port-forward |
| Optional: network policy | [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) | Default deny, then allow; requires a CNI that enforces policies |

## Tasks

### 1. Kustomize layout

```
k8s/base/              app Deployment, Service, ServiceAccount, HPA, PDB, kustomization.yaml
k8s/overlays/kind/     namespace, DynamoDB Local, table Job, Secret, config values, image tag
```

- The base contains nothing environment-specific: no namespace-specific DNS names, no
  DynamoDB Local, no endpoint URL.
- Configuration comes from a `configMapGenerator` in the overlay, so that a config
  change produces a new ConfigMap name and triggers a rollout. Verify this.
- The overlay sets the image tag with the `images` field, not by patching YAML.
- Update `scripts/kind-up.sh` to use `kubectl apply -k`.

### 2. Config and Secret

- Non-sensitive settings go in the generated ConfigMap, loaded with `envFrom`.
- The fake DynamoDB Local credentials go in a Secret, generated by a
  `secretGenerator` from a file that is **not** committed (commit an `.example` file).
  In lab 11 this Secret disappears because the Pod gets real credentials from EKS Pod
  Identity.

### 3. Probes

- Startup, readiness and liveness probes on the correct endpoints from the spec.
- Choose timings and write the reasoning in the journal: how long can the app take to
  start, how quickly should a broken Pod stop receiving traffic, how long before a
  hung container is restarted.

### 4. Resources

- Set CPU and memory requests and a memory limit. Measure actual usage with
  `kubectl top pod` under light load before choosing numbers.
- Decide whether to set a CPU limit. Read about CPU throttling and record your decision.
- Note which QoS class your Pods get.

### 5. Zero-downtime rollouts

- Rolling update strategy that never drops below the desired replica count.
- A `preStop` hook and a `terminationGracePeriodSeconds` that, together with Uvicorn's
  graceful timeout, let in-flight requests finish and give endpoints time to update.
  The image has no `sleep` binary guarantee; check what your image has, or use the
  `sleep` lifecycle action if your Kubernetes version supports it (look it up).

### 6. Security

- Label the namespace to **enforce** the `restricted` Pod Security Standard.
- Pod and container security context: non-root, numeric UID matching the image,
  read-only root file system, no privilege escalation, all capabilities dropped,
  `RuntimeDefault` seccomp profile. Use an `emptyDir` for `/tmp`.
- A dedicated ServiceAccount with token automounting disabled.
- The DynamoDB Local Deployment and the Job must also pass `restricted`. Find out what
  each image needs.

### 7. Availability

- A PodDisruptionBudget that keeps at least 2 Pods available.
- Topology spread constraints that spread Pods across nodes.

### 8. Autoscaling

- Install metrics-server on kind.
- An HPA (`autoscaling/v2`) on CPU utilization, min 2, max 6, with a scale-down
  stabilization window.
- Write a load generator as a Kubernetes **Job** with `parallelism` that calls the
  redirect endpoint in a loop for a fixed duration.

### 9. CI

Add a step to the `lint` job in CI that renders each overlay with `kubectl kustomize`
and validates the output with kubeconform.

## Acceptance checks

```bash
scripts/kind-down.sh && scripts/kind-up.sh
kubectl get ns shortlink --show-labels                    # pod-security.kubernetes.io/enforce=restricted
kubectl -n shortlink get pods -o wide                     # spread across both workers
kubectl -n shortlink get pod <app pod> -o jsonpath='{.status.qosClass}'
kubectl -n shortlink exec <app pod> -- touch /test        # fails: read-only file system
kubectl -n shortlink exec <app pod> -- id                 # uid 10001

# Zero downtime: run this in one terminal ...
# (The default namespace is used because the restricted namespace would reject this Pod.)
kubectl -n default run probe --rm -i --restart=Never --image=curlimages/curl -- \
  sh -c 'while true; do curl -s -o /dev/null -w "%{http_code}\n" http://<svc>.shortlink.svc.cluster.local/healthz; sleep 0.2; done' \
  > /tmp/rollout.txt
# ... and in another, trigger a rollout (change a ConfigMap value and apply -k).
# Stop the first command with Ctrl-C after the rollout, then:
sort /tmp/rollout.txt | uniq -c                           # only 200 lines

kubectl -n shortlink get hpa -w                           # scales up under the load Job, back down after
kubectl drain <worker node> --ignore-daemonsets --delete-emptydir-data   # PDB respected
kubectl uncordon <worker node>
kubectl kustomize k8s/overlays/kind | kubeconform -strict -summary   # valid
```

## Break it

1. Point the liveness probe at `/readyz`, then stop DynamoDB Local. Watch the restart
   count. Explain why this causes an outage instead of preventing one.
2. Set the memory limit far too low. Find `OOMKilled` and the exit code.
3. Remove `runAsNonRoot` and `runAsUser`, and change the image to one that runs as root.
   Read the admission error.
4. Remove the CPU request and look at the HPA's status.
5. Set `minAvailable` in the PDB equal to the replica count and try to drain a node.
6. Remove the `preStop` hook and repeat the zero-downtime test several times. Do you see
   any non-200 responses?

## Self-check questions

1. What exactly happens to traffic when a readiness probe fails? When a liveness probe
   fails?
2. What is the difference between exceeding a CPU limit and exceeding a memory limit?
3. Why does a `preStop` delay help even though the app handles `SIGTERM` correctly?
4. Why does `configMapGenerator` trigger a rollout while editing a plain ConfigMap
   does not?
5. Write the HPA formula and calculate the desired replicas for 3 Pods at 90% CPU with
   a 50% target.
6. What does the `restricted` Pod Security Standard require that `baseline` does not?
