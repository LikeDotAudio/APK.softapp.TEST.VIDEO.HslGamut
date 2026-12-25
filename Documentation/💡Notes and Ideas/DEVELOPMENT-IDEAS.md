# Development ideas: TEST.VIDEO.HslGamut

Ideas that are visible in the code and its comments. This is not a plan. Roadmap items live only in the root `roadmap.htm` of the APK.audio monorepo; this code cites none.

## The split from the SPOG meter bench

The README says the app is split out of the SPOG test bench (`meter-input`). The idea: one instrument, one repository, one tile, usable inside SPOG or alone.

## The working reference

`drawHSL` in `PODS/POD.THIN/WEB.SPOG/src/editors/meter-input/scopes-gamut.ts` does this work on real pixels. It does not use a polar plot: x is lightness, y is chroma (max minus min), inside a triangle.

That difference matters. The tile text asks for a polar display, and the working reference draws a lightness triangle. One of the two must win when the page gets its input.

## A shared scaffold

The same drawing script serves several names. The direction it shows: give each tile a working shell first, then replace the simulated branch with the real input and the real arithmetic, repository by repository.

## Ideas the earlier pages stated

The first roadmap index named WebGPU acceleration and hardware probe integration. No code for either exists here.

## A declared topic

`display.json` reserves `APK.audio/Test/HslGamut`. It points to a bus output that the code does not have yet.
