# Kubernetes (`kubectl`) Command Study Guide

A simple, reusable reference covering core `kubectl` commands, common mistakes, modern DevOps habits, and interview questions.

---

## 1. `kubectl create deployment <name> --image=<image-name>:<tag>`

- **What it does:** Creates a Deployment that starts and manages your application containers.
- **Why it helps a DevOps engineer:** It is the fastest way to launch a quick test app inside a cluster without writing a YAML file first.
- **Modern DevOps habit:** In real production work, engineers usually avoid running `create` commands manually. They store YAML files in Git and deploy with **Helm** or **Argo CD** (GitOps). Always pin a specific version tag (like `v1.2.0`) instead of `latest` so updates do not break your app unexpectedly.
- **Interview Q:** *Why use a Deployment instead of creating a Pod directly?*
  **Answer:** A Deployment automatically replaces crashed Pods, lets you scale to multiple copies (replicas), and supports zero-downtime rolling updates. A single Pod cannot do this on its own.

---

## 2. `kubectl get pods` *(Shortcut: `kubectl get po`)*

- **What it does:** Lists all Pods in the current namespace along with their readiness, status, restart count, and age.
- **Why it helps a DevOps engineer:** This is usually the first command you run to check if workloads are healthy (`Running`) or stuck (`Pending`, `CrashLoopBackOff`, `ImagePullBackOff`).
- **Useful flags:**
  - `-o wide`: Shows the worker node name and internal Pod IP.
  - `-w`: Watches for status changes live.
  - `-n <namespace>`: Checks Pods in a specific namespace.

---

## 3. `kubectl get deployments` *(Shortcut: `kubectl get deploy`)*

- **What it does:** Lists all Deployments and shows whether the desired number of copies are running and available (`READY`).
- **Common mistake to avoid:** Spelling mistakes like `depolyment` or `depolyments` return `the server doesn't have a resource type`. Using the short form `deploy` avoids typos and saves time.
- **Why it helps a DevOps engineer:** Gives a high-level view of application health and rollout progress after an update.

---

## 4. `kubectl get services` *(Shortcut: `kubectl get svc`)*

- **What it does:** Lists all Services, their type (`ClusterIP`, `NodePort`, `LoadBalancer`), cluster IP, external IP, and exposed ports.
- **Why it helps a DevOps engineer:** Pod IPs change every time a Pod is recreated. A Service gives your app a stable IP and DNS name so traffic always reaches healthy Pods.
- **Modern DevOps habit:** Teams commonly pair Services with an **Ingress Controller** or the newer **Gateway API** to route external HTTP/HTTPS traffic cleanly.

---

## 5. `kubectl get nodes` *(Shortcut: `kubectl get no`)*

- **What it does:** Lists all control-plane and worker nodes in the cluster, showing their status (`Ready` / `NotReady`), role, age, and Kubernetes version.
- **Why it helps a DevOps engineer:** When Pods stay `Pending`, this command helps you verify whether your cluster servers are healthy and online.

---

## 6. `kubectl describe pod <pod-name>` *(or `kubectl describe pods`)*

- **What it does:** Displays full configuration details for a Pod—including its node, IP, container state, labels, volumes, resource requests/limits, QoS class, and the **Events** timeline.
- **Why it helps a DevOps engineer:** This is the main troubleshooting command when a Pod fails to start or schedule. The **Events** section usually tells you the exact cause (bad image name, missing secret, insufficient memory, etc.).
- **Modern DevOps habit:** Always configure CPU and memory `requests` and `limits` in production so Pods do not run in the lowest-priority `BestEffort` QoS class.

---

## 7. `kubectl logs <pod-name>`

- **What it does:** Prints the standard output (`stdout` / `stderr`) logs from the application running inside a container.
- **Common mistake to avoid:** Do **not** run `kubectl get logs`. Logs are not a Kubernetes resource type, so `get` does not work on them—always use `kubectl logs <pod-name>`.
- **Useful flags:**
  - `-f`: Streams live logs in real time.
  - `--previous`: Shows logs from a container that crashed before restarting.
  - `-c <container-name>`: Targets one container when a Pod has multiple containers.
- **Modern DevOps habit:** In production, teams ship logs to a central platform (like **Grafana Loki**, **ELK**, or **Datadog**) so logs are preserved even after Pods are deleted.

---

## 8. `kubectl delete <resource> <name>`

