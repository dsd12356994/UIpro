---
name: polished-web-design
description: Use when a web page, dashboard, or UI needs to look genuinely designed rather than generic "AI-generated" (purple gradients, uniform rounded cards, centered hero text). Screenshot real reference sites before making design decisions, avoid the specific tells listed below, and verify interactive effects quantitatively rather than trusting that they "look plausible."
---

# Polished Web Design (Not "AI Slop")

Distilled from a real session: a dashboard went through two failed generic passes before this method actually produced something that read as designed, plus a separate round of debugging a WebGL effect that "looked right" in logs but was silently broken in the actual output. Both halves matter — the visual judgment and the verification discipline.

## 1. The core method: look at real references, don't guess

Describing "make it look professional" to yourself and then writing CSS from that description is how generic output happens. Instead:

1. Get a list of real reference sites (ask the user for links, or use known galleries: Awwwards site-of-the-day, mesh3d.gallery for WebGL/Three.js work, Siteinspire).
2. Launch headless Chromium and actually screenshot them. If Playwright/Chromium isn't installed yet:
   ```
   npm install playwright   # or: npx playwright install chromium
   ```
   A minimal screenshot script:
   ```js
   import { chromium } from "playwright";
   const browser = await chromium.launch();
   const page = await browser.newPage({ viewport: { width: 1440, height: 1000 } });
   await page.goto(url, { waitUntil: "networkidle", timeout: 20000 });
   await page.waitForTimeout(1500);
   await page.screenshot({ path: "out.png" });
   ```
3. Actually look at the screenshots (read them as images) before writing any CSS. A text description of a site (even a good one) doesn't carry the actual visual information — type scale, color restraint, edge treatment, spacing rhythm. You have to see it.
4. Some sites block headless browsers (bot detection) — expect some failures, move on to the next reference rather than forcing it.
5. Derive general principles from what you see; don't copy specific site's code, copy, or assets. The goal is understanding the visual language, not reproducing a specific work.

If a bigger site's landing page is mostly a directory/wrapper (e.g. an awards gallery's own homepage), click through to the actual featured work — that's the real reference, not the list page around it.

## 2. The generic "AI slop" tells — avoid these specifically

These are the patterns that make output read as templated at a glance, in roughly descending order of how much they give it away:

- **Loud multi-hue gradient text** across a headline (purple → cyan, etc.). A *subtle*, monochrome gradient on a small logotype is fine — it's the loud rainbow-across-all-the-headline-text version that's the tell.
- **Purple/violet as the default accent color.** Checked across half a dozen real award-winning sites in one session — not one used purple as its primary accent. Electric blue, yellow, or a single restrained hue tied to actual content color showed up instead. Purple-on-dark specifically reads as "AI app," not as a deliberate choice.
- **Uniform rounded-corner card grids with soft drop shadows** — the SaaS-pricing-page look. Real reference sites lean toward hard edges or minimal radius, hairline 1px borders instead of soft shadows.
- **Centered hero text over a radial gradient glow blob.** Confident sites use large, often left-aligned type at real scale, not a centered paragraph with a decorative background glow.
- **A separate "card body" of text below an image/video**, disconnected from the visual it describes. Better: the label/description lives directly on the visual with a gradient scrim, so content and description read as one unit.

## 3. What reads as designed instead

- Big, confident typography at a real scale (`clamp()` up to 100px+ for a hero), not timid 40px headlines.
- A distinctive font pairing — a display face for headlines, a monospace for labels/technical metadata — instead of the default system font stack everywhere.
- One accent color, used sparingly (an active state, a single button, a hairline highlight) — not painted across every interactive element. Let real content (photos, video, illustration) carry color; keep UI chrome closer to monochrome so content doesn't compete with a matching-hued shell.
- Asymmetric/bento-style layouts (one featured element + smaller supporting ones) over uniform N-up grids — breaks the "4 equal cards" template pattern immediately.
- Real interaction where it earns its place: a hero that responds to the cursor, a scroll-triggered reveal — not decoration for its own sake, but also not something to skip if the content is genuinely interactive (e.g. showcasing a 3D/particle engine — put the *real* effect front and center, autoplay/looping, not a static screenshot of it).

## 4. Verification discipline for interactive/generated effects

The visual judgment above only matters if what you ship actually does what you think it does. Two real bugs this session looked completely fine until measured:

- **A particle repel effect that had zero measurable effect** — scaled for a field "a few units across" when the actual field was ~100 units across, so the interaction zone only ever touched ~14 of 2000 particles. Looked plausible in a screenshot; a before/after pixel-brightness comparison at the interaction point showed the values were bit-for-bit identical.
- **A video-texture effect where the console log showed success but the captured frame was always wrong** — React state updated, but the WebGL canvas never actually repainted before the screenshot was taken, because the canvas's render-loop was already disabled in the rendering context.

The lesson: for anything with an unclear/unmeasurable "did this actually change" question, don't eyeball it — measure it.

- **Static claims** ("does this look different after doing X"): take two screenshots, crop to the region that should have changed, average the pixel values (or diff them), compare the numbers. Not "it looks about the same" — an actual number.
- **Interactivity claims** ("does this respond to input"): drive it programmatically (`page.mouse.move(x, y)`) and re-screenshot, don't just visually inspect a single static state.
- **Performance/lifecycle claims** ("does this pause when off-screen," "does this loop stop"): count events directly (e.g. monkey-patch `requestAnimationFrame` via `page.addInitScript` to count calls before/after the state change) rather than assuming a library's documented behavior is what's actually happening in your specific setup.
- **Timing/sync claims** (an effect that's supposed to be frame-accurate or synced to some input): if the content itself can carry ground-truth info (e.g. a test pattern with a burned-in timecode), use that instead of inferring correctness from surrounding logic.
- When something "looks like it's working" but a claim about it is unverified, don't ship on the assumption — find a way to measure it, even roughly. It's usually cheaper than debugging the wrong subsystem later.

## 5. When something silently isn't working, get real diagnostics before re-guessing

If a fix doesn't change the outcome, resist patching the same code again with different numbers. Get real information first:
- Check the actual console/log output, not just whether the process exited cleanly — pipe browser console logs through explicitly if the normal CLI/tool doesn't surface them (e.g. an `onBrowserLog`-style callback via the tool's programmatic API).
- Read the actual source of the library/API you're using, not just its type signature or a summary of its docs, when behavior doesn't match expectations.
- Check for version mismatches between related dependencies if a tool's own diagnostics flag one (e.g. a CLI's own version-checker) — don't dismiss a flagged mismatch as unrelated noise without at least testing whether fixing it changes anything.
