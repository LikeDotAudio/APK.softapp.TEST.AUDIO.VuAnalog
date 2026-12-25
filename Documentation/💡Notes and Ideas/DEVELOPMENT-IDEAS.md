# Development ideas: TEST.AUDIO.VuAnalog

Visible in the code and history. Not a plan; roadmap items live only in the monorepo's root `roadmap.htm`.

- **A ballistics laboratory.** One dial, many movements: the point is comparison, with a pulse button made for it.
- **A meter library as data.** Presets mirror a JSON tree with multilingual labels and cosmetics, so more of a meter (scale domain, colours, sub-ticks) can later come from data. Today only the timings are used.
- **Testable physics.** Keeping the engine free of the DOM lets the standards' numbers be checked in Node.
- **Scales per standard.** `domain` on each REF preset (PPM, LUFS, BBC 1 to 7) points to dials that change with the selection; the renderer draws one VU scale now.
