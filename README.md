# planners — printable planner product site

Static site for the printable planners, ADHD daily pages and budget trackers sold in the
Gumroad store (https://tmbtp.gumroad.com) and on Etsy (https://www.etsy.com/shop/PlannerFreshStart).

Live at https://tmbtp-public.github.io/planners/ (GitHub Pages, served from `main`, root folder).

## Pages

| File | Live URL |
| --- | --- |
| index.html | https://tmbtp-public.github.io/planners/ |
| about.html | https://tmbtp-public.github.io/planners/about.html |
| undated-weekly-planner.html | .../undated-weekly-planner.html |
| adhd-daily-focus-planner.html | .../adhd-daily-focus-planner.html |
| fresh-start-planner-bundle.html | .../fresh-start-planner-bundle.html |
| adhd-weekly-reset-planner.html | .../adhd-weekly-reset-planner.html |
| monthly-budget-planner.html | .../monthly-budget-planner.html |
| paycheck-budget-debt-snowball-planner.html | .../paycheck-budget-debt-snowball-planner.html |
| adhd-budget-spreadsheet.html | .../adhd-budget-spreadsheet.html |
| adhd-money-bundle-spreadsheet.html | .../adhd-money-bundle-spreadsheet.html |

`style.css`, `sitemap.xml`, `robots.txt` sit at the root. `google88d831abf05efe02.html` is the
Google Search Console ownership file for the property https://tmbtp-public.github.io/planners/ —
do not delete it, or the property loses its verified owner.

## Images are NOT stored in this repo

Every `<img>` points at Gumroad's public image CDN (`public-files.gumroad.com`), because the
GitHub web uploader renames uploaded files with numeric prefixes. If a Gumroad product or its
images are deleted, the matching image here breaks. This table says what to replace.

| Page | Image on the page | Gumroad file ID |
| --- | --- | --- |
| undated-weekly-planner.html | cover | 5bdf95tapkrn94pnai9dgki2zht3 |
| adhd-daily-focus-planner.html | cover | j3hwkfgp439rvxmzar22u3qvs82k |
| fresh-start-planner-bundle.html | cover | rs6b0x1ci80yinb0jed52y4tbx7b |
| adhd-weekly-reset-planner.html | cover | lrdlcm5ur52yypll4dxo0v36ytxf |
| monthly-budget-planner.html | cover | 7s3vpqncdlvfasv8arhxd67q4jg5 |
| paycheck-budget-debt-snowball-planner.html | cover | q3rchklwbhwc9hr6njjvxquelcvw |
| adhd-budget-spreadsheet.html | cover | 8k8oga2cm0hi01jd4fw1r9hzz72t |
| adhd-budget-spreadsheet.html | What's included | u55s5ci2229hwobwnon5hwojz2ii |
| adhd-budget-spreadsheet.html | Closer look | h2wxg68442grurvl2hipbsxi3pvf |
| adhd-money-bundle-spreadsheet.html | cover | k3has4ygypk2spxxb8eti4f78xth |
| adhd-money-bundle-spreadsheet.html | What's included | dd2pdf9pogvwwm7dtaxrcrp2d30x |
| adhd-money-bundle-spreadsheet.html | Closer look | o0tjc2i56el2cb9tnhp7crtimdn4 |

Full URL for each is `https://public-files.gumroad.com/<file ID>`.

The bundle cover changed on 2026-12-15: the old file was `lripuh8kb9214xkfvmien8c4j1tw`.
The Gumroad listing for the bundle now uses the same corrected 16:9 file for its description image
and `8tt5o5li8eq3zx0dg88bm3xsynyh` (600x600) as its thumbnail. Both read SAVE 46%.

**Stale files: never reference these.** Gumroad still serves both old bundle covers at their original
URLs and gives no way to delete them, so they stay publicly fetchable and keep reading SAVE 40%:

- `https://public-files.gumroad.com/lripuh8kb9214xkfvmien8c4j1tw` (1280x720), stale, SAVE 40%, do not use
- `https://public-files.gumroad.com/gj80gcbxnok9dsq6vaarjpi0zrtr` (600x600), stale, SAVE 40%, do not use

The only correct bundle covers are `rs6b0x1ci80yinb0jed52y4tbx7b` (1280x720) and
`8tt5o5li8eq3zx0dg88bm3xsynyh` (600x600), both reading SAVE 46%. If you are picking a bundle image,
check the percentage on the downloaded pixels, not the file name, the page text or the alt text.

## Editing

The pages are generated, not hand-written. The generator lives outside this repo (a Python
script that reads a products JSON and writes the HTML, the sitemap and robots.txt). Until the
images move into the repo, edits go in through the GitHub web editor, one file at a time.

Content rules used when the pages were written:
- every price, title and description comes from the live Gumroad listing;
- no reviews, no ratings, no scarcity claims;
- the bundle's saving is stated as 46% with the arithmetic shown ($27.95 separately vs $14.99),
  which matches the corrected Gumroad listing copy;
- Etsy buy buttons are not on the pages yet.

## SEO

One H1 per page, unique title and meta description, Product and Breadcrumb structured data,
descriptive alt text, internal links between related products, canonical tags, `sitemap.xml`
(10 URLs) and `robots.txt` pointing at it. Sitemap submitted to Google Search Console on
2026-12-15; Google first reported "Impossible de récupérer le sitemap" (server side checked: 200,
application/xml, valid XML, allowed by robots.txt) and the sitemap was resubmitted the same evening.
Property owners in Search Console: smi3nat@gmail.com and tmbtp.public@gmail.com.
