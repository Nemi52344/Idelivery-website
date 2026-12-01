# iDelivery

Marketing website for iDelivery — EV rental, leasing and fleet sales for delivery
riders and businesses in India.

Live at <https://idelivery-mobility.netlify.app>.

## What this is

A plain static site. No framework, no build step, no dependencies to install.
The HTML you see in the repo is the HTML the browser gets.

```
index.html  riders.html  fleet.html  about.html  careers.html  contact.html  404.html
assets/
  styles.css            all of the CSS
  site.js               all of the JS: nav, forms, maps, calculators, job listings
  india-states.js       state outlines for the cities map (index only)
  vendor/               third-party CSS, vendored rather than loaded from a CDN
img/
  partners/  clients/  team/  real/   and the page photographs
docs/                   our own working notes, not served on the site
netlify.toml            publish settings, redirects and headers
```

**The pages stay at the repo root.** `riders.html` at the root *is* `/riders` on
the live site. Moving a page into a folder changes its URL and breaks every link
and bookmark pointing at it, so the root is where they belong.

## Running it

Any static file server will do. From the repo root:

```
npx serve .
```

The site is also wired into this project's `.claude/launch.json` as
`idelivery-new` on port 8084.

## Deploying

Netlify, from the command line. **The repository is not connected to Netlify**,
so pushing to `main` does *not* update the live site — the deploy is a separate
step:

```
netlify deploy --prod --dir . --site cc9290c0-f3cd-43d0-bbc5-923dbd877c6b
```

Worth connecting the repo to Netlify at some point so a push deploys by itself.

## Things to know

- **Forms** are Netlify Forms — `contact`, `rider-application`, `fleet-enquiry`
  and `careers-application`. They only work while the site setting
  `ignore_html_forms` is **false**; when it was true, every submission returned
  404 and was silently discarded. Email notifications are configured per form,
  but each recipient has to click Netlify's confirmation link before anything
  reaches their inbox.
- **Form limits** on the current Free plan: 100 submissions a month across all
  four, and 10 MB total for uploaded CVs.
- **The site is set to `noindex`** in `netlify.toml`, so search engines are told
  not to list it. Delete that block to let it be found.
- **Images carry no content hash** in their filenames, so there are deliberately
  no long cache headers — see the note in `netlify.toml`.
