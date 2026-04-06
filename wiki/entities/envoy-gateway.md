---
type: entity
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-envoy-gateway-extensions]
---

# Envoy Gateway

## Definition

The official Ingress Gateway built on Envoy proxy, designed to simplify configuring and managing Envoy as an API Gateway. Uses the Kubernetes Gateway API as its configuration language and extends it via Policy Attachment.

## Key Information

- Fully compatible with the latest [[kubernetes-gateway-api]] version — supports Gateway, HTTPRoute, GRPCRoute, TLSRoute, TCPRoute, UDPRoute (Source: [[2026-04-06-envoy-gateway-extensions]])
- Extends Gateway API with 5 custom policy resources: ClientTrafficPolicy, BackendTrafficPolicy, SecurityPolicy, EnvoyExtensionPolicy, EnvoyPatchPolicy (Source: [[2026-04-06-envoy-gateway-extensions]])
- Supports WebAssembly and External Process extensions for custom logic (Source: [[2026-04-06-envoy-gateway-extensions]])
- Solves the problem of raw Envoy configuration complexity — hundreds/thousands of lines reduced to a few lines of YAML via policy abstractions (Source: [[2026-04-06-envoy-gateway-extensions]])
- GitHub: https://github.com/envoyproxy/gateway

## Relations

- Built on: Envoy proxy
- Uses: [[kubernetes-gateway-api]], [[policy-attachment]]
- Exemplifies: [[deep-modules]] (simple Gateway API surface, powerful Envoy internals hidden)
