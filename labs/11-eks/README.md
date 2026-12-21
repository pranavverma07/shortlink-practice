# Lab 11: Amazon EKS

## Goal

Run the application on an EKS cluster built with Terraform, with Pods getting
DynamoDB permissions through EKS Pod Identity (no Secrets, no keys), a public load
balancer, autoscaling, and automatic deployment from GitHub Actions with a smoke test
and rollback.

## Cost warning

This lab costs money for every hour the cluster exists. The main items are the EKS
control plane, the worker nodes, the NAT gateway and the load balancer. Read
[EKS pricing](https://aws.amazon.com/eks/pricing/),
[EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/) and
[VPC pricing](https://aws.amazon.com/vpc/pricing/) for your region and write the
hourly estimate in your journal **before** you create anything.

Plan the lab as two or three focused sessions. Create the cluster at the start of a
session and destroy it at the end with your teardown script. Use a single NAT gateway
for dev and record what that trades away. Check the Billing console
the next day.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| EKS | [What is Amazon EKS?](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) | Control plane vs data plane responsibilities |
| Versions | [Kubernetes versions on EKS](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) | Standard vs extended support, and the price difference |
| VPC for EKS | [Amazon EKS networking requirements](https://docs.aws.amazon.com/eks/latest/userguide/network-reqs.html) and [Subnet tags for load balancers](https://docs.aws.amazon.com/eks/latest/userguide/network-load-balancing.html) | Public vs private subnets, the tags load balancers need |
| VPC module | [terraform-aws-modules/vpc](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest) | Inputs for AZs, subnets, NAT gateways, subnet tags |
| EKS module | [terraform-aws-modules/eks](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest) | Cluster version, managed node groups, add-ons, access entries; read the upgrade notes for the major version you pin |
| EKS resources | [aws_eks_pod_identity_association](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_pod_identity_association), [aws_eks_access_entry](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_access_entry), [aws_eks_access_policy_association](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_access_policy_association), [aws_eks_addon](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_addon) | You will write these yourself instead of using module shortcuts |
| Module sources | [Module sources](https://developer.hashicorp.com/terraform/language/modules/configuration) and [Version constraints](https://developer.hashicorp.com/terraform/language/expressions/version-constraints) | Pinning a registry module version |
| Node groups | [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) | Instance types, scaling, updates |
| Add-ons | [Amazon EKS add-ons](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html) | VPC CNI, CoreDNS, kube-proxy, Pod Identity Agent |
| Cluster access | [Access entries](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html) and [Access policies](https://docs.aws.amazon.com/eks/latest/userguide/access-policies.html) | Mapping IAM principals to Kubernetes permissions, namespace-scoped policies |
| Pod Identity | [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html), [Set up the agent](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-agent-setup.html), [Create the role](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-role.html), [Assign the role](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html) | Trust policy principal, associations by namespace and service account |
| Load balancing | [Network load balancing on EKS](https://docs.aws.amazon.com/eks/latest/userguide/network-load-balancing.html) | What creates the load balancer for a `LoadBalancer` Service |
| Metrics | [Metrics server on EKS](https://docs.aws.amazon.com/eks/latest/userguide/metrics-server.html) | Installing it for the HPA |
| kubeconfig | [aws eks update-kubeconfig](https://docs.aws.amazon.com/cli/latest/reference/eks/update-kubeconfig.html) | `--role-arn`, `--alias` |
| Best practices | [EKS Best Practices Guide](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html) | Security and reliability sections |
| Kustomize images | [images field](https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/images/) | Setting an image by digest |
| Optional | [AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html) | ALB Ingress, target type `ip` |

## Tasks

### 1. Cluster as code: `infra/live/dev/eks/`

A new Terraform layer with its own state. Use the community VPC and EKS modules from
the Terraform Registry, each pinned to an exact version. Read each module's inputs
page and set every value deliberately rather than relying on defaults you have not
read.

- **VPC**: at least two Availability Zones, public and private subnets, a single NAT
  gateway, and the subnet tags that let Kubernetes place load balancers.
- **Cluster**: a pinned Kubernetes version that is in **standard** support, access
  entries authentication mode (API), and your SSO role as cluster admin.
- **Nodes**: one managed node group in the private subnets, two small nodes, maximum
  three.
- **Add-ons**: VPC CNI, CoreDNS, kube-proxy and the Pod Identity Agent.
- Run `plan` and read the full list of resources it will create. Note which of them
  cost money.

Stretch: replace the VPC module with your own VPC resources and compare the effort.

### 2. IAM for Pods and for deployments

Write these as plain Terraform resources (not module shortcuts) so you see every
piece:

- **App Pod role** `shortlink-<env>-app-pod`: trusted by the EKS Pod Identity service
  principal, with the `shortlink-<env>-app` managed policy from lab 09 attached.
- **Deploy role** `shortlink-<env>-github-deploy` in the `ci` layer: assumable from the
  `dev` environment only, allowed to describe this one cluster and nothing else in AWS.

Then, in the `eks` layer:

- A Pod Identity association for the app's namespace and service account.
- An access entry for the deploy role with a Kubernetes access policy scoped to the
  `shortlink` namespace only. It must not be able to read Secrets in other namespaces
  or change cluster-wide objects.

Decide which layer the app Pod role lives in. Neither role belongs in the `eks` layer:
both must survive a cluster teardown so that CI configuration does not change every
session. Record your reasoning.

### 3. Overlay: `k8s/overlays/eks/`

- Namespace with Pod Security `restricted` enforced.
- Config: `STORAGE_BACKEND=dynamodb`, the real table name and region, `BASE_URL` set
  to the load balancer address (decide how to handle the chicken-and-egg problem and
  record it in an ADR in lab 13).
- **No** DynamoDB Local, **no** table Job, **no** credentials Secret.
- The image from ECR referenced **by digest**.
- A `LoadBalancer` Service for public access. Restrict which source IPs may reach it
  to your own IP.
- HPA and PDB from the base, with replica counts suitable for two nodes.

### 4. Deploy from CI

Add a `deploy` job to `release.yml`, after `verify`, in the `dev` environment:

1. Assume the deploy role with OIDC.
2. Write a kubeconfig for the cluster.
3. Set the image in the EKS overlay to the digest from the `publish` job.
4. Apply the overlay, then wait for the rollout with a timeout.
5. Run `scripts/smoke-test.sh` against the load balancer address.
6. If the rollout or the smoke test fails, roll back the Deployment and fail the job.

The cluster may not exist when the workflow runs (because you deleted it to save
money). The job must detect this and skip deployment with a clear message instead of
failing.

### 5. Teardown: `scripts/eks-down.sh`

Delete in the right order so nothing is left behind or stuck: Kubernetes objects that
create AWS resources first (find out why `terraform destroy` alone can leave a load
balancer behind and fail to delete the VPC), then `terraform destroy` on the `eks`
layer, then the `foundation` layer if you are done for the day.
At the end, the script checks for remaining load balancers, NAT gateways and Elastic
IPs tagged for this project and prints them.

## Acceptance checks

```bash
scripts/tf.sh infra/live/dev/eks check
scripts/tf.sh infra/live/dev/eks plan && scripts/tf.sh infra/live/dev/eks apply
aws eks update-kubeconfig --name <cluster> --alias dev
kubectl get nodes -o wide                                # 2 Ready nodes, different AZs

# after the first CI deploy:
kubectl -n shortlink get deploy,pod,svc,hpa,pdb
kubectl -n shortlink exec <pod> -- env | grep AWS_       # Pod Identity variables present, no access keys
kubectl -n shortlink get secrets                         # no AWS credentials Secret
LB=$(kubectl -n shortlink get svc <svc> -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
scripts/smoke-test.sh -u "http://$LB"                    # all PASS
curl -s "http://$LB/version" | jq .commit                # matches the merge commit

# deploy role is limited:
aws eks update-kubeconfig --name <cluster> --role-arn <deploy role> --alias deploy
kubectl --context deploy -n kube-system get secrets      # Forbidden
kubectl --context deploy get nodes                       # Forbidden (cluster-scoped)

# resilience:
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data   # service stays up
kubectl uncordon <node>

scripts/eks-down.sh                                      # nothing billable remains
```

Also: merge a change that breaks the app's startup. The deploy job must roll back,
fail, and leave the previous version serving traffic.

## Break it

1. Remove the Pod Identity association and restart the Pods. What does the app log,
   and what does `/readyz` return?
2. Change the association to a different service account name.
3. Deploy with an image digest that does not exist in ECR.
4. Delete the cluster without deleting the `LoadBalancer` Service first. Check the EC2
   console for what remains. Clean it up by hand and note what you had to delete.
5. Make the deploy job apply a manifest into the `default` namespace. Read the
   authorization error and identify which access policy scope blocked it.

Keep the source IP restriction in place for the whole lab. A public URL shortener
can be abused to disguise phishing links.

## Self-check questions

1. Which credential provider in the boto3 chain is used inside the Pod, and which
   environment variables make it work?
2. What is the difference between EKS Pod Identity and IAM Roles for Service Accounts
   (IRSA)? When would you still choose IRSA?
3. What is the difference between an IAM policy on the deploy role and a Kubernetes
   access policy on its access entry? Which one controls `kubectl get pods`?
4. Why does a cluster need a NAT gateway when nodes are in private subnets?
5. What happens to running Pods if the EKS control plane is briefly unavailable?
