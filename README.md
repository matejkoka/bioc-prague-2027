# Bioconductor workshop in Prague

**17–19 February 2027 · 9:00–17:00 · First Faculty of Medicine, Charles University, Prague**

**Where:** Kateřinská 32, Prague, Workshop 1 in room 3.073, Workshop 2 in room 3.074.

Two workshops on Bioconductor:

| Workshop | Topic | Materials |
|---|---|---|
| 1 | **Bulk RNA-seq Data Analysis in Bioconductor**: bulk RNA-seq, tidyomics and Bioconductor in general | [materials/workshop1-bulk-rnaseq](materials/workshop1-bulk-rnaseq/) |
| 2 | **Bioconductor Developers Workshop**: developing and contributing Bioconductor software | [materials/workshop2-developers](materials/workshop2-developers/) |

Website: `https://<your-username>.github.io/<repo-name>/` (after enabling GitHub Pages, see below)

## Workshop 1: Bulk RNA-seq Data Analysis in Bioconductor

This course shows how to use Bioconductor packages to analyse bulk RNA-seq data: importing and annotating quantified data in R, exploratory analysis and quality control, differential expression analysis and gene set enrichment analysis.

- Learn the **tidyomics** syntax, a much easier and more user-friendly way to work with omics data
- Work with **genomic ranges** and annotation packages

**Prerequisites:** familiarity with R. No prior Bioconductor knowledge is needed; learning it is the goal of the workshop.

## Workshop 2: Bioconductor Developers Workshop

For future developers: developing and contributing Bioconductor software.

Participants learn to develop an R package for manipulating biological sequences (DNA and RNA) following Bioconductor's guidelines, with a strong focus on object-oriented programming with S4 classes. Topics: version control, R package structure, documenting code, unit tests, S4, adding C++/Rust code, benchmarking and writing vignettes.

**Prerequisites:** familiarity with R (base syntax, vectors, matrices, data.frames, lists, functions). Knowledge of biological sequences, reproducible research, vignettes (Rmd) and object-oriented development is beneficial but not expected.

## Instructors

- Mike Love, UNC at Chapel Hill
- Robert Ivánek, University of Basel
- Fabrício Almeida da Silva, Ghent University
- Laurent Gatto, UCLouvain

## Continue the course

This repository is meant to outlive the workshop.

- **Learn on your own:** work through the [materials](materials/).
- **Improve the materials:** see [CONTRIBUTING.md](CONTRIBUTING.md). Issues and pull requests are welcome.
- **Run your own edition:** fork this repository or click *Use this template* (enable it in Settings), then adapt it.

## Publishing the website

1. Push this repository to GitHub.
2. Go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` deploys the site on every push to `main`.

## License

Course content: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Website code: MIT (see [LICENSE](LICENSE)).
