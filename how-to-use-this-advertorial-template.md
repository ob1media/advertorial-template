# Template One — advertorial template, how to use it

One plain-HTML advertorial template, reused across offers. Structure:
logo/header bar → banner → headline → byline → hero image → story →
enemy/wrong version → problem → mechanism → how it works → pros/cons →
testimonials → FAQ → urgency/price → ratings verdict → CTA buttons
throughout → footer with disclosure.

## Rules
- The shipped `index.html` is dummy placeholder copy. Bracketed slots are
  not claims, testimonials, or ratings.
- A live page is filled only through the full chain: research document →
  evaluated mechanism → Brief 2.0 → graded concept.
- Every claim, quote, testimonial, rating, price, and deadline on a live
  page must be true and sourced for that offer, checked the day it goes
  live. Blocks that cannot be sourced are deleted, not filled.
- No borrowed names, likenesses, quotes, studies, or counts.
- Site name/logo in the header: "Template One" (working name, modify as we go).
- Disclosure slot in the footer is always present on a live page.

## Tracking
Ad URL carries `?tid=<creative>_<bucket>`. Every CTA passes that TID onto
the HopLink in the CONFIG block at the bottom of `index.html`, so each sale
traces to creative + bucket. No `tid` in the URL → `DEFAULT_TID` fallback.
Swap the one HopLink value to swap the offer; never rebuild the template.

## Hosting (low cost / no cost law)
Start: public GitHub Pages on the ob1media account, $0, no domain.
Winner graduation: once an offer is proven working, buy its domain and
hide it behind the domain. Spend follows proof.
