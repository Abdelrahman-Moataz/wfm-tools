# wfm-tools

The source of https://wfm-tools.vercel.app - free workforce-management and forecasting
calculators: Erlang B and C, staffing, occupancy, service level, average speed of answer,
abandon rate, shrinkage, productive hours, concurrency, backlog, hiring, forecast accuracy
and the forecasting methods, each worked out on the page.

It is one self-contained page: all HTML, CSS and JavaScript live in `index.html`, with no
build step and no external scripts. Open it in a browser and it runs.

## Deploy

The site is deployed on Vercel. Any change to `index.html` is the whole change.

## Changes

- 2027-01-01: readability pass. Calculator number badges (`.tn`) were rendered at 75% opacity,
  which dropped their contrast to 3.4-4.2:1 against the page background; they are now full
  opacity and 12px (was 10.5px). Small 11.5px labels (kicker, contents heading, step counters,
  progress, source line, figure captions) are now 12px. No colour, layout or wording changed.
