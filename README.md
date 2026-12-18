# multicore-gpu

Projet IT390 – Programmation des architectures multicœurs et accélérateurs  
ENSEIRB-MATMECA · CISD · 2026-2027  
Sabrina Abdelli & Lélio Quétin

## Contenu

| Dossier | Sujet | Machine | Versions |
|---|---|---|---|
| `stencil/` | Calcul stencil 2D | PlaFRIM (miriel) | AVX2 · StarPU · AVX2 + StarPU |
| `histogram/` | Calcul d'histogramme | CREMI (GPU) | OpenMP · CUDA |
| `soutenance/` | Slides et figures | | |

## Utilisation

```bash
cd stencil      # ou histogram
make
./stencil       # ou ./histogram
```
