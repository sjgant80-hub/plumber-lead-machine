# Plumber Lead Machine

**Trades reference implementation for FallHub.**

Pre-configured FallHub instance for a UK plumbing business. Fork this to accelerate deploying FallHub for any trade. Serves the same reference role for [TradesHub](https://sjgant80-hub.github.io/tradeshub/) that [Wishwood](https://sjgant80-hub.github.io/wishwood/) serves for [Roost](https://sjgant80-hub.github.io/roost/).

- **Publisher:** [AI-Native Solutions](https://www.ai-nativesolutions.com/)
- **Licence:** MIT
- **Seal:** `◊·κ=1`
- **Status:** reference implementation · fork accelerator

## What's in this fork

- Pre-populated kernel for a plumbing / heating business
- Rates (callout £85, hourly £65, emergency ×1.5)
- Specialities + not-offered list (boiler service, emergency repairs, bathroom install)
- Service area template (postcode centre + 15-mile radius default)
- Supplier API stubs for Plumbase / Screwfix / Toolstation
- FallAccount pre-installed
- FallSecurity pre-installed
- Chase cadence configured (7 / 14 / 21 days)

## Deploy your own trade in 20 minutes

Two paths:

1. **Concierge install** — use [FallForge](https://sjgant80-hub.github.io/fallforge/install.html) which will pull this repo as its base template and rewrite the kernel from your business's online footprint
2. **Fork manually** — clone this repo, edit `ai/kernel.json` with your business details, deploy

## Related

- [TradesHub](https://sjgant80-hub.github.io/tradeshub/) — the showroom this references
- [FallHub trades vertical spec](https://sjgant80-hub.github.io/fallhub/verticals/trades.html)
- [FallForge concierge](https://sjgant80-hub.github.io/fallforge/) — automates the whole install
- [Module marketplace](https://sjgant80-hub.github.io/fallhub/modules.html)

MIT · Copyright © 2026 AI-Native Solutions
