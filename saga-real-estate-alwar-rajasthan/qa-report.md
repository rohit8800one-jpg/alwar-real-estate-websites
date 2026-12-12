# QA report — Saga Real Estate-Alwar(Rajasthan) · S06 The NRI Returns (Phase 3, worker B09)

Client: Saga Real Estate-Alwar(Rajasthan), Alwar, Rajasthan · phone +91 80580 13642 ·
story S06, cast west, style soft_morning_pastel, headline H1, accent #D9A7A0.
Built 2026-12-10. No push (coordinator pushes). Group S06-west-soft_morning_pastel-g1 (s3–s6 reused); s1–s2 unique to this client.

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.** Headline
  "Find Your Dream Home / with Saga Real Estate-Alwar(Rajasthan)", loader-name wordmark unchanged, loader-sub
  "THE NRI RETURNS". Nameboard: composited 19px dark (['Saga Real', 'Estate-Alwar(Rajasthan)']) on grounded bbox, 5% inset rect 109,145,261,212.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path for
  this client, so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same family recognisable, with AI variation.** s1–s2 generated
  from a per-client character sheet derived from the shared group's sheet; the
  shared s3–s6 family matches the group sheet. Faces vary slightly scene to
  scene, as in every sample — same people, not identical renders.
  Hands and faces clean in all used images; no extra fingers or distorted hands
  visible. Children only in wholesome everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** No legible text, logos or watermarks anywhere.
  Portal screens and nameboard (s6) are blank except the composited client name.
  Any faint marks are illegible at site size.
- [x] **PASS — Ritual neutral.** No religious iconography; neutral welcome (lamp/flowers/sweets) only.
- [x] **PASS — No returns/appreciation claims anywhere** (no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel and wa.me links present in the call card, visit card, footer and
  SITE_CONFIG (wa/tel 918058013642, displayPhone +91 80580 13642).
- [x] **PASS — Hero weight within target.** 591 KB total
  (s1–s6 all ≤150 KB); 6 × 1024×1024 webp; `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

Still-image review of qa-comps.jpg (6 composited scenes): comp1 tablet portal clean, comp2 oval airplane window with nested paste extending beyond the frame onto the cabin wall (known seam class), comp3 windshield clean, comp4 project gate clean, comp5 portal reads as a picture above the laptop rather than the laptop screen (minor), comp6 nameboard 'Saga Real Estate-Alwar(Rajasthan)' legible at full size (19px, small at mobile). No faces sliced by paste edges in s1/s2; grandfather's face cropped by the left frame edge (model framing, not paste). No live scroll probe was possible from this build; coordinator's live desktop + mobile check still required.

## Defects / notes

- s5 v1 wasted: people large, laptop low/off-centre, grandmother face straddles paste boundary; retry clean
- comp4: minor inherited slice on nested son at paste right edge
- s5: grandfather shakes representative's hand; father not clearly visible — narrative swap, visually fine
- s1: mother (32, maroon bandhani) not visible in this scene — 5 of 6 family members present (narrative minor, family still recognisable)
- s1/s2: grandfather's face slightly cropped by left frame edge (model framing, not paste)
- s2: oval airplane window narrower than the square paste — paste edge will cross the window frame (known dive seam class)
- comp2: nested paste extends beyond the oval airplane window onto the cabin wall (seam class, engine crossfade softens in motion)
- comp5: portal reads as a picture on the wall above the laptop rather than the laptop screen (minor)
- nameboard 19px on the wall board — legible at full size, small at mobile
- inherited shared-group defects: comp4 minor inherited slice on nested son at paste right edge; s5 grandfather shakes representative's hand, father not clearly visible (narrative swap, visually fine)

## Images

Generated 3 total, used 3. Wasted 0:
- None.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept). All five references resolve.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S06 / west / soft_morning_pastel) and 6
  scenes added. Parses cleanly.
- Hero initial text = chapter 1 (Find Your Dream Home / with Saga Real Estate-Alwar(Rajasthan) / Scroll to begin your story.);
  Next card = scene 2 (Descending Home / Sunrise over the city); loader-sub = THE NRI RETURNS.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical, including its
  comment; section numbers in comments were not renumbered (cosmetic only).
- No "Demo Homes" text anywhere; no RERA; no prices. Demo-listings
  wording kept as-is per the standing listings rule.
- Shared files untouched: story-engine.js / story-style.css md5-identical to the
  dive-story-samples copies.
