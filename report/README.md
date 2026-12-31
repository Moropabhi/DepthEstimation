# Report and presentation

`report.tex` is the editable five-page report. `../slides/slides.tex` is the canonical editable presentation and is limited to 12 slides. `slides.tex` is a matching copy so both materials can be compiled from this directory. The report figures and CSV evidence are organized under `figures/` and `data/`; source notebooks and evaluation outputs remain in the project root and `testing/`.

Compile the report and slides separately with two `pdflatex` passes. The report and presentation use notebook-derived results and images; no model training or evaluation is required to rebuild them.
