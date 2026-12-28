# CKA Scheduling Study Guide

A focused reference covering the Kubernetes scheduling topics you’ll meet in the CKA exam. Use it to review concepts, commands, and the reasoning behind each mechanism.

---

## Quick Study Map

| Topic | Main idea | Key mechanism |
|-------|-----------|---------------|
| Manual scheduling | Assign a Pod without the scheduler | `spec.nodeName` / Binding |
| Labels & selectors | Organize and select objects | `metadata.labels` / `spec.selector` |
| Taints & tolerations | Node rejects unwanted Pods | Node taint + Pod toleration |
| NodeSelector | Simple exact label match | `spec.nodeSelector` |
| Node affinity | Flexible requirements & preferences | `spec.affinity.nodeAffinity` |
| Resources | Reserve capacity and set ceilings | `resources.requests` / `resources.limits` |
| DaemonSet | One Pod on every eligible node | `kind: DaemonSet` |
| Static Pod | Kubelet-managed local Pod | `staticPodPath` |
| Multiple schedulers | Pick a scheduler per Pod | `spec.schedulerName` |
| Scheduler profiles | Customize phases and plugins | Queue, filter, score, bind plugins |

---

## 1. Scheduling Flow

Kubernetes scheduling is a multi-stage process:

1. **Scheduling queue** – Unscheduled Pods are ordered (priority influences order).
2. **Filtering** – Nodes that cannot run the Pod are removed.
3. **Scoring** – Remaining nodes are ranked.
4. **Binding** – The Pod is assigned to the highest-scoring suitable node.

Anything that makes a Pod unschedulable (missing capacity, taints, affinity rules, etc.) usually shows up in Events or in the Pod status as `Pending`.

**Useful commands**
```bash
kubectl get pods -A -o wide
kubectl describe pod <pod>
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl describe node <node>
```

---

## 2. Manual Scheduling

Normally the default scheduler fills `spec.nodeName`. When you set it yourself, the scheduler is bypassed.

- Create the Pod with `spec.nodeName: <node-name>` already set.
- A Pod that has neither a nodeName nor a working scheduler stays `Pending`.
- Binding objects exist, but for CKA practice you almost always just set `nodeName` in the manifest.

**Check assignment**
```bash
kubectl get pod <name> -o wide
kubectl get pod <name> -o yaml
kubectl describe pod <name>
```

Use Events to confirm why a Pod is still Pending if the node name is wrong or the node is missing.

---

## 3. Labels and Selectors

Labels are key/value pairs under `metadata.labels`. Selectors match those labels.

- Controllers (ReplicaSet, Deployment, DaemonSet, Service, etc.) use a selector to find the Pods they own.
- The selector on a ReplicaSet/Deployment **must** match the labels on the Pod template.
- Object-level labels on the controller itself are for other objects to select the controller; they are separate from the Pod-template labels.
- Annotations hold non-identifying metadata (build info, contact, etc.) and are not used for selection.

**Filtering examples**
```bash
kubectl get pods --show-labels
kubectl get pods -l app=frontend
kubectl get pods -l 'environment=production,tier=frontend'
kubectl get rs,pods -l app=myapp
```

When a controller is not managing the expected Pods, compare its `spec.selector` with the labels on the Pod template.

---

## 4. Taints and Tolerations

Taints are applied to nodes. Tolerations are declared on Pods.

A taint has the form `key=value:effect`.

| Effect | Behavior |
|--------|----------|
| `NoSchedule` | New Pods without a matching toleration are not scheduled |
| `PreferNoSchedule` | Prefer not to schedule, but not a hard rule |
| `NoExecute` | New Pods are blocked **and** existing non-tolerating Pods are evicted |

A toleration only prevents rejection. It does **not** force a Pod onto the tainted node. Control-plane nodes typically carry a taint so regular workloads stay off them.

**Commands**
```bash
kubectl taint nodes node1 app=blue:NoSchedule
kubectl taint nodes node1 app=blue:NoSchedule-   # remove
kubectl describe node node1 | grep -i taint
```

In a Pod (or Pod template):
```yaml
spec:
  tolerations:
  - key: "app"
    operator: "Equal"
    value: "blue"
    effect: "NoSchedule"
```

---

## 5. NodeSelector

The simplest constraint: exact key/value match against node labels.

```bash
kubectl label nodes node1 size=large
```

```yaml
spec:
  nodeSelector:
    size: large
```

Only exact matches are supported. For anything more expressive (operators, multiple terms, preferences), use node affinity.

---

## 6. Node Affinity

Node affinity lives under `spec.affinity.nodeAffinity` and supports richer rules.

- `requiredDuringSchedulingIgnoredDuringExecution` → hard requirement
- `preferredDuringSchedulingIgnoredDuringExecution` → soft preference (weight)

“IgnoredDuringExecution” means that if labels change after the Pod is running, the Pod is **not** evicted.

Operators include `In`, `NotIn`, `Exists`, `DoesNotExist`.

Inside a required rule:
- Multiple `nodeSelectorTerms` are ORed.
- Multiple expressions inside one term are ANDed.

**Inspect and set labels**
```bash
kubectl get nodes --show-labels
kubectl label nodes node1 size=large
```

---

## 7. Taints vs Node Affinity

- **Taints / tolerations** → repel Pods from a node.
- **Node affinity / nodeSelector** → attract a Pod toward certain nodes.

