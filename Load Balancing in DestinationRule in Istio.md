Exactly! Kubernetes Service already provides load balancing between pods. So why does Istio introduce another load balancing mechanism through `DestinationRule`?

The key thing to understand is that **Istio's Envoy proxy can directly select and communicate with the destination pods, bypassing Kubernetes Service ClusterIP load balancing.**

The Kubernetes Service still plays an important role in service discovery.

Let's understand how this works internally.

## 1. Without Istio — Kubernetes native load balancing

Suppose you have two Spring Boot microservices.

- `order-service`
- `payment-service` with three replicas

The Order Service makes the following API call:

```http
GET http://payment-service:8080/payments/123
```

### Architecture

```mermaid
flowchart TD
    A[Order Service Pod] --> B[CoreDNS]
    B -->|Resolves service name| C[ClusterIP 10.96.10.20]
    C --> D[kube-proxy programmed rules]
    D --> E[Payment Pod 1<br/>10.1.1.10]
    D --> F[Payment Pod 2<br/>10.1.1.11]
    D --> G[Payment Pod 3<br/>10.1.1.12]
```

### Internally, what happens?

1. Order Service requests `payment-service:8080`.
2. CoreDNS resolves the service name to its ClusterIP.
3. The application establishes a TCP connection to the ClusterIP.
4. Networking rules configured by `kube-proxy` select a backend pod.
5. The destination IP is translated to the selected pod's IP using DNAT in iptables mode.
6. Traffic reaches the selected Payment Service pod.

Kubernetes maintains the available backend endpoints through EndpointSlices.

