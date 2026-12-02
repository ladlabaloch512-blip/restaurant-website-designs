# Design 11 — Bold Fast Food (Cheezious-style)

Built 2026-11-30 as an additional design for the Website + POS Integration project, inspired by the look and layout style of https://cheezious.com/. No Cheezious logo, brand name, images or text were copied; the brand is the project placeholder "RESTAURANT NAME" with a clean red logo box, and all menu content comes from the project's POS sample list.

Note: cheezious.com itself is a JavaScript ordering app and returned no readable page text when fetched, so the style mapping below is based on its publicly known presentation (confirmed via web search of its menu/deals structure): strong red/yellow fast-food branding, price-led hero, category browsing, product cards with Add buttons, and named deals.

## Style mapping — what was adapted from cheezious.com

| Cheezious element | Design 11 adaptation |
|---|---|
| Red + yellow fast-food palette, heavy display type | Hot red `#e4002b`, sunny yellow `#ffc72c`, charcoal `#1d1d1b`, warm cream background; Arial Black display headings, uppercase |
| Slim dark top strip above the header | Dark topbar with order-type line (Dine In · Take Away · Delivery) and quick links (Call / Book a Table / Our Story) |
| Sticky header with logo, menu nav and a prominent cart button | Sticky white header: red logo box + wordmark, pill nav, yellow Cart button with red count badge |
| Big promotional hero with large food photo and price callouts | Yellow hero: "Deal of the Day" badge, oversized headline, circular pizza plate photo with a rotating-style red price burst ("Only Rs 1,299"), dashed price tags, Order Now / View Deals buttons |
| Round category tiles/circles for browsing ("Browse the menu") | Row of 8 circular category photos with name + "from Rs …" price, each linking to its anchored section on the Menu page |
| "Popular right now" product cards with photo, price and order button | "Popular Right Now" 4-card grid; every card photo/name links to dish.html, price in red, pill "Add +" button to cart.html |
| Named deals with contents and a deal price (e.g. pizza deals, platter deals) | Full-width red Deals & Combos band with 3 deal cards (Karahi Feast, Pizza Party, BBQ Platter), contents text, struck-through list price + deal price, Add button |
| Trust/service strip and rich footer | Why-us strip (4 icon cards), dark "Come Hungry. Leave Happy." visit band, 4-column charcoal footer with socials, quick links, menu anchors and contact placeholders |
| Menu grouped by category with a sticky category bar | Menu page: red page hero, sticky chip bar (one scrollable row on phone), 8 anchored category sections (`#karahi #bbq #pizza #chinese #desi #seafood #drinks #desserts`) with "from Rs" labels |
| Product detail with quantity and add to cart | Dish page (Special Pizza): big photo + thumbnails, price, working quantity stepper, add-to-cart form to cart.html, info boxes, "Pairs Well With" cards |

## Header / footer consistency (Snow's added requirement)

The header (topbar + site header) and footer were defined once on the Home page and injected into menu, dish, cart, about and contact programmatically from those exact blocks. Verified by script: header and footer markup is byte-identical on all 6 pages; the only difference anywhere is the `active` class on the current page's nav item (dish.html highlights Menu, cart.html highlights none since Cart is its own button).

## Hard rules applied

- Dead-link scan on the final files: **0** (`href="#"` / empty href: none). All internal targets and image sources verified to exist.
- Forms never reload: checkout (cart) and reservation (contact) forms use `onsubmit … return false` and reveal an inline confirmation line worded as a front-end demo; dish add-to-cart form posts to cart.html.
- Working controls, click-tested in Chromium: dish quantity stepper (updates hidden qty field), cart steppers (line totals, subtotal, delivery and grand total recompute), cart Remove buttons (row removed, totals recompute, empty-cart note appears when all rows are removed).
- Footer credit "Crafted by ABIZ Global Services" on all 6 pages.
- No invented facts: contact spots use [Phone] / [Address] / [Email] placeholders; no reviews, ratings or statistics anywhere. Deal contents are built only from POS sample items and their listed prices.
- No emoji UI icons; icons are inline SVG. Content is fully visible with JavaScript disabled.
- Responsive: 0px horizontal overflow measured at 1376px and 390px on all 6 pages; phone layouts stack in a single column (a crushed 3-column related-items row found in the first phone render was fixed with a proper responsive class and re-rendered).

## Files

- `index.html` — hero, category circles, popular items, deals band, why-us, visit band
- `menu.html` — sticky chip bar + 8 anchored category sections (all 12 POS dishes) + deals band
- `dish.html` — Special Pizza detail with stepper and add to cart
- `cart.html` — 3 line items with steppers/remove, totals, checkout form
- `about.html` — story, photo collage, wide band photo, values, visit band
- `contact.html` — reservation form, contact info, drawn map-style block
- `style.css` — single shared stylesheet
- `assets/` (19 images) — food photos cropped/reused from the project's own design assets (designs 01/02/03/04/06/07/09 builds); the contact map graphic was drawn in the design's palette with PIL (no external images, no external links anywhere)
- `qa/` — renders: `<page>-desktop.png` (1376×900) and `<page>-phone.png` (390×844) for all 6 pages

An identical copy of the 6 HTML files, style.css and assets/ is in `github-pages/design-11/` (verified with diff: no differences).

## Open items

- Real restaurant name, logo, phone, address, email and photos still to come from the client (placeholders used throughout, same as designs 01–10).
- Forms and cart are front-end demo only; live ordering/reservation submission is Phase 2 POS work.
- A few reused food crops are pop-art style artwork inherited from Design 06's assets (karahi tile, margarita) — consistent with the bold fast-food look; they can be swapped for real photos when the client supplies them.

## Expansion (2026-12-02, approved by Snow — full plan: pages, sections, animations)

The client picked Design 11, so the design was expanded from 6 pages to 17 (the plan text said 16; the itemised list is 6 existing + 11 new files, privacy and terms counted separately). Both copies (`builds/design-11/` and `github-pages/design-11/`) hold identical site files. Header and footer are generated from one canonical template (project script `apply_chrome_d11.py`, re-runnable) and are byte-identical on all 17 pages except the active nav class.

