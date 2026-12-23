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

## Updating the documentation

1. Make the change on a branch and open a pull request to `master`. The
   `Docs build` check builds the site and fails on any warning.
2. Merge when the firmware it describes is released as stable. The site is built
   from `master` by Read the Docs.

The firmware's release steps are in `RELEASING.md` in `EVO-micropython`.
