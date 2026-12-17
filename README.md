# fairway-escapes-booking

Styling for the Fairway Escapes direct booking site (book.fairwayescapes.co.uk), which runs on Hostfully. Built and looked after by UPTAY LTD.

## How it's used

GitHub Pages serves the files in this repo. Hostfully loads the stylesheet from:

`https://joemcgraw97.github.io/fairway-escapes-booking/css/booking-site.css?v=1`

That address is set in Hostfully under **Agency Settings > White Labeling > CSS URL**.

## What the stylesheet does

It only changes how the pages look. It can't touch listing text, prices, payments or bookings.

- **Brand:** bottle green (#0A3B2E), DM Serif Display headings and prices, Inter text, the website's gold (#CFAF3C) for icons and the current tab line, the main buttons (Book Now, Check Availability, Confirm, Go back) 46px tall like the website's booking box, the same header and footer feel as fairwayescapes.co.uk, and the site's 1280px page width on computers. Hostfully's own two theme colours (Agency Settings > Direct Booking Website) are set to the same green; the stylesheet repeats them as a backup.
- **Screen sizes:** works on Hostfully's own breakpoints (576, 768, 992, 1200 and 1400px), checked from 320px phones up to 2500px screens.
- **Accessibility:** the text colours it sets pass WCAG AA contrast, one clear keyboard focus ring, 24px+ tap targets (small links like "Back to Website" get a bigger invisible tap area), less motion for anyone who has asked their device for it, and reworded text (the Neighbourhood heading, the footer link) is read once by screen readers, not twice. Hover effects on computers only, the same across every page.
- **Home page:** shorter hero photo with a soft dark wash so the headline reads, welcome text that breaks evenly, then the house as one wide card ("Check Availability", the same wording as the website's booking buttons) instead of a "Featured Properties" grid.
- **House page:**
  - Title: place name in the heading font, the facts with gold icons (two by two on phones), tabs that fit on the smallest phones, and a tabs bar that sticks to the very top.
  - Booking box: styled like the one on the website (dates, guests picker, price breakdown and error messages included), even field spacing, and repeated "Total Rent" and "Total Fees" lines hidden. It follows the page on computers and upright tablets when the screen is tall enough to show all of it, and fits phones down to 320px.
  - Layout: one column from 576 to 767px (large phones on their side and small tablets), like phones.
  - Amenities: lined up, with gold icons.
  - Calendar: matched to the booking box calendar, three months side by side on wide screens, and past days and today faded and crossed out (Hostfully's 12 hour lead time and 4pm check in mean today can't be booked).
- **Search page:** nothing links here, but anyone who lands on it sees the house in the home page card. From 992px the map sits beside the card, level top and bottom, and from 1400px the card is smaller and the map bigger (40/60). The card that opens on the map pin is in the site's font with the facts in full.
- **Payment page:**
  - Summary: green band with the greeting, and the summary card over it.
  - Figures: in one column, with a single fee shown on its own.
  - Pay today: a pale green "Pay today" line, so the button is the only solid green bar, and a bigger tap area on "Rental (x nights)".
  - Phones: Hostfully's pay bar at the bottom has a gap above the button, never shows at the same time as the card's own Pay today and button, and leaves the footer clear. One column from 576 to 767px.
- **Wrong link page:** Hostfully's mascot and hostfully.com links hidden. The message is restyled, centred between header and footer, and breaks evenly. Go back matches the other buttons (Hostfully sends it to the booking site home page).
- **Removed:** the search bar, Home and Book Now links, phone number, promo code box, "GBP" after prices, the "Featured" badge, the search page Filters button, and Reviews while there is no review text.
- **Logo:** not clickable, so guests aren't sent to the home page from the house or payment page.
- **Back to Website:** the link in the header and footer is set in Hostfully (Direct Booking Engine > Page navigation), so its words and address can be changed there. The stylesheet styles it like the site nav, keeps it in the header on phones and adds the arrow.

Every rule hooks onto Hostfully's `hf-dbs` body class and `data-testid` names. If Hostfully renames one, that rule simply stops applying and the page falls back to Hostfully's own look. Every rule has a plain English note in the file saying what it does and why.

## Updating it

1. Edit `css/booking-site.css`. This repo is the master copy. The UPTAY Fairway Escapes project folder (Hostfully folder) keeps a copy of the repo, updated after each release.
2. Commit to `main`. GitHub Pages republishes within a minute or two.
3. GitHub caches the file for about 10 minutes, so give it that long before checking. (Bumping the `?v=` number in Hostfully makes it show straight away, but that is a change in Hostfully, so only with the owners' OK.)
4. Check the booking site on desktop, tablet and phone: home, house page, search page, payment page and a wrong link.

## Undo

Either commit the previous version of `css/booking-site.css` back (every version is in the history), or clear the CSS URL box in Hostfully. Clearing it puts the booking site straight back to Hostfully's own styling. Nothing else depends on this repo.

## Version

Current: **v7** (17 Dec 2026). Each update replaces `css/booking-site.css`; earlier versions are in the commit history if ever needed.

## Notes

- Public on purpose: free GitHub Pages needs a public repo. Only styling goes in here, nothing private.
- `.nojekyll` tells GitHub Pages to serve the files exactly as they are.
