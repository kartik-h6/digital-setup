# Eight words that replace "make it premium"

- **Source:** a shared prompt list, received 29 December 2026 (no author credited)
- **Retrieved:** 29 December 2026
- **Used for:** writing the brief before an AI builds or restyles a page in this site
- **Also kept at:** `references/premium-website-keywords.md` in Knowledge_OS — update both together

"Make it premium" tells the model nothing. It has no idea which of its habits you mean by
premium — so it reaches for the loudest ones: purple gradients, emoji, a glow. These eight words
name the decision instead of the adjective.

---

## The eight

| Word | What it actually instructs | What to watch |
|---|---|---|
| **Visual hierarchy** | Order the page by size, contrast and space; one primary action per screen | If everything is bold, nothing is |
| **12-column grid** | Use a layout system, not eyeballed spacing — consistent gutters and breakpoints | Define it once, in one place |
| **Type scale** | A defined ratio (e.g. 1.25) with a limited set of sizes | Three sizes used well beats seven |
| **One accent colour** | Reserve the accent for the action; everything else is neutral | A second accent undoes it |
| **WebGL hero** | A rendered hero instead of a static image | Costs GPU, battery and load time — needs a fallback for reduced motion and slow devices |
| **Staggered reveal** | Elements enter in sequence, not all at once | Keep it under ~400 ms, once per view — never on scroll-back |
| **Scroll-linked motion** | Motion tied to scroll position | The most expensive of the eight; must be gated on performance and `prefers-reduced-motion` |
| **Micro-interactions** | Small feedback on hover, focus and press | Should be felt, not noticed |

## How to use it

Put the words in the brief, not the adjective. For example:

> Build this page with a 12-column grid and a type scale of 1.25. One accent colour, used only for
> the primary action. Clear visual hierarchy: one primary action per screen. A WebGL hero, a
> staggered reveal on first view, scroll-linked motion on the section transitions, and
> micro-interactions on buttons and links. Motion must respect reduced motion and pass a
> performance check.

Then say what the page is **for** — the eight words give the look, not the argument.

## When not to use all eight

- **This site, for most pages.** The reader is a shop owner deciding whether a page is worth
  ₹1,499. That is why Digital Setup deliberately has no ambient scroll animation: motion must
  not delay the decision. Use the words for the structure (hierarchy, grid, type scale, one
  accent) and leave the heavy motion out.
- **A portfolio** can carry the heavy ones (WebGL hero, scroll-linked motion), because it is
  selling craft — but still gate them on a performance check so slow phones and reduced-motion
  users get the static version.
- **Accessibility is not optional.** Every one of the motion terms needs a
  `prefers-reduced-motion` path, and no animation may hide content from a keyboard or a screen
  reader.

## The word that is missing

The list names the technique but not the restraint. Add **performance budget** (a number for
load time or bundle size) and **reduced motion** to the brief — they are what stop the eight from
turning into a slow page.

## Unverified

- The list is unattributed; the one-line instructions and the "what to watch" column are my
  reading of each term, not the author's.
- "Staggered reveal under ~400 ms" is a common guideline, not a measured standard.
