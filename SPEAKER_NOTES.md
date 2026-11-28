# Speaker Notes: Nike Pegasus 43 Mobile Shoe Page

Use these notes alongside `deck.html` or `nike-pegasus-43-deck.pdf` when presenting to a hiring manager or recruiter. Total runtime is about 4 to 5 minutes.

---

## Slide 1: Pegasus 43 hits 98/100 on Slow 4G with 0 px shift.

**What to say:**
"Here is the short summary of what I built. I took the Nike Pegasus 43 launch page from a 375 px phone plan, built and locked the layout so nothing moves while loading, and shipped it to Vercel from GitHub.

Under a Slow 4G mobile speed test, the live site delivers three core results: 98 out of 100 on Lighthouse Performance, 0 px of size-grid shift, and 108 by 52 px size buttons that easily clear the 44 px thumb target minimum. For a runner buying shoes on their phone, that means no pinching, no chasing moving buttons, and fewer wrong-size returns."

**Three headline results to call out:**
- **Lighthouse Performance:** `98 / 100` (budget minimum is `90`)
- **Grid shift:** `0 px` (`CLS 0.000`)
- **Button size:** `108 × 52 px` (budget minimum is `44 px`)
- **Live site:** `https://nike-size-run-mu.vercel.app`

---

## Slide 2: All 26 sizes sit above the fold on a 375 px phone.

**What to say:**
"Here is a real screenshot from the live Vercel page on a 375 px phone-width screen. Everything a runner needs fits on the first screen without pinching or scrolling past clutter.

You see the Nike navigation bar, a studio photo of the shoe, the name and $140 price, and the size grid right in the thumb zone. Low-stock buttons show the exact remaining count right on the button, like 1 left, 2 left, and 4 left, sold-out sizes are greyed out and crossed off, M 5.5 / W 7 is selected in black, and the Add to Bag button sits right underneath."

---

## Slide 3: December 10 shoppers hit Slow 4G with 9 sizes sold out.

**What to say:**
"This project is modeled on a real launch: the Nike Pegasus 43 dropping on December 10. Most shoppers hit launch pages on a phone, often over Slow 4G mobile data.

At the same time, the December 8 stock snapshot shows tight availability across all 26 sizes: 10 sizes are in stock, 9 are already sold out, and 7 have between 1 and 5 pairs left. Over a third of the size run is gone before launch, so shoppers need to spot what is available at a glance."

---

## Slide 4: Late assets shove size buttons down mid-tap.

**What to say:**
"When I tested my first build on a throttled Slow 4G connection, I found two connected problems for runners on a phone: zooming and a moving size grid.

First, desktop-style pages shrink text and buttons on a small screen, forcing runners to pinch and zoom just to read sizes. Second, on Slow 4G, three things above the size buttons finished loading late: an unsized shoe photo, a price box without a locked height while the font loaded, and a size list fetched separately after the page opened.

As soon as a runner saw their size and moved their thumb to tap it, those late items pushed the buttons downward. Their finger landed on the wrong size or a sold-out option, leading to abandoned carts or wrong-size returns."

---

## Slide 5: Designing at 375 px first guarantees 44 px thumb targets.

**What to say:**
"My first insight was to design for a 375 px phone screen before touching desktop. Laying out the page top to bottom for a thumb gave a clear order: square shoe photo first, then product name and $140 price, then the size grid, then Add to Bag.

I initially tried stacking all 26 size buttons vertically, but that pushed the Add to Bag button off the bottom of the screen. Moving to a 2-row horizontal scroll kept 6 to 8 sizes and the main button visible right away, while holding every button at 108 by 52 px."

---

## Slide 6: Shoppers tap immediately, so the grid must stay frozen at 0 px.

**What to say:**
"My second insight was that big buttons are not enough if they move while a finger is in the air. Runners tap the moment sizes appear.

To keep the size grid frozen at 0 px from first paint, I reserved fixed space for the shoe photo, locked the height of the price box while the font loads, and included all 26 sizes in the initial page load instead of waiting on a second request."

---

## Slide 7: Locked containers and disabled sold-out states keep taps accurate.

**What to say:**
"This slide ties together all four steps of the project from start to finish:
First, the 375 px page plan and speed budget set our rules: 90+ performance, 0 px shift, and 44 px+ buttons.
Second, the phone build brought Nike's visual system together with compressed 23 KB studio shoe photos.
Third, locking the photo, price box, and initial 26 sizes kept the size grid completely still.
Fourth, on the live page, the 9 sold-out sizes from the December 8 snapshot are greyed out, crossed through, and blocked from clicks, while low-stock sizes show exact remaining counts right on the buttons."

---

## Slide 8: GitHub CI enforces speed and stock accuracy on every push.

**What to say:**
"Finally, I connected the GitHub repo directly to Vercel so every update deploys automatically, and added two automated checks that run on every push.

One check compares the live size list against the December 8 stock snapshot so a sold-out size can never accidentally go live as available. The second runs Mobile Lighthouse against the live Vercel URL to confirm our three results hold: 98 out of 100 on Performance, 0 px grid shift, and 108 by 52 px buttons.

My biggest lesson from this project is simple: never judge a mobile page on fast office Wi-Fi. Throttling to Slow 4G early exposed the exact layout jumps shoppers hit in real life. As a next step, I would lock the price row to a single non-wrapping line as well, so even a longer sale or currency label cannot push the size grid down."

---

## Common Recruiter & Hiring Manager Questions

**How did you make sure phone shoppers do not have to pinch the screen?**
I designed the layout for a 375 px phone screen from the start, with readable text and 108 by 52 px size buttons in a 2-row horizontal rail so Add to Bag stays on the first screen.

**How did you keep the size grid from moving?**
I reserved a fixed square box for the shoe photo, gave the price element a fixed minimum height so font loading never resizes it, and loaded all 26 sizes immediately with the page instead of fetching them afterward.

**Why show exact counts like `1 left` on the buttons instead of a separate note below?**
Putting the count right on the button keeps all stock information in one glanceable place and avoids extra text below the grid. Sold-out sizes stay visible, greyed out, crossed off, and disabled so shoppers know right away what is gone.

**How did you verify the results?**
I ran Google's Mobile Lighthouse audit directly against the live Vercel URL (`https://nike-size-run-mu.vercel.app`) under Slow 4G settings, recording 98 Performance and 0.000 layout shift, and verified the live 375 px phone view visually.
