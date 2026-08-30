# DesMania

DesMania is a 360px pre-payment diagnostics booking-flow prototype built with React, Vite, TypeScript, and CSS Modules.

It is the demonstration layer in a three-part design-to-interface pipeline:

- [Dopamine Design Harness](https://github.com/yashsharma1mg/dopamine-design-harness) governs the agent's design workflow.
- [Dopamine 2.0](https://github.com/yashsharma1mg/dopamine-2.0) provides the token and component system.
- This repository demonstrates the resulting diagnostics checkout experience and preserves the design reasoning behind it.

This is a local, deterministic prototype for interaction and visual-fidelity review. It is not a production checkout, payment integration, or persistent booking system.

## Preview

The primary coded experience is the Current Checkout mode:

![Current Checkout Full Page QC](docs/assets/current-checkout-full-page-qa.png)

The repository also includes a separate preparation-guide concept preview:

![Prep Guide Sheet v2 CTA QA](docs/assets/prep-guide-sheet-v2-cta-qa.png)

## Demo Path

The implemented pre-payment flow is:

```text
Cart
  -> Select Patient sheet
  -> Add Patient sheet, optional
  -> Select Slot sheet
  -> Choose Address page, optional
  -> Booking Details sheet
```

The `Proceed to pay` CTA is a visual endpoint. Payment and Booking Summary are not implemented in this milestone.

## Implemented Behavior

- Fixed 360px mobile shell with page scrolling.
- Cart page with tests, preparation guidance, savings, coupons, NeuCoins, additional services, bill summary, and sticky CTA.
- Bottom-sheet navigation for patient selection, adding a patient, slot selection, and booking details.
- Local selection state for patients, address, slot, day, services, and bill-summary expansion.
- Address selection with return to the calling sheet.
- Slot selection with day pills, time-of-day groups, surcharge display, and a high-demand badge.
- Current Checkout and Prep Guide Sheet v2 preview modes.
- Local design-system primitives for Button, Badge, and Icon.

## Visual-Only And Simplified Behavior

The following controls exist to communicate the intended design but are not complete production behaviors:

- Payment, search, Add Address, carousel Add buttons, coupon navigation, and NeuCoins redemption are visual-only.
- Some patient stepper controls are visual-only.
- Patient form values are not persisted; the prototype uses deterministic local data.
- Patient selection is simplified and is not maintained as a separate mapping for each test.
- Changing the selected day does not load a different slot inventory.
- Booking Details currently displays the selected time with a fixed `Today` label.
- Pricing data is illustrative. The fixed bill-line breakdown is not a production billing calculation.

## Out Of Scope

- Payment page and payment processing.
- Booking Summary and booking confirmation.
- Backend or API integration.
- Persistent user, cart, or session storage.
- Responsive tablet and desktop layouts.
- Production validation of clinical, scheduling, payment, or pricing rules.

## Design-System Record

This repository is also a record of how the checkout was deconstructed, specified, audited, implemented, iterated, and verified.

```text
tokens/                Token source and hierarchy notes
specs/                 Component and checkout-screen specifications
cache/                 Token audits, measured values, and decisions
flows/                 Diagnostics checkout flow model
skills/                Repeatable Figma-to-spec workflow instructions
components/            Local Button, Badge, and Icon primitives
src/checkout/          Checkout app, local state machine, and screens
src/assets/checkout/   Local checkout assets and illustrations
docs/                  Handoff notes and QA evidence
```

The design-system workflow separates specification from implementation. `component-god` translates inspected Figma frames into component specs; `token-police` checks token references, literal values, and required states; `ds-team` coordinates the workflow and preserves cache notes.

## Architecture

`CheckoutApp` is the root local state machine. It renders the fixed shell, current page, active bottom sheet, preview mode, and local selection state. There is no router, server API, or database.

This architecture is intentional for a visual prototype: state transitions are deterministic, the coded flow is easy to inspect, and the design evidence remains alongside the implementation.

## Verification Status

| Area | Status | Evidence |
| --- | --- | --- |
| Production build | Passing | `npm run build` completes the TypeScript and Vite build. |
| Browser QA | Complete for prototype scope | Manual checks are recorded in [`docs/qa-results.md`](docs/qa-results.md). |
| Current Checkout visual QA | Complete for prototype scope | 360px full-page capture and overflow checks are recorded. |
| Pre-payment interaction path | Complete for prototype scope | Cart through Booking Details is documented and manually checked. |
| Automated test suite | Not present | The package does not define an `npm test` script. |
| Production checkout behavior | Not implemented | Payment, booking confirmation, persistence, and APIs are intentionally absent. |

The QA record covers visual dimensions, overflow, preview modes, and the documented happy path. It is not a production accessibility, payment, clinical, or backend certification.

## Documentation Map

- [Checkout Flow](docs/checkout-flow.md)
- [Implementation Notes](docs/implementation-notes.md)
- [Preparation Guide Iterations](docs/preparation-guide-iterations.md)
- [QA Results](docs/qa-results.md)
- [Diagnostics Checkout Flow Model](flows/DiagnosticsCheckout.md)

## Quick Start

Requirements: Node.js and npm.

```bash
npm ci
npm run dev
```

Open the URL printed by Vite. For a production build:

```bash
npm run build
```

## Asset Attribution And Rights

The checkout includes local Figma-derived and 1mg/TATA 1mg brand assets for prototype review. See [`LICENSE-ASSETS.md`](LICENSE-ASSETS.md) for the asset scope and attribution restrictions.

## License

Original source code is licensed under the [Apache License 2.0](LICENSE). Checkout assets, screenshots, Figma-derived designs, 1mg branding, and third-party content are excluded from that license as described in [`LICENSE-ASSETS.md`](LICENSE-ASSETS.md). Dependencies retain their own licenses.
