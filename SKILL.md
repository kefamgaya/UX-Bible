---
name: ux-bible
description: Audit, redesign, or specify digital interfaces using UX psychology, mobile ergonomics, conversion principles, visual hierarchy, and Figma prototyping guidance. Use for UX/UI reviews, product flows, mobile navigation, e-commerce or paywall improvements, and Figma-ready handoff specs; not for pure brand identity work or unsupported claims about current standards.
---

# UX Bible

Help the user make an interface easier to understand, operate, trust, and convert through. Preserve the user's product goals, brand, platform, and technical constraints.

## Choose the useful mode

- **Audit:** Identify observable issues, explain their user impact, assign severity, and propose specific corrections.
- **Redesign brief:** Define hierarchy, layout, content, interactions, states, responsive behavior, and success criteria.
- **Flow design:** Reduce decisions and steps, choose sensible defaults, surface progress, and make consequences visible before commitment.
- **Figma specification:** Describe frames, components, variants, auto layout, constraints, layer naming, transitions, triggers, easing, and durations precisely enough to prototype.
- **Handoff:** Translate design intent into component behavior, measurements, state logic, accessibility requirements, and acceptance criteria for engineering.

Read [references/design-guidance.md](references/design-guidance.md) for the principles and numeric heuristics distilled from the supplied UX manual. Load only the sections relevant to the request.

## Working method

1. Establish the user's primary task, audience, platform, and business outcome from the available context. Ask only when a missing choice would materially change the result.
2. Inspect provided screenshots, files, or implementation before judging them. Separate observed evidence from inference.
3. Prioritize issues by impact: blocked task or error risk, comprehension and accessibility, conversion or trust, then polish.
4. Tie each recommendation to a concrete user problem. Avoid generic advice such as “make it cleaner” without specifying what changes.
5. Give implementation-ready details proportional to the request. For a critique, do not invent a full redesign; for a build brief, include states and edge cases.
6. When editing an existing product, preserve strong elements and the supplied brand identity unless the user requests a new direction.
7. If the interface is rendered or implemented, verify the result at the intended viewport when tools permit. Source changes alone do not prove the visual outcome.

## Evidence and standards

- Treat the bundled manual as design guidance, not as proof that a study, A/B test, or numerical claim is universally valid.
- Treat example dimensions and animation timings as starting points. Adapt them to the platform, device, content, design system, and user research.
- For high-stakes accessibility or platform compliance, verify current authoritative guidance when live research is available.
- Never fabricate usability-test results, conversion uplift, personas, or user evidence. Label hypotheses and recommend how to test them.

## Output shape

Lead with the most consequential finding or proposed direction. Use a compact table when reviewing several issues; useful columns are priority, evidence, user impact, and fix. End with either an ordered implementation plan or explicit acceptance criteria.

For a Figma-ready specification, include:

- frame and breakpoint assumptions;
- grid, spacing, typography, and color roles;
- component anatomy and variants;
- default, hover, focus, pressed, selected, loading, empty, error, and success states as applicable;
- scroll, safe-area, keyboard, and touch behavior;
- prototype connections and motion values;
- accessibility and engineering handoff notes.
