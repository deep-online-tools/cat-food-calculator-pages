# Sniper Pages — Upload Guide (Option B)

Two ready-to-upload pages for catfoodcalculator.online. They reuse your existing `/styles.css?v=13`, fonts (DM Sans/Manrope), favicon and header/footer style, so they match the site with no extra CSS files.

## 1. Upload steps
1. Upload folder `mixed-cat-food-calculator/` (containing `index.html`) to your site root, so the page lives at https://catfoodcalculator.online/mixed-cat-food-calculator/
2. Upload folder `cat-food-portion-calculator/` (containing `index.html`) to the site root: https://catfoodcalculator.online/cat-food-portion-calculator/
3. Open both URLs and confirm they load, styles apply, and the "Open the free calculator" buttons go to the homepage calculator.
4. Optional (later): embed the calculator itself on each page preset to Mixed mode / portion view. The current pages link to the main calculator, which already supports Dry/Wet/Mixed modes.

## 2. Internal links to add on homepage
In the homepage "Wet and Dry Cat Food Calculator" section, add links with these exact anchors:
- `<a href="/mixed-cat-food-calculator/">mixed cat food calculator</a>`
- `<a href="/cat-food-portion-calculator/">cat food portion calculator</a>`

Also add one link to each page from the blog food-label guide (`/blog/#food-label-guide` section). The two new pages already cross-link each other and link back to the homepage.

## 3. Sitemap entries to add
Add these three `<url>` entries to sitemap.xml (homepage `/` is currently missing — add it too):

```xml
<url><loc>https://catfoodcalculator.online/</loc></url>
<url><loc>https://catfoodcalculator.online/mixed-cat-food-calculator/</loc></url>
<url><loc>https://catfoodcalculator.online/cat-food-portion-calculator/</loc></url>
```

After uploading, resubmit the sitemap in Google Search Console (Sitemaps → enter sitemap.xml → Submit) and request indexing for the two new URLs (URL Inspection → Request indexing).

## 4. Backlink routing (campaign note)
- Mixed-feeding anchors → /mixed-cat-food-calculator/
- Portion anchors → /cat-food-portion-calculator/
- Generic "Cat Food Calculator" anchors → homepage

## 5. Accuracy notes
- Numbers use the site's WSAVA-based equations (100 × weight^0.67 and 130 × weight^0.4, kg) and the existing feeding-chart examples.
- Healthy adult cats in ideal body condition only; kittens/seniors/pregnancy/weight-change are directed to a vet-provided calorie target. No veterinary endorsement is claimed. Estimates disclaimer is in the footer of each page.
- Each page has a unique title, meta description, canonical URL, visible FAQ and matching FAQPage JSON-LD schema.
