# Project guide: tidycensus.tutorials

`tidycensus.tutorials` is a learnr2 tutorial package with one tutorial
per chapter of *Analyzing US Census Data: Methods, Maps, and Models in
R*, covering how to get, wrangle, plot, map, and model US Census Bureau
data in R.

## Read first: making-tutorials

The rules for every tutorial live in
**[learnr2-tutorials/making-tutorials](https://github.com/learnr2-tutorials/making-tutorials)**
(locally:
[`../making-tutorials/`](https://learnr2-tutorials.github.io/making-tutorials/)):
its
[guide](https://github.com/learnr2-tutorials/making-tutorials/blob/main/guide.md)
and [style
rules](https://github.com/learnr2-tutorials/making-tutorials/blob/main/style.md).
Read them first. They are the default wherever this file is silent.

This file is the package’s `PROJECT-GUIDE.md`, which the guide requires
of every collection (§1, *The project guide*). It says only what is
specific to this package: its source, what the guide leaves to the
project, and the departures. `CLAUDE.md` only imports it. Both are
build-ignored. When a lesson learned here applies to every collection,
fix it in making-tutorials, not here.

## The source

**[*Analyzing US Census Data: Methods, Maps, and Models in
R*](https://walker-data.com/census-r/)** by Kyle Walker. Its source is
[walkerke/census-with-r-book](https://github.com/walkerke/census-with-r-book):
one `.Rmd` per chapter (`02-tidycensus.Rmd`), with hand-made images in
`img/` and `img/screenshots/`. Work from the `.Rmd`, so that copied
sentences are exact.

**License: [CC BY-NC-ND
4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).** (The book’s
website says 4.0. The LICENSE file in its repo is the 3.0 text. We cite
the website.) The guide’s *unaltered or not at all* rules apply (§7,
*The source’s license*), with its NC-ND acknowledgment. Check every
tutorial with `python3 tools/verbatim.py <tutorial.qmd> <chapter.Rmd>`.
Several of Chapter 1’s figures are other people’s work, including the
Census hierarchy diagram, which is the Census Bureau’s, so leave them
out. The book’s images have no alt text, so we write our own.

| Chapter | Tutorial directory |
|----|----|
| 1 [The United States Census and the R programming language](https://walker-data.com/census-r/the-united-states-census-and-the-r-programming-language.html) | `census-and-r` |
| 2 [An introduction to tidycensus](https://walker-data.com/census-r/an-introduction-to-tidycensus.html) | `an-introduction-to-tidycensus` |
| 3 [Wrangling Census data with tidyverse tools](https://walker-data.com/census-r/wrangling-census-data-with-tidyverse-tools.html) | `wrangling-census-data` |
| 4 [Exploring US Census data with visualization](https://walker-data.com/census-r/exploring-us-census-data-with-visualization.html) | `census-visualization` |
| 5 [Census geographic data and applications in R](https://walker-data.com/census-r/census-geographic-data-and-applications-in-r.html) | `census-geographic-data` |
| 6 [Mapping Census data with R](https://walker-data.com/census-r/mapping-census-data-with-r.html) | `mapping-census-data` |
| 7 [Spatial analysis with US Census data](https://walker-data.com/census-r/spatial-analysis-with-us-census-data.html) | `spatial-analysis` |
| 8 [Modeling US Census data](https://walker-data.com/census-r/modeling-us-census-data.html) | `modeling-census-data` |
| 9 [Introduction to Census microdata](https://walker-data.com/census-r/introduction-to-census-microdata.html) | `introduction-to-microdata` |
| 10 [Analyzing Census microdata](https://walker-data.com/census-r/analyzing-census-microdata.html) | `analyzing-census-microdata` |
| 11 [Other Census and government data resources](https://walker-data.com/census-r/other-census-and-government-data-resources.html) | `other-government-data` |
| 12 [Working with Census data outside the United States](https://walker-data.com/census-r/working-with-census-data-outside-the-united-states.html) | `census-data-outside-us` |

## What this package sets

- **Reference tutorial:**
  `inst/tutorials/an-introduction-to-tidycensus/`. Copy its patterns,
  including the API-key exercise.
- **Length:** 20 to 25 exercises, at most two topics, about 40 minutes.
- **Students arrive** having done `vscode.tutorials` through its Quarto
  tutorial and the R4DS tutorials in `misc.tutorials`, so they know the
  tidyverse and ggplot2. A plot in the Chapter 2 tutorial is fine even
  though the book’s plotting chapter is Chapter 4. What must not be
  anticipated is the book’s Census content: margin-of-error arithmetic
  before Chapter 3, geometry before Chapter 5.
- **Chapter 1** has almost no requests of its own, so its tutorial
  borrows **tidycensus** requests from Chapter 2, and uses only
  **tidycensus**.
- **The chapter’s places**: keep them, such as Wisconsin counties, Dane
  County tracts, and Cimarron County blocks.
- **Evidence for plots and maps** is a screenshot: “Take a screenshot of
  the plot in your rendered page and paste it below.” with
  `allow_image = TRUE, allow_text = FALSE`. Everything else done in the
  QMD is submitted with `show_file()`.
- **The Introduction** is three exercises: the repo, `analysis.qmd`, and
  `.gitignore`; the libraries, in one chunk; and the Census API key. A
  tutorial that makes no **tidycensus** request has no key exercise.
- **The shape of a topic** (see the reference tutorial):
  1.  Request and print, in one chunk, with `#| message: false`, because
      **tidycensus** reports what it is doing in messages.
  2.  Refine the request while it is still the last chunk, one exercise
      per change.
  3.  Clean up, cache, and ignore `analysis_cache` (the guide’s cache
      arc).
  4.  “Add a new chunk” starts the working chunk: a count, a table, a
      rough plot, the improved plot.
  5.  A commit closes the first topic. The Summary’s commit closes the
      second.

## Census data

The guide’s *Data from an API* rules apply (§6). Census specifics:

- **The key** is installed with
  `tidycensus::census_api_key("YOUR-KEY-HERE", install = TRUE)`, after
  signing up at the [Census API key signup
  page](https://api.census.gov/data/key_signup.html), and checked with
  `nzchar(Sys.getenv("CENSUS_API_KEY"))`.
- **Saved requests** are checked with
  `Rscript tools/check_saved_data.R inst/tutorials/<slug>`, which
  reports `same` or `DIFFERS` for each; add `--write` to save fresh
  results.
- **Use tidycensus 2.0.0 or later** (DESCRIPTION requires it). The book
  was written against 1.3. Where a function behaves differently now,
  follow current behavior, and where the book’s code hit a bug that has
  since been fixed, use the fixed function.
- **`get_pums()` returns rows in no fixed order**, so a recorded PUMS
  request ends in `|> arrange(SERIALNO, SPORDER)`. Sort block-level
  `get_decennial()` requests too.
- **tigris downloads** are saved like any request. `shift_geometry()`
  needs **lwgeom**, which **tigris** does not declare, so it is in
  `Suggests`.
- **tmap is version 4.** The book’s tmap code is version 3, which still
  runs but prints a block of messages. Write version 4 syntax, and never
  use a book sentence that names a version 3 argument.

## Departures from the guide

Each entry names the rule, says what this package does instead, and why.
An entry marked *not yet resolved* has no recorded reason: either fix
the tutorials or record a reason here.

- **The second cache is one exercise.** The guide (§2, *Caching*) caches
  a second artifact in two exercises, clean up and then cache. Here the
  second topic’s request chunk is cleaned up and cached in a single
  exercise, to keep a two-topic tutorial within 25 exercises. Its
  evidence is `show_file("analysis.qmd")`.