To create a dedicated node pool:

1. Taint the node so ordinary Pods stay away.
2. Add matching tolerations only on the authorized Pods.
3. Optionally add node affinity or nodeSelector so those Pods prefer (or require) the dedicated nodes.

A taint alone does not reserve a node exclusively; the combination is what gives you isolation.

---

## 8. Resource Requests and Limits

- **Request** – minimum amount the scheduler reserves. Used for placement decisions.
- **Limit** – maximum the container is allowed to use at runtime.

If a node does not have enough allocatable capacity for the requests, the Pod stays Pending.

- CPU over limit → throttled.
- Memory over limit → can be OOM-killed.

Set both under each container:
```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

**Inspection**
```bash
kubectl describe pod <name>
kubectl describe node <node>
```

Namespace-level `ResourceQuota` and `LimitRange` objects can also constrain what you can request. If you need to change immutable fields on a running Pod, recreate it (`kubectl replace --force -f ...` or delete + apply).

---

## 9. DaemonSets

A DaemonSet ensures one (or more, with advanced settings) Pod runs on every eligible node. When nodes are added or removed, the DaemonSet controller adjusts automatically.

Typical uses: logging agents, monitoring agents, network plugins, kube-proxy.

- No `replicas` field (count is driven by nodes).
- Manifest is very similar to a Deployment; change `kind: DaemonSet`.
- Placement still respects taints, tolerations, and affinity rules.

```bash
kubectl get daemonsets -A
kubectl get ds -o wide
kubectl describe daemonset <name> -n <namespace>
```

---

## 10. Static Pods

Static Pods are managed directly by the kubelet from a local manifest directory (`staticPodPath` in the kubelet config). They continue to run even if the API server is unavailable.

- The API server shows a **mirror Pod** so you can see status with `kubectl`.
- The real source of truth is the file on the node. Edit or remove that file to change or delete the static Pod.
- Mirror Pods usually have a node-name suffix.
- Do not treat editing the mirror Pod as a permanent change.

**Find the path**
```bash
grep -i staticPodPath /var/lib/kubelet/config.yaml
# or
ps aux | grep kubelet
```

Then look in the configured directory on the node (often something like `/etc/kubernetes/manifests`).

```bash
kubectl get pods -A -o wide
kubectl get pod <mirror-pod> -o yaml
```

---

## 11. Multiple Schedulers

A cluster can run more than one scheduler. Each has a name. Pods select which one to use with:

```yaml
spec:
  schedulerName: my-scheduler
```

Pods that omit `schedulerName` use the default scheduler.

- Events and scheduler logs are the main tools for diagnosing why a Pod was (or was not) scheduled by a particular scheduler.
- Leader election matters if you run multiple replicas of a custom scheduler for high availability.

```bash
kubectl describe pod <name>
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

## 12. Scheduler Profiles

The scheduling cycle exposes extension points that plugins can implement:

- **QueueSort** – order of the scheduling queue
- **Filter** – remove unsuitable nodes
- **Score** / **NormalizeScore** – rank remaining nodes
- Binding-related points: Reserve, Permit, PreBind, Bind, PostBind, Unreserve

A single scheduler process can expose multiple profiles with different plugin configurations. The Pod’s `schedulerName` selects the profile/instance.

Pod priority is expressed with a `PriorityClass`. Higher priority affects queue order.

```bash
kubectl get priorityclass
kubectl create priorityclass <name> --value=<n> --description="..."
```

---

## Command Checklist

```bash
# Nodes & labels
kubectl get nodes --show-labels
kubectl label nodes <node> <key>=<value>
kubectl describe node <node>

# Pods & events
kubectl get pods -A -o wide
kubectl describe pod <pod>
kubectl get events --sort-by=.metadata.creationTimestamp

# Taints
kubectl taint nodes <node> <key>=<value>:<effect>
kubectl taint nodes <node> <key>=<value>:<effect>-

# DaemonSets & priority
kubectl get daemonsets -A
kubectl get priorityclass
```

---

## Exam-Style Review Questions

1. Why does a Pod stay Pending when no scheduler is running?
2. What is the difference between a taint and a toleration?
3. How does `NoExecute` differ from `NoSchedule`?
4. Does a matching toleration guarantee that a Pod lands on the tainted node?
5. When would you choose node affinity over nodeSelector?
6. What is the difference between required and preferred node-affinity rules?
7. How does the scheduler use resource requests?
8. What happens when a container exceeds its CPU limit? Its memory limit?
9. How does a DaemonSet differ from a Deployment in terms of Pod count?
10. How do you identify a static Pod, and where is its real definition?
11. How does `spec.schedulerName` affect scheduling?
12. Briefly describe the queue → filter → score → bind flow.
13. How can you combine taints and affinity to create a dedicated node pool?

---

## Quick Decision Guide

| Goal | Preferred tool |
|------|----------------|
| Exact node label match | `nodeSelector` |
| Complex rules / soft preferences | Node affinity |
| Keep ordinary Pods off a node | Taint + tolerations |
| Dedicated node pool | Taint + toleration + affinity |
| One agent per node | DaemonSet |
| Bypass scheduler entirely | `spec.nodeName` or static Pod |
| Custom scheduling behavior | Custom scheduler / profile + `schedulerName` |

Study the concepts, practice the commands, and always check Events when a Pod refuses to schedule. That combination covers the majority of scheduling questions on the exam.
