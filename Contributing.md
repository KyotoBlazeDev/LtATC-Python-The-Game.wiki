# Contributing

Bug reports, documentation improvements, accessibility work, tests, lessons, Sandbox improvements, and well-sourced historical corrections are welcome. Read the full [contributing guide](https://github.com/KyotoBlazeDev/LtATC-Python-The-Game/blob/main/CONTRIBUTING.md) before submitting a pull request.

## Report a bug

Check [existing issues](https://github.com/KyotoBlazeDev/LtATC-Python-The-Game/issues) first. Include your operating system, Python version, display resolution and scaling, steps to reproduce, expected and actual behavior, and relevant errors or screenshots. Do not include private information.

For interface lifecycle issues, mention whether the problem followed a display switch, minimizing or restoring, opening a dialog, deleting an aircraft, returning to the menu, or changing display scaling.

## Run checks

From the game repository root, install the test dependency and run:

```powershell
python -m pip install pytest
python -m pytest -q
python -m compileall -q game lessons sandbox story ui main.py
```

For visible UI changes, check 100%, 125%, 150%, and 175% display scaling. Preserve keyboard navigation and the Windows 95-inspired design.

## Incident study contributions

Use authoritative sources such as official NTSB reports. Provide a direct link and investigation identifier, distinguish documented facts from simplified gameplay, and avoid invented quotations, transcripts, or precise flight paths. Write about real incidents respectfully.

If AI-assisted tools materially helped with a contribution, review and test the result, verify its sources, and disclose the assistance in the pull request.
