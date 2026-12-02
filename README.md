# CV – Mirco Pergreffi

## 1. Install LaTeX

You need a LaTeX distribution that includes `pdflatex`. The packages the CV uses are `lmodern`, `microtype`, `geometry`, `titlesec`, `enumitem`, `tabularx`, `hyperref` and `babel`.k

### Linux (Fedora)
```bash
sudo dnf install texlive-scheme-medium
```

## 2. Compile

Open a terminal in the folder that contains the `.tex` file and run:

```bash
latexmk -pdf CV.tex && latexmk -c
```