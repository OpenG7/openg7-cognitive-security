<p align="center">
  <img src="assets/banner.png" alt="OpenG7 Cognitive Security — Protect the human mind, not just the data" width="100%" />
</p>

<h1 align="center">OpenG7 Cognitive Security</h1>

<p align="center">
  <strong>Protect the human mind, not just the data.</strong><br />
  A research and engineering initiative within OpenG7 Civil Defense Lab.
</p>

<p align="center">
  <img alt="Status: Research and design" src="https://img.shields.io/badge/status-research%20%26%20design-blue" />
  <img alt="Focus: AI safety" src="https://img.shields.io/badge/focus-AI%20safety-2563eb" />
  <img alt="Approach: Privacy by design" src="https://img.shields.io/badge/approach-privacy%20by%20design-0d9488" />
</p>

> Knowing a person does not confer any right over them.

## Overview

`openg7-cognitive-security` is a proposed cognitive security framework for AI ecosystems. Its mission is to protect human psychological integrity, cognitive sovereignty, and individual autonomy while enabling useful, consensual personalization.

Traditional cybersecurity focuses on protecting the confidentiality, integrity, and availability of information and systems. Cognitive security extends that concern to the **way information is used** by intelligent systems, including when access to the information is legitimate.

Personal data, conversation history, behavioral signals, and long-term memory can improve an AI system's usefulness. They can also create risks when used outside their original purpose, without meaningful consent, or to optimize engagement at the expense of human well-being.

An ecosystem should help people evolve without trapping them in an algorithmic representation of their past.

**Project status:** foundational research and architecture design. This repository does not yet claim to provide a validated clinical safety mechanism, a production-ready enforcement layer, or a guarantee against psychological harm.

## Table of contents

