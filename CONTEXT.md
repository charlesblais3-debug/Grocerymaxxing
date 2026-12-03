# Grocerymaxxing: project context

A briefing for anyone (person or AI assistant) picking up this project. It says what the
site does, how it is built, the rules it must keep, and where things live.
Last updated: 2026-12-03.

- **Live site:** https://charlesblais3-debug.github.io/Grocerymaxxing/
- **Repository:** `charlesblais3-debug/Grocerymaxxing`, branch `ccr-e6680b23-x8a9ax` (the default
  branch; every push to it is tested and deployed).
- **Language:** French first (Québec), English second. Every visible string exists in both.

---

## 1. What the site does

Grocerymaxxing helps people in Québec cook and meal-prep cheaply. It gathers real recipes
from recipe sites and prices every one of them against **this week's grocery flyers** at the
stores the visitor actually shops at.

- **Stores:** Super C, Maxi, IGA, Metro, Provigo, Walmart, Adonis.
- **Regions (8):** Montréal, Laval / Rive-Nord, Rive-Sud, Québec, Sherbrooke, Gatineau,
  Trois-Rivières, Saguenay. Not every store is in every region.
- **Pages** (hash routes):
  | Route | Page | What it shows |
  |---|---|---|
  | `#/` | Browse (`src/Browse.jsx`) | Spotlight recipe, search, quick filters, filter drawer, recipe cards with cost per meal |
  | `#/r/<id>` | Recipe (`src/Recipe.jsx`) | Cost card, cost at each store, ingredient "receipt" with the flyer deal used per line, nutrition |
  | `#/idees` | Ideas (`src/Ideas.jsx`) | Bundles of different recipes that reuse the same deals |
  | `#/circulaires` | Flyers (`src/Flyers.jsx`) | Tabs: store match (which store is cheapest for you), top deals, all deals |
  | `#/plan` | Plan (`src/Plan.jsx`) | Week planner, suggested week, budget, grocery list by aisle or store, share/print/calendar export |
  | `#/a-propos` | About (`src/About.jsx`) | How prices and nutrition are worked out |

---

## 2. Rules that must not be broken

1. **Never invent recipes.** Recipes come only from the publisher's own schema.org/Recipe
   data. A field the source does not publish stays empty. Nothing is written or "completed".
2. **Never copy the method.** Ingredient lists, yields and nutrition are copied, but the
   preparation steps are not: each recipe links to the original page.
3. **Respect the sites.** `robots.txt` is honoured, requests are rate-limited, and sites that
   refuse crawlers (HTTP 402/403) are skipped.
4. **No substitutions in pricing.** A flyer product prices only the exact food a line asks for
   (peach ≠ plum, walnut ≠ pecan, salmon steak ≠ beef steak, smoked salmon ≠ fresh salmon).
5. **A flyer can only lower a cost.** Each line costs `min(store flyer price, reference price)`,
   and the reference price is the same for every store.
6. **Be honest about estimates.** Calculated nutrition is labelled as calculated; partly priced
   recipes are marked "incomplete" and kept out of cost rankings; the app always shows how many
   lines were priced and with what.
7. **No backend.** The site is static. Everything is computed in the visitor's browser from
   JSON files built at deploy time.
8. **Pricing checks must stay at 0 violations** (`scripts/verify-prices.mjs`, run in CI).

---

## 3. Architecture

```
GitHub Actions (update-data.yml)          data/ (committed)            public/data/ (built, gitignored)
 daily    fetch-flyers.mjs  ─────────▶  flyers.json        ─┐
 Mondays  fetch-baseline.mjs ────────▶  baseline.json       │   build-index.mjs   recipes.json
 Mondays  fetch-shelf.mjs   ─────────▶  shelf.json          ├──────────────────▶ flyers-index.json
 Mondays  fetch-recipes.mjs ─────────▶  recipes.json        │                    flyers-<region>.json
 daily    history.mjs       ─────────▶  price-history.json ─┘                    meta.json (reference prices, sources)
                                                                                        │
                                       deploy.yml: npm test → vite build → verify-prices → GitHub Pages
                                                                                        │
                                                       React app costs recipes for the visitor's stores
```

