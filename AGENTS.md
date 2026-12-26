# CLAUDE.md
> UPDATE 2026-12-26: the CLI (`cli.py ui.py config.py __main__.py`) and `pyproject.toml`/`uv.lock` moved to `test_GalaxyAppsDownloader/cli/` (module `galaxyapps_cli`); `src_` keeps only the core (`api validation download presets`) plus `LICENSE` and `ESSENCE.tex`. See ESTRUCTURA.tex.

> SPLIT LAYOUT (2026-12-25). GalaxyAppsDownloader is now three sibling repositories, none inside another:
> `src_GalaxyAppsDownloader` (`galaxyapps/` package, `pyproject.toml`, `uv.lock`, `packaging/arch/PKGBUILD`, `old/` = legacy Android app sources without its tests/README),
> `test_GalaxyAppsDownloader` (`CMakeLists.txt` + `run_tests.sh`, `tests/` = the 46 unittest tests, `old_android_tests/{unit,androidTest}` = old `old/app/src/{test,androidTest}`),
> `doc_GalaxyAppsDownloader` (this one: README.md, `docs/manual/` LaTeX manual, `old/app/README.md`).
> Old path -> new repo: `galaxyapps/ pyproject.toml uv.lock packaging/ old/` -> src_; `tests/` -> test_/tests; `old/app/src/test` -> test_/old_android_tests/unit; `old/app/src/androidTest` -> test_/old_android_tests/androidTest; `README.md docs/ old/app/README.md` -> here (same relative paths).
> Run the tests: `cmake -S ../test_GalaxyAppsDownloader -B build && ctest --test-dir build` or `../test_GalaxyAppsDownloader/run_tests.sh`. Variables: `GAD_SRC_DIR`, `GAD_DOC_DIR`.
> Changes in src_: `readme = "README.md"` removed from pyproject.toml (README lives here) and `check()` removed from the PKGBUILD (tests live in test_). There is no LICENSE file in the original and none was invented.
> Historical absolute path (docs/manual/latexmkrc): /home/nerio/code/minervarr/latexApaSeveTemplate/tex.
