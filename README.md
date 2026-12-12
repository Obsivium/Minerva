# Minerva

A small Python command-line name generator using gemstone names, Greek gods, and Roman deities from [Darius Kazemi's Corpora collection](https://github.com/dariusk/corpora).

Each run chooses one source, downloads its JSON dataset, takes the last word of each string entry, converts it to title case, and prints one random result.

## Run locally

Requires Python 3, `pip`, `venv`, and internet access to GitHub's raw content host.

```sh
git clone https://github.com/Obsivium/Minerva.git
cd Minerva
python3 -m venv .venv
. .venv/bin/activate
python -m pip install requests
python minerva.py
```

On Windows, activate the environment with `.venv\Scripts\activate` instead.

Example output (results vary):

```text
Minerva
```

## Customize the sources

Edit `name_data` in [minerva.py](minerva.py). Each entry defines:

- `link` — the JSON dataset URL.
- `element` — the key containing the list of names.
- `extract_func` — a function that transforms each string before title casing.

For example, use `lambda x: x` to retain a complete name instead of its last word.

## Failure behavior

On a request or parsing error, the script prints an error message and returns an empty list for that source. If no usable names remain, it prints `No valid name found`; it does not retry another source. Data is fetched on every run and is not cached.

## Credits and license

Datasets come from the Corpora collection; consult its repository for dataset terms. This script is licensed under [GNU GPL v3](LICENSE).
