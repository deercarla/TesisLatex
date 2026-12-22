# Characterization of Educational Trajectories Based on Code Productions

LaTeX source of my thesis for the Licenciatura en Ciencias de Datos (Data Science), Facultad de Ciencias Exactas y Naturales, Universidad de Buenos Aires, 2024.

**Author:** Carla de Erausquin  
**Supervisor:** Matías López y Rosenfeld  
**Co-supervisor:** Pablo Turjanski

## Branches

| Branch | Language | Contents |
| --- | --- | --- |
| `main` | Spanish | The original thesis, as submitted to UBA |
| `english` | English | A revised English translation |

The Spanish version is the one that was submitted and graded. The English version keeps the same figures, data and findings, but it is not a word-for-word translation: it also corrects some citations, technical statements and inconsistencies. These are listed in `CHANGES.md` on the `english` branch.

Exercise names and the labels inside the figures remain in Spanish in both versions.

To switch to the English version:

```
git checkout english
```

## About the thesis

The thesis studies whether students' code alone can help characterize who drops out of an introductory Python course. It uses the submissions of 819 students to 31 exercises from an online course at Universidad Nacional de San Martín (UNSAM).

1. Student code is cleaned with Python's `ast` library and converted into embeddings with CodeBERT.
2. The embeddings are reduced with PCA and clustered with K-means and Fuzzy-2-means.
3. The clusters are compared across exercises (ARI, NMI and Jaccard) and across students (maximum cliques).

Code alone was not enough to predict accurately who would complete the course. When each student was represented as a single vector, the clusters mainly reflected how many exercises the student had submitted.

## Files

| File | Contents |
| --- | --- |
| `tesis.tex` | Main document |
| `caratula.tex` | Title page |
| `abs_esp.tex`, `abs_en.tex` | Abstracts in Spanish and English |
| `agradecimientos.tex` | Acknowledgments |
| `tesis.bib` | Bibliography |
| `tesis.cls` | Document class |
| `imagenes/` | Figures |
| `CHANGES.md` | Changes from the original (`english` branch only) |

## Building the PDF

You need a LaTeX distribution with `latexmk`. From the repository folder, run:

```
latexmk -pdf -interaction=nonstopmode tesis.tex
```

After switching branches, clear the old build files first, because the document language changes:

```
latexmk -C tesis.tex
```

With TinyTeX, install the required packages first:

```
tlmgr install titlesec caption listings algorithms algorithmicx enumitem tocloft placeins setspace float cite xcolor amsmath geometry url hyperref babel-english babel-spanish
```

The project also compiles on Overleaf with pdfLaTeX and `tesis.tex` as the main document.
