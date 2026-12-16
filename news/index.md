# Changelog

## walker.census (development version)

- The README has a new section, Suggested paths, for instructors. It
  says that every student should complete the Chapter 1 tutorial, which
  installs the Census API key, and restates the starting points that the
  book’s preface suggests for different readers, as tutorials.

- learnr2 now comes from CRAN: the `Remotes:` entry for its development
  version is gone from DESCRIPTION, and the README says so.

- Only the first tutorial, *The United States Census and the R
  Programming Language*, walks students through installing a Census API
  key. Each later tutorial that makes a request assumes the key: its
  Introduction names that tutorial and asks only for the check that the
  key is installed.

- The package is renamed from `tidycensus.tutorials` to `walker.census`,
  under the making-tutorials guide’s naming rules: the author’s surname
  and the book’s subject, with no `tutorials`. The repository moves to
  learnr2-tutorials/walker.census and the website to
  <https://learnr2-tutorials.github.io/walker.census/>.

- Every tutorial now has 28 to 30 exercises, in two topics of roughly
  equal length, the making-tutorials guide’s new standard (25 to 35).
  The new exercises, mostly in each second topic, explore the data the
  tutorial already requests before its final plot: counts, tables,
  extremes, margins of error, and rough plots. No new Census request was
  needed.

- Added first drafts of the tutorials for Chapters 11 and 12.

- Fixed problems found by doing each tutorial as a student would, with
  live requests: screenshot questions that took no image, clipped
  subtitles, and requests whose rows come back in no fixed order.

## walker.census 0.0.1

- Deleted every earlier tutorial and started over.
- The package now follows *Analyzing US Census Data* by Kyle Walker,
  with one tutorial per chapter, built on learnr2.
- Each tutorial analyzes one or two saved datasets from its chapter.
  Students use AI to build the analysis in their own Quarto document.
- Knowledge drops use the book’s sentences and figures, unaltered, under
  its CC BY-NC-ND 4.0 license.
- Added first drafts of the tutorials for Chapters 1 through 10.
- Requires tidycensus 2.0.0 or later.
