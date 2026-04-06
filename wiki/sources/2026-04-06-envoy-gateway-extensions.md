---
type: source
date: 2026-04-06
source: raw/articles/beyond-gateway-api-introduction-to-envoy-gateway-ext.md
tags: [kubernetes, envoy, gateway-api, api-design, cloud-native, traffic-management]
---

# Source: Beyond Gateway API — Introducing Envoy Gateway's Gateway API Extensions

**Author:** Huabing Zhao (Tetrate)
**Published:** 2024-08-31
**URL:** https://www.zhaohuabing.com/post/2024-09-22-introducing-envoy-gateways-gateway-api-extensions-en/
**Context:** Summary of a KubeCon China 2024 talk in Hong Kong

## Key Points

- Kubernetes **Ingress API** is too limited for real-world traffic management — only supports host/path routing and TLS termination
- Ingress controllers filled gaps with **annotations and custom resources** (NGINX's `nginx.org/path-regex`, Traefik's `IngressRoute`), fragmenting the ecosystem and hurting portability
- The **[[kubernetes-gateway-api]]** is the next-generation Ingress API — richer resource types (Gateway, HTTPRoute, GRPCRoute, TLSRoute, TCPRoute, UDPRoute) with more routing options built in
- Any standard is inherently the **lowest common denominator** — features tied to specific implementations (rate limiting, access control) can't be standardized directly
- The Gateway API's key innovation is **[[policy-attachment]]**: a mechanism to extend the API through custom policies attached to Gateway/HTTPRoute resources without modifying the core API
- **[[envoy-gateway]]** is the official Gateway Controller for Envoy, fully supporting Gateway API + extensions via Policy Attachment

## Envoy Gateway's Policy Resources

| Policy | Scope | Purpose |
|--------|-------|---------|
| **ClientTrafficPolicy** | Gateway/Listener | TCP/TLS/HTTP settings between client and Envoy |
| **BackendTrafficPolicy** | Gateway/HTTPRoute | Rate limiting, load balancing, circuit breaking between Envoy and backends |
| **SecurityPolicy** | Gateway/HTTPRoute | CORS, JWT, OIDC, Basic Auth, IP-based access control, external auth |
| **EnvoyExtensionPolicy** | Gateway/HTTPRoute | Custom logic via WebAssembly or External Process extensions |
| **EnvoyPatchPolicy** | Gateway | Arbitrary patches to generated Envoy config (escape hatch) |

### Policy Attachment Hierarchy
- Parent policy applies to all children (Gateway → all Listeners/Routes)
- Child policy overrides parent for the same policy type
- Same-type policies on one resource: earliest creation time wins

### Extension Mechanisms: Wasm vs External Process

| Factor | WebAssembly | External Process |
|--------|-------------|------------------|
| Performance | Better (runs inside Envoy) | Network overhead (mitigated by sidecar + UDS) |
| Functionality | Sandbox restrictions | Full system access, any language |
| Deployment | Loaded from OCI registry or HTTP URL | Separate process to manage |
| Security | Bug can crash Envoy | Isolated — Envoy unaffected by failures |
| Scalability | Scales with Envoy | Scales independently |

### EnvoyPatchPolicy: The Escape Hatch
- Allows arbitrary patches to generated Envoy config for edge cases
- Disabled by default; use `egctl` to inspect config before and after patching
- Risky: depends on internal config structure that may change on upgrade
- Use as temporary workaround or for prototyping only

## Key Quotes

> "Any standard, no matter how well-defined, can only serve as the lowest common denominator across all implementations."

> "These non-standard extensions hurt the portability of the Ingress API. Users have to relearn and reconfigure different API setups when switching between Ingress Controllers."

## Relationships to Other Sources

- The evolution Ingress → Gateway API illustrates [[different-layer-different-abstraction]]: annotations are hacks at the wrong layer; Policy Attachment puts extension points at the right layer (Source: [[2026-04-06-philosophy-of-software-design]])
- Policy Attachment is an example of [[deep-modules]] thinking: the core Gateway API is the deep, stable interface; policies extend it without modifying it
- BackendTrafficPolicy's rate limiting simplification (few lines of YAML vs hundreds of lines of raw Envoy config) exemplifies [[pull-complexity-downwards]] (Source: [[2026-04-06-philosophy-of-software-design]])
- The "lowest common denominator" problem connects to [[general-purpose-modules]]: the core API is general-purpose, policies handle the special-purpose parts

## Derived Concepts

- [[kubernetes-gateway-api]]
- [[policy-attachment]]
