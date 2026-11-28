# Speaker Notes: Nike Pegasus 43 Mobile Shoe Page

Use these notes alongside `deck.html` or `nike-pegasus-43-deck.pdf` when walking a hiring manager or recruiter through the project. Total runtime is about 4 to 5 minutes.

---

## Slide 1: Pegasus 43 hits 98/100 on Slow 4G with 0 px shift.

**What to say:**
"Here is the quick summary of what I built. I redesigned and shipped a mobile shoe page for the Nike Pegasus 43 launch, built specifically for shoppers on a standard phone screen and a slow mobile connection.

On a real Slow 4G mobile speed test, the live site scores 98 out of 100 and loads with zero screen jumping. For a shopper trying to buy a limited shoe on launch morning, that means they see their size right away, tap it once, and never accidentally add the wrong size to their bag because the page shifted."

**Headline points:**
- **Live site:** `https://nike-size-run-mu.vercel.app`
- **Mobile speed score:** `98 / 100`
- **Page jump during load:** `0` (buttons stay still from the start)
- **Live stock:** All `26` sizes match the December 8 inventory (`9` sold out, `7` low stock, `10` in stock)

---

## Slide 2: All 26 sizes sit above the fold on a 375 px phone.

**What to say:**
"Here is what the finished page looks like on a phone screen. Everything a shopper needs fits on the first screen without pinching, zooming, or scrolling past clutter.

At the top is the Nike navigation bar, followed by a clean studio photo of the shoe, the product name, and the $140 price. Right below that is the size selector showing M 5.5 / W 7 selected in black, sold-out sizes clearly greyed out and crossed off, and the Add to Bag button right where your thumb naturally rests."

---

## Slide 3: December 10 shoppers hit Slow 4G with 9 sizes sold out.

**What to say:**
"To make the project realistic, I anchored it to a real launch scenario: the Nike Pegasus 43 dropping on December 10. Most people buying sneakers on launch day are on their phones, often on a spotty cellular connection.

At the same time, inventory is tight. In the December 8 stock snapshot, out of 26 total sizes, 9 are already sold out, 7 only have a few pairs left, and 10 are fully in stock. Because more than a third of the sizes are unavailable, shoppers need to see what is left at a glance."

---

## Slide 4: Late assets shove size buttons down mid-tap.

**What to say:**
"When I tested an unoptimized version of the page on a throttled mobile connection, I found a chain reaction that hurts conversion.

First, pages designed for desktop first shrink everything down on a phone, forcing shoppers to pinch and zoom. Second, on a slow connection, the shoe photo, the price text, and the size list finish loading at different times.

So a shopper sees their size appear, moves their thumb to tap it, and right before their finger lands, the photo or font finishes loading and pushes the size buttons downward. They end up tapping the wrong size or hitting a sold-out option. That leads to abandoned carts or expensive wrong-size returns."

---

## Slide 5: Designing at 375 px first guarantees 44 px thumb targets.

**What to say:**
"That led to my first big product decision: design for the phone screen first, before thinking about desktop. I laid out the page in the exact order a shopper uses it: photo first, then name and price, then size selection, then Add to Bag.

I initially tried stacking all 26 sizes vertically, but that pushed the Add to Bag button off the bottom of the screen. Switching to a compact 2-row horizontal scroll kept the main button visible right away, while making every size button large enough for a thumb to tap comfortably."

---

## Slide 6: Shoppers tap immediately, so the grid must stay frozen at 0 px.

**What to say:**
"My second key decision was keeping the size buttons completely still from the moment the page opens. Shoppers do not wait for a loading spinner to finish; they reach for their size as soon as they see it.

To stop the page from jumping, I locked the space for the shoe photo, the price, and the size list ahead of time so nothing pushes the buttons down while the rest of the page finishes loading. Even warning messages like 'low stock' appear below the buttons instead of above them, so nothing ever shifts under a shopper's finger."

---

## Slide 7: Locked containers and disabled sold-out states keep taps accurate.

**What to say:**
"For the look and feel, I followed Nike's own design language: crisp black and white, soft light-gray studio backgrounds for the shoe photos, and clean pill-shaped action buttons. I also compressed the product photos so they load quickly on mobile data without losing sharpness.

For the 9 sold-out sizes, I kept them visible in the grid rather than hiding them, but clearly greyed them out, crossed them through, and disabled clicks. That way shoppers know right away that their size is gone instead of wondering if the site is broken."

---

## Slide 8: GitHub CI enforces speed and stock accuracy on every push.

**What to say:**
"Finally, I did not want this to just work once on my laptop. I hosted the project on Vercel connected directly to GitHub so every update goes live automatically, and I set up two automated checks that run before any change ships.

One check verifies that the page's size list still matches the official December 8 stock sheet so a sold-out size can never accidentally appear in stock. The second runs a live mobile speed audit against the real Vercel site to make sure speed stays above 90 and layout shift stays at zero. The live site currently hits 98 on speed and zero screen shift."

---

## Common Recruiter & Hiring Manager Questions

**How did you approach this project?**
I started from the shopper's perspective on a slow phone connection, traced where people actually make mistakes or drop off, and worked backward to design a layout and testing setup that prevents those errors.

**What was the biggest trade-off you made?**
Showing all 26 sizes in a 2-row horizontal scroll instead of a tall grid or a dropdown menu. A dropdown hides stock availability behind an extra tap, and a tall grid hides the Add to Bag button off-screen. The 2-row rail kept everything important on the first screen without shrinking button sizes.

**How did you test that it actually works?**
I tested the live site using Google's mobile speed testing tool set to simulate a slower phone and a Slow 4G connection, and I verified visually on a phone-sized screen that sold-out sizes are blocked and the buttons never shift while loading.
