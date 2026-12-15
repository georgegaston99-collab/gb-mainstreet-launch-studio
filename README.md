# GB Main Street Launch Studio

**AI launch commercials for Arkansas Delta small businesses — made locally, in person, with the owner in the room.**

By George Gaston, GB SOLUTIONS, LLC · Forrest City, Arkansas

## The niche
Restaurants, shops, barbershops, groomers, and service firms in small Delta towns can't afford a $100–150/hr video crew, and national agencies don't know their streets. We turn an owner's own photos into a 15–45 second vertical launch commercial — new menu item, grand opening, seasonal special — using AI video models, then teach the owner to run the next one themselves.

This repo is the operating system for that work: intake, prompts, shot templates, quality gates, pricing, and delivery checklists. It is built to support hands-on local AI help of the kind OpenAI's OpenWorks program describes — free help for the business, skills that stay with the owner.

## How a launch ad gets made
1. **Intake (in person)** — owner picks one offer; we shoot/collect 5–10 real photos of the product, place, and people. No stock, no fake storefronts.
2. **Script** — 3 beats: hook (0–3s), product in use (3–30s), clear final shot + name/location/hours.
3. **Generate** — AI video model (e.g. HappyWan via Higgsfield, or current best) from the owner's photos as references. Credit cost estimated and approved before every batch.
4. **Quality gate** — owner approves; check text spelling, logo, faces/hands, claims. Nothing publishes without the owner's tap.
5. **Deliver + teach** — vertical file for TikTok/Reels/Shorts/Facebook, caption pack, and a 15-minute teach-back so the owner can brief the next one.

## Guardrails
- Owner's real photos, real business, real claims only. No invented reviews, prices, or endorsements.
- No automated mass outreach. Every business is approached in person or by referral.
- Client data never goes into model training; training opt-outs stay off.
- Costs stated up front; generation credits are never spent without approval.

## Repo map
- `docs/` — niche definition, offer/pricing, workflow
- `prompts/` — reusable generation prompts by business type
- `templates/` — intake form, script template, caption pack
- `checklists/` — quality gate, delivery, teach-back
- `examples/` — worked examples (fictional demo businesses until client permission), including `first-demo-production-pack.md` — the shootable 30-second "Weekend Double Smash" demo: shot list, voiceovers, generation prompt, caption pack, cost/quality gates

## Status
v0.1 — framed 2026-12-14, first demo production pack added same day. First demo build next; first local business pilot after that.

© 2026 GB SOLUTIONS, LLC. All rights reserved.
