# maps-dev

Pre-production site for the Straatwijsheid map: <https://maps-dev.straatwijsheid.nl>. Release candidates of the map are deployed here before they go to <https://maps.straatwijsheid.nl>, so a change to how the map is delivered (straatwijsheid/core#45) can be tried on the real host first.

This repository holds no map code or data of its own. A candidate is a release here with the asset `site.zip`; the `deploy` workflow puts the newest one (or a named tag) on the site, and `site/` is only the placeholder shown when there is no release. It is not indexed by search engines and shows a pre-production banner.
