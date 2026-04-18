<!--
SYNC IMPACT REPORT
==================
Version change: 0.0.0 → 1.0.0 (initial ratification)
Modified principles: N/A (initial adoption — all principles newly defined)
Added sections:
  - Core Principles (I. Clean Code, II. Simple UX, III. Mobile-First Responsive Design,
    IV. Progressive Web App Compliance)
  - Additional Constraints (technology, performance, accessibility floor)
  - Development Workflow & Quality Gates
  - Governance
Removed sections: None (template placeholders replaced)
Templates requiring updates:
  - ✅ .specify/templates/plan-template.md — Constitution Check section is generic ("[Gates
    determined based on constitution file]") and remains compatible; no edit required.
  - ✅ .specify/templates/spec-template.md — already enforces measurable, technology-agnostic
    success criteria; no edit required.
  - ✅ .specify/templates/tasks-template.md — phase structure already supports the
    accessibility/PWA/responsive task categories implied by these principles; no edit required.
  - ✅ .specify/templates/checklist-template.md — generic structure; no edit required.
  - ✅ CLAUDE.md — already directs assistants to read the current plan for context; no edit required.
Follow-up TODOs: None.
-->

# Finance App Constitution

## Core Principles

### I. Clean Code (NON-NEGOTIABLE)

Code MUST be optimized for the next reader, not the original author.

- Functions, components, and modules MUST have a single, clearly named responsibility;
  any unit exceeding ~50 lines or two levels of nested control flow MUST be decomposed or
  justified inline.
- Names MUST describe intent (`unsettledTransactions`, not `data2`); abbreviations are
  forbidden unless they are domain-standard (e.g., `APR`, `USD`).
