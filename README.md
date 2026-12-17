# fairway-escapes-booking

Styling for the Fairway Escapes direct booking site (book.fairwayescapes.co.uk), which runs on Hostfully. Built and looked after by UPTAY LTD.

## How it's used

GitHub Pages serves the files in this repo. Hostfully loads the stylesheet from:

`https://joemcgraw97.github.io/fairway-escapes-booking/css/booking-site.css?v=1`

That address is set in Hostfully under **Agency Settings > White Labeling > CSS URL**.

## What the stylesheet does

It only changes how the pages look. It can't touch listing text, prices, payments or bookings.

- **Brand:** bottle green (#0A3B2E), DM Serif Display headings and Inter text, the same header and footer feel as fairwayescapes.co.uk, and the site's 1280px page width on computers.
- **Accessibility:** the text colours it sets pass WCAG AA contrast, one clear keyboard focus ring, 24px+ tap targets, and less motion for anyone who has asked their device for it.
- **Home page:** shorter hero photo with a soft dark wash so the headline reads, then the house as one wide card ("See the house and book") instead of a "Featured Properties" grid.
- **House page:** booking box styled like the one on the website (dates, guests picker, price breakdown and error messages included), even field spacing, and the tabs bar sticks to the very top.
- **Payment page:** green band with the greeting, summary card over it, figures in one column, green "Pay today" line and button.
- **Wrong link page:** Hostfully's mascot and hostfully.com links hidden, message restyled.
- **Removed:** the search bar, Home and Book Now links, phone number, promo code box, "GBP" after prices, the "Featured" badge, the search page Filters button, and Reviews while there is no review text.
- **Logo:** not clickable, so guests aren't sent to the home page from the house or payment page.

Every rule hooks onto Hostfully's `hf-dbs` body class and `data-testid` names. If Hostfully renames one, that rule simply stops applying and the page falls back to Hostfully's own look.

## Updating it

1. Edit `css/booking-site.css`. The master copy lives in the UPTAY Fairway Escapes project folder (Hostfully folder).
2. Commit to `main`. GitHub Pages republishes within a minute or two.
3. GitHub caches the file for about 10 minutes, so give it that long before checking. (Bumping the `?v=` number in Hostfully makes it show straight away, but that is a change in Hostfully, so only with the owners' OK.)
4. Check the booking site on desktop, tablet and phone: home, house page, payment page and a wrong link.

## Undo

Either commit the previous version of `css/booking-site.css` back (every version is in the history), or clear the CSS URL box in Hostfully. Clearing it puts the booking site straight back to Hostfully's own styling. Nothing else depends on this repo.

## Versions

- **v1** (16 Dec 2026): first styles.
- **v2** (16 Dec 2026): matched to the website's nav, footer, colours and type.
- **v6** (16 Dec 2026): payment page redesign, one house home page with a darker hero, every booking box state styled, the site's page width, accessibility pass, tablet fixes. (v3 to v5 were previews only and never went live.)

## Notes

- Public on purpose: free GitHub Pages needs a public repo. Only styling goes in here, nothing private.
- `.nojekyll` tells GitHub Pages to serve the files exactly as they are.
