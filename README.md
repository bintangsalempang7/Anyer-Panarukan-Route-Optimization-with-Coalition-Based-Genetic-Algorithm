# Anyer–Panarukan Daendels Route Optimization using Coalition Genetic Algorithm (Extended)

This project implements an extended **Coalition-based Genetic Algorithm (GA)** to solve the **Open Asymmetric Traveling Salesman Problem (Open ATSP)** along the historic Anyer–Panarukan Daendels Great Post Road corridor (**52 locations**: 1 starting point in Anyer, 50 intermediate points, and 1 destination point in Panarukan).

Developed using Python and Jupyter Notebook as a coursework project for **Optimization Techniques (Teknik Optimalisasi)** at Satya Wacana Christian University (2026), this extended version upgrades the distance matrix to open-source road routing (**OSRM**), evaluates pure-random initial populations, and introduces a head-to-head benchmark against a **Standard GA (Non-Coalition)** alongside Nearest Neighbor and a baseline reference route.

---

## Key Updates in the Extended Version
* **Real Road Distance Matrix via OSRM:** Uses a $52 \times 52$ directed road distance matrix fetched from the public **OSRM (*Open Source Routing Machine*)** server (`osrm_table_v1`), eliminating paid API dependencies when reproducing experiments (`API_MODE = "reuse"`).
* **Pure-Random Initialization (`SEED_NN = False`):** Evaluates the standalone convergence capability of the coalition mechanism without seeding the initial generation with Nearest Neighbor heuristic solutions.
* **Head-to-Head Benchmark (Coalition GA vs. Non-Coalition GA):** Adds a 10-run comparative experiment (seeds 42–51) comparing **Coalition GA** (*Father = Elite, Mother = Newcomer*) against **Standard GA (Non-Coalition)** to measure convergence speed and stability.
* **Updated Report & Interactive Visualizations:** Includes the latest experimental analysis, generational coalition tracking, and interactive route maps.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `Teknik_Optimalisasi_Daendels_GA_Lanjutan.ipynb` | Google Colab / Jupyter Notebook containing location dataset generation, OSRM distance matrix retrieval, Coalition GA & Non-Coalition GA implementations, 10-run benchmarks, visualizations, and validation. |
| `Laporan_Proyek_Daendels_GA_Lanjutan.pdf` | Comprehensive project report detailing the background, methodology, experimental results, and comparative analysis. |

*(Note: Please ensure the filenames in the table above match the exact `.ipynb` and `.pdf` filenames uploaded to this repository).*

---

## Methodology Overview

### 1. Dataset & Directed Road Matrix
* **52 Locations:** Covers the modern northern coastal corridor (Pantura) from **Anyer (Serang Regency, Banten)** to **Panarukan (Situbondo Regency, East Java)**, verified against official Indonesian administrative codes (`geografis` v1.3.2).
* **Directed Distance Matrix ($52 \times 52$):** Sourced via OSRM (*driving profile* as an overland Java corridor proxy), yielding an average road-to-straight-line (Haversine) detour ratio of **1.18x** with **0 anomalies**.

### 2. Coalition-Based Genetic Algorithm Mechanism
Unlike conventional GAs that pair parents from a single homogeneous pool, the Coalition GA assigns distinct roles to each parent per generation:
* **Father (Elite):** Selected via rank-weighted probability from the top-performing individuals ($N_{\text{elite}} = 5$).
* **Mother (Newcomers):** Fresh candidate solutions generated every generation (a mix of random permutations, randomized Nearest Neighbor tours, and segment-mutated elites) guaranteed to be **unique and distinct** from all current elites, selected via tournament selection ($k = 3$).
* **Genetic Operators & Repair:** Uses **Order Crossover (OX)**, mixed mutation (*Swap* and *Inversion*), a permutation repair routine (`repair_permutation`) to prevent duplicate city visits, and lightweight local search refinement.

### 3. Experimental Parameters
| Parameter | Value | Description |
| :--- | :---: | :--- |
| `POP_SIZE` | 100 | Population size per generation |
| `MAX_GENERATIONS` | 500 | Maximum number of generations |
| `CROSSOVER_RATE` | 0.90 | Probability of Order Crossover (OX) |
| `MUTATION_RATE` | 0.15 | Mutation probability (*mixed*: swap & inversion) |
| `ELITISM_RATE` | 0.05 | Top 5 elite individuals preserved per generation |
| `NEWCOMER_RATE` | 0.10 | 10 new candidate mothers generated per generation |
| `PATIENCE` | 75 | Early stopping threshold if no improvement occurs for 75 generations |
| `N_RUNS` | 10 | Independent experimental runs (Seeds 42 to 51) |

---

## Experimental Results & Benchmarks

### 1. Optimization Method Comparison (52 Locations)
| Method | Total Distance (km) | Savings vs. Reference | Savings vs. NN | Execution Time (1 Run) |
| :--- | :---: | :---: | :---: | :---: |
| **Reference Route** (West→East ID order) | 1,309.068 km | — | — | < 0.001 s |
| **Nearest Neighbor (NN)** | 1,293.472 km | 1.191% | — | 0.001 s |
| **Coalition GA (Best)** | **1,286.906 km** | **1.693%** | **0.508%** | ~7.43 s |

### 2. Impact of Coalition Mechanism (10 Runs, Pure-Random Initialization)
Evaluated across seeds 42–51 without heuristic seeding (`SEED_NN = False`) to isolate the search efficiency of **Coalition GA** versus **Non-Coalition GA**:

| Evaluation Metric (10 Runs) | Coalition GA | Non-Coalition GA |
| :--- | :---: | :---: |
| **Best Distance (Min)** | **1,286.906 km** | **1,286.906 km** |
| **Average Distance (Mean)** | 1,286.906 km | 1,286.906 km |
| **Standard Deviation (Std)** | 0.000 km | 0.000 km |
| **Avg. Convergence Generation** | **61.6 generations** | 88.3 generations |
| **Avg. Total Generations Executed** | **136.6 generations** | 163.3 generations |
| **Avg. Runtime per Run** | **7.430 s** | 7.881 s |

> **Key Takeaway:** While both GA variants consistently converged to the exact same optimal distance (**1,286.906 km**) across all 10 independent runs, **Coalition GA converged ~30.2% faster** (averaging 61.6 generations vs. 88.3 generations for Non-Coalition GA) due to continuous genetic diversity injected by the *Newcomer (Mother)* pool.

---

## How to Run the Notebook
1. Open the `.ipynb` notebook in **Google Colab** or **Jupyter Notebook**.
2. Run **Cells 1–5** to install dependencies and generate the `cities.csv` dataset.
3. In **Cells 6–8**, ensure `API_MODE = "reuse"` is set so the notebook loads or fetches the road distance matrix directly from the public **OSRM** server without requiring an API key.
4. Run **Cells 9–20** sequentially to execute the Coalition GA simulation, the 10-run Coalition vs. Non-Coalition benchmark, statistical validations, and interactive route maps (`folium`).
