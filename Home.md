## What is this?

This wiki is a supplement to the `README.md` file. The `README.md` file provides a short description of this repository; however, the wiki provides more information.

## What is this repository?

This repository is for replication purposes for an academic project examining differences in rates of the number of interruptions and topics discussed during Senate judiciary confirmation hearings. Those who wish to replicate all parts of the project have access to all of the data, code, and files generated for this project.

## What tools are we using in this repository?

### Reports

The drafts of the manuscript are generated using Quarto (1.3.450), `.qmd`, files which are like highly customizable and multi-language `.rmd` files. The code to perform the analyses relies on the R statistical computing language and on Python. For the R code used in this project, the repository comes with the `renv` information to install all of the project's dependencies with the same versions used by the authors. For the Python code used in this project, the repository comes with `poetry` information to install all of the project's dependencies with the same versions used by the author.

For more information on using Quarto, please see the [Quarto team's official documentation](https://quarto.org/) which provides a comprehensive guide to the basics of using the tool along with more advanced customization. For documentation on using `renv` environments, please see the [Posit team's official documentation](https://rstudio.github.io/renv/articles/renv.html). For documentation on using `poetry` environments, please see the [Poetry team's official documentation](https://python-poetry.org/)

### Cleaning

To clean the data we are using a mixture of Python (3.11), the Pola-rs (0.19.7) Python API, and the DuckDB (0.9.1) PostgreSQL API. Except for converting the PDF documents into a simple data.frame data structure, we are relying on PostgreSQL DuckDB databases. Our SQL IDE is DBeaver (23.2.2.202310081633).

### Analysis

To analyze the data we are primarily using Python (3.11) libraries in Quarto (1.3.450) which essentially executes the code in a Jupyter Notebook and then converts it into a LaTeX document to produce the PDF. For specific library details, please see the Poetry.lock file produced with Poetry (1.5.1).

## How can you use these materials?

If you are not familiar with Quarto, I'd recommend checking out their [extensive documentation on it](https://quarto.org/). I also have a [blog post](https://damoncroberts.com/blog/posts/quarto-website-creation/website_index.html) on my website describing how I set up a Website using Quarto and the [basics of Quarto](https://damoncroberts.com/blog/posts/quarto_basics/quarto_basics_index.html). For this particular repository, the project is technically designated as a Book (just has the individual pages interact with one another slightly differently than a website; nonetheless, both are Quarto projects).

## How can you contribute?

This repository is for replication purposes. If you are not a listed collaborator on the project and if you notice an issue in the project, feel free to create an Issue in the repository by going to the "Issues" tab. For those who notify us of issues, we are happy to acknowledge your feedback on our project!

For those that are listed as collaborators on the project and want to know how to collaborate, please read the [Collaboration](https://github.com/DamonCharlesRoberts/judiciary_nominations/wiki/Notes-for-collaborators) page on this [WIKI](https://github.com/DamonCharlesRoberts/judiciary_nominations/wiki/).
