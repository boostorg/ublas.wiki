## Overview
As it is difficult to accept contributions before checking it's legitimacy, so to ensure a smooth workflow continuous integration's for [AsciiDoc documentation](https://asciidoc-py.github.io/index.html) have been added via pull [#143](https://github.com/boostorg/ublas/pull/143)


## Build Steps

There are two github actions :

 1. [This github action](https://github.com/boostorg/ublas/blob/develop/.github/workflows/documentation.yml) checks the compilation of the existing AsciiDoc Boost.uBlas [documentation](https://github.com/boostorg/ublas/tree/develop/doc). It is triggered for every branch.

 2. [This github action](https://github.com/boostorg/ublas/blob/feature/doc/.github/workflows/docs.yml) checks the compilation of the Boost.uBlas [documentation](https://github.com/boostorg/ublas/blob/feature/doc) in the [feature/doc](https://github.com/boostorg/ublas/blob/feature/doc) branch and generates html files which are pushed into the (https://github.com/boostorg/ublas/blob/gh-pages) branch in order to create/update https://boostorg.github.io/ublas/.