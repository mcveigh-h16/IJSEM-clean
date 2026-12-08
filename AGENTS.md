# Repository Guidelines

## Project Structure

- `ijsem_html_parser.py` is the documented entry point for extracting organism names, accessions, and type strains from saved IJSEM articles. The `ijsem_html_parser_wgs_fix*.py` scripts are parser variants.
- `bulk_url_extractor.py` extracts article links from saved IJSEM email HTML. `IJSEMwebscraper*.py` and the debugging notebooks cover browser-based workflows. Older scripts and notebooks live in `old_script_versions/`.
- `Descriptions/` contains extracted descriptions. Root-level annotation JSON, `.spacy` corpora, and `config*.cfg` support named-entity recognition. The parser loads the trained model from `output/model-best/`.

## Run and Develop

Run commands from the repository root.

- `python bulk_url_extractor.py IJSEMemail111` reads `IJSEMemail111.htm` and writes `IJSEMemail111.txt`.
- `python ijsem_html_parser.py` processes locally saved article HTML and writes an Excel workbook. Set `INPUT_HTML_DIR` and `OUTPUT_DIR` for your environment. The parser uses Beautiful Soup, pandas, XlsxWriter, and spaCy with `en_core_web_md` and the trained model. Taxonomy comparison requires the internal NCBI `srcchk` tool on Linux.
- `python labelstudio_to_spacy2.py` converts a Label Studio export using the script's `INPUT_FILE` and `OUTPUT_FILE` settings. To retrain, run `python -m spacy train config4.cfg --output <training-dir>` with a new output directory.

## Coding Style

Use four spaces for Python indentation, `snake_case` for functions and variables, and uppercase names for module-level settings. Preserve workbook column names and spaCy entity labels unless the change explicitly updates their consumers.

## Testing

Check parser changes on a small, separate directory of saved articles and compare workbook rows with the source descriptions. For extraction fixes, include an article that exercises the changed case. Use `Selenium_firefox_test.ipynb` for Firefox setup checks when changing browser scripts. `config4.cfg` uses `test_annotations.spacy` as its evaluation corpus.

## Commits and Pull Requests

Recent history uses short subjects. Follow descriptive examples such as `added warning message if accession not found`. In a pull request, identify the script or notebook changed, explain the behavior change, and report the checks you ran. Link the issue when one exists. Review staged files for generated workbooks, accession lists, and notebook checkpoints before committing.
