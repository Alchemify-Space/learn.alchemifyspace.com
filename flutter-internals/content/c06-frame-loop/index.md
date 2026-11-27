# The frame loop

Nobody calls `build()` for you — or rather, the framework does, once per frame,
when the engine says it is time. This chapter builds that loop: begin-frame
callbacks, draw-frame callbacks, dirty lists and tickers for animation.

After it, your mini program will update itself repeatedly instead of only once.
