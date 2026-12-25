# Microservice Project

Deploy the demo storefront to an existing Amazon EKS test cluster. The [Kubernetes manifest](deployment-service.yml) runs the frontend, backend services, Redis, and a Locust load generator. Kubernetes pulls the container images listed in the manifest, so you can deploy directly from `main` without building the service branches.

## 1. Connect to your EKS cluster

You need the AWS CLI, `kubectl`, and an EKS cluster with ready worker nodes. Your AWS identity needs access to the cluster and permission to manage Deployments and Services in the `webapps` namespace. If you still need to provision a cluster, the `Infra-Steps` branch contains the project's original setup notes. Run `git show origin/Infra-Steps:setup-infra.md` to read them.

Run the following commands from the repository root. Replace `your-test-cluster` with your EKS cluster name and adjust the AWS region if needed.

```bash
export AWS_REGION=ap-south-1
export EKS_CLUSTER=your-test-cluster
export KUBE_CONTEXT=microservice-test
export NAMESPACE=webapps

aws sts get-caller-identity
aws eks update-kubeconfig --region "$AWS_REGION" --name "$EKS_CLUSTER" --alias "$KUBE_CONTEXT"
kubectl --context "$KUBE_CONTEXT" get nodes
```

Confirm that the AWS account is the one you intend to use and that the worker nodes show `Ready`. Check whether the namespace exists.

```bash
kubectl --context "$KUBE_CONTEXT" get namespace "$NAMESPACE"
```

If Kubernetes returns `NotFound`, create it. If it returns `Forbidden`, ask your cluster administrator to confirm or create the namespace and grant you deployment access.

```bash
kubectl --context "$KUBE_CONTEXT" create namespace "$NAMESPACE"
```

## 2. Validate and deploy

The manifest includes a `LoadBalancer` Service named `frontend-external`. Applying it on EKS can provision an AWS load balancer, which can incur charges and may expose the demo publicly depending on your cluster configuration. The Locust deployment also starts generating traffic against the storefront automatically.

```bash
kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE" apply --dry-run=server -f deployment-service.yml
```

If the dry run succeeds, apply the manifest.

```bash
kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE" apply -f deployment-service.yml
```

Wait for the project deployments to roll out. If a rollout fails, use the troubleshooting commands below before continuing.

```bash
(
  for service in emailservice checkoutservice recommendationservice frontend paymentservice \
    productcatalogservice cartservice loadgenerator currencyservice shippingservice redis-cart adservice; do
    kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE" rollout status "deployment/$service" --timeout=5m || exit 1
  done
)
kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE" get pods,svc
```

## 3. Smoke-test the storefront

Forward the frontend Service to your machine and keep the terminal open while testing.

```bash
kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE" port-forward svc/frontend 8080:80
```

Open `http://127.0.0.1:8080` in your browser. Open a product, add it to the cart, confirm that the cart shows the item, and complete checkout with test data. Verify that the order confirmation page appears. Use fictitious contact and payment details for this demo. Press `Ctrl+C` in the port-forward terminal when finished.

To check access through the AWS load balancer, run the command below and open the hostname or IP shown under `EXTERNAL-IP` over HTTP. Port forwarding works independently of the load balancer.

```bash
kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE" get svc frontend-external
```

## Troubleshooting

Start with pod status and recent events.

```bash
kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE" get pods
kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE" get events --sort-by=.lastTimestamp
```

Use the failing pod name from `get pods` in these commands.

```bash
kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE" describe pod POD_NAME
kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE" logs POD_NAME
```

- `ImagePullBackOff` or `ErrImagePull` means you should check the image name and tag, registry access, and whether the image supports your worker node architecture. Run `kubectl --context "$KUBE_CONTEXT" get nodes -L kubernetes.io/arch` to see the node architectures.
- `CrashLoopBackOff` means the container keeps exiting or restarting. Run the `logs` command again with `--previous` to inspect the last failed container.
- `Pending` pods can indicate scheduling or capacity problems. Check the `Events` section from `describe pod`.
- A persistent `<pending>` value for `frontend-external` means you should inspect `kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE" describe svc frontend-external` for load balancer provisioning events.

## Deploy through Jenkins

The [Jenkinsfile](Jenkinsfile) on `main` applies the same manifest. For this route, the Jenkins agent needs `kubectl` and the Jenkins controller needs the Kubernetes CLI plugin. Create the `webapps` namespace before running the pipeline. Configure the Jenkins credential with ID `k8-token` for a Kubernetes identity authorized to deploy into that namespace, and update the hard-coded EKS API endpoint and cluster settings in both stages to match your cluster.

The Jenkins verification stage lists Services. After a successful Jenkins build, run the rollout and storefront checks above to confirm the application works.

## Remove the test deployment

In your test namespace, the following command removes the resources defined in the manifest, including the Service that requested the AWS load balancer. It also removes the demo cart data stored by Redis. Check in AWS that the load balancer has been removed before leaving the test environment idle.

```bash
kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE" delete -f deployment-service.yml --ignore-not-found
```
