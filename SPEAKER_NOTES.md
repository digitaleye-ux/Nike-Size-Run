# Speaker Notes: Nike Pegasus 43 Mobile Size Run

Use these notes alongside `deck.html` or `nike-pegasus-43-deck.pdf` when presenting to your manager. Total runtime is roughly 5 to 6 minutes.

---

## Slide 1: Pegasus 43 hits 98/100 on Slow 4G with 0 px shift.

**What to say:**
"Here is the short version up front. I rebuilt the Nike Pegasus 43 mobile product page for a 375 px phone screen, connected it to Vercel from GitHub, and tested it under Slow 4G throttling. On the live URL, it scores 98 out of 100 on Mobile Lighthouse Performance with a Cumulative Layout Shift of 0.000.

More importantly for launch day, the size grid never moves after first paint. Every box above the size buttons holds its exact height from the start, and all 26 sizes reflect the 8 December stock snapshot. When a shopper taps a size on a slow connection, they get the exact size they aimed for instead of hitting a shifted button and returning the wrong pair."

**Key numbers to call out:**
- **Live URL:** `https://nike-size-run-mu.vercel.app`
- **Performance:** `98 / 100` (budget floor is `90`)
- **Size grid shift:** `0 px` (`CLS 0.000`)
- **Inventory:** `26` sizes (`9` sold out, `7` low stock, `10` in stock)

---

## Slide 2: All 26 sizes sit above the fold on a 375 px phone.

**What to say:**
"Before walking through how I built it, here is what the live page looks like on a 375 by 812 phone viewport. From top to bottom, everything a shopper needs sits on the first screen without pinching or scrolling past filler.

At the top is a 56 px sticky bar with the Swoosh and 40 px circular Search and Bag buttons. Below that is a 375 by 375 square studio image on Soft Cloud gray, followed by the product name, concentric colorway swatch, and the $140 price. Right underneath is the 2-row horizontal size selector showing M 5.5 / W 7 selected in black, sold-out sizes greyed out and struck through, and the full-width Add to Bag pill right in the thumb zone."

**Transition to Slide 3:**
"Let me explain the launch conditions that drove every one of these layout choices."

---

## Slide 3: December 10 shoppers hit Slow 4G with 9 sizes sold out.

**What to say:**
"The Nike Pegasus 43, style HV7521-001 in Black, White, and Volt, launches on December 10 at $140. Our Web Platform Slow 4G Mobile Check Profile models how global phone traffic actually hits the page: a 375 by 812 CSS pixel screen at 3x density, Slow 4G network speeds at 150 ms round-trip time and 1638.4 Kbps, and a 4x CPU slowdown.

On top of the slow network, the 8 December 2026 stock snapshot is tight. Out of 26 sizes from M 3.5 / W 5 up to M 16 / W 17.5, 9 sizes are already sold out, 7 have 5 or fewer pairs left, and only 10 are in full stock. That means more than a third of the grid is unavailable before launch, so shoppers have to tell what is in stock at a glance."

**Transition to Slide 4:**
"Now look at what happens when a normal unoptimized product page meets those exact conditions."

---

## Slide 4: Late assets shove size buttons down mid-tap.

**What to say:**
"This is the failure chain I traced under Slow 4G and 4x CPU throttling. First, pages designed for desktop first shrink text and buttons down on a phone, which forces shoppers to pinch-to-zoom just to read the sizes.

Second, on Slow 4G, requests land at 562.5 ms latency, and three elements above the size grid arrived late: an unsized hero image that started at 0 px height, a price box with no minimum height that resized when the web font swapped in, and client-side `fetch('/sizes.json')` that painted the size buttons after initial load.

Third, as soon as the shopper sees M 8 appear and moves their thumb to tap it, one of those late assets finishes loading and shoves the grid down. Their thumb lands on the neighboring button or a sold-out cell. That turns into cart frustration, bounce, or wrong-size orders that come back as costly returns."

**Transition to Slide 5:**
"Two design rules came directly out of that trace."

---

## Slide 5: Designing at 375 px first guarantees 44 px thumb targets.

**What to say:**
"The first insight was starting at 375 px first instead of scaling down a desktop page. Designing top to bottom for a thumb forced a clear order: 1:1 product photo first, then name and price, then the size grid, then the Add to Bag pill.

