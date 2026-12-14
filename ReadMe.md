# Certificate generator

Generate a personalized certificate for each name in a CSV file. The Python CLI renders PNGs, converts them to PDFs, and packages the PDFs in a ZIP archive.

## Set up

Install [uv](https://docs.astral.sh/uv/), then clone the repository and install the locked dependencies.

```sh
git clone https://github.com/ali-aljufairi/Ceritificate.git
cd Ceritificate
uv sync --locked
```

## Generate certificates

1. Create a `csv/` directory and save a CSV file there. The [reader](modules/data_clean.py) expects a column named `Name` with a capital N.
2. Optionally put a PNG template in `cert/` and a TrueType font in `font/`. On first use, the program can create a white template and download a default font.
3. Run `uv run python main.py`. Choose the CSV, template, and font, then enter an archive name without the `.zip` extension.

Example CSV

```csv
Name
Alex Chen
Sam Rivera
```

Find the archive in `zip/`. Keep unrelated documents out of `PDFs/` because the [cleanup step](modules/zip_manager.py) deletes the individual PDFs there after archiving.

Run `uv run python main.py --help` for text color, font size, and position options.
