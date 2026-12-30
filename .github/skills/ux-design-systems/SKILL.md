---
name: ux-design-systems
description: Produce implementation-ready UX specifications for product flows and interfaces, including information architecture, interaction states, responsive behavior, accessibility, and design-system alignment. Use for new or revised user experiences.
---

# UX Design & Interaction Systems

## Goal
Translate product requirements into a coherent, testable experience. Design the whole interaction, not only the happy path. Follow existing design-system and repository conventions; do not invent a parallel visual language.

## Workflow

### 1. Establish context
Read the product brief, acceptance criteria, existing screens/components, design tokens, navigation patterns, and platform constraints. Identify the primary task, user mental model, frequency, risk, and environment. Flag missing product decisions instead of silently deciding them.

### 2. Map the experience
Define entry points, prerequisites, exit destinations, shortest successful path, information hierarchy, primary/secondary actions, navigation/back behavior, interruption/resume/cancellation, and authentication/authorization boundaries. Use a flow diagram when it reduces ambiguity.

### 3. Specify states and transitions
Cover applicable initial/populated, loading/delayed, empty/first-use, validation, recoverable/terminal failure, success, disabled, permission-denied, offline, and expired states. Specify retry, duplicate submission, cancellation, and resume behavior. For async operations, explain progress and confirmation; never imply success before confirmation.

### 4. Define content and interaction
Specify labels, helper text, validation timing, error recovery, confirmation language, and destructive-action safeguards. Use plain consistent language. Make errors actionable and preserve user input when safe. Avoid unexplained jargon and ambiguous icons.

### 5. Apply design-system discipline
Reuse components, semantic tokens, typography, spacing, elevation, and motion patterns. Maintain consistent grouping and responsive behavior. Do not introduce a new component/token when an existing primitive works. Document genuine system gaps and the smallest proposed extension.

### 6. Accessibility and localization
Specify keyboard/focus order, visible focus, screen-reader names/announcements, contrast, target sizes, reduced motion, and non-color status cues as relevant. Account for text expansion, RTL/LTR direction, localized numbers/dates, and mixed-direction content. Do not assume translated strings fit the source layout.

### 7. Deliver the spec
Include context/design intent; user flow/navigation; screen/component hierarchy; interaction/state matrix; content/validation rules; responsive behavior; accessibility/localization; reused components/tokens and gaps; open decisions; implementation checklist. Edit only the delegated design artifact. Do not claim to modify Figma unless a tool actually did so.

## Review before handoff
Walk through the happy path and at least one failure/recovery path. Map every acceptance criterion to an interaction. Ensure engineering need not invent state transitions or copy.
