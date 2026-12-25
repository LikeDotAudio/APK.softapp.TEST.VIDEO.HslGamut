# Character: TEST.VIDEO.HslGamut

A scaffold that wears the name of a finished instrument. For now it cares about looking and launching like its place in the test bench: tile, title, grid, dark ground, one yellow button.

## Voice

- The script header: "Standalone real-time canvas renderer conforming to APK Softapps SDK." (`js/app.js:2`)
- The one comment that tells the truth about the drawing: "Signal Simulation / Visualization" (`js/app.js:51`)
- The words it boots with, while the animation already runs: `INIT · STANDBY` (`index.html:108`)
- The footer, which never changes: `STATUS: ACTIVE` (`index.html:123`)

## Odd choices

- The word `hsl` selects the same circle and looping curve that a vectorscope gets. Hue is not an angle here and saturation is not a radius: both axes are sine functions of time. (`js/app.js:54`, `:73`)
- One script file holds drawing code for many instruments: parades, needle meters, bar meters and a single waveform are all in it, unreachable.
- The buttons for media capture and reset are drawn before there is code behind them.

## Scars

Before these pages, the git history held one commit, the initial scaffold. No fix is recorded, so there is no scar to tell yet.
