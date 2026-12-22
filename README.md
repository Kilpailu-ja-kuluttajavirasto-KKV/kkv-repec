# KKV RePEc archive

This repository contains the GitHub Pages source for KKV's RePEc archive. The public site is [here](https://kilpailu-ja-kuluttajavirasto-kkv.github.io/kkv-repec/) and publishes from `main`'s `/docs` folder. KKV has approved the archive handle `RePEc:cxc` and the Working Papers series handle `RePEc:cxc:wpaper`.

**Status:** the archive, Working Papers series, and 15 item records are prepared locally. All 17 `.redif` records passed RePEc’s syntax checker using pasted template text; the new files are not yet pushed, so the live Pages site has not been checked for public access. Do not request RePEc activation until the changes are published and their public URLs are verified. The provisional archive path is [here](https://kilpailu-ja-kuluttajavirasto-kkv.github.io/kkv-repec/RePEc/cxc/).

## Maintain the archive

- Starter templates are in `docs/templates/`. Replace every placeholder with KKV-approved information before saving as a `.redif` record; do not submit the `.example` files.
- Archive files go under `docs/RePEc/cxc/`. Use `cxcarch.redif` for the archive record and `cxcseri.redif` for the series records.
- The Working Papers series directory is `docs/RePEc/cxc/wpaper/`; use its six-character code in the matching RePEc handles. Other approved series codes are Research Reports `report`, Policy Briefs `briefs`, and Reviews `review`; create their series records and directories when adding those collections. Use UTF-8 `.redif` files and the correct ReDIF type for each item.
- Keep an `index.html` in the archive directory and each series directory, linking to every file and subdirectory there. Update the links whenever records change; RePEc uses them to discover the files.
- Keep publications at their existing public KKV URLs unless KKV decides otherwise. Never commit confidential material.

## Check and activate

After Pages publishes, use its **Visit site** URL to check the archive path `/RePEc/cxc/`. Verify the indexes and `.redif` files are publicly accessible, then validate each record with RePEc's [syntax checker](https://econpapers.repec.org/scripts/redifcheck.pl). When KKV has approved the archive and series records and at least one real item record, email [repec@repec.org](mailto:repec@repec.org) the archive URL to request activation.

See the [RePEc setup guide](https://ideas.repec.org/stepbystep.html) and its [server requirements](https://ideas.repec.org/t/httpserver.html) for details.
