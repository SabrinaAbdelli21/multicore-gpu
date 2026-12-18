# multicore-gpu

Devoir noté IT390 CISD – Programmation des architectures multicœurs et accélérateurs (ENSEIRB-MATMECA, 2026-2027).

**Binôme :** Sabrina Abdelli – Lelio Quetin

## Objectif

Optimiser deux programmes donnés en version naïve, vérifier que les résultats restent corrects, puis mesurer les gains :

| Partie | Programme | Machine | Mesures | Versions |
|---|---|---|---|---|
| 1 | `stencil/` | PlaFRIM, nœud `miriel` | temps + énergie | AVX2, StarPU, AVX2 + StarPU |
| 2 | `histogram/` | CREMI, machine avec GPU | temps | OpenMP, CUDA |

## Organisation du dépôt

    multicore-gpu/
    ├── stencil/        partie 1 : code, scripts de test/mesure, résultats
    ├── histogram/      partie 2 : code, scripts de test/mesure, résultats
    └── soutenance/     diapos et figures

Dans chaque partie :
- `*.c` / `*.cu` : une version = un fichier ;
- `scripts/check.sh` : compare chaque version à la version naïve ;
- `scripts/bench.sh` : lance les mesures ;
- `results/` : mesures brutes (`.csv`) et courbes.

## Partie 1 – Stencil

| Version | Fichier | État |
|---|---|---|
| Naïve (fournie) | `stencil.c` | ✅ |
| AVX2 | `stencil_avx2.c` | ⏳ |
| StarPU | `stencil_starpu.c` | ⏳ |
| AVX2 + StarPU | `stencil_avx2_starpu.c` | ⏳ |

Compilation (PlaFRIM) : `cd stencil && make` (modules et arguments à compléter)

## Partie 2 – Histogramme

| Version | Fichier | État |
|---|---|---|
| Naïve (fournie) | `histogram.c` | ✅ |
| OpenMP | `histogram_omp.c` | ⏳ |
| CUDA | `histogram_cuda.cu` | ⏳ |

Compilation (CREMI) : `cd histogram && make` (arguments à compléter)

## Répartition du travail

| Tâche | Responsable |
|---|---|
| Stencil AVX2, StarPU, AVX2 + StarPU | Sabrina |
| Histogramme OpenMP, CUDA | Lelio |
| Mesures, courbes, soutenance | les deux |

## Dates

- Rendu des codes : 8 janvier, midi (date à confirmer avec l'enseignant)
- Soutenance : mercredi 13 janvier (10 min + 5 min de questions)

## Règles Git

- `main` contient uniquement des versions qui compilent et passent `check.sh`.
- Une branche par version : `stencil-avx2`, `histo-openmp`, etc.
- Le tag `v0-original` pointe vers le code fourni, non modifié.
