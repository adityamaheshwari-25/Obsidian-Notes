So its basically how you manage your networking, logging and all those stuff that are repeated in all the microservices...are basically embedded into something called as proxy and they communicate to the Control Plane as well....and this approach is called as Service mesh.

It is a dedicated and configurable infrastructure layer that
handles the communication between services without
having to change the code in a microservice architecture.

Service mesh are responsible for networking, logging, security and related stuff...

So there are open source solutions to it, you don't have to create your own service mesh, you can create though, some open source solution is Like the Istio only....

This Proxy(service mesh) works under the data plane.

<img width="1776" height="898" alt="image" src="https://github.com/user-attachments/assets/d730b821-fe5c-4c93-852b-c7ee36e563ec" />

---

Istio actually extends Kubernetes, so you can see CRDs here.

Istio, Kaili, AWS EKS, 

Kaili is basically used for visualizing service mesh, that's it.

---

Istio uses Envoy as it sidecar-proxy.

A service mesh is ==a dedicated infrastructure layer that manages, secures, and monitors how services talk to each other in a distributed application==—without forcing you to bake that networking logic into your app code.

## Location

- Data plane: Proxy instances (often sidecars running alongside each service instance or pod) sit right in the traffic path to intercept, route, and protect incoming and outgoing calls. 
- Control plane: A central management layer sits above the proxies to push routing rules, security policies, and certificates across the mesh.

## Functional Purpose

- Traffic management: Handles load balancing, service discovery, retries, timeouts, circuit breaking, and traffic splitting (like canary rollouts).
- Security: Enforces mutual TLS (mTLS) encryption and access policies so only authorized services can communicate.
- Observability: Collects metrics, logs, and distributed traces across service calls to help spot bottlenecks and failures faster. 

## Primary User Interaction

- Developers: Write core business logic without manually coding retries, encryption, or tracing libraries into every service.
- Platform & ops teams: Configure traffic shifts, access rules, and telemetry centrally via configuration files, APIs, or mesh dashboards—often using tools like Istio or Linkerd. 

---

And actually Kaili visualization tool can help in debugging as well those microservices.

Sidecar containers share the same volume and storage. These basically help us separating some functionalities from the main business logic.

<img width="1490" height="786" alt="image" src="https://github.com/user-attachments/assets/c8363264-ac19-4b22-b696-a79759bb02de" />

<img width="1741" height="784" alt="image" src="https://github.com/user-attachments/assets/2ac60596-63c4-4b8e-9550-19ff73d67725" />

So the recommended way is to use the Istio Gateway.
We can create our custom as well.

Now to route the request to the respective microservices after the Gateway is where we use the Virtual Services. So all the routing rules are configured through the virtual services.

So when you have different versions of one service like version v1, v2 and v3 like that, then basically how you gonna communicate and all, that thing can be eased by the use of the virtual machines actually instead of using plain Kubernetes thing.

In case of plain Kubernetes when you want to route some traffic here and there, it's that image.

<img width="1858" height="1063" alt="image" src="https://github.com/user-attachments/assets/2c693aec-1758-4287-b565-0662f5b7922d" />

<img width="1918" height="988" alt="image" src="https://github.com/user-attachments/assets/143548c5-06e8-4174-8325-77ddd6ffad39" />
The drawback of it is like it can only distribute the traffic the equally among all the pods.....

But with the virtual service and all, you can do it easily using the weight, it can be all done through the virtual service distribution.
Like this:
<img width="1852" height="921" alt="image" src="https://github.com/user-attachments/assets/135ee3b4-44e5-46b2-b1a8-25bedd4bddc6" />

We also have a DestinationRule actually!
<img width="1896" height="978" alt="image" src="https://github.com/user-attachments/assets/98763212-44a0-4495-9cae-d8e4fe97e893" />

<img width="1843" height="912" alt="image" src="https://github.com/user-attachments/assets/5ca72546-e234-4248-a310-3a30aacb4457" />


---

### Kaili

