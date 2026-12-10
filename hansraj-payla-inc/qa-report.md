# QA report — Hansraj Payla INC (S10 · The Growing Family)

- Client: Hansraj Payla INC, Alwar, Rajasthan · phone +91 90011 26441
- Story S10, cast west, style fresh_monsoon, headline H4
- Method: v2 mechanical backwards rebuild (S05 method). `composite.py` pixel-diff = 0 for all 5 composites.
- Images: generated 10, used 6, wasted 4 (s4 v1 — tablet too low/small; s3 v1 — faces sliced by paste; s5 v1 — faces sliced by paste; s1 retry — bare pregnant belly exposed, rejected, s1 v1 kept).
- Hero weight: 726,978 bytes = 710 KB (target ≤ 1.2 MB). Scenes: s1 119,024 · s2 100,136 · s3 132,152 · s4 140,642 · s5 128,234 · s6 106,790 — all 1024×1024, all ≤ 150 KB.
- `node --check story-ring.js` OK. All refs resolve (`../story-style.css`, `./story-ring.js`, `../story-engine.js`, `../site.js`, `../effects-newstyle.js`). Section order verified: listings → insights → contact → about. SITE_CONFIG parses: scenes[6], chapters[3], brand, story; listings (6), photos (6), areas (["Alwar"]) intact. Backup of the original index.html: `~/workspace/dive-story-rollout/pilot/hansraj-payla-inc/index-backup.html`.

## Playbook §10 QA gate — honest results

- [PARTIAL] Client name spelled exactly as `client_display_name` in headline, loader, and on the nameboard — headline ("Hansraj Payla INC Takes You") and loader ("HANSRAJ PAYLA INC") exact. Nameboard in s6 left BLANK: no name-compositing step exists in this pilot's method (same as the S05 sample); the name was not painted onto the board.
- [PARTIAL] Real logo composited (or `NEEDS_LOGO` logged); correct aspect ratio; legible at mobile size — no logo composited into any scene (blank nameboard, see above). Site uses the text wordmark (HANSRAJ PAYLA / INC). `logo.webp` exists in the site folder but is not referenced by the hero. Logged here as NEEDS_LOGO-compositing (not a missing file).
- [PARTIAL] Seam test: scroll slowly through all 5 transitions, no visible rectangle, jump or colour pop — checked on still composites only (no live browser in this session; live desktop/mobile scroll check still needed). comp3/comp4/comp5: portal reads naturally, faces whole. comp2: window portal reads naturally, but both faces are nicked by a sliver at the paste edges. comp1: FAILS the still test — the photo frame is smaller than the 50% paste zone, so the nested scene reads as a floating rectangle over the wall; the wife's brush hand is hidden behind the paste; the husband's face is nicked at the paste's left edge. s1's one regen was spent on a worse image (exposed belly), so s1 cannot be re-rolled under the one-regen rule.
- [PARTIAL] Same person recognisable across scenes; hands and faces clean — the same couple is recognisable in all 6 scenes (same faces; outfits vary). No distorted hands or extra fingers. Deductions: s1 brush hand hidden by paste; s2 faces nicked by slivers (see seam item).
- [PASS] No stray AI text anywhere in the images — no legible text, letters, logos or watermarks in any scene (the paint can in s1 carries only illegible label marks).
- [PASS] Ritual/iconography matches `ritual` — neutral; no religious iconography anywhere.
- [PASS] No returns/appreciation claims anywhere — none present (N/A for S10).
- [PASS] Footer disclaimer present; RERA shown only if provided — footer contains "Visuals are representative."; no RERA number anywhere (none provided).
- [PASS] Call and WhatsApp buttons work with the right number — `tel:+919001126441` and `wa.me/919001126441` verified in markup (hero call card, contact section, footer, float button). Live tap test not possible in this session.
- [PASS] Hero asset weight within target — 710 KB ≤ 1.2 MB; every scene ≤ 150 KB.
- [NOT VERIFIED] Reduced-motion and no-WebGL fallbacks work — shared `story-engine.js`/`story-style.css` untouched (md5-identical to the samples); no live browser in this session to exercise the fallbacks.

## Notes / needs review

1. s1 composite is the weakest link (see seam item). Fixing it properly needs either a second s1 regen (rule currently allows one only) or a re-shoot of s1 with the frame filling the full central square — parent decision.
2. s5 story continuity: the wife is still visibly pregnant at the nursery doorway and no crib/nursery interior is shown (doorway only). The arc still reads, but a newborn/cot in scene 5 would be truer to the brief.
3. Character description: the S10 brief says "South Indian"; this build used "Rajasthani" to match the assigned cast west (Alwar, Rajasthan). Every other word of the character sheet and the whole fresh_monsoon style block are verbatim from STORY_BRIEFS.md.
4. Pre-existing page text "Price on request" remains in the listing detail panel (no price value anywhere; no change made).
