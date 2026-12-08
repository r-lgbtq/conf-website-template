# rainbowR conference website template

This is a Quarto template for a future rainbowR conference website. 

## Program entries

`R/program.R` renders program content from two tables, so speaker biographies and abstracts are never copied into the Quarto pages. The CSV templates are [program-speakers.csv](assets/program-speakers.csv) and [program-talks.csv](assets/program-talks.csv); the active pages read these files with `read_program_csv()` then use `add_speakers()` and `add_talks()`.

Collect speaker and talk details with two [Tally](https://tally.so) forms, curate the responses, then export them as CSV over the two files above. Alternatively, replace `read_program_csv()` in both pages with `read_program_tally(SPEAKERS_FORM_ID, TALKS_FORM_ID)`, which imports the submissions directly with the [tallyr](https://ellakaye.github.io/tallyr/) package (install with `pak::pak("EllaKaye/tallyr")` and set `TALLY_API_KEY` in `.Renviron`). Label each form question with the column names below, or pass `speakers_names`/`talks_names` to rename them.

The speaker table requires `name` and `bio`; `pronouns` is its own optional column. The talk table requires `title`, `speaker`, and `kind` (`keynote`, `regular`, or `lightning`). The templates include optional columns for image metadata, session headings, social links, recordings, slides, and repositories. The full field reference is in [assets/program-data-dictionary.md](assets/program-data-dictionary.md).