Kiali is the web-based observability and management console for an Istio service mesh, letting you visualize live traffic topology, check service health, and inspect or validate Istio configuration. It usually runs as an Istio add-on (or via the Kiali Operator) on Kubernetes and acts as the human-friendly UI on top of the mesh's telemetry.

Key Capabilities

• Traffic & topology graphs: Infers service-to-service communication from telemetry and offers views such as App, Versioned App, Workload, and Service graphs (plus traffic-flow animations and edge metrics).
• Health & troubleshooting: Highlights error rates, failing edges, and workload/service health at a glance so you can spot broken hops fast.
• Config editing & validation: Lets you inspect and edit Istio custom resource YAML, catch misconfigurations, and use guided wizards (for example, traffic shifting).
• Observability integrations: Pulls metrics from Prometheus, links out to Grafana for deeper dashboards, and pairs with Jaeger for end-to-end distributed tracing.

Common Usage Examples

• Canary rollouts & traffic shifting: Use Kiali's traffic-shifting wizard to split a small percentage of requests to v2 of a service, then watch error rates and latency on the graph edge before moving to 100%.
• Pinpointing 5xx spikes: Open a namespace graph, filter for errors, click the red edge or node, and jump to logs, metrics, or a Jaeger trace to see whether a retry storm, timeout, or misrouted VirtualService is to blame.
• Auditing mesh configs: Check Istio config validations after applying routing or security changes to catch conflicting rules or missing sidecars early.

Closest Equivalents & Related Terms

Kiali doesn't really have a direct 1:1 drop-in twin for Istio's own config wizards and validations, so people usually talk about adjacent tools instead:
• Mesh UIs / dashboards: Cilium Hubble (eBPF-based network/service map for Cilium) or Linkerd Viz (the dashboard/metrics add-on for Linkerd)—similar mental model, different service mesh/data plane.
• Underlying telemetry stack: Prometheus (metrics), Grafana (general dashboards), and Jaeger (tracing), which Kiali complements rather than replaces.
For setup details and add-on manifests, see the Istio Kiali integration docs or the Kiali official site.

---

#### Example Flow
If a user visits https://example.com:
1. The request hits the Istio Ingress Gateway load balancer on port 443.
2. The Gateway verifies the SSL certificate and accepts the connection.
3. The attached VirtualService sees the /orders path and routes the request to the orders-service.
4. The orders-service Envoy sidecar receives the traffic and forwards it to your app.

---

Traffic rules in conjunction of virtual services help in the complex traffic management policies.


