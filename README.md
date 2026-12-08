# Anyer–Panarukan Route Optimization with Coalition-Based Genetic Algorithm

Route optimization study along the Daendels Road corridor (Anyer to Panarukan, Java, Indonesia), covering 52 locations. The project starts with an **Open Asymmetric TSP** solved by a Genetic Algorithm with a coalition-based reproduction scheme, and continues with a **Shortest Path Problem** comparison of four methods (GA Murni, GA Modifikasi/Koalisi, ACO, PSO) against an exact Dijkstra baseline.

Developed for the course *Teknik Optimalisasi* at Universitas Kristen Satya Wacana, 2026.

## Table of Contents

- [Overview](#overview)
- [Project 1: Open TSP with GA Coalition](#project-1-open-tsp-with-ga-coalition)
- [Project 2: Shortest Path Comparison](#project-2-shortest-path-comparison)
- [Repository Structure](#repository-structure)
- [Data Source](#data-source)
- [Requirements](#requirements)
- [How to Run](#how-to-run)
- [Results Summary](#results-summary)
- [Limitations](#limitations)
- [References](#references)
- [Author](#author)

## Overview

| | Project 1 | Project 2 |
|---|---|---|
| Problem | Open Asymmetric TSP (visit all 52 locations, Anyer to Panarukan) | Shortest Path Problem (Anyer to Panarukan, not all nodes required) |
| Graph / matrix | Complete directed 52 × 52 distance matrix | Sparse graph: each node linked to its 4 nearest neighbours (115 edge pairs) |
| Main method | GA with coalition (Bapak / Ibu / Anak), OX crossover, local search, elitism | GA Murni, GA Modifikasi (coalition + local search), ACO, PSO |
| Baseline | Reference route (dataset ID order), Nearest Neighbor | Dijkstra (exact) |
| Distance source | OSRM public server, DRIVING profile | Same matrix, OSRM DRIVING profile |

## Project 1: Open TSP with GA Coalition

The objective is to minimize the total distance of an open route that starts at Anyer and ends at Panarukan, visiting each intermediate location exactly once. Distance is defined as

Z(r) = Σ D[rᵢ, rᵢ₊₁], for i = 1 to n−1

**Method highlights**

- **Chromosome:** a permutation of all 52 location IDs, with Anyer fixed first and Panarukan fixed last.
- **Fitness:** `1 / (1 + Z)`.
- **Coalition scheme:** *Bapak* (elite individual), *Ibu* (newcomer selected for diversity), and *Anak* (offspring from crossover and mutation).
- **Crossover:** Order Crossover (OX).
- **Mutation:** mixed mode, swap or segment inversion.
- **Repair:** `repair_permutation` ensures every intermediate location appears exactly once.
- **Local search, elitism, and diversity keep** are applied to each generation.

**Parameters**

| Parameter | Value |
|---|---|
| Population size | 100 |
| Max generations | 500 |
| Crossover rate | 0.90 |
| Mutation rate | 0.15 |
| Elite count | 5 |
| Newcomer rate | 0.10 |
| Children per generation | 100 |
| Local search probability | 0.50 |
| Local search trials | 20 |
| Patience | 75 generations without improvement |
| Diversity keep | 0.20 |
| Runs | 10 (seeds 42–51) |

**Key result:** best total distance of **1,286.906 km** (seed 42, found at generation 60). All 10 seeds converged to the same distance. The coalition variant reached its best solution earlier on average (generation 61.6 vs. 88.3) and ran slightly faster (7.845 s vs. 8.641 s per run) than the variant without coalition.

## Project 2: Shortest Path Comparison

The objective is to find the shortest simple path from Anyer to Panarukan:

min f(P) = Σ w(pᵢ, pᵢ₊₁), with p₁ = Anyer, pₘ = Panarukan, and (pᵢ, pᵢ₊₁) ∈ E

**Graph construction:** each node is connected to its 4 nearest neighbours, using the average of the two directed distances, and edges are made bidirectional. The resulting graph has 52 nodes, 115 edge pairs, and node degrees between 4 and 6.

**Algorithms compared**

- **GA Murni:** tournament selection (size 3), single-point crossover on shared nodes with loop removal, random segment rebuild mutation, elitism of 1, no local search.
- **GA Modifikasi (Koalisi):** coalition scheme with local search that replaces path segments with shortcuts or 1–2 substitute nodes, and duplicate removal.
- **ACO:** 50 ants, α = 1, β = 2, ρ = 0.1, e = 2, Q = 10 × average edge weight.
- **PSO:** 50 particles, continuous priority vectors mapped to paths, ω from 0.9 to 0.4, c1 = c2 = 2, v_max = 0.2.
- **Dijkstra:** exact reference used only to obtain the optimum, not part of the comparison.

**Protocol:** 10 independent runs per algorithm (seeds 42–51), budget of 5,000 function evaluations (FEs) per run, Friedman test followed by pairwise Wilcoxon signed-rank tests with Holm correction (α = 0.05).

**Key results**

| Algorithm | Best (km) | Mean (km) | Std. dev. (km) | Gap (%) | Runs reaching optimum |
|---|---|---|---|---|---|
| GA Modifikasi | 1136.85 | 1136.85 | 0.00 | 0.000 | 10/10 |
| GA Murni | 1136.85 | 1143.05 | 4.27 | 0.545 | 1/10 |
| PSO | 1137.40 | 1146.21 | 7.31 | 0.823 | 0/10 |
| ACO | 1208.09 | 1213.84 | 4.13 | 6.772 | 0/10 |

The exact optimum is **1136.85 km** (26 nodes). The Friedman test gives χ² = 26.576 and p = 7.22 × 10⁻⁶, indicating significant differences among algorithms. The ACO result is attributed to early stagnation; a parameter sensitivity test showed that reducing β improves ACO performance (best 1178.65 km at β = 1), but no tested variant matched the other three algorithms.

## Repository Structure

```
.
├── Teknik_Optimalisasi_Daendels_GA_Koalisi.ipynb   # Project 1: Open TSP notebook (GA Coalition)
├── Laporan_Proyek_Daendels_GA_Koalisi_BAB_I-V.pdf  # Project 1: report (Chapters I–V)
├── TAS_Teknik_Optimalisasi_Daendels.ipynb          # Project 2: Shortest Path notebook (GA, ACO, PSO, Dijkstra)
├── LaporanTAS_Proyek_Akhir_Daendels.pdf            # Project 2: final project report
└── README.md
```

## Data Source

- **Locations:** 52 points from Anyer (Banten) to Panarukan (East Java), covering Banten, DKI Jakarta, West Java, Central Java, and East Java. Names and administrative hierarchy were matched to regional administrative codes. Coordinates are derived from Kemendagri/BIG data via the `geografis` package v1.3.2, representing village/sub-district centres or the nearest point to a sub-district centre.
- **Distance matrix:** 52 × 52 directed matrix in kilometres, obtained from the **OSRM Table Service** (public server, `osrm_table_v1`, profile `DRIVING`). Maximum snapping distance: 852.72 m.

## Requirements

- Python 3.9+
- Jupyter Notebook or Google Colab
- Common libraries: `numpy`, `pandas`, `matplotlib`, `scipy`, `networkx`

Install locally with:

```bash
pip install numpy pandas matplotlib scipy networkx jupyter
```

## How to Run

1. Clone the repository or download the files.
2. Open the notebooks in Jupyter Notebook or Google Colab.
3. Run **Project 1** notebook (`Teknik_Optimalisasi_Daendels_GA_Koalisi.ipynb`) to load the distance matrix and reproduce the Open TSP experiments.
4. Run **Project 2** notebook (`TAS_Teknik_Optimalisasi_Daendels.ipynb`) to build the graph and run GA Murni, GA Modifikasi, ACO, PSO, and Dijkstra.
5. Refer to the PDF reports for the full methodology, figures, and statistical analysis.

Results are reproducible with the specified seeds (42–51).

## Results Summary

- **Project 1:** the best open route found by GA Coalition is 1,286.906 km, which is 1.693% shorter than the reference route (1,309.068 km) and 0.508% shorter than Nearest Neighbor (1,293.473 km).
- **Project 2:** GA Modifikasi (coalition with local search) is the only method that reaches the exact optimum of 1136.85 km in every run, and it is statistically better than the other three algorithms.

## Limitations

- The distance matrix uses the OSRM **DRIVING** (car) profile, so the results do not represent motorcycle routing. The Project 1 notebook text originally mentioned Google Routes API with `TWO_WHEELER`, but the cached data and metadata confirm OSRM DRIVING was used.
- Coordinates are representative points of administrative regions and were not all visually verified against road access.
- The reference route is the dataset ID order (west to east), not a verified historical alignment of the Daendels road.
- GA and other metaheuristics do not guarantee global optimality in Project 1; Project 2 has an exact reference, but only for the specific 4-nearest-neighbour graph.
- Project 2 ACO and PSO parameters were not individually tuned, and the coalition and local search contributions were not tested separately.
- Toll roads may be included in the OSRM routes.
- Runtime values depend on hardware and implementation.

## References

- Project OSRM. (n.d.). *OSRM HTTP server API documentation*. https://projectosrm.org/docs/v26.4.0/http
- Tsai, C.-W., Tseng, S.-P., Chiang, M.-C., Yang, C.-S., & Hong, T.-P. (2014). A high-performance genetic algorithm: Using traveling salesman problem as a case. *The Scientific World Journal*, 2014, Article 178621. https://doi.org/10.1155/2014/178621
- Xu, J., Pei, L., & Zhu, R.-Z. (2018). Application of a genetic algorithm with random crossover and dynamic mutation on the travelling salesman problem. *Procedia Computer Science*, 131, 937–945. https://doi.org/10.1016/j.procs.2018.04.230
- Dijkstra, E. W. (1959). A note on two problems in connexion with graphs. *Numerische Mathematik*, 1, 269–271.
- Dorigo, M., Maniezzo, V., & Colorni, A. (1996). Ant system: Optimization by a colony of cooperating agents. *IEEE Transactions on Systems, Man, and Cybernetics, Part B*, 26(1), 29–41.
- Kennedy, J., & Eberhart, R. (1995). Particle swarm optimization. *Proceedings of the IEEE International Conference on Neural Networks*, 1942–1948.
- Luxen, D., & Vetter, C. (2011). Real-time routing with OpenStreetMap data. *Proceedings of the 19th ACM SIGSPATIAL International Conference on Advances in Geographic Information Systems*, 513–516.
- Holland, J. H. (1975). *Adaptation in Natural and Artificial Systems*. University of Michigan Press.

## Author

**Anugerah Bintang Matoto Salempang** (NIM: 672024170)
Universitas Kristen Satya Wacana, Salatiga

Lecturer: Alz Danny Wowor, S.Si., M.Cs.