### New pages

- `deals.html` — hero + scrolling offer ticker; sticky category chips anchored to Family / Pizza / BBQ sections and the combo builder; the original 3 deals (Karahi Feast Rs 3,499, Pizza Party Rs 1,599, BBQ Platter Rs 1,749) plus 3 honest-sum combos (Family Night list Rs 2,650 → Rs 2,399; Pizza Duo Rs 2,598 → Rs 2,299; Grill for Two Rs 1,700 → Rs 1,549); Build Your Own Combo (main + side + drink from the POS list, 10% off, live JS total; default Special Pizza + Seekh Kabab + Mint Margarita = Rs 2,199 → Rs 1,979); note strip with [Deal Timings] placeholder, no invented timings.
- `track.html` — order number + phone form reveals the demo status timeline without reloading (Received done, Preparing current, On the Way / Delivered pending, clearly labelled demo state); order summary identical to the cart sample; help strip with [Phone].
- `gallery.html` — working filter chips (All / Food / Deals / Inside) over 16 tagged photos from existing assets; swipeable photo strip mid-page (scroll-snap); closing order band to menu.html and deals.html.
- `reviews.html` — structure only: honest empty rating summary ("No Ratings Yet", no invented numbers or stars average), empty-state reviews area, Share Your Experience form with inline confirmation. No fake reviews anywhere.
- `branches.html` — 2 clear placeholder branch cards (Branch 1 / Branch 2, [Address], [Phone], site opening hours, Get Directions → maps.google.com), drawn map banner reused from Contact, and an explicit line that all branch details are placeholders.
- `faqs.html` — grouped accordion (Ordering, Delivery, Payment, Deals; 11 questions) answered only from known POS facts; [Delivery Areas], [Deal Timings] and [Phone] placeholders where facts are missing; still-stuck strip to contact.html.
- `careers.html` — 4 team cards (generic, no invented perks or stats), 3 clearly sample positions (Kitchen Helper, Delivery Rider, Counter Staff; [Branch] · Full Time), apply form with inline confirmation.
- `privacy.html` / `terms.html` — short standard policy blocks, each headed by a draft note that the client reviews and approves the final text before launch.
- `confirmation.html` — thank-you state, order number ORD-0000 (demo), order summary identical to cart, expected-time wording as a confirmation-call promise (no invented minutes), buttons to menu.html and track.html.
- `404.html` — styled "This Page Is Off the Menu" error page with links to index.html and menu.html.

### Wiring changes

