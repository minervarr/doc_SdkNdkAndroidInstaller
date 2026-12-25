# doc_SdkNdkAndroidInstaller: documentation repository

SPLIT LAYOUT. The original single repository (sdkNdkAndroidInstaller; GitHub remote sdkNdkAnddHlpr) was split into three
independent sibling repositories without history. Old path -> new location:

- android_sdk_gui.py, android_sdk_setup.py, packaging/arch/PKGBUILD -> src_SdkNdkAndroidInstaller/ (same relative paths)
- docs/manual/ (LaTeX manual) -> doc_SdkNdkAndroidInstaller/docs/manual/ (this repository, same relative paths)
- checks -> test_SdkNdkAndroidInstaller/ (the original had no tests; the split adds ctest tests that call the programs' own --self-test/--help)
- NOT carried over: the binary git_wrapper and __pycache__/*.pyc (both were tracked by mistake in the original).

Rules: always use `git_wrapper` instead of plain `git`; documentation is written in .tex files.
Build the manual with: cd docs/manual && latexmk -lualatex main.tex
(latexmkrc points at the apa7x class by an absolute historical path; it is harmless if missing when apa7x is in TEXMFHOME.)
