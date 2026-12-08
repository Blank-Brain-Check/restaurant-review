# Restaurant Review Generator - Static MVP

## Files

- index.html - Main page
- style.css - Mobile-friendly styling
- script.js - Review logic and restaurant configuration

## Setup

1. Open `script.js`.
2. Find the `RESTAURANT` configuration near the top.
3. Change:
   - `name`
   - `logo`
   - `googleReviewUrl`
   - review text if desired.
4. Open `index.html` in a browser to test.

## Google review link

Replace:

https://www.google.com/maps

with the restaurant's actual Google Maps review URL.

The “Copy & Review on Google” button attempts to copy the selected review and opens the configured Google Maps URL. The customer must paste/edit the review and submit it themselves. A website cannot automatically paste into Google Maps' review field.

## Deploy for free

You can upload these three files to a static host such as Cloudflare Pages or GitHub Pages.

No server, database, API key, or monthly backend cost is required.

## QR code

Once the site has a public URL, create a QR code pointing to that URL and print it on restaurant tables, bills, receipts, etc.

## Important

The customer chooses their own star rating. The experience buttons are used to tailor the review suggestions; they do not force a particular Google rating.


Combined button behavior
------------------------
The "Copy Review & Open Google" button copies the selected review and opens the configured Google review URL. The customer must paste the copied text into Google and submit it. A website cannot directly populate Google Maps' review field. Clipboard access works best when the site is hosted over HTTPS.
