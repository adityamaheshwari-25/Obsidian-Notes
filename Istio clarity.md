Let's understand all of these using a **real-world microservices deployment scenario**.

Suppose you have developed a Spring Boot microservice called `httpbin`, and you have deployed two versions of it in Kubernetes.

- **v1** – Existing stable production version.
- **v2** – New version containing additional features.

You don't want to release the new version to everyone immediately. You want to send 90% of traffic to v1 and 10% to v2. This is known as a **Canary Deployment**.

This is where Istio's `VirtualService`, `DestinationRule`, `subsets`, `weight` and `trafficPolicy` come into play.

## 1. Overall architecture

```mermaid
flowchart TD
    A[Client] --> B[Istio Ingress Gateway]
    B --> C[VirtualService]
    C -->|90%| D[httpbin subset v1]
    C -->|10%| E[httpbin subset v2]
    D --> F[ROUND_ROBIN]
    E --> G[RANDOM]
    F --> H[Pod v1-A]
    F --> I[Pod v1-B]
    F --> J[Pod v1-C]
    G --> K[Pod v2-A]
    G --> L[Pod v2-B]

    DR[DestinationRule] -. Defines subsets and policies .-> D
    DR -. Defines subsets and policies .-> E
```

| Component | Responsibility |
|---|---|
| Gateway | Accepts incoming external traffic |
| VirtualService | Decides where traffic should go |
| DestinationRule | Defines destination groups and how traffic is handled |
| Subset | Groups specific pods using labels |
| Weight | Determines how much traffic each destination receives |
| TrafficPolicy | Defines how traffic is handled for a destination |
| LoadBalancer | Determines which individual pod receives a request |

These are logical routing decisions executed by the proxies. VirtualService and DestinationRule are configuration resources, not separate network hops.

---

## 2. What is a Subset?

A **subset is a named group of endpoints belonging to the same service**, usually identified using Kubernetes pod labels.

Suppose you have five pods running.

| Pod | Labels | Version |
|---|---|---|
| httpbin-v1-xyz | `app=httpbin, version=v1` | v1 |
| httpbin-v1-abc | `app=httpbin, version=v1` | v1 |
| httpbin-v1-def | `app=httpbin, version=v1` | v1 |
| httpbin-v2-ghi | `app=httpbin, version=v2` | v2 |
| httpbin-v2-jkl | `app=httpbin, version=v2` | v2 |

All five pods are exposed through a single Kubernetes Service.

### Kubernetes Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: httpbin
spec:
  selector:
    app: httpbin
  ports:
  - name: http
    port: 8000
    targetPort: 8080
```

Notice that the selector only contains `app: httpbin`. Therefore, it selects both versions.

Now, using Istio, we can logically divide these pods into two groups.

### DestinationRule

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin
spec:
  host: httpbin

  subsets:
  - name: v1
    labels:
      version: v1

  - name: v2
    labels:
      version: v2
```

```mermaid
flowchart TD
    A[Kubernetes Service: httpbin]
    A --> B[Subset v1]
    A --> C[Subset v2]
    B --> D[Pod 1]
    B --> E[Pod 2]
    B --> F[Pod 3]
    C --> G[Pod 4]
    C --> H[Pod 5]
```

Whenever Istio encounters `subset: v1`, it knows which pods are eligible to receive the traffic.

