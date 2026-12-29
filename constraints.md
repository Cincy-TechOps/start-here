# Constraints and Design Principles

Cincinnati TechOps operates within a set of requirements and design principles intended to protect University infrastructure, support meaningful learning, and ensure the long-term sustainability of our initiatives.

> [!IMPORTANT]
> These apply across our organization, regardless of the individual project or learning environment.

## Requirements

The following requirements are **non-negotiable**.

### Production Network Isolation

Lab environments must remain completely isolated from the University of Cincinnati's production network.

Lab operations must not depend on production network connectivity or provide a path for lab traffic to reach University production infrastructure.

### Infrastructure Protection

Students must be able to configure, misconfigure, troubleshoot, and rebuild lab environments without affecting University production systems.

Experiments and intentional failures must remain contained within their designated learning environments.

## Design Principles

These principles guide how we design, develop, and maintain our technical environments.

### Standardization

Use consistent configurations, naming conventions, and infrastructure designs wherever practical.

A consistent environment makes development, troubleshooting, and maintenance easier for everyone.

### Recoverability

Learning environments should be designed to return to a known working state with minimal time and effort.

Making mistakes is part of learning. Recovering from them should not become an unnecessary barrier.

### Maintainability

Design solutions that future members can understand, operate, and improve without depending on the individuals who originally built them. Favor simplicity over unnecessary complexity.

Document what we build, how it works, and how to maintain it. Documentation should evolve alongside the implementation and provide enough context for someone unfamiliar with the original work to continue it.

Design infrastructure and learning materials with future use in mind. Where practical, solutions should accommodate expanding initiatives without requiring a complete redesign.

### Educational Value

Technical decisions should support meaningful learning outcomes.

The complexity of an environment should be appropriate for its intended audience and the concepts being taught.

## Resource Considerations

Our initiatives operate with finite resources. Consider the following when proposing or implementing changes.

Leverage existing equipment wherever practical. New purchases should address a meaningful technical, educational, or operational need. Consider the time and effort required to deploy, maintain, troubleshoot, and reset an environment. Time is a valuable asset when deploying in the classroom. There is only ~8-10 minutes of setup time for a lab. A solution should not introduce unnecessary work for the people responsible for operating it.

## Continue Reading

- [Organization](organization.md) — Understand how our organization and repositories are structured.
- [Return to Start Here](README.md)

---
<!-- markdownlint-disable MD033 -->
<sub>Property of University of Cincinnati · School of Information Technology</sub>
