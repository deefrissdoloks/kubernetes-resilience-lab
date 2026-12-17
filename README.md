<div align="center">

![Kubernetes Resilience Lab](assets/header.svg)

**Breaking things on purpose to see how Kubernetes recovers.**

`Kubernetes` `kubectl` `HPA` `Self-healing`

[Portfolio](https://deefrissdoloks.github.io/defris-dolokaribu-portfolio/) · [GitHub](https://github.com/deefrissdoloks) · [Email](mailto:defrisdoloksaribu@gmail.com)

</div>

---

## At a glance

| | |
|---|---|
| **Type** | DevOps / Orchestration |
| **Status** | Completed |
| **Author** | Defris Doloksaribu, D3 Computer Technology, Institut Teknologi Del |

## Why this project

Knowing that Kubernetes restarts failed pods is not the same as seeing it happen. This lab runs controlled experiments on scaling and failure, then records what changed.

## Features

- Autoscaling experiments with the Horizontal Pod Autoscaler (HPA)
- Failure injection: deleting pods and watching replacements
- Observing rollout and recovery with kubectl
- Notes on what the cluster did and why

## Tech stack

| Area | Technology |
|---|---|
| Orchestration | Kubernetes |
| CLI | kubectl |
| Scaling | Horizontal Pod Autoscaler |

## How it works

```mermaid
flowchart TD
  H[HPA] -. adjusts replicas .-> D[Deployment]
  D --> P1[Pod]
  D --> P2[Pod]
  D --> P3[Pod new]
  K[kubectl delete pod] -->|simulated failure| P1
```

## Key concepts

**Deployment**: keeps a desired number of identical pods running.

**HPA**: changes the number of replicas based on metrics such as CPU.

**Self-healing**: the control loop replaces pods that fail or disappear.

## Getting started

```bash
git clone https://github.com/deefrissdoloks/kubernetes-resilience-lab.git
cd kubernetes-resilience-lab
kubectl apply -f .
kubectl get pods -w
kubectl get hpa
```

## What I learned

How a Deployment reconciles the desired state, and how scaling thresholds affect response time.

## Roadmap / to-do

- [ ] Cluster used (minikube, kind, k3s, or cloud)
- [ ] Each experiment with commands and observed output
- [ ] Before/after pod counts from the HPA test
- [ ] Metrics server setup, required for HPA

<!-- Screenshots: put images in docs/ and uncomment
![Screenshot](docs/screenshot.png)
-->

## License

<!-- Add a LICENSE file (MIT is common for portfolio projects) -->

---

<div align="center">

Built by **Defris Doloksaribu** · Feedback and collaboration welcome

</div>
