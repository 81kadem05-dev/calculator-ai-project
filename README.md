# Calculator

A small browser calculator with addition, subtraction, multiplication, division, decimal input, a remembered light/dark theme, and recent calculation history.

## Run locally

Open `index.html` in a browser, or start a local web server from this folder:

```powershell
py -m http.server 8000
```

Then visit `http://localhost:8000`.

## Test the Python version

The original Flask implementation and its pytest checks are in `milestone1`:

```powershell
py -m pip install -r milestone1/requirements.txt
py -m pytest milestone1/tests -q
```

## Publish with GitHub Pages

This project’s static entry point is `index.html`. After pushing the repository to GitHub, open the repository’s **Settings**, choose **Pages**, and select the `main` branch with the root folder as the publishing source. GitHub Pages will provide a public site URL when publishing is ready.
