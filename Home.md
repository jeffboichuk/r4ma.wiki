## Prereq

You must use the development version of bookdown and the package **rstudioapi**. Install with the following code: 

```
devtools::install_github('rstudio/rstudioapi')
devtools::install_github('rstudio/bookdown')
```

## Steps to Edit
1. Modify the `.Rmd` files
2. Run `bookdown::serve_book()`. View the content in the "Viewer Pane" or in your browser
3. Review file diffs and commit
4. Review at https://jeffboichuk.github.io/r4ma/

## Helpful Functions
 - `bookdown::serve_book()` makes it easy to live-preview HTML book pages
 - `bookdown::preview_chapter('01-marketing.Rmd')` function to render a single chapter instead of the whole book 

## Bookdown Configurations
 - `book.bib` is for our book/article citations 
 - `packages.bib` is for our R package citations

## Resources
 - **R4DS Source Code**: https://github.com/hadley/r4ds
 - **Bookdown Example Code**: https://github.com/rstudio/bookdown/tree/master/inst/examples

## License
https://creativecommons.org/licenses/