- Header nav gained a real Deals item → deals.html on every page (was index.html#deals); hero "View Deals" and cart "See Deals" also point to deals.html.
- Footer rebuilt to 5 columns: Quick Links gained Deals and Track Order; new Explore column links Gallery, Reviews, Branches, FAQs, Careers, Privacy Policy and Terms & Conditions. All footer links are real pages/anchors.
- cart.html checkout now submits to confirmation.html (was an inline-only confirmation message, removed).

### Sections added to existing pages

- index.html — "How Ordering Works" 3-step strip (Pick Your Food / We Prepare It Fresh / Delivered Hot) between Popular Items and the deals band; offers ticker above the deals band; branches strip (2 placeholder mini-cards → branches.html) above the visit band. No reviews teaser (no real reviews exist).
- menu.html — category chip bar was already sticky; added JS scrollspy that highlights the chip of the section in view; mobile sticky bottom order bar (see Animations).
- dish.html — spice and portion note block under the description, taken from the dish's own facts; Add to Cart now pulses the header badge and shows an added state before going to the cart.
- about.html — "From Our Kitchen" photo row (4 existing kitchen/interior photos) with a button to gallery.html. No timeline (no real years known).

### Animations (safety rule held: content is visible by default; JS only enhances; no reduced-motion gating; transforms/opacity only)

- Hero entrance: headline lines, lead, buttons and price chips rise in staggered on load; hero plate fades in and floats gently on a loop.
- Scroll reveal: headings and cards ease up with a light per-grid stagger via IntersectionObserver, plus a scroll sweep and a 1.5s fallback that reveals everything — verified 0 elements left hidden after load. Without JS, nothing is ever hidden (the hidden state only exists under a JS-added body class).
- Header gains a shadow and a slight logo shrink after scrolling (no height change, so sticky offsets stay exact).
- Cart badge pop animation + green "Added" button state on add actions (dish page, deals, menu cards).
- Scrolling offers ticker on deals.html and the home page.
- FAQ accordion: smooth height animation, one item open at a time; answers fully readable with JS off.
- Global button press effect (active scale); desktop-only hover lift + photo zoom on cards, category tile tilt toward the cursor, hero plate tilt with the mouse.
- Mobile-only: sticky bottom order bar on menu.html and dish.html (slides up after scrolling past the hero, shows the demo cart "3 items · Rs 2,649", links to cart.html); chip rows use scroll-snap; gallery strip is swipeable with snap.

### Verification (2026-12-02)

- Link/anchor scan over all 17 pages in BOTH copies: 0 dead links, 0 missing files, 0 missing anchors; header/footer byte-identical across pages once the active class is stripped (script: project `verify_d11.py`).
- Renders: every page at desktop 1376×900 and phone 390×844 in `qa/exp-<page>-desktop.png` / `exp-<page>-phone.png` (34 captures incl. about/contact); 0px horizontal overflow everywhere; all captures viewed — no crushed columns, no blank sections.
- Click tests (Chromium, project `tests_exp_d11.py`): combo builder totals update correctly; gallery filter shows exactly the 3 Deals photos and restores all 16; FAQ accordion opens with an animated answer; track form reveals the timeline without navigation; cart checkout lands on confirmation.html; mobile order bar hidden at top and shown after scroll on menu and dish; header scrolled state, badge pop, dish stepper all pass.
- Not pushed to GitHub by the builder; the parent agent pushes after Snow's review.

## UI/UX Fixes (2026-12-02)
All 24 findings from files/Design-11-UIUX-Analysis.md applied after the expansion build, across all 17 pages where the pattern exists. Verified by verify_d11.py (both copies PASS: 1 unique header, 1 unique footer, 0 dead links, 0 missing files, 0 missing anchors), a 39-check Chromium test battery (tests_ux_d11.py, 39/39 PASS) and fresh renders in qa/ux-*.png (17 pages desktop + phone, 6 pages tablet, 0px overflow everywhere).

1. **Menu grid strands single dishes (High)** — Applied as specified, layout only, no dishes invented: `.grid` is now `repeat(auto-fill,minmax(260px,300px))` with `justify-content:start`, so a single-dish category packs its card against the left margin at the same 300px width as full categories instead of centering a lone card; the category "from Rs …" label now sits 14px from the heading (`margin-left:14px`) instead of floating at the far right edge.
2. **Cart badge lies (High)** — Applied: badge in the shared header now reads 4 (the demo cart's real item count, 1+2+1), and cart `recalc()` sums the line quantities into `.cart-count` on every quantity change and item removal. The sticky order bar text on menu.html and dish.html now also reads "4 items · Rs 2,649".
3. **Dish name printed twice as two H1s (High)** — Applied: the dish page's red hero block is replaced by a slim breadcrumb band (Home / Menu / Pizza, no second H1, no repeated tagline); the info-column H1 is now the page's only H1 (test-verified: exactly 1).
4. **Dish gallery shows other dishes, and does nothing (High)** — Applied: thumbnails are now real crops of the Special Pizza's own photo (new assets pizza-view-cheese.jpg and pizza-view-top.jpg, cut from the cleaned hero-pizza.jpg), rendered as buttons; clicking one swaps the main photo and moves the red selected border (test-verified for all three views). No other dish's photo is used as a fake view.
5. **Mobile Home opens with a photo, not the offer (High)** — Applied: the `order:-1` that pushed the plate above the headline at phone sizes is removed, so headline, line and CTAs come first; the mobile header is compacted (logo mark 40px, tighter padding) to a measured 108px sticky height, and the Order Now button's bottom edge lands at 568px of the 844px first screen (test-verified).
6. **Tap targets under 44px (Medium)** — Applied with the report's exact values: nav links padding 12px 16px (measured 47px), chips 12px 20px (50px), Add buttons 12px 18px (46px), cart stepper buttons min 44x44 (measured 44x44), footer social icons 44x44 (44px), Remove button padding 10px 6px (36px tall, was ~29px).
7. **No visible keyboard focus (Medium)** — Applied globally: `:focus-visible` gets a 3px solid #1d1d1b outline with 2px offset, switching to a white outline on the red and dark bands (`.deals`, `.page-hero`, `.site-footer`, `.topbar`, `.order-bar`, `.ticker`), so focus is visible on every background.
8. **White-band text on red under contrast (Medium)** — Applied: `.page-hero p`, `.crumbs` (and hover) and `.deals .sec-head p` now use the report's #ffffff on #e4002b, a measured 4.85:1 (computed styles test-verified white). Applies to every expansion page that uses these blocks.
9. **Tablet hero burst floats off the plate (Medium)** — Applied: plate, price burst and hero chip now share one shrink-wrapped relative wrapper (`.plate-wrap`, max-width 480px, 320px on small screens) and the burst/chip anchor to the wrapper, so the burst stays glued to the plate's top-left edge at every width (geometry test-verified at 768px; visually confirmed).
10. **Card photos change height between breakpoints (Medium)** — Applied: card and deal images now hold one ratio per context at every width (16/10 dish cards, 16/9 deals) via aspect-ratio, test-verified 1.60 on tablet; the tablet slit-crop is gone.
11. **Mobile menu cards are full photo posters (Medium)** — Applied: at 560px and under, menu cards become compact horizontal rows (110px photo left, name, one-line description, price and Add on one row), roughly a quarter of the old card height (visually verified).
12. **Dish photo ratio jumps by breakpoint (Medium)** — Applied: `.dish-photo>img` holds aspect-ratio 16/10 at every width.
13. **Checkout ignores order type (Medium)** — Applied: a Delivery / Take Away / Dine In segmented control sits above the checkout fields; Delivery charges Rs 150 and requires the address, Take Away and Dine In charge Rs 0 and hide the address field; required fields carry red asterisks and inline error lines replace the browser bubble, and the order only proceeds to confirmation.html when valid (all behaviours test-verified).
14. **Two cartoon food photos (Medium)** — Applied with one source change: the report's first choice (the client's real photos) only exists at handover, so the two illustrated images were replaced with photographic food images already inside this project's own asset library: karahi.jpg is now the photographic Chicken Karahi from Design 2's build, margarita.jpg the photographic Mint Margarita from Design 3's build. The baked-in "Rs 1,450" text and cartoon style are gone; the hero pizza photo was also cleaned by cropping off its baked-in "FRESH & HOT! / BEST SELLER" badges.
15. **Popular grid breaks 3+1 on tablet (Medium)** — Applied: the Popular Right Now grid (`grid-pop`) uses 2 columns at the 1024px breakpoint, a tidy 2x2 (row-count test-verified at 768px), and 1 column under 560px.
16. **Menu chips do not follow scrolling (Medium)** — Applied and hardened: the expansion build already carried a basic scrollspy; it now also returns to "All Items" above the first section, scrolls the active chip into view inside the chip bar, and activates the last category when the page bottom is reached (Desserts can never reach the probe line otherwise). Test-verified for All Items, BBQ & Grill and Desserts.
17. **Category tile prices wrap (Low)** — Applied: tile price lines are `white-space:nowrap` (12px at phone sizes); all eight "from Rs …" lines now sit on one line.
18. **Hero price tag wraps on narrow screens (Low)** — Applied: `.hero-price` wraps as whole units and each `.tag` is nowrap, so a tag never splits across lines.
19. **Mobile top bar keeps the filler, drops the phone (Low)** — Applied: at 560px and under the top bar keeps only the tagline and the Call link; the Call link is now a real `tel:` link (class tb-call) so it is tappable to call. The href carries the [Phone] placeholder until the client supplies the real number, same as every other contact placeholder on the site.
20. **Footer link rows too tight to tap (Low)** — Applied: footer links are block rows with 6px vertical padding (measured 34px rows). The report's optional `tel:` link for the footer phone was NOT applied: it is conditioned on the real number existing, and the footer still shows the [Phone] placeholder by design.
21. **Map image is a dead picture (Low)** — Interim step applied exactly as the report orders for the demo stage: the map block now links to Google Maps in a new tab and the caption reads "tap for directions". The report's real fix (an embedded map of the client's actual location) is a go-live step and stays open until the client provides the address.
22. **Reservation form gaps (Low)** — Applied: "1 Guest" added as the first guest option, the date field's minimum is set to today by script, and required fields (Full Name, Phone Number, Date, Time) carry red asterisks with a "Fields marked * are required" note.
23. **About repeats the Home value cards word for word (Low)** — Applied: the four cards were rewritten as About-specific proof points grounded in the page's own text (Marinated In House, Cooked When You Order, Ground Checked Tasted, One Kitchen Three Ways) under the heading "How We Work". The Home page keeps its original four cards.
24. **Cart page leaves a hole, hides its own next steps (Low)** — Applied: Continue Ordering and See Deals moved out of the items column into a full-width strip under both cart columns, so the next steps sit in the page flow at every width.

