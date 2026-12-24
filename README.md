# Lower Saxony, Bückeburg Archive, Documents (Jupyter Book 2)

## Cloning

you must clone the repo this way:

`git clone --recurse-submodules https://github.com/kurt-krueckeberg/jb2-nla`


### To switch the project to the latest jb2-extensions

To switch the project to the latest jb2-extensions, run these inside the project's folder:

```text
git pull
git submodule update --remote
git commit -am "Update jb2-extensions"
git push
```

## Requirements

- MyST, installed in a Python virtual environment:

  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  pip install mystmd
  ```

- Node.js 18 or later: `sudo dnf install nodejs`
- Typst, for the PDF: `sudo dnf install typst`

## Build

With the virtual environment active:

```bash
myst start          # serve the site as a MyST application (http://localhost:3000)
myst build --html   # static HTML in _build/html
myst build --pdf    # Typst PDF in exports/book.pdf
```

To view the static HTML locally:

```bash
python3 -m http.server 8000 -d _build/html   # then open http://localhost:8000
```