- **Data sources**
  | Data | Source | Refresh |
  |---|---|---|
  | Flyers (7 stores × 8 regions) | Flipp's public flyer endpoints | daily (~5–6 am Montréal) |
  | Price evidence only (never shown) | Flyers of T&T, Kim Phat, Marché Tradition, Bonichoix, Richelieu, PA, Mayrand, Costco | daily |
  | Everyday shelf prices | Walmart online catalogue (via Flipp search) | Mondays |
  | Regular prices | Statistics Canada table 18-10-0245-01, Québec monthly averages | Mondays |
  | Recipes | 23 recipe sites listed in `scripts/sources.mjs` | Mondays, incremental |
- **The data bot** commits to `data/` as `data: refresh flyers/recipes <date>`, which triggers a
  deploy. Pull before working; these commits arrive almost every day.
- **`data/last-run.md`** reports what each source returned on the last run.

---

## 4. Repository map

```
shared/          Logic shared by the build scripts and the browser (plain ES modules)
  text.js          Tokenising, stemming, de-accenting, quantity parsing, Québec local date
  ingredients.js   260 canonical ingredients (FR + EN names, synonyms, aisle, members, unit weights)
  match.js         Ingredient-line parser and matcher; flyer/shelf product matcher; product forms
  price.js         Flyer price → $/g (printed unit, package size, multipacks, per-piece weights)
  cost.js          Best offers per store; costRecipe(); complete()/reliable()
  nutrition.js     Typical macros per 100 g; computeNutrition() for recipes with no published values
  taxonomy.js      Meal types, cuisines, proteins, diet tags (derived from ingredients)
  planner.js       Batches per recipe, suggestPlan(), plan share-link encode/decode
  synergy.js       "Ideas": bundles of recipes sharing the same deals
  deals.js         Deal sections, top deals, member-price detection (Scène+, "prix membre")
  stores.js        Store guide: which store is cheapest for your recipes
  score.js         Deal score against regular price and history
scripts/         Node scripts (gatherers, index build, checks)
  fetch-*.mjs, sources.mjs, history.mjs, build-index.mjs   see section 3
  verify-prices.mjs        Pricing-rule check: must print "0 violations"
  audit.mjs                Lists the lines and recipes most likely to be wrong
  check-against-source.mjs Compares our line costs with Budget Bytes' printed costs (median ratio ≈ 1)
  rebuild-history.mjs      Re-derives price history from every flyers.json in git history
src/             React 18 app (Vite, plain CSS, no UI library)
  main.jsx, App.jsx   Entry, header, routing, lazy pages, error boundary
  store.jsx           App state (context), persisted settings, layered memos
  ui.jsx              Shared components: icons, cards, store menu, macro ring, sparkline…
  i18n.js             All strings as key: [fr, en]
  styles.css          Design system (tokens, light + dark)
public/          sw.js (service worker), manifest.webmanifest, icons/
tests/core.test.js   Vitest suite (91 tests)
.github/workflows/   update-data.yml (gather), deploy.yml (test, build, verify, publish)
```

---

## 5. How a recipe gets a price

1. **Parse each ingredient line** (`parseIngredientLine`): quantity, unit, size hints
   ("2 6-oz fillets" → 2 × 170 g), optional/"to taste" flags, alternatives ("or").
2. **Match it to a canonical ingredient** (`matchIngredient`) and, where the ingredient has
   members, to the exact member. Price keys look like `beef_steak~surlonge` (`id~member`).
3. **Convert to grams** with unit weights from `ingredients.js`.
4. **Match flyer items the same way** (`matchFlyerItemFull`) with strict guards:
   - `NOT_FOR` / `FLYER_VETO` word lists keep non-food or wrong products out
     (gift wrap is not tortillas, hot chocolate is not chocolate).
   - **Product forms** (`forms()` / `formsCompatible()`): smoked, breaded, canned, frozen,
     dried… A smoked salmon deal never prices a "salmon fillet" line.
