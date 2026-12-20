# MCV4U — Calcul différentiel et vecteurs (Mme Bernatchez)

Sources LaTeX des Notes de cours et Feuilles de travail, avec le gabarit de marque `mmebernatchez.cls`.

- `uniteN/X.Y_notes.tex` → Notes de cours ; `uniteN/X.Y_devoir.tex` → Feuille de travail
- `./build.sh unite1` compile chaque fichier en **version élève** et **version enseignante** (réponses en rouge) dans `pdf/unite1/`
- Compilation : XeLaTeX (polices Atkinson Hyperlegible, Space Grotesk, Fira Math dans `fonts/`)

## Faire une modification

1. Modifie le fichier `.tex` (directement sur GitHub : ouvre le fichier, clique sur le crayon, puis « Commit changes »).
2. GitHub recompile automatiquement les PDF (onglet **Actions**, environ 3 à 5 minutes).
3. Les PDF à jour remplacent les anciens dans `pdf/` et le zip de l'unité dans `dist/`. Les liens ne changent pas.