I tested a tall vertical grid of all 26 sizes and rejected it because it pushed Add to Bag below the fold. Instead, I used a 2-row horizontal scroll rail. That keeps 6 to 8 sizes plus the primary Add to Bag button visible on the first screen, while holding every single size button at 108 by 52 px. That comfortably clears the 44 px minimum touch target required by WCAG and our speed budget. I also kept sold-out sizes in the rail instead of hiding them, so shoppers never wonder why a size disappeared."

**Transition to Slide 6:**
"Big buttons alone are not enough if those buttons move while a finger is in the air."

---

## Slide 6: Shoppers tap immediately, so the grid must stay frozen at 0 px.

**What to say:**
"The second insight is why 0 px shift is non-negotiable. Shoppers do not wait for a network spinner to finish before moving their thumb. They reach the instant buttons paint.

To freeze the size grid at 0 px from first paint, I locked every element above it. The hero image sits in a fixed 375 by 375 CSS square. The price wrapper has a `min-height` of 32 px with `line-height: 28px` on `[data-testid="price"]`, paired with self-hosted `Inter` woff2 fonts. All 26 sizes are pre-hydrated in initial state at `t = 0` rather than waiting for a client fetch. And any validation error or low-stock notice renders below the size grid so picking a size never shifts the buttons above it."

**Transition to Slide 7:**
"Here is how those rules look in the shipped code and styling."

---

## Slide 7: Locked containers and disabled sold-out states keep taps accurate.

**What to say:**
"On the visual and data side, I applied Nike's `DESIGN.md` system across the whole page: `#111111` ink black, `#ffffff` canvas, `#f5f5f5` Soft Cloud product stage, pill CTAs, and zero decorative drop shadows.

I replaced vector shoe placeholders with two 750 by 750 studio WebP photographs compressed to 23 KB and 28 KB with `fetchPriority="high"`. For typography, `font-synthesis: none` stops the browser from faking bold weights and shifting metrics, and `tabular-nums` keeps prices and counts aligned. For inventory, any size where `!in_stock || stock_status === 'sold_out'` gets `data-testid="size-button-sold-out"`, native `disabled`, `aria-disabled="true"`, greyed-out styling, a line-through label, and click prevention across all 9 sold-out sizes."

**Transition to Slide 8:**
"Finally, here is the tool stack and the automated guardrails keeping this fast and accurate in production."

---

## Slide 8: GitHub CI enforces speed and stock accuracy on every push.

**What to say:**
"I built the app in Next.js 16 and Tailwind CSS using Claude Code, verified layout stability with Chrome DevTools Slow 4G traces, and hosted it on Vercel connected directly to `digitaleye-ux/Nike-Size-Run`.

To make sure a regression never ships before or after December 10, two automated checks run in GitHub Actions on every push to `main`. First, `verify-sizes-snapshot.mjs` compares both `public/sizes.json` and the legacy stock list against the 8 December snapshot across all 26 SKUs and fails the build if a single sold-out or low-stock flag drifts. Second, `.lighthouserc.json` audits the live Vercel URL (`https://nike-size-run-mu.vercel.app`) against `speed-budget.json`: Performance at least 90, size grid shift at 0 px, and touch targets at least 44 px.

In the latest live run, we hit 98 Performance, 0.000 CLS, 0.9 s First Contentful Paint, 2.0 s Largest Contentful Paint, 96 Accessibility, and 100 on Best Practices and SEO. The page is live and ready for launch review."

---

## Anticipated Manager Q&A

**Why not hide sold-out sizes to save space?**
Hiding sold-out sizes breaks a shopper's mental scan of the size run and makes them think the site is buggy or missing sizes. Keeping all 9 sold-out sizes visible, greyed out, struck through, and `disabled` communicates availability honestly while keeping grid geometry predictable.

**Why did you choose a horizontal 2-row grid instead of a dropdown or vertical grid?**
A dropdown adds an extra tap and hides stock status until opened. A full vertical grid pushes the Add to Bag button off the bottom of a 375 px screen. The 2-row horizontal rail shows 6 to 8 sizes immediately, keeps Add to Bag above the fold, and gives every button 108 by 52 px of thumb space.

**How do we know the sold-out list will not go out of sync with the snapshot?**
`scripts/verify-sizes-snapshot.mjs` runs in GitHub Actions before the build and exits with a non-zero status if any SKU, `in_stock` flag, `stock_quantity`, or `stock_status` differs from `Pegasus Size and Stock Snapshot, 8 December 2026.json`.
