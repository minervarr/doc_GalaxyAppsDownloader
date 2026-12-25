# CLAUDE.md

> SPLIT LAYOUT (2026-12-25). GalaxyAppsDownloader is now three sibling repositories, none inside another:
> `src-galaxy-apps-downloader` (`galaxyapps/` package, `pyproject.toml`, `uv.lock`, `packaging/arch/PKGBUILD`, `old/` = legacy Android app sources without its tests/README),
> `test-galaxy-apps-downloader` (`CMakeLists.txt` + `run_tests.sh`, `tests/` = the 46 unittest tests, `old_android_tests/{unit,androidTest}` = old `old/app/src/{test,androidTest}`),
> `doc-galaxy-apps-downloader` (this one: README.md, `docs/manual/` LaTeX manual, `old/app/README.md`).
> Old path -> new repo: `galaxyapps/ pyproject.toml uv.lock packaging/ old/` -> src_; `tests/` -> test_/tests; `old/app/src/test` -> test_/old_android_tests/unit; `old/app/src/androidTest` -> test_/old_android_tests/androidTest; `README.md docs/ old/app/README.md` -> here (same relative paths).
> Run the tests: `cmake -S ../test-galaxy-apps-downloader -B build && ctest --test-dir build` or `../test-galaxy-apps-downloader/run_tests.sh`. Variables: `GAD_SRC_DIR`, `GAD_DOC_DIR`.
> Changes in src_: `readme = "README.md"` removed from pyproject.toml (README lives here) and `check()` removed from the PKGBUILD (tests live in test_). There is no LICENSE file in the original and none was invented.
> Historical absolute path (docs/manual/latexmkrc): /home/nerio/code/minervarr/latexApaSeveTemplate/tex.