Subsets are defined inside a `DestinationRule`. [istio.io](https://istio.io/latest/docs/reference/config/networking/destination-rule/?utm_source=chatgpt.com)

**You don't need to create separate Kubernetes Services for v1 and v2.**

---

## 3. What is Weight?

Weight determines the proportion of traffic sent to each destination.

Let's modify your existing VirtualService.

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin
spec:
  hosts:
  - "httpbin.example.com"

  gateways:
  - httpbin-gateway

  http:
  - match:
    - uri:
        prefix: /status
    - uri:
        prefix: /delay

    route:
    - destination:
        host: httpbin
        subset: v1
        port:
          number: 8000
      weight: 90

    - destination:
        host: httpbin
        subset: v2
        port:
          number: 8000
      weight: 10
```

Suppose 10,000 matching HTTP requests arrive.

| Version | Weight | Expected requests |
|---|---:|---:|
| v1 | 90 | 9,000 |
| v2 | 10 | 1,000 |

The actual distribution may vary slightly because traffic selection is probabilistic.

### How is weight calculated?

\[
Traffic\ Share = \frac{Destination\ Weight}{Total\ Weight}\times100
\]

Weights are relative proportions. Even weights of `9` and `1` represent a 90:10 split. [istio.io](https://istio.io/latest/docs/reference/config/networking/virtual-service/?utm_source=chatgpt.com)

### How companies use this for Canary Deployments

| Deployment stage | v1 | v2 |
|---|---:|---:|
| Initial release | 100% | 0% |
| Canary testing | 95% | 5% |
| Increase exposure | 75% | 25% |
| Monitor performance | 50% | 50% |
| Full rollout | 0% | 100% |
| Rollback if failure occurs | 100% | 0% |

You can integrate this with Argo Rollouts and Prometheus to automate progressive delivery.

**Traffic weight is independent of the number of pod replicas.** Even if v1 has 10 pods and v2 has 2 pods, you can configure a 50:50 traffic split.

---

## 4. VirtualService vs DestinationRule

This is the most important distinction to understand.

| Feature | VirtualService | DestinationRule |
|---|---|---|
| Primary responsibility | Traffic routing | Destination traffic policies |
| Main question | Where should the request go? | How should the request be handled? |
| Path-based routing | Yes | No |
| Header-based routing | Yes | No |
| Traffic splitting | Yes | No |
| Weight configuration | Yes | No |
| Subset definition | No | Yes |
| Subset reference | Yes | Defines them |
| Load balancing algorithm | No | Yes |
| Retries | Yes | No |
| Request timeout | Yes | No |
| Circuit breaking settings | No | Yes |
| Connection pooling | No | Yes |
| Client-side TLS configuration | No | Yes |
| Fault injection | Yes | No |
| Traffic mirroring | Yes | No |

### VirtualService

```yaml
route:
- destination:
    host: httpbin
    subset: v1
  weight: 90

- destination:
    host: httpbin
    subset: v2
  weight: 10
```

It decides which version receives the request.

### DestinationRule

```yaml
spec:
  host: httpbin
  trafficPolicy:
    loadBalancer:
      simple: ROUND_ROBIN

  subsets:
  - name: v1
    labels:
      version: v1

  - name: v2
    labels:
      version: v2
```

It defines what v1 and v2 mean and how requests are distributed among their pods.

DestinationRule policies logically apply after the routing decision. [istio.io](https://istio.io/latest/docs/reference/config/networking/destination-rule/?utm_source=chatgpt.com)

---

## 5. What is TrafficPolicy in DestinationRule?

`trafficPolicy` defines how Istio manages traffic going to a particular destination.

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin
spec:
  host: httpbin

  trafficPolicy:
    loadBalancer:
      simple: ROUND_ROBIN

    connectionPool:
      tcp:
        maxConnections: 100

    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s

    tls:
      mode: ISTIO_MUTUAL
```

### Major TrafficPolicy configurations

| Configuration | Purpose |
|---|---|
| `loadBalancer` | Selects the pod that receives a request |
| `connectionPool` | Controls connections, pending requests and concurrency |
| `outlierDetection` | Temporarily removes unhealthy endpoints from load balancing |
| `tls` | Configures TLS and mutual TLS for outgoing connections |
| `portLevelSettings` | Applies policies to specific service ports |

`RANDOM`, `ROUND_ROBIN` and `LEAST_REQUEST` are specifically **load balancing algorithms inside TrafficPolicy**.

---

## 6. Types of load balancing algorithms

Assume you have three replicas of your Spring Boot microservice.

- Pod A
- Pod B
- Pod C

### 6.1 ROUND_ROBIN

Requests are distributed in rotation among healthy pods of equal weight.

```yaml
trafficPolicy:
  loadBalancer:
    simple: ROUND_ROBIN
```

| Request | Destination |
|---|---|
| Request 1 | Pod A |
| Request 2 | Pod B |
| Request 3 | Pod C |
| Request 4 | Pod A |
| Request 5 | Pod B |
| Request 6 | Pod C |

**Problem:** What happens if Pod A is already processing several expensive requests?

Round robin can continue sending requests to Pod A without considering its current workload.

**Use case:** Stateless microservices with similar request processing times and pod capacities.

---

### 6.2 RANDOM

Selects a random healthy pod for each load balancing decision.

```yaml
trafficPolicy:
  loadBalancer:
    simple: RANDOM
```

| Request | Possible destination |
|---|---|
| Request 1 | Pod B |
| Request 2 | Pod B |
| Request 3 | Pod A |
| Request 4 | Pod C |
| Request 5 | Pod A |
| Request 6 | Pod B |

The same pod can receive multiple consecutive requests.

**Use case:** Simple traffic distribution across a large number of similar replicas.

---

### 6.3 LEAST_REQUEST

Favors pods with fewer active requests.

```yaml
trafficPolicy:
  loadBalancer:
    simple: LEAST_REQUEST
```

Suppose the current workload is as follows.

| Pod | Active requests |
|---|---:|
| Pod A | 100 |
| Pod B | 5 |
| Pod C | 45 |

Pod B is favored because it has fewer outstanding requests.

The algorithm typically samples healthy endpoints and chooses the less busy one, so it doesn't guarantee that the globally least busy pod is selected every time.

**Use cases**

- Payment services
- Order processing services
- Spring Boot REST APIs
- Services with varying response times
- Database-intensive microservices

Istio recommends `LEAST_REQUEST` over `ROUND_ROBIN` for most scenarios. [istio.io](https://istio.io/latest/docs/reference/config/networking/destination-rule/?utm_source=chatgpt.com)

---

### 6.4 PASSTHROUGH

Forwards the connection to the original destination IP address requested by the caller without performing load balancing.

```yaml
trafficPolicy:
  loadBalancer:
    simple: PASSTHROUGH
```

This is meant for advanced networking scenarios where the original destination must be preserved.

---

### 6.5 LEAST_CONN

```yaml
trafficPolicy:
  loadBalancer:
    simple: LEAST_CONN
```

This option is **deprecated** in Istio. Use `LEAST_REQUEST` instead. [istio.io](https://istio.io/latest/docs/reference/config/networking/destination-rule/?utm_source=chatgpt.com)

---

### 6.6 Consistent Hashing

Remember the consistent hashing concept you learned while designing a distributed cache? The underlying idea is similar here.

You can make requests containing the same identifier preferentially reach the same pod.

```yaml
trafficPolicy:
  loadBalancer:
    consistentHash:
      httpHeaderName: x-user-id
```

| Request | User ID | Destination |
|---|---|---|
| Request 1 | 101 | Pod A |
| Request 2 | 102 | Pod B |
| Request 3 | 101 | Pod A |
| Request 4 | 103 | Pod C |
| Request 5 | 102 | Pod B |

This provides **soft session affinity**. Pod additions and removals can change the mapping.

Istio supports hashing based on inputs including:

- HTTP headers
- HTTP cookies
- Source IP addresses
- HTTP query parameters

It also supports Ring Hash and Maglev algorithms.

**Use cases**

- Session affinity
- Pod-local caching
- User-specific request routing

`consistentHash` is a separate load balancer configuration option alongside `simple`.

---

## 7. Load balancing algorithms comparison

| Algorithm | Selection strategy | Considers active requests? |
|---|---|---|
| `ROUND_ROBIN` | Rotation | No |
| `RANDOM` | Random selection | No |
| `LEAST_REQUEST` | Favors less busy pods | Yes |
| `PASSTHROUGH` | Original destination IP | No |
| `LEAST_CONN` | Deprecated | — |
| `consistentHash` | Hash-based affinity | No |

---

## 8. Can different subsets have different TrafficPolicies?

**Yes.** This is one of the useful features of DestinationRule.

You can configure different load balancing algorithms for different versions of the same microservice.

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin
spec:
  host: httpbin

  # Service-level policy
  trafficPolicy:
    loadBalancer:
      simple: LEAST_REQUEST

  subsets:
  - name: v1
    labels:
      version: v1

    trafficPolicy:
      loadBalancer:
        simple: ROUND_ROBIN

  - name: v2
    labels:
      version: v2

    trafficPolicy:
      loadBalancer:
        simple: RANDOM
```

| Destination | Load balancing policy |
|---|---|
| httpbin without a subset | LEAST_REQUEST |
| httpbin v1 | ROUND_ROBIN |
| httpbin v2 | RANDOM |

A subset can override the corresponding service-level traffic policy.

---

## 9. How everything works together

Imagine 1,000 requests arrive at:

```http
GET http://httpbin.example.com/status/200
```

Using the VirtualService and DestinationRule we created above, the expected distribution looks like this.

```mermaid
flowchart TD
    A[1000 HTTP Requests] --> B[Ingress Gateway]
    B --> C[VirtualService]
    C -->|90%| D[Subset v1 - 900 requests]
    C -->|10%| E[Subset v2 - 100 requests]

    D --> F[ROUND_ROBIN]
    E --> G[RANDOM]

    F --> H[Pod A - 300]
    F --> I[Pod B - 300]
    F --> J[Pod C - 300]

    G --> K[Pod D - 47]
    G --> L[Pod E - 53]
```

These numbers illustrate one possible distribution.

### Request processing step by step

1. The ingress gateway receives the request.
2. VirtualService matches the hostname and `/status` URI prefix.
3. The weighted routing rule selects either v1 or v2.
4. DestinationRule subset labels determine the eligible pods.
5. The configured load balancing algorithm selects an individual pod.
6. The proxy forwards the request to that pod.
7. The microservice processes the request and returns the response.

## 10. What about your original YAML?

Your original configuration contains only:

```yaml
route:
- destination:
    port:
      number: 8000
    host: httpbin
```

Since you haven't specified any subset or weight:

- All matching traffic goes to `httpbin`.
- All eligible service endpoints can receive traffic.
- No version-based traffic splitting is configured.
- Istio uses its applicable default load balancing behavior unless another policy overrides it.
- An explicit DestinationRule is optional for this basic routing scenario.

## Interview takeaway

Remember these five lines.

- **VirtualService** — Where should traffic go?
- **DestinationRule** — How should traffic be handled at the destination?
- **Subset** — Which group of pods is eligible?
- **Weight** — How much traffic should each group receive?
- **LoadBalancer** — Which individual pod should receive the request?

**Weight distributes traffic between destinations, while the load balancing algorithm distributes traffic among the pods within a selected destination.**
