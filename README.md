# YF Grid — type specimen

Interactive type specimen for **YF Grid**, the in-house display face built from the
YF monogram grid. Regular · 400 · v3.000.

**Live:** https://yfagency.github.io/yf-grid-specimen/

Or open `index.html` in any browser. No build step, no dependencies, no network calls —
the face is embedded in the page as a base64 woff2, so the specimen renders correctly
on a machine that does not have the font installed.

## What's in it

- **The system** — the square set and the katakana it derives from
- **Scale** — the size ramp, 96px down to 14px
- **Character set** — uppercase, lowercase, figures, punctuation, maths & symbols,
  arrows in all eight directions, katakana
- **Pattern system** — stroked and solid tiles generated from live text, plus lockups
- **Web usage** — the `@font-face` declaration and the three utility classes
  (`.yf-display`, `.yf-label`, `.yf-pattern`)

## Using the face on the web

The specimen's own **Web usage** section is the reference. The short version: the
pattern tile is `.712 × font-size`, so a seamless tile at 28px needs
`line-height: .712`. Display sizes want `letter-spacing: .02em`; anything at label
size needs considerably more air at `.12em`.

Production sites should link `/fonts/YFGrid-Regular.woff2` rather than inlining it —
the embedded copy here exists so the specimen is portable on its own.

---

YF · Yoroshiku Fantastic K.K.
