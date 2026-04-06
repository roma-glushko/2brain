---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-envoy-gateway-extensions]
---

# Kubernetes Gateway API

## Definition

The next-generation Ingress API for Kubernetes, replacing the limited Ingress resource. Provides a unified, extensible specification for managing inbound traffic with richer resource types and built-in extension mechanisms.

## Key Information

### Why It Replaced Ingress

The original Ingress API only supported host-based routing, path-based routing (prefix/exact only), and TLS termination. Controllers filled gaps with annotations (`nginx.org/path-regex`) and custom resources (`IngressRoute`), fragmenting the ecosystem. Users had to relearn APIs when switching controllers. (Source: [[2026-04-06-envoy-gateway-extensions]])

### Resource Types

- **Gateway**: Defines listeners (ports, protocols, TLS config) — the infrastructure layer
- **HTTPRoute / GRPCRoute**: Define routing rules — path, header, query parameter matching
- **TLSRoute / TCPRoute / UDPRoute**: Protocol-specific routing
- Built-in support for: regex path matching, header matching, traffic splitting, request redirection

(Source: [[2026-04-06-envoy-gateway-extensions]])

### Extension Mechanisms

The core API is deliberately the **lowest common denominator** — general enough for all implementations. Extensions are handled through:

1. **[[policy-attachment]]**: Custom policies attached to Gateway/Route resources (the primary mechanism)
2. **Custom Backend resources**: Route traffic to non-Kubernetes backends (IP addresses, hostnames, UDS)
3. **Custom Filter resources**: Advanced request/response processing within HTTPRoute rules

This separates the stable core (Gateway, HTTPRoute) from implementation-specific features (rate limiting, auth) — each controller extends without modifying the base API. (Source: [[2026-04-06-envoy-gateway-extensions]])

### Role-Oriented Design

The Gateway API separates concerns by role:
- **Infrastructure provider**: Manages GatewayClass (which controller to use)
- **Cluster operator**: Manages Gateway (listeners, ports, TLS)
- **Application developer**: Manages HTTPRoute (routing rules)

## Relations

- Evolved from: Kubernetes Ingress API
- Extended by: [[envoy-gateway]], other Gateway controllers
- Extension mechanism: [[policy-attachment]]
- Design principle: [[general-purpose-modules]] (core API is general, policies are special-purpose)
- Architecture: [[different-layer-different-abstraction]] (Gateway → Route → Backend = different layers)
