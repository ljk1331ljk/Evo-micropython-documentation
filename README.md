# Evo MicroPython Documentation

Sphinx documentation for the Evo MicroPython firmware APIs used by the
EVOX1P and EVOX1E ESP32-S3 boards.

## Build locally

```sh
python -m pip install -r docs/requirements.txt
sphinx-build -b html docs docs/_build/html
```

Open `docs/_build/html/index.html` after the build completes.
