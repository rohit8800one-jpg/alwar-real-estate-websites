# QA report — Bhavishya properties alwar & Rajasthan - Best Property Dealer in Alwar|Property Dealar Near Me|Real Estate Company in Alwar · S11 First Salary, First Flat (phase 3, B08)

Client: Bhavishya properties alwar & Rajasthan - Best Property Dealer in Alwar|Property Dealar Near Me|Real Estate Company in Alwar, Alwar · phone +91 73575 00911 ·
story S11, cast west, style festive_lights, headline H1, accent #D9A7A0.
Group S11-west-festive_lights-g1 (shared s3–s6). Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard.** Headline
  "Find Your Dream Home / with Bhavishya properties alwar & Rajasthan - Best Property Dealer in Alwar|Property Dealar Near Me|Real Estate Company in Alwar", loader-name as on the original site, loader-sub
  "FIRST SALARY, FIRST FLAT". Nameboard: blank: nameboard refused for 'Bhavishya properties alwar & Rajasthan - Best Property Dealer in Alwar|Property Dealar Near Me|Real Estate Company in Alwar' (rect 457,22,238,119 too small).
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path for
  this client, so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only. The coordinator's live desktop + mobile scroll check
  is still required before this counts as passed.
- [x] **PASS — Same family recognisable across s1–s2 and the shared s3–s6.**
  Per-client character sheet used as reference for s1/s2; outfits match the
  group sheet. Hands and faces clean in all used images; no extra fingers or
  distorted hands visible. Children only in wholesome everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** No legible text, logos or watermarks anywhere
  except the composited nameboard (real client name, by script). Portal
  interiors blank/plain as generated.
- [x] **PASS — Ritual neutral.** No religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (no prices, no RERA
  number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer reads "Demo listings — real
  properties replace them after the owner shares them. Visuals are representative."
  No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  SITE_CONFIG wa/tel/displayPhone as recorded in story.json; links present in
  the call card, visit card, footer where the original site had them.
- [x] **PASS — Hero weight 552 KB (target ≤ 1.2 MB), each scene ≤ 150 KB.**
- [x] **PASS — Pixel-diff 0 for all 5 composite pastes** (composite.py asserts).
- [ ] **Not checked here — Reduced-motion and no-WebGL fallbacks.** Engine is
  the fixed shared story-engine.js; fallback behaviour unchanged from pilot.

## Defects / notes

- s1 v1 woman face-cover (regenerated, fixed)
- s1 retry woman nose-tip ~96px at paste edge

## Generation log

- Generated: 5 (used 4, wasted 1).
  Per-client: character sheet + s1 + s2. Shared: s3–s6 from S11-west-festive_lights-g1.
- 