5. **Normalise the flyer price to $/g** (`unitPrice`): printed `/lb`, `/kg`, `/100 g`, package
   size, multipacks ("12X341/355 ML"), "ch." = per piece. Contradictory prices are rejected.
6. **Reference price** per price key, identical for all stores, in this order:
   StatCan Québec average → median of plain flyer prices seen in the last 26 weeks
   (`price-history.json`; retailers' "regular price" claims are not used) → Walmart shelf price.
7. **Line cost** = grams × min(this store's flyer $/g, reference $/g).
8. **Recipe cost** (`costRecipe`) returns `total`, `per` (per meal / serving / unit),
   `priced`/`countable`, `coverage`, `deals`, `savings`, and each line's source
   (`flyer`, `base`, `pantry`, `free`, `have`, `optional`, or `null` = unpriced).
   - Spices and "to taste" lines are pantry items and don't count.
   - An unpriced meat/fish line, or one that is ≥ 20 % of the dish's weight, makes the
     recipe incomplete.
9. **Store selection:** one store by default; "multi" mode compares several and takes the
   best offer per line. Member-only prices can be hidden (`noMember`).

After any change to matching or pricing, run `npm run index`, `verify-prices.mjs` (0 violations)
and the tests. If old observations were recorded under faulty rules, run `rebuild-history.mjs`.

---

## 6. Meals, servings and nutrition

- **Meals vs servings.** Sources' serving counts vary wildly (a "serving" of dip vs a dinner),
  so build-index counts **meals** for meal dishes: about **550 kcal** each (from published
  nutrition) or about **350 g of food** each (from ingredient weights), or the source's own
  count when it is plausible. `mealBasis` records which (`source`, `kcal`, `weight`), and the
  recipe page explains it. Cost is shown per meal when `meals` is set.
- **Nutrition.** Published values are kept as published. When there are none, or when they
  fail sanity checks (whole-recipe totals compared with our calculation: calorie typos,
  calories < protein × 3, more than 2.5× our calories, protein far too low for a meat dish or
  far too high), macros are **calculated** from ingredient weights (`computeNutrition`) and
  labelled "calculated". Shellfish weights count edible meat only (lobster 30 %, crab legs 50 %).
- **Protein per dollar** is shown only when cost coverage is at least 75 %.

---

## 7. Diet tags and taxonomy

- Diet tags (vegetarian, vegan, gluten-free, dairy-free, nut-free…) are **derived from the
  ingredients**, not taken from the source's claims, and never contradict a line.
- Only the main option of a line counts ("butter or vegan butter" → butter); swap brackets
  are ignored.
- Hidden animal products are handled per member (fish sauce, gelatin, anchovy in Worcestershire…).
- Meal types, cuisines and main protein come from `classify()` in `taxonomy.js`.

---

## 8. Front end

- **State** lives in `src/store.jsx` (`useApp()`), built as layered memos so a change only
  recomputes what depends on it:
  `base → area → perStore → selected → offers → have → costs → ideas → actions → value`.
- **Persisted settings** in `localStorage`, all prefixed `gm.`:
  `lang`, `region`, `plan`, `multi`, `days`, `people`, `budget`, `checks`, `pantry`, `favs`,
  `extras`, `left`, `recent`, `targets`, `theme`, `noMember`.
- **Data loading:** `recipes.json`, `meta.json`, `flyers-index.json` and the visitor's
  `flyers-<region>.json` are fetched together. While the region is switching, the previous
  region stays on screen.
- **Plan links:** a plan can be shared as a URL (`id_batches_day~…`, `encodePlan`/`decodePlan`).
- **Design system:** "Marché Moderne" (light) and "Bistro Nocturne" (dark).
  - Fonts: Fraunces (headings) and Plus Jakarta Sans (text).
  - Tokens in `styles.css`: `--bg`, `--surface`, `--card`, `--brand` (#0e5a43 green), `--accent`
    (amber), `--save`, `--link-1…5` with ink colours. Text contrast meets WCAG AA in both themes.
  - Layout: frosted sticky header; store menu as a popover (bottom sheet on phones, portaled
    to `<body>`); mobile tab bar.
  - Breakpoints checked at 1440, 414, 390, 375 and 360 px.
- **Offline / PWA:** `public/sw.js` (cache `gm-v2`) fetches pages and data files from the
  network first, with a 2.5 s timeout before using the cached copy (so the grocery list works in
  a store with a weak signal). Built assets and icons are served from the cache first. Bump
  `CACHE` when caching rules change.
- **Strings:** add every new string to `src/i18n.js` as `key: ['français', 'English']`
  (no duplicate keys).

---

## 9. Working on the project

```bash
npm install
npm run dev                         # builds public/data from data/, starts Vite
npm test                            # Vitest suite (91 tests)
npm run build                       # index + production build in dist/
npm run verify                      # index + verify-prices + audit
node scripts/check-against-source.mjs   # cost sanity vs Budget Bytes
npm run fetch:flyers | fetch:recipes | fetch:baseline   # gatherers (need network)
```

**A change is done when** the tests pass, `verify-prices.mjs` prints 0 violations, the build
succeeds, and UI changes have been checked in a browser at desktop and phone widths in both
themes and both languages.

**Conventions**
- No new dependencies without a strong reason (plain React + CSS).
- Shared logic goes in `shared/` so scripts and the app agree.
- Matching fixes come with a test in `tests/core.test.js`.
- Recipe IDs are short hex hashes; don't change how they are made, or saved plans and links break.

**Adding a recipe source:** add it to `scripts/sources.mjs` (`wp(...)` covers most WordPress
blogs) and run the data workflow. The site must publish schema.org/Recipe JSON-LD and allow
crawling.

---

## 10. Current numbers (2026-12-03)

- 1,377 recipes from 23 sources (French and English); 1,278 have nutrition.
- 15,731 ingredient lines: 15,585 matched, 14,031 with a weight.
- 1,118 recipes fully priced, the same at every store, as the rules require.
- 2,236 flyer items in the app this week (732 unit-priced), 341 reference prices (88 from StatCan).
- Pricing check: 247,860 recipe × store × date checks, 0 violations.

---

## 11. Known limits and open ideas

- **All prices are estimates:** weight conversions and product matching are approximations.
  StatCan prices lag by a couple of months.
- **Flipp dependence:** if Flipp's endpoints change, flyers stop updating (the daily run then
  fails and the site keeps the last good data).
- **Meat-only recipes count as few meals** because they are counted by weight. For example,
  "Air Fryer Chicken Thighs" (4 thighs) counts as 1 meal with 88 g of protein. Counting them
  differently is an open option, not yet decided.
- **Walmart shelf prices** are the only "everyday price" source besides flyers and StatCan.

## 12. History of major work

1. **Pricing correctness:** reference prices, no substitution, product forms, flyer
   unit-price recovery, the `verify-prices` checks, the Budget Bytes comparison.
2. **Advisor review (4 phases):**
   - Diet tags from ingredients.
   - UI bug fixes.
   - Layered state.
   - Grocery list by product with human units.
   - Planner preferences.
   - Matcher leaks.
   - Smaller data files (per-region flyers).
   - PWA, accessibility, SEO, CI.
   - Shareable plans, cheapest-store tip, checkout estimate, price trends.
3. **Redesign:** Marché Moderne / Bistro Nocturne (new tokens, fonts, header, store menu,
   bento home, filter drawer, Ideas highlighting, Flyers tabs, recipe receipt, plan page).
4. **Spotlight and store match:**
   - The spotlight shows a well-rated main dish (≥ 4.5★, ≥ 10 votes).
   - The Flyers page opens on the store match.
5. **Nutrition fix:** per-meal nutrition was built on wrong serving counts. Published values
   now get sanity checks against calculated whole-recipe totals.
6. **v3 polish:** click-through pills, clickable spotlight, phone header, small fixes.
