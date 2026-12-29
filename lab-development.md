# Lab Development

Our labs should be educationally meaningful and maintainable. This guide establishes a common approach to developing and maintaining them.

## Repository Structure

New lab repositories should be created using the [lab-template](https://github.com/Cincy-TechOps/lab-template) repository.

![Utilizing lab template for new repository](./media/organization/lab-template-example.png)

The template provides a standardized starting point for documentation, supporting resources, and repository configuration.

| Resource | Purpose |
| --- | --- |
| `README.md` | Entry point and navigation for the lab. |
| `lab.yml` | Structured lab metadata. |
| `docs/overview.md` | Learning objectives, scope, and prerequisites. |
| `docs/rationale.md` | Design decisions and reasoning behind the implementation. |
| `docs/student-guide.md` | Instructions and resources for students completing the lab. |
| `docs/instructor-guide.md` | Preparation, facilitation, and recovery instructions. |
| `docs/validation.md` | Procedures for verifying that the lab operates as intended. |
| `docs/incidents/` | Optional controlled failure and troubleshooting scenarios. |
| `media/` | Supporting images, diagrams, and other visual resources. |

The lab template is the authoritative starting point for repository structure. Additional resources may be introduced when justified by the needs of an individual lab.

## Development Lifecycle

### 1. Plan

Before developing a lab, establish:

- What students should learn.
- What knowledge students are expected to have beforehand.
- What equipment and resources are required.
- How students will demonstrate their understanding.

The intended learning outcomes should drive the technical implementation, not the other way around.

### 2. Design

Develop the topology, configurations, and technical approach required to achieve the learning objectives.

Where practical, build upon existing infrastructure and established configurations rather than introducing unnecessary changes. Document significant design decisions and their reasoning in `docs/rationale.md`. All designs must comply with our organizational [Constraints and Design Principles](constraints.md).

### 3. Develop

Create the student-facing instructions, instructor resources, configurations, and supporting materials.

Student instructions should be appropriate for the intended audience and provide enough guidance to support learning without unnecessarily removing opportunities for independent problem-solving. Instructor resources should provide enough information for someone unfamiliar with the original development process to facilitate the lab successfully.

### 4. Validate

Execute the lab using its intended equipment, configurations, and instructions.

Verify that the learning objectives are achievable, the instructions are accurate, and the environment can be returned to a known working state. Document repeatable validation procedures in `docs/validation.md`.

### 5. Release

Once the lab has been validated and is ready for use, publish a versioned release through GitHub. Released versions provide a consistent reference point for instructors and future contributors.

### 6. Maintain

Use feedback from students, instructors, and contributors to identify opportunities for improvement.

Track bugs, proposed enhancements, and maintenance tasks through GitHub Issues. Changes should follow the collaboration practices outlined in the [Git Guide](git-guide.md).

## Validation

Before publishing a stable release, verify that:

- The lab complies with organizational requirements.
- The required equipment and configurations are documented.
- The student instructions can be followed successfully.
- The intended learning outcomes are achievable.
- Instructor preparation and facilitation procedures are documented.
- The environment can be recovered or reset.
- Documentation accurately reflects the implementation.

Where practical, have someone other than the original developer execute the lab. A fresh perspective can reveal assumptions, unclear instructions, and undocumented dependencies.

## Versioning and Releases

Each lab is versioned independently using a convention based on Semantic Versioning.

Versions follow the format `vMAJOR.MINOR.PATCH`.

| Version | When to increment | Example |
| --- | --- | --- |
| Major | Significant changes that introduce incompatible requirements or behavior. | Redesigning the required topology. |
| Minor | New content or functionality compatible with the existing lab. | Adding an optional troubleshooting exercise. |
| Patch | Corrections that preserve the intended functionality. | Correcting an inaccurate configuration command. |

Versions beginning with `v0` may be used during initial development. The first validated stable release should be published as `v1.0.0`.

Not every commit or merged pull request requires a new release. Related improvements may be grouped together and published once they have been validated. Authorized maintainers are responsible for publishing official releases. Published version tags should not be overwritten. Corrections should be published as a new version.

For instructions on creating tags and publishing releases, refer to the [Git Guide](git-guide.md#versioning-and-releases).

## Continue Reading

- [First Contribution](first-contribution.md) — Walk through your first contribution to Cincinnati TechOps.
- [Return to Start Here](README.md)

---
<!-- markdownlint-disable MD033 -->
<sub>Property of University of Cincinnati · School of Information Technology</sub>