In [Istio](https://preliminary.istio.io/), ==a **DestinationRule** sets post-routing traffic policies for a service, a **subset** is a named group of endpoints (usually pods) matched by labels inside that rule, and **weighted routing** splits traffic by percentage across destinations or subsets==—commonly in a `VirtualService` for canary releases and A/B testing. 

How the three pieces fit together

Think of routing as a two-step handoff:

- **VirtualService** decides _where_ requests go (which host, subset, and percentage weight).

- **DestinationRule** decides _how_ Envoy talks to that destination after routing happens (load balancing, connection pools, outlier detection/circuit breaking, and TLS). 

DestinationRule

A `DestinationRule` applies policies to traffic aimed at a target `host` once routing picks it. You can set defaults at the top level (or per port with `portLevelSettings`) and override them per subset.

Common settings include:

- Load-balancing modes (such as round-robin, random, least-request, or consistent hashing)

- Connection-pool limits and circuit-breaker / outlier ejection rules

- Upstream TLS or port-scoped overrides



Subsets

A subset slices a service's endpoints by pod labels (commonly `version: v1` or `version: v2`) so you can target or tune them independently.

- Any subset name cited in routing must exist in the matching `DestinationRule`; missing names trigger errors (such as 503), and unmatched labels yield an empty pool.

- Subset policies stay dormant until a route actually directs traffic to them.

Weighted routing

Weighted routing assigns relative `weight` values across destinations (often subsets of one host) to shift share gradually—such as 90/10 or 75/25 splits—while observing metrics before full cutover.

Quick config sketch

yaml

```
subsets:
  - name: stable
    labels: { track: prod }
  - name: canary
    labels: { track: next }
# Route weights: stable 90, canary 10
```

Use code with caution.

Share your **rollout goal** (canary shift, A/B header match, or fault isolation) and **service port/protocol** so I can draft matching **VirtualService** and **DestinationRule** manifests.

---

why we require the subset, if we already have the service for the pods in Istio?

A Kubernetes `Service` groups all pods of an app together, while an Istio **subset** splits those pods by labels (like `v1` and `v2`) under that single Service.

You need subsets to:

- **Split traffic cleanly:** Route specific percentages (e.g., 90% to `v1`, 10% to `v2`) regardless of how many pods each version has.
- **Keep one Service:** Avoid creating separate Services (`app-v1`, `app-v2`) or changing the URL callers use.
- **Apply version-specific rules:** Set different load balancing or circuit-breaking policies per version.

If you only have one version of your app, you don't need subsets at all.

**Correct—you cannot split traffic cleanly using only standard Kubernetes Services.**

With a standard K8s `Service`:

- **Traffic follows pod count, not percentages:** If you have 9 `v1` pods and 1 `v2` pod, you get a rough 90/10 split.
- **Autoscaling breaks the ratio:** If `v2` scales up to handle load, it automatically gets more traffic than you intended.
- **No smart routing:** It cannot route based on HTTP headers, cookies, or user attributes—it only round-robins across matching pods.


so for multiple version of the applications you need subset and k8s services right?

**Yes, in** [Istio](https://preliminary.istio.io/) **you need both:**

- **One Kubernetes `Service`** to discover all the pods of your app and give clients a single DNS name (`my-app`).
- **Istio `subsets`** (in a `DestinationRule`) to divide those discovered pods by label (like `version: v1` and `version: v2`).
- **A `VirtualService`** to actually route traffic between those subsets (e.g., 80% to `v1`, 20% to `v2`).


Fault injection is used ==to **test how resilient an application is** by deliberately introducing failures==—like slow responses or server crashes—to make sure your system recovers gracefully instead of breaking completely.

In Istio service mesh, a timeout is ==a time limit set on a network request so your apps do not wait forever for a slow service to reply==.

And look there's separate timeout and delay thing, don't confuse on both.

---

**Retries in** [Istio](https://preliminary.istio.io/) automatically resend failed requests when a brief, temporary issue occurs, such as a momentary network blip or a transient server error. Instead of writing retry logic directly into your application code, you configure the number of attempts, per-try timeouts, and specific trigger conditions (like `5xx` errors or connection failures) inside an Istio `VirtualService`. This improves overall service reliability and prevents minor, isolated hiccups from turning into user-facing errors.

**Circuit breaking in** [Istio](https://preliminary.istio.io/) protects your system from cascading failures when a backend service becomes overloaded, slow, or unhealthy. Configured inside a `DestinationRule` using connection pool limits and outlier detection, it caps the maximum number of concurrent requests and temporarily ejects failing service instances from the load-balancing pool. By failing fast and stopping traffic to struggling pods, circuit breaking gives the degraded service time to recover without bringing down the rest of the mesh.

**A/B testing in** Istio allows you to route live user traffic between two or more versions of an application to compare performance, user engagement, or new features in production. By combining subsets defined in a `DestinationRule` (such as `v1` and `v2`) with routing rules in a `VirtualService`, you can split traffic either by percentage weights or by specific request attributes like HTTP headers and cookies. This lets teams safely validate changes with a targeted group of users before rolling out an update to everyone.

---

### Security in Istio

<img width="1114" height="837" alt="image" src="https://github.com/user-attachments/assets/766ba6ce-ecc0-481d-bcf3-8b0cbee0f71c" />

Istio Security Architecture
<img width="1890" height="979" alt="image" src="https://github.com/user-attachments/assets/2dfa657c-6129-48fc-8730-acd0e4ebae06" />

Actually you have to learn the security aspect of the things!!!

**Mutual TLS (mTLS)** in [Istio](https://preliminary.istio.io/) is a security mechanism that encrypts service-to-service traffic and verifies the identity of both communicating services. Unlike standard TLS where only the client verifies the server's certificate, mTLS requires both sides to present and validate cryptographic certificates before exchanging data. Istio handles this process automatically through its data plane proxies (Envoy sidecars or ambient ztunnel proxies), issuing, rotating, and validating certificates behind the scenes without requiring changes to your application code.


#### Peer Authentication
[PeerAuthentication](https://istio.io/latest/docs/reference/config/security/peer_authentication/) is the Istio security resource used to define how incoming traffic is authenticated for workloads in the mesh. It acts as a server-side policy that controls whether a service accepts only encrypted mTLS traffic (`STRICT`), both encrypted mTLS and plain-text traffic (`PERMISSIVE`), or plain-text traffic only (`DISABLE`). You can apply `PeerAuthentication` policies across the entire mesh, within a specific namespace, or to individual workloads using label selectors, making it easy to gradually enforce strict mTLS security across your cluster.


Having no `PeerAuthentication` policy in Istio]( means ==you have not created a custom rule to set mutual TLS (mTLS) requirements==, so Istio falls back to its default **`PERMISSIVE`** mode—accepting both encrypted mTLS and plain text traffic.

**Authentication:** Istio verifies the identity of services and users. For service-to-service traffic, Istio commonly uses mutual TLS (mTLS): each workload presents a certificate, and both sides verify each other before communicating. This helps confirm _who_ is sending and receiving a request and encrypts traffic between them.

**Authorization:** After Istio verifies an identity, it can decide whether that identity is allowed to perform an action. Authorization policies can allow or deny traffic based on details such as the source workload, destination, request path, HTTP method, or namespace. In short, authentication checks _who you are_; authorization checks _what you may do_.

**Certificate management:** Istio’s control plane, `istiod`, manages workload certificates used for mTLS. It issues certificates to workloads, helps distribute them securely, and rotates them before they expire. This lets services establish encrypted connections without teams manually creating and updating a separate certificate for every workload.


An Istio **AuthorizationPolicy** is ==a rule that controls which services, users, or IP addresses can reach your apps and what actions they can take==.


**Key and Certification Flow in Istio**
<img width="949" height="1015" alt="image" src="https://github.com/user-attachments/assets/0a270414-b637-4ad1-86dd-39926bd47af3" />

There are different kinds of certificate as well, root certificate, workload certificate etc etc.

`istio-system` namespace is for the mesh wide implementation.

#### Observability in Istio

<img width="1021" height="682" alt="image" src="https://github.com/user-attachments/assets/a01c424b-d68d-49bb-9d77-45ba490da0bc" />


### Service Mesh Interface 

**Service Mesh Interface (SMI)** is an open standard that defines a common set of Kubernetes APIs for managing service meshes, allowing developers to configure service-to-service communication independently of the underlying service mesh implementation. It primarily focuses on three capabilities — **Traffic Access Control** (which services can communicate), **Traffic Splitting** (distributing traffic between different service versions), and **Traffic Metrics** (monitoring latency, request rates and error rates). Its main objective was to provide portability and reduce vendor dependency. [smi-spec.io](https://smi-spec.io/?utm_source=chatgpt.com)

**Relationship with Istio —** Istio is an actual service mesh implementation, whereas SMI defines a standardized interface for interacting with service meshes. Istio has its own native APIs, such as `VirtualService`, `DestinationRule` and `AuthorizationPolicy`. Historically, an SMI adapter for Istio translated SMI resources into Istio-specific configurations. However, CNCF archived the SMI project in September 2023, and the Istio adapter was also archived. Today, it is recommended to focus on Istio's native APIs and Kubernetes Gateway API. [GitHub](https://github.com/servicemeshinterface/smi-adapter-istio?utm_source=chatgpt.com)








