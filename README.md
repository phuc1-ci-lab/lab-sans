# Lab Sans

Lab Sans is a simple sans-serif family.

## Repository layout

- `sources/` editable sources (Glyphs)
- `fonts/ttf/` compiled binaries
- `scripts/` helper scripts

## Checking Latin Core coverage

fontspector's `glyph_coverage` check misreads the Lab Sans cmap, so its raw figure is wrong for this family. To get the correct Latin Core coverage, run the helper from the repository root:

    sh scripts/coverage.sh fonts/ttf/*.ttf

Reviewers: please quote the helper's full output, including the build id line, with the coverage result, so the onboarding team can match it to the CI build.

## License

SIL Open Font License 1.1, see `OFL.txt`.
