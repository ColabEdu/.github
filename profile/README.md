# ColabEdu — Pedagogy as Code & Sovereign Educational AI

[![OPS Version](https://img.shields.io/badge/OPS%20Standard-v0.9.17-blue.svg)](https://github.com/ColabEdu/ce-specs-registry)
[![License](https://img.shields.io/badge/OPS%20License-Apache%202.0-orange.svg)](https://github.com/ColabEdu/ce-specs-registry/blob/main/LICENSE)
[![Documentation](https://img.shields.io/badge/Docs-colabedu.org-0ea5e9.svg)](https://colabedu.org)
[![Platform](https://img.shields.io/badge/Platform-colabedu.net-14b8a6.svg)](https://colabedu.net)

**ColabEdu** builds open standards and sovereign AI infrastructure for education. We separate our **100% open specification ecosystem** ([colabedu.org](https://colabedu.org)) from our **institutional & government platform** ([colabedu.net](https://colabedu.net)), ensuring interoperability without vendor lock-in.

---

## 🌍 Our Mission: Equity, Inclusion & Educational Sovereignty

EdTech has too often fragmented classrooms with disconnected apps and opaque black-box AI. ColabEdu is built around four commitments:

- **👩‍🏫 For Educators — Reclaiming Time & Sovereignty:** AI Copilots and deterministic rubric grading (`Grading V2`) that reduce bureaucratic burden while keeping teachers in 100% control of criteria, classroom directives, and final grades.
- **🎓 For Students — A Safe Space to Learn:** Interactive lessons and Socratic Tutors that guide students step-by-step without giving away answers, honoring authentic classroom modalities (handwritten scans, oral audio, and interactive widgets).
- **🤝 For Underserved, Immigrant & Newcomer (ELL) Communities:** Dual-language Socratic guidance that breaks language barriers in STEM and humanities, paired with **Equity Grants & Sponsored Memberships** so underserved schools can access high-performance educational AI at zero cost.
- **🏛️ For Governments & School Districts:** Federated governance, strict **GDPR & FERPA** compliance, ephemeral evaluation, and zero training on student submissions—eliminating subjective grading variance and preventing *pedagogical drift* across rural and metropolitan classrooms.

---

## 📐 Open Pedagogy Specification (OPS)

The **Open Pedagogy Specification (OPS)** treats curriculum, assessment, and didactic governance as versioned, Git-auditable code (*Pedagogy as Code*).

- **Formal Contracts:** YAML schemas compiled to **JSON Schema Draft 2020-12** in [`ColabEdu/ce-specs-registry`](https://github.com/ColabEdu/ce-specs-registry) (Apache 2.0).
- **Multi-Layer Architecture:**
  - **Taxonomy & Standards:** `Taxonomy`, `StandardSpec`, `SubjectArea`, `NormativeMatrix`, `SubjectArchetype`
  - **Content & Learning (C0/LMS):** `InteractiveLesson`, `ResourceLearning`
  - **Assessment & Grading (C0–C2):** `BlockRubric`, `Recipe`, `ExerciseSpec`, `AssessmentItem`, `ExerciseType`, `ArchetypeCatalog`
  - **Curriculum & Governance (C3/Meta):** `CourseSpec`, `PathwayTemplate`, `Directive`, `Persona`, `OerRepositoryProfile`
- **Global Standards Grounding:** Designed for statutory alignment across **LOMLOE & EBAU/EvAU** (Spain), **SEP / MCCEMS** (Mexico), **California CDE**, **College Board AP**, **IB Diploma**, and **OECD PISA** competency scales.

---

## 🚀 How to Adopt & Promote Open OPS

1. **Explore the Schema Registry:** Inspect and validate the canonical OPS v0.9.17 schemas in [`ColabEdu/ce-specs-registry`](https://github.com/ColabEdu/ce-specs-registry) (`pnpm test`).
2. **Read the Docs & Live Catalog:** Browse the [OPS Whitepaper](https://colabedu.org/en/oas-spec/), the [OPS YAML Reference](https://colabedu.org/en/specs-repository/oas-yaml-reference/), and [500+ interactive lessons & exam simulations](https://colabedu.org/catalog).
3. **Integrate Without Lock-In:** Implement OPS YAML/JSON contracts in your own LMS, LTI Advantage v1.3 tools, or open-weight LLM pipelines.
4. **Collaborate on Standards & Inclusion:** Open issues or PRs in [`ce-specs-registry`](https://github.com/ColabEdu/ce-specs-registry) to propose new regional taxonomies, accessibility extensions, or multilingual pedagogical profiles.

---

## 🔗 Ecosystem Links

| Resource | Description | Link |
|---|---|---|
| **OPS Registry (Open Source)** | Canonical YAML & JSON Schemas (Apache 2.0) | [github.com/ColabEdu/ce-specs-registry](https://github.com/ColabEdu/ce-specs-registry) |
| **Open Standard & Docs** | Whitepaper, YAML Reference & Live Catalog (EN / ES) | [colabedu.org](https://colabedu.org) |
| **ColabEdu Platform** | Sovereign AI Suite for Schools, Districts & Governments | [colabedu.net](https://colabedu.net) |
