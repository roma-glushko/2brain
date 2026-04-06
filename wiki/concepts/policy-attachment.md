---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-envoy-gateway-extensions]
---

# Policy Attachment

## Definition

An extension mechanism in the [[kubernetes-gateway-api]] that allows controllers to add capabilities through custom policies attached to Gateway API resources (Gateway, HTTPRoute, GRPCRoute, Service) — without modifying the core API itself.

## Key Information

### The Problem It Solves

Any standard API can only be the lowest common denominator. Features like rate limiting and access control are essential but implemented differently across data planes (Envoy vs NGINX vs HAProxy). The old Ingress approach was to use annotations or custom resources, which fragmented the ecosystem. Policy Attachment provides a **standardized way to extend** without fragmenting. (Source: [[2026-04-06-envoy-gateway-extensions]])

### How It Works

- A policy resource is created and its `targetRef` points to a Gateway API resource
- Policies inherit downward: a policy on a Gateway applies to all its Routes
- Child policies override parent policies of the same type
- Multiple same-type policies on one resource: earliest creation wins

(Source: [[2026-04-06-envoy-gateway-extensions]])

### Design Insight

Policy Attachment is an elegant separation of concerns:
- **Core API** (Gateway, HTTPRoute) remains stable, portable, and general-purpose
- **Policies** handle implementation-specific features without polluting the core
- Controllers can innovate independently while users keep a portable base

This mirrors the [[deep-modules]] principle: the core interface stays simple, and complexity is added through orthogonal extension points rather than bloating the base API. (Source: [[2026-04-06-envoy-gateway-extensions]])

## Relations

- Part of: [[kubernetes-gateway-api]]
- Used by: [[envoy-gateway]] (5 policy types: ClientTraffic, BackendTraffic, Security, EnvoyExtension, EnvoyPatch)
- Design principle: [[deep-modules]] (stable core + orthogonal extensions)
- Also exemplifies: [[general-purpose-modules]] (separate general-purpose core from special-purpose policies)
