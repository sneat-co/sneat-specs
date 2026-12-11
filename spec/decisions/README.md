---
format: https://specscore.md/decisions-index-specification
---

# Decisions

## Decisions

| # | Decision | Status | Date | Tags | Affected |
|---|----------|--------|------|------|----------|
| [0001](0001-unified-invite-and-rsvp-model.md) | Unified invite & RSVP model | Approved | 2026-06-29 | invitus, eventius, rsvp, identity | `eventius/eventius-mvp`, `eventius/eventius-bot`, `eventius/mini-products/rsvp-express` |
| [0002](0002-reserved-extension-space-ids.md) | Spaceless system namespace for global extension records | In Review | 2026-06-29 | — | `reserved-extension-space-ids` — **removed** (Idea + Feature): redundant with this Decision, which is now the authoritative record for the spaceless namespace., [`system-space-type`](../features/system-space-type/README.md) — **superseded**: its space-type-level ACL is replaced by per-record authorization., [`eventus/mini-products/togethered`](https://github.com/sneat-co/backstage) (backstage) — records at `/ext/togethered/...`., Decisions [0001](0001-unified-invite-and-rsvp-model.md) and [0003](0003-invite-acceptance-graph-edges.md) — drop `$<ext>` space references. |
| [0003](0003-invite-acceptance-graph-edges.md) | Invite acceptance — graph edges, membership, and authority | In Review | 2026-06-29 | — | — |
| [0004](0004-sneat-family-domain-and-positioning.md) | sneat.family — domain role, family positioning, and marketing site | Approved | 2026-07-13 | website, brand, positioning, seo, domains | None yet (marketing site; no SpecScore feature depends on it). Related product |
| [0005](0005-sneat-work-hosting-and-team-merge.md) | Sneat.work hosting (app.sneat.work) and the Sneat.team merge | Approved | 2026-07-13 | website, brand, hosting, domains, auth, seo | None directly (marketing + hosting). Related specs referenced descriptively: |
| [0006](0006-unified-space-registration.md) | Unified space registration — generic space types with module markers | In Review | 2026-08-23 | spaces, extensions, registration, vendors, authorization, space-types | `core-space-capability` (sneat-core-modules, Stable) — `validateOrdinarySpace` becomes registry-driven, spaceus public-slug (sneat-core-modules) — gains the HTTP route it currently lacks, schoolus / gametable / communitycentrum / sneat-club — vendor & space registration, vendor-payment-bots (backstage decision 0010) — `VendorSpaceID` links a payment bot to the registered space |
| [0007](0007-auth-and-oauth-host-split.md) | Split auth.sneat.co (Firebase sign-in) from oauth.sneat.co (Sneat OAuth server) | In Review | 2026-10-16 | auth, oauth, hosting, domains, cloudflare, firebase, reliability | Sneat OAuth server — `sneat-core-modules` `auth/oauth` (OAuth host configuration; issuer only if tokens embed the host — to be confirmed)., sneat-cli and datatug-cli device login (`strongo/deviceauth`) — endpoint URLs (and stored-credential issuer) move to `oauth.sneat.co`; users log in again once., `sneat-api-proxy` Worker (`sneat-sites/infra/sneat-api-proxy`) — routes and `/__/auth` proxying., Firebase auth configuration in Sneat apps (`sneat-libs`) — unchanged (`authDomain: auth.sneat.co`). |
| [0008](0008-sneat-work-pricing.md) | Sneat Work pricing: Free, personal Pro and per-active-team Business | Draft | 2026-12-11 | pricing,sneat-work,billing,vat,paymentus | [`sneat-work-plans`](../features/sneat-work-plans/README.md) (this repo): implements this decision., `space-hierarchy-and-admission` (sneat-core-modules): nesting, upward membership, child counters, brief status sync and the admission port, the prerequisites., `subscription-entitlements` (paymentus): the generic entitlement record Pro is read from (R32), a phase 1 prerequisite., `metered-billing` and `buyer-business-billing` (paymentus): the phase 2 prerequisites., `advertised-prices-include-vat` (backstage rule): the fleet VAT principle. |

## Open Questions

None at this time.

---
*This document follows the https://specscore.md/decisions-index-specification*
