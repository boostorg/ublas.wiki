# For Users
There are three uBLAS documentation locations. 
1. One is the [doc](https://github.com/boostorg/ublas/tree/develop/doc) folder of this repo. Starting point is the [ublas.adoc](https://github.com/boostorg/ublas/blob/develop/doc/ublas.adoc) ascii-doc file.
2. One is the Github [page](https://boostorg.github.io/ublas). It is generated from the files inside the [doc](https://github.com/boostorg/ublas/tree/develop/doc) folder. It documents code of the [develop](https://github.com/boostorg/ublas) branch. 
3. One is the official Boost [documentation](https://www.boost.org/doc/libs/1_78_0/libs/numeric/ublas/doc/index.html). The documentations refers to code inside the [master](https://github.com/boostorg/ublas/tree/master) branch.

# For Developers
There are two Github actions that continuously compile [AsciiDoc](https://asciidoc-py.github.io/index.html) documentation in the [doc](https://github.com/boostorg/ublas/tree/develop/doc) folder into a single well readable html file. 
**Soon both will be merged into one Github action**.

 1. [This Github action](https://github.com/boostorg/ublas/blob/develop/.github/workflows/documentation.yml) checks the compilation of the existing AsciiDoc Boost.uBlas [documentation](https://github.com/boostorg/ublas/tree/develop/doc). It is triggered for every branch.

 2. [This Github action](https://github.com/boostorg/ublas/blob/feature/doc/.github/workflows/docs.yml) checks the compilation of the Boost.uBlas [documentation](https://github.com/boostorg/ublas/blob/feature/doc) in the [feature/doc](https://github.com/boostorg/ublas/blob/feature/doc) branch and generates html files which are pushed into the (https://github.com/boostorg/ublas/blob/gh-pages) branch in order to create/update https://boostorg.github.io/ublas/.