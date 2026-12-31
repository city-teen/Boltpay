# Project memory

## Product intent & audience

- Sidra Pay / "Pay Snap" branded exchange-rate board for UAE→India remittance rates.
- End-users view current remittance rates; operator-facing daily manual rate update capability.
- Branding matters to the user: app header carries a custom logo image (supplied by user).

## Brand personality & voice

- Professional, financial-services tone.
- User communicates in Malayalam; UI labels in English. Possibly bilingual context.
- Brand name in header may be "Pay Snap" (from latest logo swap); earlier referred to as Sidra Pay — confirm canonical name.

## Visual design & UX direction

- Vite + React + Tailwind + lucide-react (per `.bolt/prompt`); `@/` path alias.
- Header: logo displayed top-left in a small, clearly visible frame — replaced the previous camera icon with the user-supplied logo image.
- Rate card is the primary element; secondary rate info cards beneath.
- Yellow notice banner directly below rate card for high visibility, with lucide-react `Info` icon; text: "This rate applies only for amounts above 25,000 Rs".
- Production-grade, non-cookie-cutter aesthetics.

## Decisions, constraints & rationale

- Logo placement in header top-left chosen to mirror typical brandmark position; sized small but legible.
- Minimum-amount threshold (25,000 Rs) surfaced as prominent notice under the rate card so users see rate applicability before acting.

## Open questions & assumptions

- Canonical brand name: "Pay Snap" vs "Sidra Pay".
- Whether logo is stored as a local asset or external URL; long-term asset handling.
- Whether UI should be bilingual (Malayalam + English) or English-only.
- Manual rate-update workflow (form, auth, persistence) not yet defined.
- Whether the 25,000 Rs threshold and notice text are configurable or hardcoded.
- Rate source and update cadence beyond "daily manual."