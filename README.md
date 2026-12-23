# Bundal's Trial

### Turning cryptographic trust and blockchain-backed information into accessible augmented-reality experiences

> **Vision:** Build an inclusive, intelligent assistive platform that translates complex digital and physical-world information into personalized audio, haptic, visual, and augmented-reality guidance, helping blind and visually impaired people, alongside people with other disabilities, navigate information and environments with greater confidence and independence.

**Status:** Concept / research and development · **Target:** 99% accuracy on clearly defined, independently evaluated tasks (not yet achieved or verified) · **Focus:** Accessibility, AI, AR, cryptography, blockchain, human-centered design

---

## Table of contents

1. [Overview](#overview)
2. [The problem](#the-problem)
3. [Our proposed solution](#our-proposed-solution)
4. [Who it is for](#who-it-is-for)
5. [Core objectives](#core-objectives)
6. [Planned capabilities](#planned-capabilities)
7. [How the system is envisioned to work](#how-the-system-is-envisioned-to-work)
8. [Proposed architecture](#proposed-architecture)
9. [Suggested technology stack](#suggested-technology-stack)
10. [Accuracy and evaluation](#accuracy-and-evaluation)
11. [Accessibility by design](#accessibility-by-design)
12. [Security, privacy and ethical safeguards](#security-privacy-and-ethical-safeguards)
13. [Development roadmap](#development-roadmap)
14. [Getting started](#getting-started)
15. [Proposed repository structure](#proposed-repository-structure)
16. [Contributing](#contributing)
17. [Limitations and safety](#limitations-and-safety)
18. [References](#references)
19. [License and contact](#license-and-contact)

---

## Overview

**Bundal's Trial** is a proposed research-driven software project exploring how **artificial intelligence (AI), augmented reality (AR), computer vision, cryptography, and blockchain** can work together to create more accessible experiences.

The central idea is to **convert cryptographically verified digital information and real-world observations into an accessible, interactive AR vision board**. The “vision board” is not limited to a visual screen: it is intended to have equivalent **spoken, tactile/haptic, high-contrast, and simplified interaction modes** so that users who cannot see a display can still benefit.

Rather than assuming AR restores vision, the platform aims to provide **alternative ways to perceive and understand information**. It may also support accessible training and rehabilitation activities, where appropriately designed with specialists. It is **not a medical treatment or a cure for disability**.

This README describes the **intended product and a proposed implementation plan**, not a claim that the complete application or its features already exist.

## The problem

Many digital systems and physical spaces present information primarily through sight, complex interfaces, or inaccessible workflows. People with visual, hearing, motor, cognitive, or multiple disabilities can face barriers when interpreting information, locating relevant objects, understanding their surroundings, or independently using digital services.

At the same time, blockchain and cryptographic systems can present data in technical formats that are difficult for non-specialists to interpret. A trustworthy record is not automatically an accessible one.

**The opportunity:** make information both **verifiable** and **usable**, with outputs tailored to individual accessibility preferences.

## Our proposed solution

Build a modular assistive application that can:

1. **Receive information** from a camera, accessible user input, approved APIs, or a cryptographically signed record.
2. **Verify provenance** where appropriate using signatures, hashes, or verifiable credentials. Blockchain anchoring is optional, not a requirement for every interaction.
3. **Interpret context** using AI, OCR, object recognition, and structured-data parsing.
4. **Translate meaning** into an accessible representation, such as speech, vibration patterns, large text, simplified cards, or AR annotations.
5. **Let users control the experience** through voice, screen-reader-compatible controls, switches, or touch.
6. **Measure reliability** with task-specific tests, real user feedback, and explicit uncertainty reporting.

### Why combine these technologies?

| Component | Intended role |
| --- | --- |
| **AI and computer vision** | Interpret camera scenes, text, objects, and structured information. |
| **AR** | Place contextual cues or guidance in the environment for users who benefit from visual overlays. |
| **Audio and haptics** | Deliver equivalent nonvisual guidance for blind users. |
| **Cryptography** | Check integrity, authenticity, and provenance of information. |
| **Blockchain (optional)** | Anchor proofs or audit events when a decentralized trust model is genuinely useful. |
| **Accessibility engineering** | Ensure the product works across different abilities, devices, and input methods. |

> **Design principle:** Blockchain establishes *trust in data provenance*; it does not establish that AI interpretation is correct. AR provides a presentation layer; it does not substitute for accessible audio or haptic experiences.

## Who it is for

- **Blind users:** screen-reader support, spoken descriptions, voice commands, and haptic cues.
- **People with low vision:** magnification, contrast controls, adjustable labels, and optional AR overlays.
- **Deaf or hard-of-hearing users:** captions, text alerts, visual and haptic notifications.
- **People with motor disabilities:** hands-free interactions, switch access, large touch targets, and adjustable timing.
- **People with cognitive or learning disabilities:** plain-language explanations, consistent workflows, and reduced information overload.
- **Caregivers, educators, accessibility researchers, and rehabilitation professionals:** opt-in configuration and evaluation tools, with user consent.

Needs vary within each group. Features must be validated with people who would actually use them.

## Core objectives

- Make verified and real-world information easier to understand.
- Prioritize user independence, choice, dignity, and safety.
- Provide **nonvisual-first** interaction for blind users rather than relying on AR graphics alone.
- Create a modular application that can operate without blockchain for everyday tasks.
- Protect sensitive data with privacy-preserving architecture.
- Pursue **99% performance on explicitly defined evaluation metrics** as a research goal, without making blanket accuracy or safety guarantees.
- Keep the design extensible for different disabilities and assistive devices.

## Planned capabilities

The following are **proposed features**, not confirmed implementations:

### 1. Accessible AR vision board
- Context-aware overlays for users who can benefit from visual guidance.
- Equivalent audio narration and haptic summaries.
- Adjustable layout, font size, contrast, and interaction density.
- A board of verified information cards with accessible descriptions.

### 2. AI-assisted environmental understanding
- Object and scene recognition.
- OCR and text-to-speech for printed content.
- Contextual summaries with confidence or uncertainty indicators.
- Optional hazard notifications, subject to rigorous safety testing.

### 3. Cryptographic information articulation
- Parse machine-readable signed statements or records.
- Verify signatures and content integrity.
- Convert verified records into understandable, accessible summaries.
- Clearly distinguish **verified source authenticity** from **unverified factual correctness**.

### 4. Personalized multimodal interface
- Voice input and speech output.
- Haptic feedback where device hardware supports it.
- Captioned, high-contrast, and simplified modes.
- User-defined accessibility preferences stored securely.

### 5. Optional rehabilitation and learning support
- Accessible practice exercises and progress tracking.
- Customizable activities developed with accessibility and rehabilitation professionals.
- No diagnosis, treatment recommendation, or promise of functional recovery.

## How the system is envisioned to work

**Example A: Reading a signed accessibility notice**

1. The user opens a digital notice or scans a supported marker.
2. The application reads the notice and its signature metadata.
3. A verification component checks whether the signature is valid.
4. The system presents a concise plain-language summary.
5. The user receives the content through speech, accessible text, or an AR card.
6. The interface reports verification status separately from the content summary.

**Example B: Understanding a nearby object**

1. The user grants camera permission.
2. A local or approved remote vision model analyzes a frame.
3. The system identifies a possible object and reports uncertainty.
4. The result is conveyed through audio or haptics; an optional AR label is available.
5. The user can request more detail or dismiss the result.

**Important:** These are proposed user journeys, not verified demonstrations. Object recognition must not be presented as reliable obstacle avoidance or navigation without separate safety validation.

## Proposed architecture

```text
Camera / microphone / accessible controls / signed data / approved APIs
                              |
                              v
                   Input and consent layer
                              |
                +-------------+-------------+
                |                           |
                v                           v
       AI interpretation            Signature / proof
       OCR / vision / NLP             verification
                |                           |
                +-------------+-------------+
                              |
                              v
                   Context and policy layer
                 uncertainty / permissions
                              |
                              v
                   Accessibility renderer
          +-------------------+-------------------+
          |                   |                   |
          v                   v                   v
      Audio / TTS        Haptic feedback      Visual / AR UI
                              |
                              v
                     User feedback / tests

Optional: encrypted storage and blockchain proof anchoring
```

### Architectural principles

- Prefer **on-device inference** for sensitive camera and microphone data when practical.
- Make blockchain an **optional adapter**, not a bottleneck or a dependency for safety-critical interaction.
- Keep signed-data verification independent from AI summarization.
- Support offline or degraded modes where possible.
- Record only necessary telemetry, with consent and retention limits.
- Never put raw medical, biometric, location, or identity data on a public blockchain.

## Suggested technology stack

**These are candidate technologies to evaluate, not installed dependencies or a finalized stack.**

| Layer | Candidate technologies | Why consider them |
| --- | --- | --- |
| Mobile app | Kotlin + Jetpack Compose (Android) | Native accessible mobile interface. |
| Cross-platform alternative | Flutter | Shared mobile UI if accessibility testing meets requirements. |
| AR | ARCore / Unity AR Foundation | Spatial overlays on compatible devices. |
| Computer vision | Python, OpenCV, PyTorch, ONNX Runtime | Prototyping and deploying perception models. |
| OCR | ML Kit or Tesseract | Extract text from images. |
| Speech | Platform text-to-speech and speech recognition | Audio-first access and voice commands. |
| Backend | Python + FastAPI | Optional APIs, inference orchestration, and validation. |
| Database | SQLite (local), PostgreSQL (server) | Preferences and authorized structured records. |
| Cryptography | Audited platform crypto libraries | Hashing, signature verification, and secure key management. |
| Credentials | W3C Verifiable Credentials model | Structured claims with verifiable provenance. |
| Optional blockchain | EVM-compatible test network or permissioned ledger | Experiment with anchoring hashes or audit proofs. |
| Testing | pytest, Android UI tests, accessibility audits | Automated and human-centered evaluation. |
| CI/CD | GitHub Actions | Lint, test, and build automation. |

**Recommended MVP choice:** Start with **Android/Kotlin + camera/OCR + text-to-speech + accessible controls**, then add signed-record verification. Introduce AR and blockchain only after validating the core accessibility experience.

## Accuracy and evaluation

### The 99% goal

**99% is an aspirational target, not a measured result.** A single percentage cannot describe every aspect of a system involving object recognition, OCR, speech, AR, and cryptographic verification.

Define separate metrics before making claims:

| Capability | Example metric | Evaluation approach |
| --- | --- | --- |
| OCR | Character error rate / word accuracy | Labeled documents across fonts and lighting. |
| Object recognition | Precision, recall, and class-wise F1 | Representative labeled environments and devices. |
| Speech recognition | Word error rate | Diverse accents, noise levels, and speaking styles. |
| Signature verification | Correct accept/reject behavior | Valid, invalid, expired, revoked, and tampered fixtures. |
| Accessible task completion | Success rate and user-reported usability | Consented studies with users across disability groups. |
| Latency | End-to-end response time | Real devices, offline and online conditions. |
| Safety | Missed-hazard and false-alarm rates | Controlled, independently reviewed tests. |

**Before claiming “99% accuracy,” publish:** dataset composition, sample size, test protocol, metric definition, confidence intervals, subgroup results, hardware, failure cases, and reproducible evaluation code. A 99% score on one narrow test must not be generalized to all tasks or users.

### Acceptance gates

- No unqualified safety or medical claims.
- No production navigation or hazard-avoidance release without independent safety review.
- Accessibility testing with users who have lived experience.
- Privacy and security review before collecting sensitive data.
- Publicly documented limitations and known failure modes.

## Accessibility by design

We intend to align relevant web interfaces with **WCAG 2.2** and test native experiences using platform accessibility tools and real users.

- Screen-reader labels, logical focus order, and accessible status messages.
- Audio descriptions for every essential visual-only AR element.
- Captions or text equivalents for audio alerts.
- Contrast and text resizing controls.
- Keyboard, switch, touch, and voice interaction where supported.
- Adjustable feedback intensity and reduced-motion options.
- Simple language, predictable navigation, and clear error recovery.
- No dependence on color, sound, gestures, or visual cues alone.

## Security, privacy and ethical safeguards

1. **Consent first:** Explain what camera, microphone, location, and data access are used for.
2. **Data minimization:** Collect only what a feature requires.
3. **Local processing where feasible:** Avoid unnecessary transfer of environmental images or sensitive records.
4. **Encryption and key management:** Use maintained, audited libraries; never invent custom cryptographic algorithms.
5. **Proofs, not personal records, on-chain:** Prefer off-chain encrypted data and minimal on-chain hashes only when justified.
6. **Revocation and updates:** Account for outdated or revoked credentials.
7. **Clear trust boundaries:** A valid digital signature does not prove that an issuer's claim is true.
8. **Accessible consent and deletion:** Users should be able to inspect and delete stored information where applicable.
9. **Threat modeling:** Consider spoofed inputs, prompt injection, misleading overlays, model errors, and unauthorized access.
10. **Human oversight:** Avoid presenting model output as medical advice or guaranteed physical safety guidance.

## Development roadmap

- [ ] **Phase 0: Discovery** — Interview potential users, accessibility experts, and rehabilitation professionals; refine use cases and success metrics.
- [ ] **Phase 1: Accessible MVP** — Build an Android prototype with accessible controls, OCR, text-to-speech, and user feedback.
- [ ] **Phase 2: AI interpretation** — Add constrained object/scene recognition and uncertainty messaging.
- [ ] **Phase 3: Trust layer** — Verify signed information and present provenance in plain language.
- [ ] **Phase 4: AR and multimodal interaction** — Add optional AR overlays, haptics, and personalization.
- [ ] **Phase 5: Security and usability evaluation** — Conduct accessibility audits, privacy review, and controlled studies.
- [ ] **Phase 6: Performance optimization** — Benchmark task-specific metrics against pre-registered targets.
- [ ] **Phase 7: Pilot** — Run a limited, consent-based pilot only after appropriate reviews.

*Unchecked boxes indicate planned work, not a statement of implementation status.*

## Getting started

This repository currently documents a **project concept and proposed architecture**. No runnable installation, dependency manifest, or verified setup commands are specified here.

To explore the repository:

```bash
git clone https://github.com/JS-code7/Bundal-s-Trial.git
cd Bundal-s-Trial
```

As implementation is added, this section should include prerequisites, environment setup, development commands, device requirements, test instructions, and a working demo.

**Suggested first milestone:** Create a minimal accessible Android application that reads text from a camera image aloud, provides screen-reader-friendly controls, and logs no images by default.

## Proposed repository structure

```text
Bundal-s-Trial/
├── README.md
├── docs/                 # Architecture, accessibility, threat model
├── mobile/               # Android app and accessible UI
├── ai/                   # OCR, vision models, evaluation scripts
├── backend/              # Optional API services
├── trust/                # Signature and credential verification
├── ar/                   # Optional AR experiments
├── tests/                # Automated tests and evaluation fixtures
└── .github/              # Issue templates and CI workflows
```

*Illustrative structure only; folders may not exist yet.*

## Contributing

We welcome contributions from developers, designers, accessibility advocates, researchers, and people with lived experience of disability.

Suggested contribution areas:
- Accessibility research and inclusive UX design.
- Android, AI, AR, and assistive interaction prototypes.
- Secure cryptographic verification and privacy reviews.
- Reproducible evaluation datasets and test methodologies.
- Documentation, localization, and usability testing.

**Contribution workflow (proposed):** Open an issue describing the problem, discuss accessibility and privacy implications, create a focused branch, add tests/documentation, and submit a pull request. Do not upload private health information or identifiable user recordings to issues.

## Limitations and safety

- **Research concept:** Features and performance described here are proposed unless explicitly marked as implemented.
- **No medical claims:** This project does not restore sight, cure disabilities, or replace professional rehabilitation or healthcare.
- **No guaranteed accuracy:** AI models can misidentify objects, text, or situations.
- **Not a mobility aid replacement:** Do not rely on prototypes for street crossing, obstacle avoidance, emergency response, or other safety-critical navigation.
- **AR is not universally accessible:** Blind users must have an equivalent nonvisual experience.
- **Blockchain is not a truth engine:** Cryptographic proofs can verify provenance and integrity, not the real-world truth of a statement.
- **User-specific needs matter:** There is no single interface suitable for every disability.

## References

The following standards and documentation are useful starting points for the proposed design:

- [W3C Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/)
- [Google ARCore documentation](https://developers.google.com/ar)
- [W3C Verifiable Credentials Data Model v2.0](https://www.w3.org/TR/vc-data-model-2.0/)

These references inform design choices; they do **not** imply that this repository already complies with any standard.

## License and contact

**Repository:** [JS-code7/Bundal-s-Trial](https://github.com/JS-code7/Bundal-s-Trial)

**Maintainer:** Repository owner / contributors (see GitHub profile and commit history).

**License:** Not specified. Add a `LICENSE` file before claiming an open-source license or granting reuse rights.

For questions, ideas, or collaboration, please use the repository's GitHub Issues or Discussions if enabled.

---

### Our commitment

**Technology should expand access, not create new barriers.** Bundal's Trial explores how trustworthy information, intelligent interpretation, and multimodal interfaces can help more people participate independently in the digital and physical world.

*Built around accessibility, trust, user choice, and responsible innovation.*
