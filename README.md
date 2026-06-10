# Contribution [#]: Support Google's PubSub for CloudEvent Store
 #239

**Contribution Number:** 1
**Student:** Christian Lencsak  
**Issue:** [https://github.com/lakekeeper/lakekeeper/issues/239
**Status:** [Phase I Completed /  Phase II in progress / Phase III / Phase IV] [In Progress / Complete]

---

## Why I Chose This Issue

I chose issue #239 "Support Google's PubSub for CloudEvent Store" because it represents a well-scoped feature addition with a clear and actionable goal,  adding Google Cloud Pub/Sub as a supported CloudEvents backend alongside the existing NATS and Kafka implementations. The issue is labeled "good first issue" by a maintainer, which signaled to me that the scope is appropriate for a new contributor and that the project team is open to outside help here.
This issue matches my learning goals because it involves integrating with a real cloud messaging system (GCP Pub/Sub) and navigating a production Rust codebase. The existing NATS and Kafka backends serve as concrete reference implementations, which means I won't be building from scratch, I can study the pattern the project already uses and follow it. I want to deepen my understanding of event-driven architecture and how open-source Rust projects structure pluggable backends, and this issue gives me a direct path to do both.


---

## Understanding the Issue

### Problem Description

Lakekeeper currently supports NATS and Kafka as backends for emitting CloudEvents when catalog changes occur like a table created, dropped, updated, that sort of stuff. There is no support for Google Cloud Pub/Sub, which means teams running Lakekeeper in GCP environments cannot receive change events through their native messaging infrastructure.

### Expected Behavior

Users running Lakekeeper on GCP should be able to configure Google Cloud Pub/Sub as a CloudEvent backend, and Lakekeeper should publish catalog change events to a specified Pub/Sub topic.

### Current Behavior

Only NATS and Kafka are supported as event store backends. GCP users have no native way to receive Lakekeeper change events.

### Affected Components

-The CloudEventBackend trait and the crates that implement it (the NATS and Kafka event backend crates are the reference implementations)
-Cargo workspace configuration (Cargo.toml) to add a new crate
-Likely a new lakekeeper-events-pubsub crate modeled after the existing event backend crates

---

## Reproduction Process

### Environment Setup

[Notes on setting up your local development environment - challenges you faced, how you solved them]

### Steps to Reproduce

1. [Step 1]
2. [Step 2]
3. [Observed result]

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** [What you discovered during reproduction]

---

## Solution Approach

### Analysis

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** [Restate the problem]

**Match:** [What similar patterns/solutions exist in the codebase?]

**Plan:** [Step-by-step implementation plan]
1. [Modify file X to do Y]
2. [Add function Z]
3. [Update tests]

**Implement:** [Link to your branch/commits as you work]

**Review:** [Self-review checklist - does it follow the project's contribution guidelines?]

**Evaluate:** [How will you verify it works?]

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
