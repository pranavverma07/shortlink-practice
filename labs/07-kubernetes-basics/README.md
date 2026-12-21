# Lab 07: Kubernetes fundamentals on kind

## Goal

Run the full stack on a local multi-node Kubernetes cluster built with kind: the app
as a Deployment behind a Service, DynamoDB Local for development, and a Job that
creates the table. Learn to find and fix problems with `kubectl` alone.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| Overview | [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/) | What the API server, scheduler, controller manager and kubelet each do |
| Objects | [Objects in Kubernetes](https://kubernetes.io/docs/concepts/overview/working-with-objects/) | `spec` vs `status`, desired state |
| Labels | [Labels and selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) | How Services and Deployments find Pods |
| Recommended labels | [Recommended labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/) | `app.kubernetes.io/*` |
| Namespaces | [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) | Scope of names, DNS |
| Pods | [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) and [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) | Phases, container states, restart policy, termination |
| Deployments | [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) | ReplicaSets, rolling updates, rollback |
| Jobs | [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) | `backoffLimit`, `ttlSecondsAfterFinished`, completion |
| Services | [Service](https://kubernetes.io/docs/concepts/services-networking/service/) | `ClusterIP`, `port` vs `targetPort`, EndpointSlices |
| DNS | [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/) | Service names across namespaces |
| Images | [Images](https://kubernetes.io/docs/concepts/containers/images/) | `imagePullPolicy` defaults and the `latest` tag |
| ConfigMaps (intro) | [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) | Mounting a file into a Pod (you will go deeper in lab 08) |
| Declarative config | [Declarative management](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/) | `kubectl apply`, `kubectl diff` |
| kubectl | [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) | `get -o wide`, `-o yaml`, `describe`, `logs`, `exec`, `port-forward`, `rollout` |
| Debugging | [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/), [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/), [Debug running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/) | A method, not just commands |
| kind | [Quick start](https://kind.sigs.k8s.io/docs/user/quick-start/) and [Configuration](https://kind.sigs.k8s.io/docs/user/configuration/) | Multi-node config, `kind load docker-image` |

Use `kubectl explain` constantly, for example
`kubectl explain deployment.spec.strategy --recursive`.

## Tasks

### 1. Cluster

- Write `k8s/kind-config.yaml`: one control-plane node and two workers, and a fixed
  cluster name.
- Create the cluster and confirm all three nodes are `Ready`.

### 2. Imperative first, then declarative

Before writing YAML, create a Deployment and a Service for the app with
`kubectl create` and `kubectl expose`. Look at what was created with `-o yaml`. Use
`--dry-run=client -o yaml` to generate a starting point, then delete everything.

From now on, write all manifests by hand in `k8s/base/` and use only `kubectl apply`.

### 3. Manifests in `k8s/base/`

All objects live in a `shortlink` namespace and use the recommended labels.

- `namespace.yaml`
- `dynamodb-local.yaml`: Deployment (1 replica) and ClusterIP Service. This is for
  development only; note in your journal what is wrong with running a database
  this way.
- `create-table-job.yaml`: a Job that runs your `scripts/create-table.sh` from lab 05
  in the `amazon/aws-cli` image, with the script mounted from a ConfigMap. Generate
  the ConfigMap from the script file instead of pasting the script into YAML.
- `app-deployment.yaml`: 3 replicas, your image with a **specific tag** (not `latest`),
  environment variables inline for now, container port named `http`.
- `app-service.yaml`: ClusterIP, port 80, targeting the named port `http`.

### 4. Scripts

- `scripts/kind-up.sh`: creates the cluster if it does not exist, builds the image,
  loads it into kind, applies the manifests in the right order, waits for the Job to
  complete and the Deployment to be available. Safe to run twice.
- `scripts/kind-down.sh`: deletes the cluster.

### 5. Explore

Do each of these and write what you observed in the journal:

1. Find which node each app Pod runs on.
2. Find the EndpointSlice for the app Service and match its IPs to the Pods.
3. From a temporary Pod in another namespace, resolve and call the app Service by its
   short name and by its fully qualified name. Which one works and why?
4. Make a visible change (bump `APP_VERSION`), build a new tag, load it, update the
   Deployment and watch the rolling update. Then roll back with `kubectl rollout undo`.
5. Scale to 5 replicas and back to 3 with `kubectl scale`, then explain why `kubectl
   apply` would later revert a manual scale.

## Acceptance checks

```bash
scripts/kind-down.sh && scripts/kind-up.sh              # from nothing to running, one command
kubectl get nodes                                       # 3 Ready
kubectl -n shortlink get deploy,rs,pod,svc,job          # app 3/3, job Complete
kubectl -n shortlink get endpointslices -l kubernetes.io/service-name=<app service>   # 3 endpoints

kubectl -n shortlink port-forward svc/<app service> 8000:80 &
scripts/smoke-test.sh                                   # all PASS
kill %1

kubectl -n default run curl --rm -it --restart=Never --image=curlimages/curl -- \
  curl -s http://<app service>.shortlink.svc.cluster.local/version    # JSON

kubectl -n shortlink delete pod -l app.kubernetes.io/name=shortlink --wait=false
kubectl -n shortlink get pods -w                        # replaced automatically
kubectl -n shortlink rollout history deploy/<app>       # at least 2 revisions
kubectl diff -f k8s/base/                               # no diff: cluster matches Git
```

## Break it

For each one, diagnose using only `kubectl get`, `describe`, `logs`, `events` and
`explain`. Write the exact status or event message you saw.

1. Use an image tag that does not exist.
2. Change the Service selector so it matches no Pods. What does the client see?
3. Set the Service `targetPort` to a wrong port.
4. Set `STORAGE_BACKEND=nope` so the app exits at startup. Use `logs --previous`.
5. Apply the Job before DynamoDB Local is ready. How does `backoffLimit` behave?
6. Delete the DynamoDB Local Pod. What happened to your links? (This is why lab 09
   uses the real service.)
7. Set a `nodeSelector` that matches no node. Find the scheduler's message.

## Self-check questions

1. What is the relationship between a Deployment, a ReplicaSet and a Pod?
2. What does `kubectl apply` store on the object, and how does it decide what to
   change?
3. How does a Service decide which Pods receive traffic?
4. What is the default `imagePullPolicy` for a tag of `latest`, and for any other tag?
5. Walk through what happens, component by component, between `kubectl apply` of a
   Deployment and a container running on a node.
