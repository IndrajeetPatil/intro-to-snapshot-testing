# Introduction to snapshot (aka golden) testing (in R)

[![Build and Deploy Presentation](https://github.com/IndrajeetPatil/intro-to-snapshot-testing/actions/workflows/build-presentation-r.yaml/badge.svg)](https://github.com/IndrajeetPatil/intro-to-snapshot-testing/actions/workflows/build-presentation-r.yaml)

In this presentation, I introduce what snapshot testing is, why it is necessary, and its implementation in R in the `{testthat}` package and its extensions.

<img src="media/logos_combined.webp" width="70%" alt="Logos Combined" />

In particular, the presentation provides a detailed account of how these tests are valuable in testing:

- text outputs
- graphical outputs
- Shiny apps
- entire files

Slides can be seen here:
<https://www.indrapatil.com/intro-to-snapshot-testing/>

## Running locally

Install [R](https://cloud.r-project.org/), [Quarto](https://quarto.org/), and [just](https://github.com/casey/just) (`brew install just` on macOS), then install the dependencies and preview the slides locally:

```bash
just install
just preview
```

## Acknowledgements

This deck draws on the documentation and ecosystem of [`{testthat}`](https://testthat.r-lib.org/), [`{vdiffr}`](https://vdiffr.r-lib.org/), and [`{shinytest2}`](https://rstudio.github.io/shinytest2/), as well as [Jest](https://jestjs.io/docs/snapshot-testing) snapshot testing docs. Package logos remain the property of their respective maintainers.

## Licence

Repository-authored material is released under the [CC0 1.0 Universal](LICENSE) licence. Third-party logos keep their own licences and terms.

## Feedback

Feedback and suggestions are welcome in [the issue tracker](https://github.com/IndrajeetPatil/intro-to-snapshot-testing/issues).
