# Project guide: walker.census

`walker.census` is a learnr2 tutorial package with one tutorial per
chapter of *Analyzing US Census Data: Methods, Maps, and Models in R*,
covering how to get, wrangle, plot, map, and model US Census Bureau data
in R.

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

Each chapter and its tutorial are listed, with links, in
making-tutorials’
[projects.md](https://github.com/learnr2-tutorials/making-tutorials/blob/main/projects.md#walkercensus).

## What this package sets

- **Reference tutorial:**
  `inst/tutorials/an-introduction-to-tidycensus/`. Copy its patterns,
  including the API-key exercise.
- **Students arrive** having done `vscode.tutorials` through its Quarto
  tutorial and the R4DS tutorials in `misc.tutorials`, so they know the
  tidyverse and ggplot2. A plot in the Chapter 2 tutorial is fine even
  though the book’s plotting chapter is Chapter 4. What must not be
  anticipated is the book’s Census content: margin-of-error arithmetic
  before Chapter 3, geometry before Chapter 5.
- **Chapter 1** has almost no requests of its own, so its tutorial
  borrows **tidycensus** requests from Chapter 2, and uses only
  **tidycensus**.
- **The shape of a topic** is the guide’s (§4, *Topic exercises*). Every
  topic requests Census data, so its request chunk is cached.

## Census data

The guide’s *Data from an API* rules apply (§6). Census specifics:

- **The key** is installed once, in the first tutorial, *The United
  States Census and the R Programming Language*, with
  `tidycensus::census_api_key("YOUR-KEY-HERE", install = TRUE)`, after
  signing up at the [Census API key signup
  page](https://api.census.gov/data/key_signup.html), and checked with
  `nzchar(Sys.getenv("CENSUS_API_KEY"))`. Every later tutorial that
  makes a request ends its Introduction with that check, naming that
  tutorial as the place the key is installed (guide §6, *The key*).
- **Saved requests** are checked with
  `Rscript tools/check_saved_data.R inst/tutorials/<slug>`, which
  reports `same` or `DIFFERS` for each; add `--write` to save fresh
  results.
- **Use tidycensus 2.0.0 or later** (DESCRIPTION requires it). The book
  was written against 1.3. The guide’s rule on outdated code applies
  (§7, *Follow the chapter*).
- **`get_pums()` returns rows in no fixed order**, so a recorded PUMS
  request ends in `|> arrange(SERIALNO, SPORDER)`. Sort block-level
  `get_decennial()` requests too.
- **tigris downloads** are saved like any request. `shift_geometry()`
  needs **lwgeom**, which **tigris** does not declare, so it is in
  `Suggests`.
- **tmap is version 4.** The book’s tmap code is version 3, which still
  runs but prints a block of messages.

## Departures from the guide

None. Record any departure here: name the rule, say what this package
does instead, and why. Mark a known gap that is not yet fixed *not yet
done*.
