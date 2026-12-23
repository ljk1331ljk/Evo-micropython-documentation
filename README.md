# Evo MicroPython Documentation

Sphinx documentation for the Evo MicroPython firmware APIs used by the
EVOX1P, EVOX1E and EvolutionX1E V4.0 (`EVOX1EV2`)
ESP32-S3 boards.

## Build locally

```sh
python -m pip install -r docs/requirements.txt
sphinx-build -b html docs docs/_build/html
```

Open `docs/_build/html/index.html` after the build completes.
