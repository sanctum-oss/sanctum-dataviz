# Blog covers

Draft rules for sanctum.so/blog covers, written from the first three covers made with the brand system (Sanctum Wallet launch, SANC burns, Upbit and Bithumb listing, December 2026). Status: proposal, not yet in the Figma READ ME. Everything here sits under the READ ME and the Complete Style Guide; if they disagree, they win.

## 1. Pick the expression by post type

| Post | Expression | Right-hand visual |
| --- | --- | --- |
| Product launch or feature | Core | App phone mockup |
| Listing or partnership | Core | Logo cards: the token or product, then each partner |
| Token, supply or treasury numbers for holders | Trust | One chart or table, number-first headline |
| Same numbers as a community moment | Fun | Stat card template |
| Community, campaign or event | Fun | Any Sanctum Fun template |

If two rows fit, use the READ ME rule: capital decisions are Trust, community moments are Fun, everything else is Core.

## 2. Format

- Export 2400 × 1350 PNG (16:9). Lay out on the 1920 × 1080 grid and export at 1.25x.
- File: `apps/landing/public/blog/<slug>.png` in `sanctum-s-frontend`, referenced as `image: /blog/<slug>.png` in the post frontmatter.
- One cover per post. Covers in the same batch use different backgrounds or templates, so they do not read as one image repeated.

## 3. It has to work small

The same file is used three ways:

| Where | Rendered size | What it does to the cover |
| --- | --- | --- |
| Blog index card | about 313 × 176 px at desktop, `object-cover` in a 16:9 box | Everything is about 13% of full size |
| Post page header | up to 1200 px wide | Full detail visible |
| X and link previews | `summary_large_image`, 1.91:1 | About 3.5% cropped from top and bottom |

Rules that follow:

- Headline at least 90 px on the 1080 grid, at most 2 lines, about 30 characters per line.
- No sublines or small print on covers. Anything under about 40 px on the 1080 grid is unreadable on the index card, and the post title sits right under the card anyway.
- Keep the top and bottom 4% clear of anything important.
- Before confirming, preview the cover at 313 × 176 next to the existing index cards.

## 4. Core cover

- Background: one of sky gradient (`2325:9243` with the lockup removed), solid sky `#6DC4FE`, or solid blue `#006BFF`.
- Logo: lockup top left at x 96, y 88, 340 wide on the 1080 grid. Full colour on light grounds, mono white on blue.
- Headline: bottom left at x 96, Instrument Sans Medium, sentence case, closing full stop, ink `#111111` on light grounds and white on blue. Example: "Introducing the Sanctum Wallet."
- Right half (from x about 1150): the visual from section 1.
  - **Phone mockup**: approved app screens from the app Figma file (`Zs5asdZqTDtZsuRmcmqwV8`; Home `27998:174354`, Security `27998:174639`), exported at 3x, in a dark bezel with a soft shadow. Two phones max, the main one in front.
  - **Logo cards**: white cards, 580 × 200 on the 1080 grid, radius 28, gap 40, stacked and centred vertically. Order: the Sanctum token or product first, then partners.
  - With cards, the Sanctum lockup stays in the corner as the brand mark. A token card shows the token icon plus ticker (SANC: the mint's on-chain metadata image), not the Sanctum lockup, so there is still one primary mark.

## 5. Trust cover

Built like the investor-deck cover (`146:7798`):

- White canvas. Small label top left (Medium 26, for example "SANC supply · November 2026"), blue wordmark (`243:7925`, Colour=Blue), then the headline.
- Headline leads with the number. Medium 82, black. Example: "270M SANC burned, 27% of total supply."
- Right half: one chart or table drawn with the dataviz rules (blue data, lilac accent, gold only as a third colour), with a source and date line under it.

## 6. Fun cover

- Start from a Sanctum Fun component and edit only its text properties. Pick by job: Forecast for launches and quotes, Stat card for one number, Outline for guides and listings, Contour for one-to-three-word titles, River for announcements.
- SemiBold only, never Bold. Headline 4 words or fewer.

## 7. Assets that need a home in the Figma file

- **Partner logo library**: each partner logo with its source and the date it was saved. The first batch used Upbit's logo file (Wikimedia, uploaded by Upbit) and Bithumb's BI kit (bithumbcorp.com/bithumb_logo_en.zip). Never redraw or recolour a partner logo.
- **Token icons**: SANC and each LST, from the mint's on-chain metadata.
- **Approved app screens**: screens must match what has shipped. Check small print too: the Security screen says "All transactions require at least 2 keys", which is only true once two-key protection is switched on.

## 8. Layer names agents rely on

Agents swap text by layer name. Name text layers `Headline`, `Subline`, `Label`, `Stat`, never after their sample text (some Fun templates currently use "Quote" or "DATs, ETFs, & Sanctum"), and keep the names stable across templates.