- **What it does:** Deletes a Kubernetes resource (like a Pod, Deployment, Service, or Namespace) from the cluster.
- **Common examples:**
  - `kubectl delete pod <pod-name>`
  - `kubectl delete deploy <name>`
  - `kubectl delete svc <name>`
  - `kubectl delete -f <file>.yaml` *(deletes everything defined inside that YAML file)*
- **Common mistake to avoid:** If you delete a **Pod** that belongs to a **Deployment**, Kubernetes will immediately create a new Pod to replace it. To stop the app completely, delete the **Deployment** instead.
- **Why it helps a DevOps engineer:** Helps clean up old test apps, remove broken resources, or force a Pod to restart fresh.
- **Modern DevOps habit:** Be very careful running `kubectl delete` in production—always double-check your active cluster context and namespace (`-n <namespace>`) first. In GitOps teams, you delete the YAML file from Git instead of deleting manually.

---

## 9. `kubectl edit <resource> <name>`

- **What it does:** Opens the live YAML configuration of a running resource directly in your terminal editor (`vi`/`nano`). When you save and close the file, Kubernetes applies your change immediately.
- **Common examples:**
  - `kubectl edit deploy <name>`
  - `kubectl edit svc <name>`
  - `kubectl edit configmap <name>`
- **Why it helps a DevOps engineer:** Very fast for quick debugging, testing a small change in a dev cluster, or checking the exact live configuration that Kubernetes is running right now.
- **Common mistake to avoid:** It only edits the **live cluster**, not your local YAML file or Git repo. The next time someone deploys from Git or runs `kubectl apply`, your manual edit can be overwritten (**configuration drift**).

---

## 10. Using Manifest Files (`kubectl apply -f <file>.yaml`)

- **What it does:** Creates or updates resources using a saved YAML configuration file. This is called the **declarative approach** (you describe the final state you want, and Kubernetes makes it happen).
- **Common examples:**
  - `kubectl apply -f <file>.yaml` *(create or update one file)*
  - `kubectl apply -f <folder>/` *(apply all YAML files in a folder)*
  - `kubectl diff -f <file>.yaml` *(preview what will change before applying)*
- **Main use cases:**
  - Deploying real applications to dev, staging, and production clusters.
  - Managing multiple resources together (Deployment, Service, ConfigMap, Secret) cleanly.
  - Storing infrastructure config in Git for CI/CD and GitOps pipelines.

---

## Manifest File (`apply -f`) vs. `kubectl edit`

| Feature | Manifest File (`kubectl apply -f`) | Live Edit (`kubectl edit`) |
| :--- | :--- | :--- |
| **Approach** | Declarative (saved in files) | Imperative (edited live in cluster) |
| **History & Tracking** | Full history in Git (who changed what & when) | No history or audit trail |
| **Easy Rollback** | Just revert the Git commit and re-apply | Hard to undo if you forget old values |
| **Team Collaboration** | Safe—teams can review changes via Pull Request | Risky—other teammates cannot see your change |
| **Reusability** | Easy to reuse across Dev, Staging, and Prod | One-time change on a single cluster only |
| **Best Used For** | **Production**, real projects, and CI/CD | Quick **dev/lab testing** and emergency debugging |

- **Interview Q:** *Why do DevOps engineers prefer manifest files with `kubectl apply -f` over `kubectl edit`?*
  **Answer:** Manifest files can be stored in Git for version control, code reviews, easy rollbacks, and automation across environments. `kubectl edit` changes only the live cluster directly, which causes configuration drift and gets overwritten the next time the pipeline deploys.

---

## Quick Shortcut Cheat Sheet

| Full Command | Short Form | Purpose |
| :--- | :--- | :--- |
| `kubectl get pods` | `kubectl get po` | Check running containers |
| `kubectl get deployments` | `kubectl get deploy` | Check replica counts & updates |
| `kubectl get services` | `kubectl get svc` | Check stable network endpoints |
| `kubectl get nodes` | `kubectl get no` | Check cluster server health |

---

## Standard 3-Step Debugging Workflow

When an interviewer asks, *"How do you debug a failing app in Kubernetes?"*

1. **`kubectl get pods`** — Check the Pod status (`Pending`, `CrashLoopBackOff`, `ImagePullBackOff`, etc.).
2. **`kubectl describe pod <pod-name>`** — Read the **Events** section at the bottom to find why Kubernetes failed to schedule or start it.
3. **`kubectl logs <pod-name>`** — Read the application's own error logs (use `--previous` if it keeps restarting).