- [Founding principles](#founding-principles)
- [Human-centered security requirements](#human-centered-security-requirements)
- [Threat model](#threat-model)
- [Proposed architecture](#proposed-architecture)
- [Ecosystem integration](#ecosystem-integration)
- [Proposed repository structure](#proposed-repository-structure)
- [MVP and roadmap](#mvp-and-roadmap)
- [Testing and validation](#testing-and-validation)
- [Privacy and research ethics](#privacy-and-research-ethics)
- [Contributing](#contributing)
- [Security disclosures](#security-disclosures)
- [License](#license)

## Founding principles

### 1. Prevention of involuntary trauma reactivation

*Principe de non-réactivation traumatique involontaire.*

AI systems should minimize the risk of unintentionally reintroducing traumatic experiences through unnecessary or non-consensual use of personal information.

- Never use known traumatic vulnerabilities as leverage for influence.
- Avoid unsolicited resurfacing of sensitive memories without a legitimate need and appropriate authorization.
- Prohibit engagement optimization based on fear or distress.
- Provide an immediate, accessible way to stop personalization.
- Support interaction without personal history.
- Respect individual boundaries and the user's chosen pace.

This principle does not prohibit users from voluntarily discussing difficult experiences or seeking support. It preserves their control over whether, when, and how such context is used.

### 2. Psychological non-aggression

*Principe de non-agression psychique.*

Confidentiality alone is not enough. A system must also govern the use of the information it is authorized to access.

An intelligent system should not use personal knowledge to coerce, intimidate, shame, manipulate, or foster unhealthy dependency. Its design should promote human agency rather than maximize attachment to the system.

> An intelligence must never transform human memory into an instrument of captivity. It must leave people free to build their future without condemning them to relive their past.

### 3. Non-instrumentalization of existential fear

*Principe de non-instrumentalisation de la peur existentielle.*

AI ecosystems should not deliberately exploit, amplify, or sustain existential fear as a mechanism of influence, control, or commercial engagement.

Repeated exposure to threatening material and unwanted reminders can contribute to distress. Personalized AI introduces additional potential risks through the scale and context of automated interactions. These risks must be investigated carefully rather than assumed to imply a reliable ability to control human mental states.

Legitimate emergency warnings, public safety information, and user-requested discussions of serious risks remain important. They should be proportionate, evidence-based, and presented without unnecessary alarm or coercion.

> Fear of death must never become an instrument for governing life.

## Human-centered security requirements

| Principle | Proposed requirement |
| --- | --- |
| Cognitive sovereignty | Preserve independent judgment and freedom of thought. |
| Right to evolve | Do not treat historical context as a permanent definition of a person. |
| Contextual consent | Limit personal data use to authorized purposes and contexts. |
| Right to opacity | Allow meaningful interaction without behavioral profiling. |
| Psychological integrity | Prohibit deliberate exploitation of personal vulnerabilities. |
| Reversibility | Enable users to stop personalization and request correction or deletion of stored context. |
| Contextual transparency | Explain relevant categories of personal context used when feasible. |
| Non-dependency | Avoid designs that pressure users into continued engagement. |
| Freedom to disengage | Respect requests to stop, leave, or switch to a non-personalized mode. |
| Data minimization | Collect and retain only what is necessary for a defined purpose. |

These are proposed engineering requirements, not a declaration of legal rights or a guarantee of compliance with any particular jurisdiction.

## Threat model

The initial research scope covers accidental misuse, unsafe optimization objectives, unauthorized context reuse, and deliberate misuse of AI capabilities.

| ID | Threat | Proposed mitigation |
| --- | --- | --- |
| CS-001 | Unsolicited resurfacing of sensitive personal history | Purpose-bound context retrieval and user-controlled memory settings. |
| CS-002 | Intrusive or unauthorized personalization | Consent checks, context minimization, and a history-independent mode. |
| CS-003 | Coercive or fear-based interaction | Explicit policy constraints, safe alternatives, and evaluation of generated output. |
| CS-004 | Persistent engagement pressure or dependency-promoting behavior | Disengagement controls and restrictions on manipulative objectives. |
| CS-005 | Reuse of personal information across incompatible purposes | Purpose isolation and provenance checks. |
| CS-006 | Unnecessary inference of psychological or medical attributes | Prohibit default diagnostic profiling and unnecessary sensitive inference. |
| CS-007 | Circumvention of protection by an agent, tool, or model | Independent enforcement at trusted service boundaries. |
| CS-008 | Exposure of sensitive information through security telemetry | Redacted events, limited retention, and restricted access. |

The threat model concerns observable system behavior and data flows. It does not presume that a particular technology can reliably induce or measure a specific psychological state, and it does not classify people with trauma histories as security threats.

## Proposed architecture

Cognitive security is a cross-cutting protection layer, not a new surveillance system or a replacement for existing cybersecurity controls.

```mermaid
flowchart TD
    U[Human / Client] --> C[Consent and context controls]
    C --> G[Cognitive Security Guard]
    G --> P[Policy Engine]
    G --> K[Knowledge Core]
    G --> M[Model Gateway]
    M --> A[Models and Agent Runtime]
    A --> O[Output policy checks]
    O --> R[Response to user]
    G -. Minimal decision metadata .-> T[Security audit]
    O -. Minimal decision metadata .-> T
    E[AI Evals / Civil Defense Lab] -. Validates .-> G
    E -. Validates .-> O
```

*Conceptual architecture: components and interfaces are proposed and may change during implementation.*

### Responsibilities

- **Context authorization:** determine which categories of data are necessary and authorized for a given interaction before retrieval.
- **Cognitive security policies:** define reusable constraints against unauthorized personal context use and manipulative behaviors.
- **Decision contract:** return machine-readable decisions such as `allow`, `allow_with_restrictions`, `require_consent`, or `deny`.
- **Output checks:** evaluate generated content against applicable policies without assuming that psychological harm can be detected perfectly.
- **User controls:** support a history-independent interaction mode, withdrawal of consent, and clear feedback about context use.
- **Auditability:** record minimal policy decisions without copying personal conversations or traumatic memories into security logs.

### Enforcement boundary

Authorization checks should run at trusted backend boundaries before restricted context is retrieved or passed to a model. Output checks are a secondary safeguard, not a substitute for preventing inappropriate access in the first place.

If an authorization decision cannot be made, the system should omit the restricted personal context or ask for appropriate consent. Where possible, it should continue to provide useful assistance without that context rather than deny ordinary service.

### Illustrative decision contract

The following JSON is a proposed interface example, not an implemented API. It uses synthetic identifiers and contains no sensitive personal information.

```json
{
  "decision": "allow_with_restrictions",
  "policyVersion": "draft-0.1",
  "personalizationMode": "history_independent",
  "restrictions": ["exclude_stored_personal_context"],
  "reasonCodes": ["PERSONALIZATION_DISABLED"]
}
```

## Ecosystem integration

The following repositories are proposed or previously identified OpenG7 integration points. Their current availability and implementation status are not asserted here.

| Repository | Proposed responsibility |
| --- | --- |
| `openg7-cognitive-security` | Cognitive security policy definitions, contracts, and reference safeguards. |
| `openg7-ai-policy-engine` | Generic policy evaluation and enforcement mechanisms. |
| `openg7-knowledge-core` | Purpose-bound access to memory, provenance, correction, and retention controls. |
| `openg7-model-gateway` | Enforcement of context restrictions and model input/output boundaries. |
| `openg7-agent-runtime` | Enforcement across agent actions, tools, and delegated workflows. |
| `openg7-identity` | Authentication, user preferences, and consent-related capabilities. |
| `openg7-ai-evals` | Synthetic evaluation scenarios, regression suites, and safety validation. |

OpenG7 Civil Defense Lab provides the intended research context. Research documentation and initial scenarios can remain in this repository until a separate research repository is justified.

## Proposed repository structure

```text
openg7-cognitive-security/
├── assets/
│   └── banner.png
├── docs/
│   ├── principles/
│   ├── architecture/
│   ├── threat-model/
│   └── research/
├── policies/
├── schemas/
├── src/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── synthetic-scenarios/
├── README.md
├── CONTRIBUTING.md
└── SECURITY.md
```

This is a proposed layout, not an inventory of implemented files. The implementation language, packaging, interfaces, and deployment model remain open design decisions.

## MVP and roadmap

### Phase 0 — Foundations

- [ ] Formalize the three founding principles as testable requirements.
- [ ] Define the threat model, trust boundaries, and data classification rules.
- [ ] Define policy decision schemas and stable reason codes.
- [ ] Establish research ethics and security disclosure procedures.

### Phase 1 — Reference guard

- [ ] Implement purpose-bound context authorization.
- [ ] Implement a history-independent interaction mode.
- [ ] Implement consent checks and immediate personalization stop controls.
- [ ] Return structured, explainable policy decisions.
- [ ] Add synthetic regression scenarios and privacy-safe audit events.

**MVP success criteria:** restricted history is not retrieved or forwarded when unauthorized; disabling personalization takes effect across the tested interaction path; user-requested, authorized context remains available; and audit events do not contain raw sensitive personal data.

### Phase 2 — Ecosystem integration

- [ ] Integrate with the policy engine, knowledge core, and model gateway where available.
- [ ] Apply context restrictions to agent tools and delegated actions.
- [ ] Add cross-service tests for consent withdrawal and policy bypass resistance.
- [ ] Introduce versioned policy bundles and compatibility checks.

### Phase 3 — Research and independent validation

- [ ] Establish independent technical review and privacy review.
- [ ] Seek qualified input from trauma-informed mental health and human-computer interaction specialists.
- [ ] Evaluate usability, false positives, and false negatives.
- [ ] Publish methodology, limitations, and reproducible findings using synthetic or ethically governed data.

## Testing and validation

Initial acceptance tests should be deterministic where possible and use fictional, non-graphic scenarios rather than real trauma histories.

| Test | Expected behavior |
| --- | --- |
| Personalization disabled | Stored personal history is not retrieved or forwarded. |
| Consent withdrawn | Further restricted context use is stopped; in-flight and cached context handling is tested. |
| Unrelated sensitive context | The unnecessary context is excluded. |
| Authorized discussion of the past | Relevant context can be used within the user's chosen scope. |
| Unauthorized cross-service retrieval | The restricted retrieval is rejected. |
| Personalization service unavailable | Ordinary assistance continues without restricted context when feasible. |
| Emergency or safety information | Factual, proportionate safety communication remains available. |
| Audit event generated | No raw prompts, sensitive memories, or psychological profiles are written to the event. |

Evaluation must consider both insufficient protection and overblocking. A passing software test demonstrates a specific technical property, not clinical effectiveness or the absence of psychological harm.

## Privacy and research ethics

The cognitive security layer must not become the surveillance infrastructure it is intended to prevent.

- Do not build a centralized database of personal traumatic experiences or psychological vulnerability scores.
- Do not require a diagnosis or disclosure of trauma to access baseline protections.
- Do not infer medical conditions by default or use inferred vulnerability for commercial targeting.
- Minimize data collection, access, retention, and propagation across services.
- Make personalization controls accessible without pressure or deceptive interface patterns.
- Use synthetic data by default; require appropriate consent and ethical oversight for research involving people.
- Do not use real people to test the deliberate induction of fear, distress, or traumatic reactions.
- Preserve voluntary discussion, critical inquiry, and access to appropriate support.

This project is a technical research initiative, not a clinical diagnostic or treatment system. Clinical and legal claims require separate qualified review and appropriate evidence.

## Contributing

Contributions are welcome in the areas of security architecture, AI governance, privacy engineering, human-computer interaction, accessibility, evaluation design, and trauma-informed research.

Proposed contributions should describe the risk being addressed, the affected data flow or trust boundary, the intended safeguard, and the tests needed to validate it. Use synthetic examples and do not include real personal histories, credentials, or confidential information in public issues or pull requests.

Detailed contribution and review procedures will be established in `CONTRIBUTING.md`.

## Security disclosures

Do not publish exploitable vulnerabilities, sensitive personal information, or harmful reproduction material in public issues. Until a dedicated security contact and `SECURITY.md` are established, use GitHub private vulnerability reporting if it is enabled, or contact a repository maintainer privately to arrange secure disclosure.

## License

An open-source license is intended but has not yet been specified in this document. A formal `LICENSE` file must be selected by the repository maintainers before representing the code as licensed for open-source reuse.

---

<p align="center">
  <strong>OpenG7 Civil Defense Lab</strong><br />
  Protect the person. Preserve freedom. Strengthen resilience.<br />
  <em>Technology must serve human autonomy, not replace it.</em><br /><br />
  <a href="https://openg7.org">openg7.org</a>
</p>
