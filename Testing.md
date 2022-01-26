Best way to test reone is to test it against original games:

- Use [scripts/extract.py](https://raw.githubusercontent.com/seedhartha/reone/master/scripts/extract.py) to extract game resources and convert them to human-readable format
- Examine converted resources to determine expected behavior
- Launch reone in developer mode and warp to any module from the main menu
- Optionally, use console commands, e.g. `info`, `exec`, `listglobals`, `listlocals`