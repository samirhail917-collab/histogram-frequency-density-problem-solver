# Histogram Frequency Density Problem Solver

A problem-solving study tool for histogram frequency density, class width and bar area, with worked steps, checks and practice questions.

## Live page

Open the solver: https://samirhail917-collab.github.io/histogram-frequency-density-problem-solver/

## What it does

- Finds frequency density from frequency and class width.
- Finds frequency from density and class width (the bar area).
- Finds class width from frequency and density.
- Checks every answer by reversing the calculation.
- Includes common mistakes and three practice questions with revealable answers.

## Formulae

- `frequency density = frequency / class width`
- `frequency = frequency density x class width`

## Why it is built this way

Public GitHub issue feedback shaped the design, and the reporters are credited here with thanks. No code was copied from those projects; this is an original single-file implementation.

- [tidyverse/ggplot2#4039](https://github.com/tidyverse/ggplot2/issues/4039) discusses frequency density in histograms, reinforcing that density and frequency are different quantities and must be labelled separately, as this page does.
- The bar-area check responds to the common error of reading frequency from bar height alone when class widths are unequal.

## Feedback

Please use this repository's Issues page to report unclear steps or practice questions you would like added. Issue reporters who improve the tool will be credited in this README.

## Licence

MIT. See [LICENSE](LICENSE).
