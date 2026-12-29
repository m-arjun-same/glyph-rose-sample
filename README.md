# GLYPH_001 // Digital Rose

Live sample built 2026-12-29 after studying @formflux.dev's coding-animation reels.

Their recipe: parametric geometry sampled into tens of thousands of coloured
characters, phased grow/pose/drift, rendered frame-by-frame in Python.
This sample runs the same recipe live in the browser — no video, no libraries.

- One parametric rose (stem tube, folded leaves, sepals, 5 petal layers with
  cup + tip-roll), sampled into ~75,000 glyphs
- Each glyph carries a bud pose and a bloom pose; the bloom is a morph
- WebGL point sprites with a character atlas, additive glow on black
- Timeline: grow stem → leaves → form bud → bloom → glyphs drift → loop
- Drag to rotate, SCATTER explodes the cloud, REPLAY restarts

Single file: `index.html`. Ponytail: smallest complete build, zero dependencies.