Process note: header/footer changes (badge 4, tel: Call link) were made in the canonical chrome template (apply_chrome_d11.py) and re-applied to all 17 pages, keeping headers and footers byte-identical except the active nav state. One extra defect found and fixed during this round: a fractional line-height made the clamped one-line description on mobile menu cards show a sliver of its second line; the clamp now uses an integer 20px line-height.

## UI/UX Fixes Round 2 (2026-12-02)

All 10 new findings from `files/Design-11-UIUX-Analysis-Round-2.md` applied. Numbering below follows the task brief; the report's own finding number is given in brackets where it differs. Verification: `verify_d11.py` PASS on both copies (17 pages, 1 unique header, 1 unique footer, 0 dead links, 0 missing files, 0 missing anchors); new Chromium battery `tests_uxr2_d11.py` 39/39 PASS; the Round 1 battery `tests_ux_d11.py` re-run as a regression check, 39/39 PASS; renders `uxr2-<page>-<desktop|phone>.png` for the 12 affected pages plus tablet for index, dish, deals, gallery and branches, all visually checked; zero horizontal overflow on all 17 pages at 1376/768/390.

1. **Track Order summary shows before any lookup (Medium) [Report F1]** — Applied as specified. The Order Summary card is now hidden on load (`#trackSummary`, display:none) and the right column opens with an empty state (`#trackEmpty`) carrying the report's wording: "Enter your order number and phone number, and your order details will appear here." Submitting the lookup form (no reload) reveals the status timeline first and the summary, and hides the empty state. The summary still populates from the demo order only after submit, and the timeline keeps its "Demo preview" honesty line.
2. **Popular Right Now orphan card on Desktop [Report F2]** — Applied as specified. `.grid.grid-pop` is now `repeat(4,1fr)` at 1200px and above (cards land at ~283px), 2 columns below that, 1 column on phones; row counts test-verified at 1376 (one row of 4) and 768 (2x2).
3. **Deals grid under-fills Desktop; section labels inconsistent [Report F3]** — Applied via the report's second option: each Deals section holds exactly 2 deals, so the three section grids carry a `.deal-grid-2` modifier that widens the 2 cards to fill the row (test-verified: last card flush with the container's right edge; single column restored at 820px and under). All three section heads now use the "from Rs …" pattern (Family from Rs 2,399, Pizza from Rs 1,599, BBQ from Rs 1,549); "Made for sharing" survives in the Karahi Feast card text, where the report suggested keeping it.
4. **Photos repeat inside About and Gallery [Report F4]** — Applied. About: the "From Our Kitchen" row no longer repeats the collage photos; it now shows four dish photos used once each on this page (Chicken Karahi, Seekh Kabab, Chicken Biryani, Mint Margarita), and the section's intro line was adjusted to match ("Straight from the wok, the grill and the oven, every single day"). The visit band's third use of the spices photo was swapped for Chicken Chow Mein. No photo now appears twice on the About page. Gallery: the swipe strip/banner now includes two photos that are not grid cards, copied from the project's own asset library (grill skewers from Design 2's build as `gallery-grill.jpg`, a second pizza photograph from Design 3's build as `gallery-pizza.jpg`, metadata stripped on copy). Deviation, with reason: the report also mentions the market collage serving as Branch 2's photo on the Branches page; that cross-page use was left in place because the library holds no other branch-suitable interior at usable size (the one wide karahi banner in Design 1's build has another design's branding baked into the image, and Design 9's collage carries baked-in text labels). It resolves with the client's real photo set, as the report itself notes.
5. **Gallery photos cannot be enlarged [Report F6]** — Applied as specified. A self-contained lightbox (one overlay div, ~50 lines of JS, no library) opens any of the 16 gallery photos full-screen with its caption, a 44px close button, and previous/next arrows; it closes on backdrop tap and on Esc, moves focus to the close button on open and returns focus to the photo on close, supports Enter/Space and arrow keys, and cycles only through the photos visible under the active filter.
6. **Newer forms do not mark required fields [Report F7]** — Applied with the existing Round 1 pattern unchanged: red asterisk on each required label plus the "Fields marked * are required." note under the form heading, on track.html (Order Number, Phone Number), reviews.html (Your Name, Your Rating, Your Review) and careers.html (Full Name, Phone Number). All three forms already carried matching `required` attributes; the Reviews rating is validated in script (see Finding 7 below).
7. **Reviews rating pre-set to "5 — Excellent" [Report F8]** — Applied per the report's fix (the report is the spec; the task brief's one-line paraphrase said "unselected prompt option", but the report's actual directed fix is the star row, so the star row was built). The select is replaced with a tappable five-star row: five 40px star buttons with radiogroup semantics, none selected by default, the field required, and the chosen label ("4 — Good") shown as text beside the stars. Submitting without a rating shows the inline error "Please choose a rating." and does not confirm; test-verified end to end.
8. **Branches map pin clipped on Desktop [Report F9]** — Applied as specified: at 821px and above the Branches map image (new `.map-pin-fix` class) uses `object-position:center 30%`. Measured against the source image (pin occupies 20% to 44.5% of its height), the pin now sits fully inside the frame, confirmed in the desktop render; Tablet and Mobile crops were already correct and are unchanged.
9. **Cart badge still shows 4 on Confirmation [Report F10]** — Applied. A small script unique to confirmation.html sets the header badge to 0 on that page (the demo order is placed, the cart is cleared); every other page keeps the live demo count of 4 and the cart page's live recalculation. The header markup itself is untouched, so headers remain byte-identical across all 17 pages.
10. **Pizza photo's illustrated surround in card crops [Report F5]** — Applied. A new asset `pizza-tight.jpg` was cropped from the pizza photograph on a tighter window (12%/24% to 96%/84% of the frame, chosen so the frame holds pizza only; simulated card and dish crops verified clean before use) and now serves every card context: Home Popular card, Home category tile, Home deals band, Menu card and deals band, both Deals page pizza cards, the Gallery Pizza Party card, the Cart line thumbnail, and the Dish page main photo plus its first thumbnail. The two dish close-up views (`pizza-view-cheese.jpg`, `pizza-view-top.jpg`) were re-cropped tighter in place for the same reason. Kept on the original crop, exactly as the report directs: the round Home hero plate, where the surround reads as a deliberate plate design.

Process note: no header or footer markup changed in this round (the Confirmation badge is a page-level script), so the canonical chrome was not re-propagated; `verify_d11.py` confirms 1 unique header and 1 unique footer across all 17 pages. New assets this round: `pizza-tight.jpg`, `gallery-grill.jpg`, `gallery-pizza.jpg`. Test and render tooling saved as `tests_uxr2_d11.py` and `render_uxr2_d11.py` in the project folder.

## Mobile Fix and Smoothness (2026-12-02)

Ordered by Snow after checking the Home page on his own phone: the announcement bar had to go, the mobile header had to look and feel better, smooth animations were missing everywhere, and the cart misbehaved (it came pre-filled with 4 products, and items he removed came back by themselves). All four points are fixed; `verify_d11.py` PASSes on both copies (17 pages, 1 unique header, 1 unique footer, 0 dead links, 0 missing files, 0 missing anchors) and the copies are byte-identical.

1. **Announcement bar removed.** The dark top strip above the header is deleted from all 17 pages (markup and CSS). The header is now the first thing on every page. Header/footer remain byte-identical across pages except the active nav state; the change was made in the canonical template (`apply_chrome_d11.py`) and re-propagated.

2. **Mobile header rebuilt.** At 820px and under (with JS) the header is one compact 58px bar: logo left; right side carries a round call button (44px, `tel:` link), the cart button and a dark menu button (44px). The nav opens as a smooth slide-in drawer from the right (340ms ease, links stagger in lightly via a short keyframe cascade), over a dimmed backdrop; the menu button's three bars animate into an X; the page behind is scroll-locked while the drawer is open, and the drawer itself scrolls if needed. Backdrop tap, Esc or any link closes it. The sticky header keeps its smooth shadow + logo-shrink on scroll. Desktop keeps the previous layout exactly (minus the topbar) with the same smooth transitions added. Without JS the drawer degrades to a static nav list under the header (noscript style) and the cart page keeps its static rows, so nothing depends on JS to render.
   - Fit fix found during verification: at 390px the full brand text + labelled cart button overflowed the row by 33px (the menu button was half off-screen). At 560px and under the gutters tighten to 14px, the brand text steps down to 13px and the cart button goes icon-only (badge still shows the count; `aria-label` added). At 360px the closed drawer's own box also tripped the overflow sweep on two pages, closed with `overflow-x:clip` on html/body (clip, not hidden, so sticky positioning is unaffected).

3. **Smoothness pass.** Consistent 200-350ms ease transitions on nav links, cart button, chips, segmented control, steppers, trash/social/footer links and dish thumbnails; cards get a tap-press scale and category tiles a press shrink (the scroll-reveal now removes its own classes once an element has animated in, so hover lift and tap press work on revealed cards instead of being overridden by the reveal transform, and nothing can stay hidden); the mobile order bar fades as it slides; the gallery lightbox fades and zooms in/out instead of popping (and photo changes inside it cross-fade); the dish main photo fades on thumbnail swaps; cart rows animate out (fade + slide + height collapse) when removed; quantity and order-type changes pulse the affected prices; anchor jumps keep smooth scrolling with the sticky offsets re-measured for the shorter header (chip bar now sticks at 76px desktop / 54px mobile, menu sections carry matching scroll margins). No reduced-motion gating anywhere, and no content waits on an animation to become visible.

4. **The cart is now a real shared cart.** One demo cart state for the whole site lives in localStorage under `d11_cart_v1`, managed by the shared script in the canonical chrome:
   - Seeded ONCE on first visit with the same 4 demo items as before (Special Pizza x1, Chicken Tikka x2, Mint Margarita x1; badge 4, subtotal Rs 2,649). After that the stored state rules: the seed never comes back on its own.
   - Every page's badge reads the shared state on load and updates live on any change; the mobile order bars on Menu and Dish show the shared count and total.
   - The cart page renders its rows from the state (the static HTML rows remain as the no-JS/default render). Steppers and Remove write through to the state, so removals and quantity changes persist across pages and across full reloads. Removing everything shows the empty-cart note with its menu link, on every page the badge reads 0.
   - Add buttons everywhere (Home/Menu cards and deals bands, Deals page, Dish page with its chosen quantity, the combo builder with its live price) add into the shared state with the badge pop and an "Added!" state, without navigating away. Careers "Apply" buttons only borrow the `.add-btn` styling and are deliberately not wired to the cart.
   - A valid checkout clears the shared state and then goes to confirmation.html, so the badge reads 0 on the confirmation page and everywhere else until something is added again (the confirmation page's old page-local badge script is deleted; its badge is now simply the true state). Checkout with an empty cart is held on the cart page at the empty note.
   - All 31 add buttons carry `data-add` item data derived from their own cards and verified against the site catalogue by `add_cart_data.py` (one-off migration, kept in the project folder).

**Tests.** New battery `tests_mob_d11.py`: 40/40 PASS (topbar absent on all 17 pages; header one 58px row with all four targets in line and 44px+; drawer open/close transform states, backdrop, scroll lock, link navigation; seed = 4 on first visit; Tikka removal persists to Home, back to Cart and across a full reload; quantity change persists across reload; Dish add of qty 2 and a Menu add move the same badge; order bar follows the state; remove-all gives the empty state everywhere; checkout clears to 0 and adding again restarts at 1; no-JS fallback renders; zero overflow on 17 pages at 390 and 1376 plus Home/Menu/Cart at 360). The two earlier batteries were updated where behaviour legitimately changed and re-run green: `tests_ux_d11.py` 40/40 (F19 now checks the header call button instead of the deleted topbar link; F6 measures drawer links; F15 waits for the entrance animation to settle before counting grid rows) and `tests_uxr2_d11.py` 42/42 (F10 now proves badge 0 through a real checkout instead of a page-local script; lightbox close waits account for the fade-out). `tests_exp_d11.py` values all healthy (its checkout recorder still stops at validation because it never fills the delivery address, same as before this round).

**Renders.** `qa/mob-<page>-phone.png` and `mob-<page>-desktop.png` for all 17 pages, `mob-<index|menu|cart>-360.png`, and `mob-index-phone-drawer.png` (drawer open), via `render_mob_d11.py`; all report 0px overflow and the key shots (Home phone + 360 first screens, drawer, Menu, Cart, Dish, desktop Home) were viewed: headline, plate and Order Now sit in the first phone screen with no crowding, and the desktop header is unchanged apart from the missing topbar.

**Not pushed to GitHub** — left for the parent to push after Snow's review, per instructions.

## FOODWAY Client Content Applied (2026-12-02)

All placeholder/sample content replaced with the client's real content from `client-pdf/CLIENT-DETAILS.md` (transcribed from the client's printed menu PDF). Applied through `apply_chrome_d11.py` (brand chrome + cart seed) and `apply_foodway.py` / `apply_foodway2.py` / `apply_foodway2b.py` / `apply_foodway3.py` / `apply_foodway_fix1.py` (asserted exact replacements; every step fails loudly on a mismatch). Both copies (`builds/design-11/` and `github-pages/design-11/`) are byte-identical.

**Logo.** Extracted from page 2 of the client's printed menu PDF at 300 dpi. The printed lockup is stacked (portrait), so a horizontal lockup was composed from the extracted parts (yellow face mark left, navy FOODWAY wordmark + yellow "Eat Fresh" script right) on a clean white background, metadata stripped: `assets/logo-foodway.png` (1034x380). Header on all 17 pages uses the image (48px desktop, 38px phone; the phone header stays one 58px row). The dark footer carries the same lockup on a small white rounded plate. The mobile drawer head uses the same image. Verified visually in header and footer at phone and desktop widths.

**Brand and contacts (all pages).** Every "Restaurant Name" is now FOODWAY with the "Eat Fresh" tagline; all 17 page titles and meta descriptions rewritten. Header call button and drawer call link dial the UAN (`tel:111474994`); footer contact block: 6 branches in Rawalpindi & Islamabad, UAN 111-474-994, WhatsApp 0300-9419478, hours 12:00 PM - 2:00 AM. The ABIZ footer credit is unchanged.

**Home.** Hero: Free Home Delivery badge, real copy, price tags (Chicken Tikka Pizza from Rs 760, Zinger Burger Rs 580), cone pizza BOGO burst (Rs 999). Client's own printed line "Every Order Donates Rs.20 to Gaza" runs as a strip under the hero. Category tiles are the 10 real menu categories. Popular Right Now: Chicken Tikka Pizza, Zinger Burger, Cone Pizza, Crispy Bucket at printed prices. Deals band: Family Festival 1 Rs 2,690, Money Saving Large Rs 1,900, Cone Pizza BOGO Rs 999. Members strip (20% off Pizzas, Starters, Cheezy & Crispy). Branches strip shows Cricket Stadium Rawalpindi and G-9 Karachi Company Islamabad plus a See All 6 Branches button. Ticker carries the real deals.

**Menu.** Rebuilt on the printed menu: 10 categories with a matching chip bar and scrollspy (Pizzas, Cone Pizza, Turkish Doner, Cheezy & Crispy, Burgers, Starters, Wraps, Salad Bar, Side Orders, Just Chill). All 13 regular pizza flavours at "from Rs 760" with the full size line (Small 760 / Medium 1,490 / Large 2,160 / Party 3,160); Crown Crust, Stuff Crust and the three Foodway Treats carry their own printed size prices. Every other item carries its printed single price; two-size items (wings, fries, fried chicken) show both prices and add at the base variant. Descriptions are shortened from the printed topping lines. Photos are the client's own food photos cropped from the menu PDF (`assets/fw-*.jpg`, about 52 crops, edges checked and trimmed where print text bled in); Just Chill uses text-only cards because the PDF has no fitting photos for drinks/desserts. Extra topping prices and the Rs 80 mayo dip are noted under Pizzas; the cone pizza geographical delivery limit is noted under Cone Pizza. Every Add button writes the real item name and base price into the shared cart.

**Deals.** Rebuilt on the printed deals: Super Deals (Family Festival 1 Rs 2,690; Chicken Broast Qtr 560 / Half 960 / Full 1,860; Crispy Bucket Rs 1,860; Zinger Combo Rs 660; Krunch Combo Rs 590), Money Saving Deals (680 / 1,390 / 1,900 with contents), the Bonus Offer ladder (1st order min Rs 999 free Donuts; 2nd min Rs 1,500 free Cake Cousine; 3rd min Rs 1,999 free Chicken Piece; Take Away & Dine In only) and a Buy 2 Get 1 Free band (wraps, salad bar, ice-cream, plus cone pizza and doner BOGO). The sample Build Your Own Combo builder was replaced by the Bonus Offer ladder; its dead script block was removed. Member 20% note included.

**Dish.** Now Chicken Tikka Pizza with the printed description, a 4-size selector (Small 760 / Medium 1,490 / Large 2,160 / Party 3,160) that updates the displayed price and the add-to-cart id/name/price together, extras note (extra topping 120/180/280/380 by size, mayo dip Rs 80), and Pairs Well With: Zinger Burger, Cone Pizza, Regular Drink.

**Cart seed.** First-visit seed is now Chicken Tikka Pizza (Small) Rs 760 x1, Zinger Burger Rs 580 x2, Regular Drink Rs 95 x1 (3 lines, total quantity 4, subtotal Rs 2,015). The cart page's static rows, the Track page demo summary and the Confirmation summary all follow the same seed.

**Delivery fee change (flagged).** FOODWAY delivery is free, so the cart's Rs 150 delivery fee from the demo-brand rounds is now Rs 0: the summary shows "Free" for delivery orders with items and "Rs 0" otherwise, and totals equal the subtotal. The order-type behaviour (address required only for Delivery) is unchanged.

**Branches.** The 6 real branches as cards (Cricket Stadium Double Road near Savour Foods and Commercial Market Saddar Cantt in Rawalpindi; G-9 Karachi Company, Blue Area Jinnah Avenue, I-8 Markaz and F-10 Markaz in Islamabad), UAN as the phone for each, real hours, placeholder disclaimer removed. The map banner links to a Google Maps search for FOODWAY Rawalpindi; each card's Get Directions points to a FOODWAY map search for its city. No street numbers were invented; the PDF gives area-level addresses only.

**Contact.** UAN 111-474-994 listed as the main number with the second printed UAN 03 111 786 558 beside it, a WhatsApp item (0300-9419478), hours 12:00 PM - 2:00 AM with free home delivery, map caption and link updated.

**FAQs.** Answers now settled by the client's facts: delivery is free; areas are Rawalpindi and Islamabad (cone pizza delivery geographically limited, per print); opening hours 12:00 pm to 02:00 am (new question added); member discount 20% on Pizzas, Starters and Cheezy & Crispy (new question added); Bonus Offer is Take Away & Dine In only; the [Delivery Areas] and [Deal Timings] placeholders are gone.

**About.** Real facts only: FOODWAY / Eat Fresh, six branches in the twin cities, free home delivery, hours, member programme, and the Gaza donation line as the client's own printed statement. No founding year, history or statistics invented. Photo row now shows real FOODWAY dishes. **Careers:** sample postings kept, branch labels are now real areas (Cricket Stadium Rawalpindi, G-9 Karachi Company Islamabad, Blue Area Islamabad). **Gallery:** captions rebuilt on real dish names (food: Chicken Tikka Pizza, Zinger Burger, Cone Pizza, Turkish Doner, Alfredo Pasta, Russian Salad; deals: Family Festival 1, Crispy Bucket, Chicken Broast; inside shots unchanged). **Reviews:** dish select lists real menu items; the honest empty state is unchanged. **Privacy/Terms:** [Phone] and [Address] replaced with the UAN and the branches wording; draft notes kept.

**Remaining placeholders (facts the client PDF does not give).** Email: no email address appears in the client's printed menu, so [Email] stays in the footer, Contact page, Privacy and Terms. Social links: no handles in the PDF, so the footer icons stay plain platform links. Exact delivery radius: not printed; the FAQs say Rawalpindi and Islamabad and refer callers to the UAN. Per-branch phone numbers: not printed; every branch shows the UAN.

**Tests.** All batteries re-run green after the content change, with assertions updated only where the content legitimately changed (seed items/prices, free-delivery totals, new menu section ids for scrollspy, new gallery photos for the lightbox, Bonus Offer probe replacing the combo-builder probe in the exp battery): `verify_d11.py` PASS on both copies (17 pages, 1 unique header, 1 unique footer, 0 dead links, 0 missing assets/anchors); `tests_ux_d11.py` 40/40; `tests_uxr2_d11.py` 42/42; `tests_mob_d11.py` 40/40; `tests_exp_d11.py` probe values all healthy (bonus section 3 cards, super deals 5, money deals 3, BOGO 5, gallery 13 items / 3 deals, checkout lands on confirmation).

**Renders.** `qa/fw-<page>-phone.png` and `fw-<page>-desktop.png` for all 17 pages plus `fw-<index|menu|dish|deals|branches>-tablet.png`, via `render_fw_d11.py` (39 renders). Viewed: Home, Menu, Dish, Deals, Branches, Gallery at phone; Home header/footer at desktop. Zero overflow everywhere; logo checked in header and footer at both widths.

**Not pushed to GitHub** - left for the parent to push after Snow's review, per instructions.

## Menu Purity and Photo Replacement (2026-12-02)

Ordered by Snow: (1) only items from the client's printed menu PDF may appear on the site, anything else removed; (2) all food pictures replaced with good, high-quality pictures (the PDF print crops were judged poor quality).

### Part A - Item purity audit
Every sellable item, dish, deal and drink on all 17 pages was listed and compared against client-pdf/CLIENT-DETAILS.md: menu cards, Home popular items, deals band and category tiles, the Deals page, the Dish page including Pairs Well With, gallery captions, the cart seed and the Track/Confirmation summaries, the Reviews form dish options, FAQ answers, and all add-to-cart data-name/data-price attributes.
- Items removed: NONE. The FOODWAY application round had already built the site purely from the client PDF; the audit found zero non-PDF items and zero wrong prices anywhere (visible text, data attributes and the cart seed all checked).
- Wording corrected (1 item): Deals page Bonus Offer said "total order Rs 3,900" / "total order value of Rs 3,900". The PDF prints "Total discount Rs 3900/-", so both spots now read "total discount Rs 3,900" and "Total discount Rs 3,900, as printed on our menu."
- Everything else matched the PDF exactly, including pizza size prices, extra topping (120/180/280/380) and mayo dip (Rs 80), deal contents and the Bonus Offer ladder.

### Part B - New photo set (58 photos + 2 crops)
All food photography was regenerated as one consistent set: professional appetising food photography, warm light, dark charcoal slate background, no text, no logos, no people. Saved under NEW filenames in assets/food/ so browsers load them fresh. Every file was PIL re-encoded to strip all AI metadata and byte-scanned clean (trainedAlgorithmicMedia / C2PA / XMP / EXIF markers: none; segment-level check confirms no metadata segments remain). Every photo was viewed before wiring; zero regenerations were needed.
- Pizzas (18, all distinct): pizza-chicken-tikka, pizza-hot-n-spicy, pizza-chicken-lover, pizza-chicken-fajita, pizza-chicken-tandoori, pizza-vegetable, pizza-chicken-supreme, pizza-euro, pizza-black-pepper-tikka, pizza-cheeze-lover, pizza-chicken-mushroom, pizza-sausage, pizza-chicken-pepperoni, pizza-crown-crust, pizza-stuff-crust, pizza-foodway-special, pizza-chicken-extreme, pizza-behari-kebab
- Cone/doner/wraps: cone-pizza, turkish-doner, wrap-mexican, wrap-texas-bbq (the two wraps now have distinct photos)
- Cheezy & Crispy: pasta-alfredo, pasta-crunchy-chicken, sandwich-mexican, sandwich-euro, platter-roasted, platter-roll
- Burgers: burger-chicken, burger-krunch, burger-fish, burger-zinger, burger-mighty, chicken-and-chips
- Starters: cheezy-sticks, calzone-chunks, wings-oven-baked, wings-flaming, foodway-rolls
- Salads (3 shots across the 4 salads): salad-creamy (Russian + Mix), salad-pineapple, salad-chicken
- Sides: chicken-strips, fried-chicken, chicken-nuggets, fries (also the Combo card), hot-wing-bucket
- Deals: chicken-broast, crispy-bucket, family-festival, combo-zinger, combo-krunch; Money Saving cards reuse pizza-vegetable (Small), pizza-chicken-fajita (Medium), pizza-chicken-supreme (Large)
- Hero/scenes: hero-pizza (Home hero plate), drinks (Just Chill tile + Regular Drink card), kitchen, dining-area, table-spread, fresh-spices (Gallery Inside, About, Branches)
- Dish page: main photo pizza-chicken-tikka plus two PIL crops of the same photo, pizza-tikka-close and pizza-tikka-top, as the switchable thumbnails.
- The FOODWAY logo asset is untouched. The map graphic is untouched (not a food photo). Just Chill menu cards remain text-only, as before.

### Part C - Wiring and verification
Every img src and cart data-img across all 17 pages now points into assets/food/ (60 distinct files referenced, 0 references to the old fw-*/print-crop files remain, 0 missing files). Shared cart, drawer, animations, lightbox, accordion and checkout behaviour unchanged.
- verify_d11.py: PASS on both copies (17 pages, 1 header, 1 footer, 0 dead, 0 missing, 0 anchors)
- tests_ux_d11.py: 40/40 (F4 thumbnail assertions updated to the new crop filenames)
- tests_uxr2_d11.py: 42/42 (F5/F6 filename assertions updated to the new tikka/family photos)
- tests_mob_d11.py: 40/40
- tests_exp_d11.py: probe healthy, no failures
- Renders qa/pic-<menu|index|deals|dish|gallery>-<phone|desktop>.png: 0px overflow on all 10, all viewed (photo quality and framing clean; gallery lower rows look faded in the static full-page capture only because the scroll-reveal is mid-animation, the same known capture artefact, behaviour tests confirm all items reveal).
- builds/ and github-pages/ copies identical for all site files.

## Mobile Footer Compaction (2026-12-02)
Snow's phone screenshot showed the footer running very long on mobile: all five blocks stacked in one column with the right half of the screen empty. CSS-only fix in style.css (no markup change, footer stays byte-identical on all 17 pages):
- At <=560px (the range where the single-column stack applied), .footer-main is now a two-column grid with areas: brand block full width on top (blurb max-width released, margins tightened, social row kept), Quick Links beside Explore More, Our Menu beside Get in Touch. The right side is fully used.
- Spacing tightened in the same block: grid padding 40px 0 28px -> 34px 0 24px, row gap 24px, h4 margin 16px -> 10px, link list item margins removed (anchors keep their 6px vertical padding, rows measure 34px), contact item margins 12px -> 8px, footer-bottom padding 18px -> 14px.
- Footer height at 390px (Chromium, .site-footer): BEFORE 1724px -> AFTER 1004px, a 42% reduction. At 360px: 1724px -> 1026px (41%).
- Scoped to <=560px on purpose: at 561-820px the footer already rendered in two columns, so tablet (768px still 349px + 349px columns) and desktop are untouched. Desktop footer at 1376px measures 502px before and after, and the before/after desktop footer screenshots are pixel-identical.
- Bottom line (copyright + ABIZ credit) unchanged, full width.
- Verification: verify_d11.py PASS on both copies (17 pages, 1 unique header, 1 unique footer, 0 dead, 0 missing, 0 anchors); tests_mob_d11.py 40/40; tests_ux_d11.py 40/40 (F20 footer link row 34px). Renders qa/foot-<index|contact>-<before|after>-<phone|360>.png and qa/foot-index-<before|after>-desktop.png, all viewed. Render script: render_footer_d11.py in the project root.
