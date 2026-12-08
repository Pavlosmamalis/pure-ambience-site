# How sales from this site show up in Gumroad

Last checked: 8 Dec 2026. Read this before adding or changing any Gumroad link.

## The short version

Every Gumroad link on pureambienceaudio.com carries the same label:

```
https://vls7.gumroad.com/l/pure-ambience?referrer=https://pureambienceaudio.com
```

So a view or a sale that starts on this site is credited to `pureambienceaudio.com` in Gumroad's **Referrers** list, even when the visitor's browser strips the normal referrer header.

## Which links carry it

| Page | Link | Opens | Label |
|---|---|---|---|
| `products.html` | Catalog card, "Buy on Gumroad" | Gumroad overlay checkout (`data-gumroad-overlay-checkout`) | `referrer=https://pureambienceaudio.com` |
| `products.html` | Buy section, "Buy on Gumroad →" | Gumroad overlay checkout | same |
| `products.html` | Footer, "Gumroad" | Gumroad product page | same |
| `index.html` | Footer, "Gumroad" | Gumroad product page | same |

One label for the whole site on purpose: Gumroad treats `referrer=` as a referring **domain**, so it should name the site, not a button. If we ever need to know which button sold, use a Gumroad UTM link (below).

## Where this comes from (sources, not guesses)

- `referrer=` is a documented Gumroad URL parameter: Gumroad Help, "URL parameters", section "Set a referring domain on your own site": "When a customer purchases with a link from your website, the site itself will be set as the referrer. If you want to override this based on how they found your site, you can set this with a link." Example given there: `...?monthly=true&wanted=true&variant=Pro&referrer=https://twitter.com`. https://gumroad.com/help/article/270-url-parameters
- The Referrers list and UTM links are described in Gumroad Help, "The analytics dashboard": a referrer is the original source of a visit; the list shows views, purchases, conversion and sales per source; a typed URL, bookmark, some email clients and security software show as "direct". https://gumroad.com/help/article/74-the-analytics-dashboard

## Nothing on the site strips the origin

- No link to Gumroad has `rel="noreferrer"`. (The Instagram link has `rel="noopener"` only, which keeps the referrer.)
- Both pages set `<meta name="referrer" content="strict-origin-when-cross-origin">`. That is the browser default written down, so a future host or header change cannot quietly switch it off. It sends `https://pureambienceaudio.com/` (origin only, never the full path) to Gumroad.
- The overlay checkout is Gumroad's own script (`https://gumroad.com/js/gumroad.js`). We could not read that script from our build sandbox (blocked), so how it forwards the label inside the overlay is not verified by us; the label is on the link itself, which is what Gumroad's help page documents.

## How to read it in Gumroad

1. Gumroad dashboard → **Analytics**.
2. Pick the date range (for example, the last 30 days).
3. Scroll to **Referrers**. Look for the row `pureambienceaudio.com`: views, sales, conversion and revenue from the site.
4. For per-sale detail, export the CSV: the **Referrer** column holds the referring domain.

Views we can trace are the rows that are not "direct" or "Gumroad".

## Labelling other channels (a step in the Gumroad dashboard, optional)

For Instagram, Reddit, KVR or a video description, the site label does not apply: those links go straight to Gumroad. Gumroad's own tool for that is **UTM links**: Analytics → **Links**, choose the product as destination, fill in Source, Medium and Campaign, and share the link Gumroad gives you. Gumroad records each click, and a purchase of that product within 7 days is credited to that link (same help page as above). Suggested values, so the reports stay comparable:

| Where it is posted | Source | Medium | Campaign |
|---|---|---|---|
| Instagram bio | instagram | social | bio |
| Instagram post or reel | instagram | social | post-YYYY-MM-DD |
| Reddit / KVR thread | reddit or kvr | forum | thread-YYYY-MM-DD |
| YouTube description | youtube | video | video-YYYY-MM-DD |

Do not hand-build `utm_` parameters onto the product URL instead: Gumroad's help documents UTM links made in the dashboard, not hand-made ones, so we cannot say a hand-made link is counted.

## Rules for new links

- Copy the exact URL at the top of this file for any Gumroad link on this site.
- Never add `rel="noreferrer"` to a Gumroad link.
- Keep the overlay attribute `data-gumroad-overlay-checkout="true"` on buy buttons; keep the `gumroad.js` script tag once per page that has them.
