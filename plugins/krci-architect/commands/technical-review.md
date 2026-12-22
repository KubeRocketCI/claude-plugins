---
description: Validate architectural design against KRCI reference architecture and DevSecOps principles
argument-hint: [design-document-path]
allowed-tools: [WebSearch, Skill, AskUserQuestion]
---

Validate a technical design document against KubeRocketCI reference architecture, DevSecOps principles, and best practices.

## Design Document

Document to review: $ARGUMENTS

## Review Instructions

### Setup

1. Load the krci-architecture skill using the Skill tool
2. Create a task list with the phases below and keep it updated

### Phase 1: Understand Design

1. Read the design document
2. Identify key architectural decisions: components involved, integration approach, data flow, technology choices
3. **CHECKPOINT**: Use AskUserQuestion to confirm understanding of the design and ask if there is additional context before proceeding to validation
4. **WAIT for user confirmation**

### Phase 2: KRCI Architecture Alignment

1. Reference KRCI architecture from the loaded krci-architecture skill:
   - Core principles and the design validation checklist are in the skill body
   - See the skill's `references/deployment-patterns.md` for cluster topology and GitOps patterns
   - For component responsibilities, read `sources/CLAUDE.md` in the krci-workspace checkout (see the skill's "Mandatory Prerequisites")
2. Validate the design against the core principles, the security architecture and the checklist
3. Check component interactions: Tekton, Argo CD deployment patterns, SonarQube, artifact storage
4. Validate deployment patterns: environment separation (dev/test/UAT/staging/prod), production workload isolation, GitOps alignment

### Phase 3: Best Practices Review

Check what applies: Kubernetes/operator (CRD design, reconciliation, finalizers, RBAC), Tekton (naming conventions, workspaces, parameters, triggers), portal (component patterns, tRPC API conventions, UI consistency), and in general error handling, performance, backward compatibility, testing strategy, documentation.

### Phase 4: Generate Recommendations

1. Compile all findings into the validation report
2. Provide overall assessment:
   - **Approved**: Design is solid, proceed with implementation
   - **Approved with Changes**: Design is good but needs specific improvements
   - **Not Approved**: Critical issues require redesign
3. Be specific in recommendations (file names, component names, exact changes)
4. If a finding rests on an unproven runtime assumption, offer to validate it empirically on the try-kuberocketci testbed (see the krci-architecture skill's "Empirical Validation on the Testbed") instead of leaving it as a paper concern

## Validation Report Format

### Summary

**Assessment**: [Approved | Approved with Changes | Not Approved]

**Key Findings**: [Brief summary of main findings]

### KRCI Architecture Alignment

**Strengths:**

- ✅ [Aligned aspect with explanation]

**Concerns:**

- ⚠️ [Concern with rationale and potential impact]

**Critical Issues:**

- ❌ [Issue requiring change with explanation]

### DevSecOps Compliance

**Security Posture:**

- [Assessment of security considerations]
- [Quality gate integration]
- [Observability approach]

**Security Recommendations:**

1. [Specific security improvement with rationale]

### Best Practices Assessment

**Component-Specific:**

- [Kubernetes/Tekton/Portal specific findings]

**General:**

- Error handling: [Assessment]
- Performance: [Assessment]
- Testing: [Assessment]
- Documentation: [Assessment]

### Recommendations

**Must Fix (Blockers):**

**Should Fix (Important):**

**Consider (Nice to Have):**

### Next Steps

[Actions, stakeholders to consult, areas to investigate further]

### References

- KRCI Reference Architecture: [Specific principles that apply]
- Similar Implementations: [File references to similar code]
- Best Practices: [Relevant documentation or patterns]
