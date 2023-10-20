
## Some details about how the repository is organized

- `main` branch: for big milestones; big drafts.
- `initials-#` branch: for drafts not yet to be integrated and to keep track of tasks being worked on.

## What am I looking at in this repository?

- `assets/`: Any file needed for the production of the reports but is not critical as a file containing data or code. Includes things like BibTeX files for references.
- `data/`:
    - `judge_demographic_data.csv`: A CSV file containing demographic data of the nominees put before a Senate judiciary confirmation hearing.

- `drafts/`:  Contains any PDF document or output of a report we've produced for the project.
- `src/`: Contains any code needed to produce the analysis for the project.
    - `_extensions/`: Quarto extensions used for the manuscript.
- `.gitattributes`: A `.gitattributes` file used to define how I want Github to recognize this repository's coding language composition.
- `.gitignore`: A `.gitignore` file used to define what directories and files I want github to ignore in version control.
- `LICENSE.md`: A Markdown file containing this repository's and project's licensing information.
- `README.md`: A Markdown file that acts as the landing page for the repository.
- `poetry.lock`: The information needed to initialize a poetry environment containing information about which libraries were used and under what versions.
- `pyproject.toml`: Another file produced to setup a poetry environment for replication.
- `**/__init__.py`: A file used to designate the levels of a python module.
