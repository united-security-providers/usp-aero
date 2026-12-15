# USP Aero documentation

This repository contains the USP Aero documentation, published under https://docs.united-security-providers.ch/usp-aero/.
The content is in `content/en/<product>/<version>/`.

## Building

There are no required dependencies.
Hugo, Pagefind and lychee will always be downloaded with the make target `download-tools` on first use.

```bash
make serve                  # build, then http://localhost:1313/usp-aero/ with live reload
make build                  # build into public/, search index included
make check-links            # build, then check every link, anchor and image
make update-cross-reference # updates cross component references from latest to a given version 
make import-api-docs        # copy the generated OpenAPI schemas from the products' repositories into content/
make clean                  # remove the build output; bin/ stays
make download-tools         # fetch the toolchain without building
make clean-tools            # remove the toolchain from bin/
```

## Checking the links

`make check-links` builds the site and runs [lychee](https://lychee.cli.rs/) over
the result. It checks internal and external links, heading anchors and images.
For releases, it checks that no page of a release may link into any component's `latest`.

```bash
make check-links VERSION=1.0.x   # one version, in every component
make check-links                 # the whole site; VERSION defaults to all
```

## Update cross components links

Documentation of one component can link to pages in another component. This is typical
`latest` during development, but could also apply to a released version if we want to point
to a newer released.

The following command will update all links to component platform in the component waap/1.0.x to 
version `1.0.x`.
```bash
make update-cross-reference IN=waap/1.0.x TO=platform/1.0.x
```
It replaces `latest` as well as other version numbers, so it ensures the whole documentation links
to the same version.


## Updating the theme

The theme is a Hugo module. One command moves it to the newest release and
writes `go.mod` and `go.sum`:

```bash
make update-theme                        # newest release
make update-theme THEME_VERSION=v0.3.0   # a specific one
```

Review the resulting diff, build once, and commit `go.mod` and `go.sum`.

## How the content is organized

Each product's documentation is structure the same, and which one a page belongs in decides how it is
written. Two main folders are common:

- `concepts/` - how the product works and what its terms mean. Read to form a mental model.
- `reference/`- Reference describes, it does not instruct: a procedure spanning several screens
  is a how-to guide that the reference page links to.
  - `gui/` - one page per screen or tab of the management GUI, mirroring its navigation, with one
  section per field. 
  - `api/` - the management API: one page with base URL, authentication and status codes, linking to the
    generated API reference (see [API reference](#api-reference)).

A field's entry states what the setting does and what may be put in it:

```markdown
### Connection Idle Timeout {#httpConnectionIdleTimeout}

The idle timeout for an HTTP connection. Idle time is a period in which there are no active requests
on the connection.

- **Values:** [duration](../value-types#duration)
- **Default:** `300s`
```

Never carry a default over from older documentation without checking it against the product source -
the in-app help these pages replaced had five defaults that no longer matched the code.

The anchor is the field's form control name in the product, so that the GUI can link to it, and it
has to be unique on the page. Where a screen shows the same name twice - a settable field and a
read-only table column for the same property - the settable field keeps the bare name and the column
takes a `-column` suffix (`scheduleCron` and `scheduleCron-column`). Read-only screens document
their columns and their action buttons in the same `###` structure; `###` is reserved for those
entries, so a group of fields is introduced with `##` or with plain prose, never with `###`.

Other sections/folders are added as needed to provide helpful navigation. These should be task-oriented guides,
each starting from something the reader wants to achieve. A flat list grouped under topic headings on its landing page;
a heading becomes a directory once it outgrows the grouping.

## Linking from the product GUI

The Aero management GUI links into the `reference/` section: a screen's Help button opens its
reference page, and the help icon next to a field opens that field's section. The URLs are built in
the product from a fixed path layout, not looked up, so a handful of things here are load-bearing:

- `content/{lang}/{module}/{version}/` is the layout the product assumes, with the module directories
  named `platform` and `waap`, and version directories named `<major>.<minor>.x`.
- A reference page's URL path must not change. When a page has to move, keep an `aliases` entry in
  its front matter. Concept pages and the task guides (`operations/` for the platform, `how-to/` for
  WAAP) are not linked from the product and may be reorganised freely.
- Any heading a field links to carries an **explicit** anchor id - `### Connection Timeout {#connectionTimeout}` -
  and that id never changes, in any language. Hugo's generated anchors come from the heading text and
  would differ between the English and the German page; the product can only link one id.
- `defaultContentLanguageInSubdir: false` and `defaultContentLanguage: en` stay as they are in
  `hugo.yaml`. Flipping either changes every published English URL and breaks help links in appliances
  already in the field.
- A released appliance links to `<major>.<minor>.x`, so `make prepare-release` has to have run by the
  time that appliance ships.

The full contract, including how the product resolves language and version, is
`documentation/user-manual-contract.md` in the `aero-mgmt-app` repository.

## API reference

The endpoints of each product's management API are rendered with Swagger UI from the product's OpenAPI schema,
which is generated from the OpenAPI annotations in the product's management app
(concept: `documentation/api-documentation.md` in that repository). The schema is generated, never edited here.
A wrong or incomplete description must be fixed in the annotations in the management app's source.

| Product | Page | Schema (page resources) |
|---|---|---|
| platform | `content/en/platform/<version>/reference/api/openapi-schema/index.md` | `openapi.json`, `openapi.yaml` next to it |
| waap | `content/en/waap/<version>/reference/api/openapi-schema/index.md` | `openapi.json`, `openapi.yaml` next to it |

The page renders its schema with the shortcode `{{</* api-reference */>}}` (`layouts/_shortcodes/api-reference.html`).
Swagger UI comes from the Hugo module [`github.com/hugomods/swagger-ui`](https://github.com/hugomods/swagger-ui),
imported in `hugo.yaml`; `go.mod`/`go.sum` pin it and the Swagger UI version it mounts. The shortcode uses the
module's files but not its provided shortcode, which takes no Swagger UI options, nor its CSS partial, which needs Dart Sass.
It renders Swagger UI into a shadow root, so the theme's styles and Swagger UI's don't affect each other.

Each product's management app is built in its own repository, and every build there generates the schema into
`target/api-docs/`:

| Product | Repository (`API_REPO_<product>`, default) | Schema | Generate only the schema |
|---|---|---|---|
| platform | `../aero-mgmt-app` | `quarkus-frontends/core-host/target/api-docs/` | `./mvnw process-classes -pl 'quarkus-frontends/core-host,!ui-shared-lib' -am` |
| waap | `../aero-feature-waap` | `target/api-docs/` | `./mvnw process-classes` |

To update `latest`, build the products' repositories, then import the schemas here. If a checkout isn't next to
this repository, pass its path:

```bash
make import-api-docs                                  # every product
make import-api-docs-waap API_REPO_waap=~/src/aero-feature-waap   # one product, checkout elsewhere
```

A new product needs its `API_REPO_`, `API_DOCS_SRC_`, `API_BUILD_` and `API_DOCS_DST_` variables and an entry in
`API_PRODUCTS` in the `Makefile`.

## Draft pages

A page with `draft: true` in its front matter is left out of the build entirely, so nothing may link
to it from a published page - Hugo cannot resolve the link and silently emits a dead one.

The High Availability pages are drafts until the platform's **1.1** release ships. To publish them,
remove `draft: true` from all four:

- `content/en/platform/latest/reference/gui/configuration/high-availability.md`
- `content/en/platform/latest/reference/gui/system-management/high-availability.md`
- `content/en/platform/latest/operations/ha/_index.md`
- `content/en/platform/latest/operations/ha/set-up-an-ha-cluster.md`

then re-list the guide under a "High availability" heading on
`content/en/platform/latest/operations/_index.md`, and restore the links to the HA reference pages in
`concepts/configuration-lifecycle.md` and `reference/glossary.md`, where they are currently plain
text. The management GUI already links to both HA reference pages - those screens appear whenever the
appliance reports HA support - so publishing them also fixes those help links.

## Making a release

A version is a directory. `latest` is the documentation under development, and a
release is a frozen copy of it beside it, named after the release. Products
version independently, and the version selector in the header is built from the
directories that exist.

1. Generate the OpenAPI schema from the release tag of the component in `aero-mgmt-app` and import it
   (see [API reference](#api-reference)), so that `latest` documents the released API.

2. Freeze the current documentation of the product being released, the API schema included:

```bash
make prepare-release RELEASE=waap/0.6.x
```

3. Point its references to the other product at a release, rather than at the
   `latest` they were copied from:

```bash
make update-cross-reference IN=waap/0.6.x TO=platform/1.0.x
```

4. Check that the new documentation has no dead references, and
   fix what it reports:

```bash
make check-links VERSION=0.6.x
```

5. Review the changes and then commit it to `main`:

```bash
git add content/en/waap/0.6.x
git commit -m "Release the Aero WAAP documentation as 0.6.x"
git push
```

Every push to `main` runs the `Publish` workflow, which
builds the site and replaces the `gh-pages` branch with it.
`pull requests` and pushes to other branches only run the `Build` workflow, which checks that the
site still builds.

## Retiring a release

`latest` always carries a banner saying that it is not a release, linking to the
newest one that is. Releases carry no banner until they reach their end of
life, which is a list in `hugo.yaml`:

```yaml
params:
  eol:
    - waap/0.5.x
```

Those versions show a banner saying they are no longer maintained, linking to the
current documentation.
