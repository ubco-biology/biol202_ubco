# biol202 2026.1.1

Patch release for WT1 2026, made mid-term. No datasets changed.

* `epitools` was removed from CRAN on 30 November 2026 because it was no longer
  maintained. A plain install of `biol202` would therefore fail, because R could
  no longer find `epitools` on CRAN.
* `DESCRIPTION` now has a `Remotes` field that tells `remotes::install_github()`
  to install `epitools` 0.5-10.1 (its last released version) directly from the
  CRAN archive:
  <https://cran.r-project.org/src/contrib/Archive/epitools/epitools_0.5-10.1.tar.gz>.
  This is the same version students have used all term, so results are
  unchanged.
* Students who already installed `biol202` this term do not need to do
  anything: their copy of `epitools` still works.

# biol202 2026.1

Initial tagged release. Used for BIOL 202 at UBC Okanagan, WT1 2026 (Fall term).

* 30 documented teaching datasets, each with a full help page recording source,
  variables, and units.
* Installing the package also installs every other R package the course
  requires (see `Imports` in `DESCRIPTION`), so students set up their
  environment in one step.

Future term releases will be tagged `v<year>.<term>` (e.g. `v2027.1`), with the
changes for that term listed above this entry.
