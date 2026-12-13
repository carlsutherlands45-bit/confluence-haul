# Confluence Haul & Delivery — dispatch business package

Local hauling + delivery **dispatch** business (broker model): independent
truck owners/haulers keep **85%** of each job price; the business brings the
jobs, quotes from photos, takes payment, dispatches, and keeps **15%**.

Built 2026-12-12 from `~/workspace/wealth-plan/connector-businesses-2026-12-12.md`.
Nothing published, nobody contacted, no signups, no spending.

## Business name

**Chosen: Confluence Haul & Delivery** — "confluence" is where the Missouri
and Mississippi rivers meet near St. Louis; local, trustworthy, and it says
what we do. Web search on 2026-12-12 found **no existing Missouri hauling
company** using "Confluence Haul" / "Confluence Hauling" (only an unrelated
water utility, Confluence Rivers). Note: search is not a trademark or
Secretary of State clearance — check the Missouri business name database
before filing the LLC.

Alternates (also no Missouri hauling company found in search):
1. **Mound City Haul & Delivery** — "Mound City" is St. Louis's historic nickname.
2. **Two Rivers Haul & Delivery** — a "Two Rivers Hauling" exists in Maine (trash pickup), none found in Missouri.

Names checked and **rejected as taken locally**: Arch City Junk Removal
(St. Louis), Gateway Haul / Gateway Hauling (St. Louis / St. Charles),
Show-Me Scrap and Hauling + ShowMe HaulAway + Show Me Junk 314 (Missouri),
Lou Hauling / Lou's Junk Haulers (St. Louis), We Haul STL, Big Muddy
Dump Trucking / Towing (Missouri).

## Files

| File | What it is |
|---|---|
| `index.html` | One-page quote/booking site. Single self-contained file, no external dependencies, mobile-first. |
| `hauler-pitch.md` | Recruitment messages for haulers, vetting checklist, plain-language agreement outline. |
| `launch-plan.md` | First 14 days, step by step, with scorecard targets. |

## Placeholders to replace before publishing ⚠️

1. **Business phone number** — search `index.html` for `0000000000` /
   `(000) 000-0000` (header button, hero text button, footer) and the
   `BUSINESS_PHONE` variable in the script at the bottom. **No real number
   is in the file** — do not publish until Carl picks the number customers
   will call/text.
2. **Business email** — `quotes@example.com` (footer + `BUSINESS_EMAIL` in
   the script).
3. **Service area** — currently says **"St. Louis area"** as a placeholder
   (hero, footer, page description). ⚠️ **Carl's exact town is unconfirmed**
   (only an EmergencyEmail subscription for St. Louis County and a 314 area
   code are known). Confirm his town and how far haulers will travel, then
   update those three spots — ideally naming real towns, which converts
   better and helps local search.
4. **Business name** — if Carl picks an alternate, find/replace
   "Confluence Haul & Delivery" throughout `index.html` (title, header,
   footer, script message) and the other docs.

## Deploy (GitHub Pages — same playbook as Renewal Radar)

1. Create a new **public** repo, e.g. `confluence-haul` (under
   `carlsutherlands45-bit`), no README initialization needed.
2. Push `index.html` (and optionally this README) to `main`.
3. Repo **Settings → Pages → Deploy from a branch → main → / (root) → Save**.
4. Live at `https://carlsutherlands45-bit.github.io/confluence-haul/`
   within a few minutes.
5. Put that link on the Facebook page, in group posts (where allowed), and
   in every outreach message.

The quote form has **no backend**: it composes a pre-filled text message
(`sms:` link) or email (`mailto:` link) on the customer's own phone.
Customers attach photos in that thread. This keeps hosting free and avoids
collecting personal data on a server.

## Pricing rationale

Ranges on the site come from the research file (typical junk job $150–$400,
single item $75–$150, full truckload $400–$700) and a live St. Louis
competitor's published load pricing (minimum $125; ¼ load from $205; ½ from
$375; full 17 yd³ from $690). Our published ranges sit slightly under that
competitor to win early jobs while keeping the 85/15 split viable:

| Load | Site range | Hauler gets (85%) | Business keeps (15%) |
|---|---|---|---|
| Single item | $75–$125 | $64–$106 | $11–$19 |
| Quarter | $125–$200 | $106–$170 | $19–$30 |
| Half | $225–$350 | $191–$298 | $34–$53 |
| Full | $400–$650 | $340–$553 | $60–$98 |

Card fees (~2.9% + 30¢ via Stripe) come out of the business's 15% if the
customer pays the quoted price — e.g. a $250 job nets ≈ $30 after fees.
Adjust ranges after the first 5–10 real quotes based on what local haulers
accept and what customers say yes to. Never quote below what a hauler will
actually show up for; a cheap quote with no truck is worse than no quote.

## Honesty rules baked into the site

- No fake reviews or testimonials (add real ones only, with permission).
- No license/insurance claims — the business doesn't have them yet. The FAQ
  honestly says independent local haulers do the hauling and we dispatch.
- No invented phone number — placeholders are clearly marked.
- Legal disposal / dump receipts are promised because the vetting process
  (see `hauler-pitch.md`) requires them.