Depending on your cluster configuration, Kubernetes service networking may use iptables, nftables, IPVS or an alternative implementation such as eBPF. [Kubernetes](https://kubernetes.io/docs/reference/networking/virtual-ips/?utm_source=chatgpt.com)

### The limitation

Kubernetes Service load balancing generally operates at **Layer 4 (Transport Layer)**.

It understands TCP/UDP connections but doesn't inherently understand individual HTTP requests.

---

## 2. With Istio — Envoy load balancing

Now suppose you enable Istio sidecar injection for both microservices.

Each pod contains two containers.

- Application container
- Envoy sidecar proxy

### Architecture

```mermaid
flowchart TD
    subgraph Order Pod
        A[Spring Boot Application]
        B[Envoy Sidecar]
        A --> B
    end

    C[Istiod Control Plane] -. Endpoint and routing configuration .-> B

    B -->|Direct Pod IP| D
    B -->|Direct Pod IP| F
    B -->|Direct Pod IP| H

    subgraph Payment Pod 1
        D[Envoy Sidecar] --> E[Spring Boot]
    end

    subgraph Payment Pod 2
        F[Envoy Sidecar] --> G[Spring Boot]
    end

    subgraph Payment Pod 3
        H[Envoy Sidecar] --> I[Spring Boot]
    end
```

Notice that the Payment Service ClusterIP is absent from the actual forwarding path between Envoy and the destination pods.

### Internally, what happens?

1. Order Service calls `http://payment-service:8080`.
2. DNS resolves the service name to its ClusterIP.
3. Istio's traffic interception rules redirect the outgoing connection to the local Envoy proxy.
4. Envoy identifies the destination service.
5. Envoy evaluates the routing configuration generated from the VirtualService.
6. Envoy applies the load balancing configuration generated from the DestinationRule.
7. Envoy selects a destination pod from its available endpoints.
8. Envoy establishes or reuses a connection directly to that pod's IP.
9. The destination Envoy receives the traffic and forwards it to the Spring Boot application.

**There is no second round of Kubernetes Service load balancing for that backend request in this standard Istio sidecar flow.**

---

## 3. How does Envoy know the IP addresses of the pods?

This is where **Istiod**, the Istio control plane, comes into the picture.

```mermaid
flowchart TD
    A[Kubernetes API Server]
    B[Services]
    C[EndpointSlices]
    D[VirtualServices]
    E[DestinationRules]

    A --- B
    A --- C
    A --- D
    A --- E

    B --> F[Istiod]
    C --> F
    D --> F
    E --> F

    F -->|xDS configuration| G[Envoy Proxy 1]
    F -->|xDS configuration| H[Envoy Proxy 2]
    F -->|xDS configuration| I[Ingress Gateway Envoy]
```

Istiod watches Kubernetes and Istio resources and distributes configuration to Envoy proxies using **xDS APIs**.

| API | Full form | Responsibility |
|---|---|---|
| LDS | Listener Discovery Service | Which ports and traffic to listen for |
| RDS | Route Discovery Service | Where requests should be routed |
| CDS | Cluster Discovery Service | Upstream destinations and load balancing settings |
| EDS | Endpoint Discovery Service | Available backend pod IPs and ports |
| SDS | Secret Discovery Service | Certificates and secrets |

Envoy receives endpoint information from Istiod and uses it to select the destination endpoint. [istio.io](https://istio.io/latest/docs/ops/diagnostic-tools/proxy-cmd/?utm_source=chatgpt.com)

For example, Envoy might have the following endpoint information in memory.

| Service | Endpoint | Status |
|---|---|---|
| payment-service | 10.1.1.10:8080 | Healthy |
| payment-service | 10.1.1.11:8080 | Healthy |
| payment-service | 10.1.1.12:8080 | Healthy |

If HPA scales the Payment Service from three replicas to five, Istiod receives the endpoint updates and distributes them to Envoy.

**Istiod doesn't participate in every API request.** Envoy makes routing and load balancing decisions locally using its configuration.

---

## 4. Why do we need Istio load balancing when Kubernetes already provides it?

The biggest reason is the difference between **connection-level and request-level load balancing**.

### Kubernetes — Connection-level load balancing

Suppose your Order Service creates one persistent HTTP connection using HTTP Keep-Alive.

It sends 1,000 HTTP requests through that connection.

```mermaid
flowchart TD
    A[Order Service] -->|Single TCP connection| B[Kubernetes Service]
    B -->|1000 requests| C[Payment Pod 1]
    B -. 0 requests .-> D[Payment Pod 2]
    B -. 0 requests .-> E[Payment Pod 3]
```

| Pod | Requests |
|---|---:|
| Payment Pod 1 | 1,000 |
| Payment Pod 2 | 0 |
| Payment Pod 3 | 0 |

This can happen because Kubernetes selects a backend when the TCP connection is established. Subsequent requests on that connection continue reaching the same pod.

This becomes particularly relevant with HTTP/2 and gRPC, where many requests can share a single connection.

### Istio — Request-level load balancing

When Envoy understands the HTTP protocol, it can independently select a backend for each HTTP request.

```mermaid
flowchart TD
    A[Order Service] -->|1000 HTTP requests| B[Envoy Proxy]
    B -->|334 requests| C[Payment Pod 1]
    B -->|333 requests| D[Payment Pod 2]
    B -->|333 requests| E[Payment Pod 3]
```

With `ROUND_ROBIN` and equally weighted healthy endpoints, the distribution could look like this.

| Pod | Requests |
|---|---:|
| Payment Pod 1 | 334 |
| Payment Pod 2 | 333 |
| Payment Pod 3 | 333 |

This is particularly useful for your Spring Boot and gRPC microservice architectures.

For opaque TCP traffic, Istio also operates at the connection level.

---

## 5. Kubernetes vs Istio load balancing

| Feature | Kubernetes Service | Istio Envoy |
|---|---|---|
| Networking layer | L4 | L4 and L7 |
| Load balancing unit | Connection | HTTP request or TCP connection |
| HTTP-aware | No | Yes |
| gRPC-aware | No | Yes |
| Path-based routing | No | Yes |
| Header-based routing | No | Yes |
| Weighted version routing | No | Yes |
| Canary deployment control | Limited | Yes |
| Least-request balancing | No native Service policy | Yes |
| Consistent hashing by HTTP header | No | Yes |
| Circuit breaking | No | Yes |
| Outlier detection | No | Yes |
| HTTP retries | No | Yes |
| Fault injection | No | Yes |

---

## 6. What happens in your original httpbin example?

Suppose you have configured this DestinationRule.

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin
spec:
  host: httpbin

  trafficPolicy:
    loadBalancer:
      simple: LEAST_REQUEST

  subsets:
  - name: v1
    labels:
      version: v1

  - name: v2
    labels:
      version: v2
```

And your VirtualService distributes 90% of traffic to v1 and 10% to v2.

```mermaid
flowchart TD
    A[External Client] --> B[AWS Load Balancer]
    B --> C[Istio Ingress Gateway - Envoy]

    C -->|VirtualService 90%| D[Subset v1]
    C -->|VirtualService 10%| E[Subset v2]

    D --> F[LEAST_REQUEST]
    E --> G[LEAST_REQUEST]

    F --> H[Pod v1-A]
    F --> I[Pod v1-B]
    G --> J[Pod v2-A]
    G --> K[Pod v2-B]
```

Here, the ingress gateway's Envoy proxy performs both routing and backend load balancing.

| Decision | Responsible component |
|---|---|
| Which ingress gateway receives external traffic? | AWS Load Balancer |
| Which microservice receives the request? | VirtualService |
| Which version receives the request? | VirtualService weights |
| Which pods belong to that version? | DestinationRule subsets |
| Which individual pod receives the request? | DestinationRule load balancing policy executed by Envoy |
| How does Envoy discover those pods? | Istiod and Kubernetes EndpointSlices |

---

## 7. Do we still need Kubernetes Service after installing Istio?

**Yes, in a typical Kubernetes-based Istio deployment.**

The Kubernetes Service provides:

- Stable service identity.
- DNS-based service discovery.
- ClusterIP.
- Service port mapping.
- Association with backend endpoints.
- Connectivity for clients outside the mesh.

Istio uses this service discovery information to build its own routing and load balancing configuration.

## 8. Is DestinationRule mandatory for load balancing?

**No.** Envoy already performs load balancing even when you haven't created a DestinationRule.

Creating a DestinationRule allows you to customize that behavior.

```yaml
trafficPolicy:
  loadBalancer:
    simple: ROUND_ROBIN
```

Or:

```yaml
trafficPolicy:
  loadBalancer:
    simple: RANDOM
```

Or:

```yaml
trafficPolicy:
  loadBalancer:
    simple: LEAST_REQUEST
```

## Interview-ready answer

> Kubernetes Service provides Layer 4 load balancing, generally distributing TCP connections across backend pods. Istio introduces Envoy proxies that can perform Layer 7 load balancing at the individual HTTP or gRPC request level. Istiod discovers backend endpoints from Kubernetes and distributes them to Envoy through xDS APIs. Envoy can then directly select a destination pod using the load balancing policy configured in DestinationRule, bypassing the backend Service's ClusterIP load balancing mechanism. This enables advanced traffic management features such as weighted routing, intelligent load balancing, circuit breaking and outlier detection.
