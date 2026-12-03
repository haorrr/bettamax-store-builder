---
name: bettamax-store-builder
description: Edit BettaMax online-store themes with Custom HTML blocks; /clone followed by a URL rebuilds a reference page's layout with the user's own product, images and buy buttons.
---

# BettaMax Store Builder

_Author: Võ Hoàn Hảo · Telegram: @haovipscan (https://t.me/haovipscan)_

Use this skill when the user wants to change a BettaMax store (admin.bettamax.com) in the theme editor. That covers building or restyling a product page or home page, adding Custom HTML sections, and cloning the look of another site. The skill is written for any store. Never assume one store's products, colours or URLs.

Work in the user's own browser (Claude in Chrome or the built-in browser). The user is normally already signed in to the admin.

---

## Command: `/clone <reference-url>`

Rebuild the reference page's **layout and structure** using the **user's** product, images, prices and native buy buttons.

### Step 0. Confirm the target (ask once, briefly)
- Which product (and its product-page template) is being built.
- Which theme is **live**. Open `Online store → Themes`. The theme at the top is the live one. Draft themes are listed below it, and each has its own ID in `/theme/<id>/editor`.
- If anything is unclear, ask before building. A wrong theme or template wastes the whole job.

### Step 1. Study the reference
- Read the page text and take screenshots of every section, scrolling down.
- List the sections in order, for example: announcement bar, gallery, buy box, bundle picker, trust badges, video carousel, benefits, how-to, comparison table, FAQ, final CTA, sticky add-to-cart.
- Note the visual system: accent colours, radius, font weights, card styles, and badges such as "Most Popular".
- Find dynamic parts (video carousel, marquee, sticky bar) with quick DOM checks, for example `document.querySelectorAll('video')`.

### Step 2. Collect the user's assets
- **Images and videos already uploaded:** read them from the editor preview iframe (see Tips). CDN URLs look like `https://cdn.bettamax.com/prod/<date>/<name>.png`. Videos usually also have a smaller `.../prod/encoded/<date>/<id>/<name>.mp4` version, so prefer that one.
- **Missing media:** ask the user to upload it. A quick way is to drop an Image or Video element on the page, upload, then copy the URL. The temporary element can be deleted afterwards.
- **Prices, compare-at prices, variants and bundle tiers:** read them from the native elements, never hard-code only. Hard-coded values may be used as defaults, but sync them from native at runtime.

### Step 3. Plan and get approval
Show a short mapping of reference section → user content before building anything large. Point out anything you will **not** copy (see Rules).

### Step 4. Build locally, then inject
- Write `page.html`, `page.css` and `block.js` as files first. Prefix every class with a short unique namespace (`xx-`), and wrap everything in one root, for example `<div class="xx-page">`.
- Inject them into a Custom HTML block (see Injecting code) and turn the block's **Script** toggle on.
- Place that block in a section at the **top of Body**, above the native product section. Never place it in the Header.

### Step 5. Hide the native product UI, but keep it working
See "Proxy pattern". The native buy box must stay rendered so its buttons can be clicked by script.

### Step 6. Save, have the user publish, test live
- Click **Save**. **Publish** publishes the whole theme, including drafts on other pages, and may be blocked for you. Ask the user to click it.
- Test on the live URL: pick each bundle and colour, Add to cart, check the cart drawer contents and totals, and check that Buy now reaches checkout. **Remove all test items from the cart afterwards.** Never fill in checkout.

---

## Editor anatomy

- **Left rail:** Page content (layers), Sections & Elements (drag sources, with a search box), Script header (theme-wide raw code, runs on the live store only), Settings (Cart, Animations, Homepage SEO, **Custom CSS**, Others).
- **Top bar:** template dropdown (Home, Product page, Collection, Checkout, Advertorial…), Assign product, Set as default, Save, Publish.
- **Layers:** Header (global!), Body sections, Footer (global!). Hovering a **section** row shows edit, hide and **trash** icons. Elements have no trash icon in layers. Select the element, then use the floating toolbar trash on the canvas, the "Delete elements" button at the bottom of the settings panel, or press `Delete`, but only after checking that keyboard focus is not inside a code editor or input.
- **Preview** is a same-origin `iframe`. Use `document.querySelector('iframe').contentDocument`. The editor preview has **no `<main>`**. The live storefront has `main > [Layout]` children, one per body section.
- **Product templates:** create a template, build it, then use **Assign product** (top bar) to attach products.
- **Some themes have no Home page** (for example "One Page" themes, which offer only Product, Checkout and Advertorial). The store root then renders blank. To get a home page, the store must switch to a theme that supports one. Rebuild the product templates in that theme before publishing it.

## Custom HTML block: the rules that matter

1. **Three editors:** HTML, CSS and Script (`<script>…</script>`, up to 50k). The Script has its own **toggle** that must be **on**.
2. **Script runs only on the live store:** never in the editor or preview, once per page visit, after the page has loaded. Anything the script does is invisible in the editor, so test live.
3. **Block CSS is scoped.** Every selector is rewritten to `[data-btm-html="<id>"] <selector>`. Block CSS therefore **cannot** style or hide anything outside the block. `body` and `:root` are redirected to the block itself. `@import` is not supported, so load fonts with `@font-face`.
4. **Global CSS goes in Settings → Custom CSS** (theme-wide, not prefixed). Rules that must apply at first paint go here, such as hiding native sections. Scope them so they only hit pages that contain your block, for example `main > :not(:has(.xx-page))`.
5. **HTML is normalized on save.** Comments are stripped, boolean attributes become `attr=""`, and whitespace and indentation may be collapsed. Never use HTML comments as markers. Find things by class or data attribute.
6. **Never drop a block into the Header or Footer.** They are global and appear on every page and every template. Drag-and-drop between Header and Body is not supported. To move a block, add a new Body section, add a new Custom HTML element, copy the three editors' contents across, enable Script, then delete the old block.
7. **Put the custom section at the top of Body**, above the native product section. Visitors then see the new UI first, even before the script runs. Together with the Custom CSS hide rule, this stops the old UI from flashing on page load.

## Injecting code into the editors (fast and exact)

The code editors are CodeMirror 6. Typing into them is slow and auto-indent corrupts the code, so set the content directly instead. First select the Custom HTML element in the layers panel so that its editors are mounted.

```js
const views = [...document.querySelectorAll('.cm-content')].map(c => c.cmTile.view); // [HTML, CSS, Script]
const set = (v, text) => v.dispatch({ changes: { from: 0, to: v.state.doc.length, insert: text } });
set(views[0], html); set(views[1], css); set(views[2], js);
views.map(v => v.state.doc.length); // verify
```

- Check that you are in the right block before writing. Confirm there are exactly 3 editors and that the current content is what you expect.
- When embedding code in a JS template literal, make sure it contains no backticks, `${` or backslashes. Check with grep first.
- To patch an existing block, read `v.state.doc.toString()`, edit it with exact string or regex replacement, and write it back.
- After injecting, scroll the iframe to the block and take a screenshot to confirm it renders. Then **Save**.

## Native element selectors (CSS-module class names)

Class names look like `Name-module-scss-module__hash__part`. Match on stable parts only, and exclude your own root with `!el.closest('.xx-page')`.

| Purpose | Selector |
|---|---|
| Bundle (Quantity discount) row | `[class*="QuantityDiscount"][class*="rowWrap"]` (contains `input[type=radio]`) |
| Bundle row price / compare-at | `[class*="offerPrice"]`, `[class*="offerCompareAt"]` |
| Bundle Add-to-cart | `[class*="QuantityDiscount"][class*="cartButton"]` |
| Plain Add to cart | `[class*="AddToCart"][class*="button"]` |
| Buy now | `[class*="DynamicCheckout"][class*="button"]` |
| Variant dropdown (per unit in bundle) | `button[class*="variantSelectInput"]`, current value `[data-current="true"]` |
| Variant options (portal, appear after click) | `[class*="optionPanelItem"]` / `[role="option"]` |
| Product price / compare-at | `[class*="ProductPrice-module"][class*="price"]`, `[class*="ProductCompareAtPrice-module"][class*="price"]` |
| Cart drawer checkout | button whose text matches `/proceed to checkout/i` |

These names can change between themes. Re-verify them on the live page with a quick DOM query before relying on them.

## Proxy pattern (custom UI → native buttons)

The goal is a fully custom buy box that still uses the platform's cart, bundle discount and checkout.

1. **Keep the native product section rendered**, but move it off-screen. Do not delete it, and do not hide it in the editor: hidden elements are not rendered, so there is nothing left to click.
   - Theme **Custom CSS** (applies at first paint, no flash):
     ```css
     main > :not(:has(.xx-page)){position:absolute!important;left:-20000px!important;top:0!important;width:1100px!important;max-height:2px!important;overflow:hidden!important;opacity:0!important;pointer-events:none!important}
     html.xx-syncing [role="listbox"], html.xx-syncing [class*="optionPanel"]{opacity:0!important}
     ```
     Only use the `main > …` rule if the theme's other pages never contain `.xx-page` unintentionally, which holds when the class is unique to this template. Otherwise scope it more tightly.
   - Script fallback: apply the same inline styles to the siblings of the section that contains `.xx-page`.
2. **On selection** (bundle tier or colour), update **only your UI**. You may click the native bundle radio, which is cheap and invisible. **Do not open native dropdowns on every click.** Their option panels are portals and flash on screen.
3. **On Add to cart or Buy now**, call `prepare()`: select the native bundle radio, wait about 300 ms, then for each native variant dropdown whose `[data-current="true"]` value differs from the chosen colour, add `html.xx-syncing`, click the dropdown, wait about 250 ms, click the matching option, wait about 200 ms, and finally remove the class. Then click the native cart button.
4. **Buy now:** run `prepare()`, click the native bundle cart button, poll up to 3 s for the cart drawer's "Proceed to checkout" button and click it. Fall back to the native Buy now button. Native Buy now alone may ignore the selected bundle.
5. **Sync numbers from native** on boot: tier prices, compare-at prices, "You save X%" (computed), and the sticky-bar price. Then the page stays correct when the merchant changes prices.
6. Guard double clicks with a `busy` flag. Show a small toast ("Added to cart ✓") after adding.
7. Boot with a `MutationObserver` or polling until both `.xx-page` and the native bundle rows exist.

## Useful patterns

- **Gallery:** main image plus a thumbnail strip using `data-img` attributes. Choosing a colour swaps the main image.
- **Colour picker cards:** image, name, and a "CHOOSE COLOR: <name>" heading. One colour usually applies to every unit in a bundle, which is simpler.
- **Bundle cards:** title, "You save X%", price with strike-through, a badge ("Most Popular" / "Best Value"), and a coloured strip with a message that shows only on the selected card.
- **Video carousel:** a `scroll-snap` track with 9:16 cards (`aspect-ratio:9/16; object-fit:cover`), using `autoplay muted loop playsinline preload="metadata"`. Hide empty slots with `.item:has(video[src=""]){display:none}`. Tap to unmute (one video at a time), arrows, and auto-advance every 3 s, paused on hover or touch and while sound is on. Recommend 1080×1920 or 720×1280 sources under about 5–8 MB each.
- **Sticky add-to-cart bar:** an `IntersectionObserver` on the main Add-to-cart button. Show the bar once that button scrolls above the viewport.
- **Footer email:** the EmailSupport element has the source options Off, Payment info and Custom. Choose **Custom** to type a specific address.
- **Product lists (home page):** the Product source picker selects products manually. "Slide count" sets the number of cards per row.

## Tool tips and gotchas

- The browser JS tool may **block output containing query strings or cookies**. Strip URLs before returning them, for example `s.replace(/https?:\/\/[^"'\s)]*/g,'URL')`, or return only `origin + pathname`.
- Some editor images go through a proxy (`/api/proxy-fastimage?url=…`). Decode the `url` parameter to get the CDN address.
- Clicking in the layers panel can expand rows and shift positions. Take a fresh screenshot before each click and prefer exact element checks with JS.
- When the canvas will not scroll with the mouse wheel, scroll inside the iframe instead (`el.scrollIntoView()`), or select the element in the layers panel.
- Navigating away from an editor with unsaved changes opens a "Leave site?" dialog. Accept it only when the unsaved changes are your own experiments.
- Two editor tabs on different themes can redirect each other's last-opened theme. Always check the theme ID in the URL before editing.

## Rules (always)

- **Clone the layout, not the content.** Write original copy. Do not copy the reference site's text, logos, brand name, product photos or videos unless the user owns them and says they are theirs to use. Never present another store's customer reviews as reviews of this store.
- **No fabricated social proof** on live pages: no invented review counts, star ratings, "X sold" or "people viewing now" figures, or fake testimonials. If the reference has them, leave them out and say so. Offer a real review app, or clearly labelled sample content on an unpublished draft, instead.
- **Avoid medical or guaranteed-result claims** in copy for health-adjacent products, because they risk ad and payment-processor rejection. Include a short "not a medical device" FAQ when relevant.
- **Ask before** publishing, deleting whole sections the user did not mention, switching the live theme, or anything that touches every page (Header, Footer, Script header, Custom CSS).
- Never enter payment or credential data, and never complete a checkout while testing.

## Final report to the user

Keep it short. Cover what was built, where it lives (theme, template, section), what the user must click (Publish), what was tested live and the result, anything left out on purpose (with the reason), and one suggested next step.
