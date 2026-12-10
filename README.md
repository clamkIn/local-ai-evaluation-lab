# Local AI Evaluation Lab

I gave three local setups the same small job: make a beginner-friendly needlepoint site with sample designs and examples of standout work. I wanted to see what each delivered, not just how fast it wrote HTML.

## Design

Same brief → separate local runs → review the saved pages. I chose the prompt and asked for the same task on each machine. The models generated the pages, and I used assistant checks to look at what the outputs actually contained. I kept the raw runs separate from later repairs.

| Run | What stood out |
| --- | --- |
| RTX 5070 Ti / OrcaRouter | The run ended in about 30 seconds and produced three self-contained CSS swatches. It gave generic achievement categories, but no identifiable works. |
| Flow / Coder-Next | A more elaborate page, but some images didn't load and it misclassified the Bayeux Tapestry. The [museum describes it as embroidery on linen](https://www.bayeuxmuseum.com/en/the-bayeux-tapestry/discover-the-bayeux-tapestry/tapestry-or-embroidery/). |
| RX 6800 XT / Bonsai | The raw passes hit output limits. I wouldn’t count the later repaired page as a finished raw result. |

## Where I stopped

This was a comparison of whole setups, not a controlled model or GPU benchmark. Next time I'd hold the machine and harness fixed and record time to a usable result separately from time to model stop.

[Open the tiny review fixture](fixture.html) locally in a browser. It’s a new synthetic example, not one of the model outputs. Check whether both swatches remain visible offline at narrow and wide widths, and whether the named examples match the catalog entries when you’re back online.
