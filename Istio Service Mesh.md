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