- Dead code, commented-out blocks, and speculative abstractions ("we might need this
  later") MUST NOT be merged. YAGNI applies: build for the requirement in front of you.
- Comments MUST explain WHY (constraint, invariant, workaround) — never WHAT. If a
  comment paraphrases the code, delete one of them.
- Linting and formatting MUST run automatically (pre-commit or CI) and a clean run MUST be
  a merge gate. Style debates are settled by the formatter, not by review.
- Duplication is acceptable up to three occurrences; the fourth MUST be refactored.

**Rationale**: A finance application accrues regulatory, tax, and security obligations over
years. Code that is hard to read becomes hard to audit, and hard-to-audit code becomes a
liability. Discipline at write-time is cheaper than archaeology at fix-time.

### II. Simple UX (NON-NEGOTIABLE)

Every screen MUST let the user accomplish their primary task without instructions.

- Each screen MUST have exactly one primary action, visually dominant and reachable with
  the user's thumb on a phone held one-handed.
- Inputs MUST use the most specific mobile keyboard available (`inputmode="decimal"` for
  amounts, `type="email"`, etc.) and MUST format/validate as the user types, not only on
  submit.
- Money, dates, and percentages MUST be displayed in the user's locale and currency; raw
  ISO codes or epoch timestamps are forbidden in the UI.
- Destructive actions (delete, transfer, irreversible state change) MUST require explicit
  confirmation and MUST be reversible via undo for at least 5 seconds where technically
  possible.
- Empty states, loading states, and error states MUST each be designed — never left as the
  framework default. Errors MUST tell the user what to do next, not just what failed.
- New UI surfaces MUST be testable by a first-time user reaching the success state in
  under 60 seconds without external help (verified via the spec's Success Criteria).

**Rationale**: Users come to a finance app to answer a question or make a decision, not to
learn software. Friction in the UX directly translates to abandoned tasks and support
load.

### III. Mobile-First Responsive Design (NON-NEGOTIABLE)

The mobile experience is the product; desktop is a graceful enhancement.

- All layouts MUST be designed and implemented starting at a 360 px viewport width and
  MUST scale up; desktop-first CSS (`@media (max-width: …)`) is forbidden.
- Interactive targets MUST be at least 44 × 44 CSS pixels with at least 8 px of spacing
  from neighboring targets.
- Layouts MUST use fluid units (`rem`, `%`, `clamp()`, `min()`, `max()`, CSS Grid /
  Flexbox); fixed pixel widths on containers are forbidden except for icons and dividers.
- Content MUST remain usable in both portrait and landscape orientations and MUST respect
  device safe areas (notches, home indicators) via `env(safe-area-inset-*)`.
- Text MUST remain legible and layouts MUST not break when the user sets browser font
  size up to 200% or activates OS-level dynamic type.
- The application MUST meet WCAG 2.2 Level AA contrast and focus-visibility requirements
  on every screen — accessibility is part of "responsive," not an afterthought.
- Every feature MUST be verified on at least one real iOS Safari and one real Android
  Chrome device (or BrowserStack equivalent) before merge; emulator-only verification is
  insufficient.

**Rationale**: Personal finance is consulted in line at the grocery store, on a phone, with
one hand, on flaky cellular. A layout that works only on a 15-inch laptop does not serve
the actual user.

### IV. Progressive Web App Compliance (NON-NEGOTIABLE)

The app MUST be installable and reliably usable on every modern mobile browser.

- A valid `manifest.webmanifest` MUST be served with `name`, `short_name`, `start_url`,
  `display: "standalone"`, `theme_color`, `background_color`, and a complete icon set
  including a `512×512` maskable icon and an iOS `apple-touch-icon` (180×180).
- A service worker MUST be registered on first load, MUST cache the application shell, and
  MUST serve a meaningful offline screen for any navigation request that fails.
- The app MUST pass a Lighthouse PWA audit (Installable + PWA Optimized categories) with
  no failing checks on every release branch; the audit MUST be part of CI.
- The app MUST be served exclusively over HTTPS, including in staging environments, since
  service workers and installation prompts require a secure context.
- The app MUST behave correctly when launched from the home screen in standalone mode:
  navigation must not escape the app, and OAuth/redirect flows MUST be designed for
  standalone display mode.
- Updates MUST be applied without user-visible breakage: a new service worker MUST take
  control on the next safe navigation, and the user MUST be notified (non-blocking) when
  a new version is available.
- Browser support floor: latest two major versions of iOS Safari, Android Chrome, Samsung
  Internet, Firefox, and Edge. Features that degrade outside this floor MUST do so
  gracefully, never with a blank screen.

**Rationale**: A PWA delivers app-store reach without app-store friction, but only if the
install and offline guarantees actually hold. Half-implemented PWAs erode user trust faster
than no PWA at all.

## Additional Constraints

- **Performance budget**: Largest Contentful Paint MUST be ≤ 2.5 s and Interaction to
  Next Paint MUST be ≤ 200 ms on a mid-tier Android device (Moto G class) over a
  simulated Slow 4G connection. Initial JavaScript transfer MUST be ≤ 170 KB gzipped.
- **Privacy & security**: No third-party analytics, ad, or tag-manager scripts MUST run
  before the user has consented where the user's jurisdiction requires it. Financial data
  MUST never be logged to console, third-party error trackers, or analytics payloads.
- **Internationalization readiness**: All user-facing strings MUST be externalized; no
  hard-coded English in components. Currency and number formatting MUST use
  `Intl.NumberFormat`.
- **Accessibility floor**: WCAG 2.2 AA is the minimum. New components MUST ship with
  keyboard navigation, visible focus, and screen-reader labels.

## Development Workflow & Quality Gates

- Every feature MUST pass through the spec → plan → tasks → implement flow defined in
  `.specify/templates/`. The plan's Constitution Check gate MUST cite the principles above
  and MUST be re-run after design changes.
- Pull requests MUST include: (1) lint + type-check passing, (2) Lighthouse PWA audit
  result for any change touching the shell or service worker, (3) before/after screenshots
  at 360 px and 768 px widths for any UI change, (4) explicit note when a destructive or
  irreversible action is introduced.
- Any deviation from a principle MUST be recorded in the plan's Complexity Tracking table
  with a justified rationale and a rejected simpler alternative; unjustified deviations
  block merge.
- Code review MUST verify principle compliance, not just correctness. Reviewers SHOULD
  cite the principle by number when requesting changes.

## Governance

- This constitution supersedes ad-hoc conventions, individual preferences, and prior
  undocumented practices. Where it conflicts with another document, this constitution
  wins until that document is updated.
- Amendments MUST be proposed via pull request that (a) edits this file, (b) updates the
  Sync Impact Report comment at the top, (c) bumps the version per the policy below, and
  (d) updates any dependent template flagged in the report.
- **Versioning policy** (semantic):
  - **MAJOR**: A principle is removed, redefined in a backward-incompatible way, or
    governance rules change in a way that invalidates prior decisions.
  - **MINOR**: A new principle or section is added, or an existing principle is materially
    expanded.
  - **PATCH**: Wording, clarification, typo, or non-semantic refinement.
- Compliance MUST be reviewed at every PR; a quarterly audit SHOULD additionally sample
  recent merges for principle drift and file follow-up tasks for any violations found.
- Runtime development guidance for AI assistants and contributors lives in `CLAUDE.md` and
  the `.specify/templates/` directory; those files MUST remain consistent with this
  constitution.

**Version**: 1.0.0 | **Ratified**: 2026-04-18 | **Last Amended**: 2026-04-18
