# FOCUS gap analyses

[![Unofficial community project](https://img.shields.io/badge/unofficial-community%20project-c5f24a?labelColor=0a0a0b)](DISCLAIMER.md)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fbeau-finopsorg.github.io%2Ffocus-gap-analyses%2F&label=site)](https://beau-finopsorg.github.io/focus-gap-analyses/)
[![Code: MIT](https://img.shields.io/badge/code-MIT-555)](LICENSE)
[![Docs: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-555)](LICENSE-DOCS)
[![Last commit](https://img.shields.io/github/last-commit/beau-finopsorg/focus-gap-analyses)](https://github.com/beau-finopsorg/focus-gap-analyses/commits/main)
[![Open issues](https://img.shields.io/github/issues/beau-finopsorg/focus-gap-analyses)](https://github.com/beau-finopsorg/focus-gap-analyses/issues)

Plain-language reports on how vendor billing and usage data lines up with the FinOps Open Cost and Usage Specification (FOCUS). The specification is published at https://focus.finops.org.

There are 99 reports. Each one has an "Analysis run" date and is based on public documentation only.

## Website

The reports are published at https://beau-finopsorg.github.io/focus-gap-analyses/. The landing page is the readiness scorecard. The by-company index and an HTML page for each of the 99 reports are on the same site. The unofficial disclaimer is on every page.

Every page has a Human | Machine toggle (`assets/agent-toggle.js`) that shows its Markdown. Each report's Markdown twin sits beside its HTML page, and `llms.txt` lists them all for agents.

The site is GitHub Pages from the `main` branch, `/docs` folder. Everything in `docs/` is generated; do not edit it by hand. The markdown in `analyses/` stays the source of truth. After changing a report, the dashboard, the by-company index, `design/`, or `DISCLAIMER.md`, regenerate and commit `docs/`:

```sh
python3 scripts/build_pages.py
```

The script needs Python 3.9+ and the `markdown` package. It rebuilds `docs/` from scratch and exits non-zero if a report is missing a page or an internal link is broken.

Pages use the [bf design system](https://github.com/beau-finopsorg/bf-design-system) (v1.1). `design/bf.css` and `design/bf.js` are copies; update them from that repo, not here. The shared notice, nav, and footer live in `scripts/build_pages.py`; the dashboard and by-company sources in `index/` mark where they go with `<!--bf:...-->` comments. Each report's readiness band is read from the dashboard scorecard, so ratings are set in one place.

## What's in the repo

- Written analyses, one markdown file per vendor, in [analyses/](analyses/).
- The full red-amber-green readiness dashboard and a by-company index in [index/](index/), covering all 99 reports. Linode and Kong each appear twice on the scorecard, once per billing surface, so the scorecard has 100 rows.

## What this repo is

- A set of written, dated readings of public vendor documentation against a version of the specification.
- A place to correct those readings with public evidence.

## What this repo is not

- Not a certification, a lab test, or a conformance result.
- Not an official FOCUS, FinOps Foundation, or Linux Foundation publication.
- Not a project position or an endorsement of any vendor.

## Who writes it

Beau Nelford, FOCUS Technical Community Architect, acting in a personal and community capacity. This is a personal and community project under the Beau-finopsorg handle. See [DISCLAIMER.md](DISCLAIMER.md).

## Rating scale

- **Aligned:** public documentation indicates the product's cost and usage data matches the relevant version of the specification for the columns and behaviors in scope of the analysis.
- **Partially aligned:** public documentation shows some of the required shape or columns, with documented gaps.
- **Not yet aligned (per public docs):** public documentation does not show a specification-shaped export, or the gaps are substantial.

## Read the ratings with care

Ratings are a reading of public documentation on the date shown in each report's "Analysis run" line. They may be incomplete or out of date. A vendor may have done more than it has published. Ratings are not a certification result or an official project verdict.

## Correct a report

Vendors and others can correct a report.

1. Open a [vendor correction issue](https://github.com/beau-finopsorg/focus-gap-analyses/issues/new?template=vendor-correction.yml), or send a pull request.
2. Cite public sources: docs, a changelog, or a sample export.
3. If you work for the vendor, say so.

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Request a new analysis

Open a [new data generator issue](https://github.com/beau-finopsorg/focus-gap-analyses/issues/new?template=new-data-generator.yml). Share the vendor's public documentation links and any public claim about the specification.

## License

Code, scripts, and HTML/JS are under MIT ([LICENSE](LICENSE)). The written analyses and other documentation are under CC BY 4.0 ([LICENSE-DOCS](LICENSE-DOCS)). See [LICENSE-NOTES.md](LICENSE-NOTES.md).

## Sibling repos

- https://github.com/beau-finopsorg/focus-ecosystem: a community link index.
- https://github.com/beau-finopsorg/focus-tools: community reference tools, including schema maps and reference architectures.
