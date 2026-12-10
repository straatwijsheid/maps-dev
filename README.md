# maps-dev

Pre-production site for the Straatwijsheid map: <https://maps-dev.straatwijsheid.nl>. Release candidates of the map are deployed here before they go to <https://maps.straatwijsheid.nl>, so a change to how the map is delivered (straatwijsheid/core#45) can be tried on the real host first.

This repository holds no map code or data of its own. A candidate is a release here with the asset `site.zip`; the `deploy` workflow puts the newest one (or a named tag) on the site, and `site/` is only the placeholder shown when there is no release. It is not indexed by search engines and shows a pre-production banner.

## Making and deploying a candidate

From the core repository, after a build:

```bash
python src/package_map.py          # build/dist/straatwijsheid-map.zip
python src/stage_map.py --publish  # marks it pre-production, releases it here as cand-<time> (pre-release), runs `deploy`
```

To put an earlier candidate back: `gh workflow run deploy -R straatwijsheid/maps-dev -f tag=cand-...`. A push to `main` here also redeploys the newest release.

- A candidate is the same package that `publish map` puts on the live site (page, `tiles/map.pmtiles`, `data/`, `assets/`), plus the banner, a noindex tag and a `robots.txt` that disallows everything. There is no analytics script here.
- Pages takes a site of up to 1 GB and times a deployment out after 10 minutes; a 166 MB national-size test uploaded in under a minute and deployed in 30 seconds.
- `deploy` sometimes fails with `No artifacts named "github-pages"`; wait a minute and run it again.
- Releases here are test material. Old candidates can be deleted; a scale test with synthetic data (`scale-...`) was published once and says so on the page.
- The page reads its tile file with range requests, so it works only over http(s), not from disk.
