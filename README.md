# fairway-escapes-booking

Styling for the Fairway Escapes direct booking site (book.fairwayescapes.co.uk), which runs on Hostfully. Built and looked after by UPTAY LTD.

## How it's used

GitHub Pages serves the files in this repo. Hostfully loads the stylesheet from:

`https://joemcgraw97.github.io/fairway-escapes-booking/css/booking-site.css?v=1`

That address is set in Hostfully under **Agency Settings > White Labeling > CSS URL**.

## Updating it

1. Edit `css/booking-site.css`. The master copy lives in the UPTAY Fairway Escapes project folder (Hostfully folder).
2. Commit to `main`. Pages updates within a minute or two.
3. In Hostfully, bump the `?v=` number at the end of the CSS URL (v=1 to v=2 and so on). GitHub caches files for about 10 minutes, so this makes the change show straight away.
4. Check the booking site on desktop and phone.

## Undo

Clear the CSS URL box in Hostfully. The booking site goes straight back to Hostfully's own styling. Nothing else depends on this repo.

## Notes

- Public on purpose: free GitHub Pages needs a public repo. Only styling goes in here, nothing private.
- `.nojekyll` tells GitHub Pages to serve the files exactly as they are.
