# Anyer–Panarukan Daendels Route Optimization using Coalition Genetic Algorithm

This project implements a **Coalition-based Genetic Algorithm (GA)** to find the shortest travel sequence along the Anyer–Panarukan corridor. The problem is modeled as an **Open Asymmetric Traveling Salesman Problem (Open ATSP)**: the journey starts in Anyer, ends in Panarukan, and visits each intermediate location exactly once without returning to the starting point.

This project was developed using Python and Jupyter Notebook as a coursework assignment for **Optimization Techniques (Teknik Optimalisasi)** at Satya Wacana Christian University (2026).

## Repository Contents

| File | Description |
|---|---|
| `Teknik Optimalisasi_Daendels_GA_Koalisi.ipynb` | Notebook containing location data, distance matrix generation, Coalition GA implementation, experiments, visualizations, validation, and result exports. |
| `Laporan_Proyek_Daendels_GA_Koalisi_BAB_I-V.pdf` | Project report detailing the background, theoretical framework, methodology, results, discussion, conclusion, and recommendations. |
| `README.md` | Concise guide regarding the project overview and instructions for running the notebook. |

## Project Objectives

1. Implement a Coalition-based Genetic Algorithm to optimize the Anyer–Panarukan route.
2. Determine the visiting sequence across 52 locations that yields a lower total travel distance.
3. Benchmark the Coalition GA results against a reference route and the Nearest Neighbor heuristic.
4. Evaluate solution consistency across 10 independent runs and compare the Coalition GA against a standard (non-coalition) GA.

## Data and Modeling

- **Number of locations:** 52 points, consisting of Anyer as the starting point, 50 intermediate locations, and Panarukan as the final destination.
- **Regional coverage:** Banten, DKI Jakarta, West Java, Central Java, and East Java.
- **Location attributes:** ID, location name, regency/city, province, administrative region type, latitude, and longitude. Regional names and hierarchies were matched with official administrative codes; coordinates reference Ministry of Home Affairs (Kemendagri) / Geospatial Information Agency (BIG) data via geographic package version 1.3.2.
- **Distance representation:** A `52 × 52` asymmetric distance matrix measured in kilometers.
- **Objective function:** Minimize the sum of distances across 51 travel segments connecting all locations sequentially.

### Distance Matrix Source

Based on the result metadata used in the report, the distance matrix is sourced from the **OSRM public server** via its Table Service using the **`DRIVING`** profile. Distances follow the actual road network and are directional (asymmetric), meaning the distance from location A to B is not necessarily equal to the distance from B to A.

The notebook also includes integration code for the Google Routes API using the `TWO_WHEELER` mode. However, the default configuration `API_MODE="reuse"` does not fetch a new matrix from the Google Routes API. The matrix used for the reported results was generated via OSRM with the `DRIVING` profile. Some visualization captions or titles in the notebook still reference the Google Routes API or `TWO_WHEELER`; when interpreting the experimental results in the report, refer to the source specified in `matrix_meta.json`, which is OSRM `DRIVING_OSRM`.

## Coalition Genetic Algorithm Method

The coalition method forms parent pairs from two distinct groups:

- **Father (Bapak):** Elite individuals—candidates with the best (shortest) distances from the current population.
- **Mother (Ibu):** Newcomer individuals introduced to maintain population diversity. Candidates may originate from random sequences, randomized Nearest Neighbor heuristics, or shuffled elite individuals.
- **Offspring (Anak):** New solutions generated through crossover, mutation, chromosome repair, and probabilistic local search.

Main algorithmic steps:

1. Initialize the population using both random and heuristic candidates.
2. Evaluate the total route distance of each chromosome.
3. Select the Father from the elite group and the Mother from the newcomer group.
4. Generate Offspring using Order Crossover (OX).
5. Apply mutation using swap or inversion operators.
6. Repair chromosomes to ensure every intermediate location appears exactly once while keeping the start and end points fixed.
7. Apply local search based on a predefined probability.
8. Combine the previous population, Offspring, and newcomers, then select the next generation using elitism.
9. Terminate the search when the maximum number of generations is reached or when no improvement occurs for 75 consecutive generations.

### Experimental Parameters

| Parameter | Value |
|---|---:|
| Population size | 100 individuals |
| Maximum generations | 500 |
| Crossover rate | 0.90 |
| Mutation rate | 0.15 |
| Elite count | 5 individuals |
| Newcomer rate | 0.10 |
| Offspring per generation | 100 |
| Local search probability | 0.50 |
| Local search attempts | 20 |
| Patience | 75 generations |
| Crossover operator | Order Crossover (OX) |
| Mutation operator | Hybrid swap and inversion |
| Diversity keep | 0.20 |
| Number of runs | 10 (seeds 42–51) |

Fitness is calculated using the formula `1 / (1 + Z)`, where `Z` represents the total route distance. Best solution selection remains strictly based on the lowest total distance.

## Key Results

The best solution found during the experiments achieved a total distance of **1,286.906 km**, obtained using seed `42` and first discovered at generation `60`.

### Method Comparison

| Method | Total Distance |
|---|---:|
| Reference Route | 1,309.068 km |
| Nearest Neighbor | 1,293.473 km |
| **Coalition GA** | **1,286.906 km** |

The Coalition GA achieved a total distance approximately **1.693% shorter** than the reference route and **0.508% shorter** than the Nearest Neighbor heuristic.

### 10-Run Experiment

- All 10 runs of the Coalition GA converged to the exact same best distance of `1,286.906 km`.
- The average generation at which the best solution was first found was `61.6` generations.
- The average total generations executed before termination was `136.6` generations.
- In the reported benchmarks, the Coalition GA recorded an average computation time of `7.845` seconds, compared to `8.641` seconds for the standard (non-coalition) GA.
- The average best generation for the standard (non-coalition) GA was `88.3` generations.

These figures reflect experimental outcomes specific to the dataset, parameters, and computing environment used, and do not constitute formal proof of global optimality.

## How to Run the Notebook

The notebook can be executed via **Google Colab** or a local Jupyter Notebook environment. Google Colab is recommended as the default configuration is pre-configured for Google Drive integration.

### Option 1 — Google Colab

1. Upload `Teknik Optimalisasi_Daendels_GA_Koalisi.ipynb` to Google Drive or open it directly in Google Colab.
2. Run the notebook cells sequentially from top to bottom.
3. The installation cell will automatically install the required libraries.
4. Under the default configuration (`USE_DRIVE=True`), the notebook will request permission to access your Google Drive and save all outputs to `MyDrive/daendels_ga`.
5. The notebook generates the 52-location dataset and saves it as `cities.csv`.
6. Execute the OSRM distance matrix generation section before running the genetic algorithm.
7. Proceed through the 10-run experiment, method comparison, visualization, validation, and export cells.

### Option 2 — Local Jupyter Notebook

1. Ensure Python and Jupyter Notebook are installed on your machine.
2. Open the notebook in Jupyter.
3. In the configuration section (`CONFIG` dictionary), update the storage settings to use a local directory:

   Modify the following two entries in `CONFIG`:

   ```python
   USE_DRIVE=False,
   WORK_DIR="./daendels_ga",
   ```

   Leave all other `CONFIG` parameters unchanged.
4. Run all cells from top to bottom and ensure an active internet connection when fetching the OSRM distance matrix.

### Required Libraries

The notebook installs the following dependencies in its setup cell:

```bash
pip install folium openpyxl seaborn requests pandas numpy matplotlib
```

Core libraries used:

- `numpy` and `pandas` for data manipulation and matrix operations.
- `matplotlib` and `seaborn` for convergence plots and distance heatmaps.
- `requests` for querying distance data from routing services.
- `folium` for generating interactive route maps.
- `openpyxl` for exporting results to Excel workbooks.

### Is a Google Maps API Key Required?

**No, not for running the main experiments under the default configuration.**

- `API_MODE="reuse"` instructs the Google Routes API module to rely solely on existing cached files without making new API requests.
- The OSRM matrix generation module fetches data from the public OSRM server. This requires an internet connection, but no Google Maps API Key is needed.
- If `API_MODE` is intentionally changed to `"first"` or `"refresh"`, a valid Google Routes API Key will be required and may incur charges according to Google Maps Platform pricing.
- Never hardcode your API Key into the notebook or commit it to a public repository. Store it as an environment variable or Colab Secret named `GOOGLE_MAPS_API_KEY`.

## Output Files

The notebook saves all generated files inside the `daendels_ga` working directory (located in Google Drive by default when run on Colab). Key outputs include:

| Output File | Description |
|---|---|
| `cities.csv` | Dataset containing the 52 locations. |
| `distance_matrix.csv` | Asymmetric road distance matrix in kilometers. |
| `duration_matrix_minutes.csv` | Estimated travel duration matrix in minutes. |
| `matrix_meta.json` | Metadata detailing the distance matrix source and configuration. |
| `distance_matrix.xlsx` | Distance and duration matrices formatted as an Excel workbook. |
| `best_route.csv` | Optimal route sequence along with segment and cumulative distances. |
| `comparison.csv` | Performance comparison across the Reference Route, Nearest Neighbor, and Coalition GA. |
| `experiments_10runs.csv` | Detailed metrics from all 10 Coalition GA runs. |
| `validation.csv` | Results of the 10-point route validation check. |
| `results.xlsx` | Multi-sheet Excel workbook summarizing all experimental results. |
| `results.json` | JSON summary of experimental findings and metadata. |
| `results_summary.html` | Standalone HTML summary report viewable in any web browser. |
| `convergence.png` | Genetic Algorithm convergence curve plot. |
| `heatmap_distance.png` | Heatmap visualization of the asymmetric distance matrix. |
| `comparison.png` | Bar chart comparing total distances across methods. |
| `route_map_folium.html` | Interactive Folium map displaying the optimized route. |
| `hasil_ga_koalisi.zip` | Compressed ZIP archive containing all output files in the working directory. |

Alternative route files and map outputs may depend on successful route geometry retrieval in their respective cells.

## Validation and Limitations

The notebook verifies 10 validation criteria, including location count, visit completeness, duplicate checks, fixed start and end points, segment distance availability, total distance consistency, coordinate/name verification, and road-network distance usage. All 10 validation criteria passed as documented in the report.

Key limitations to keep in mind:

1. The distance matrix relies on the OSRM `DRIVING` profile rather than a dedicated motorcycle routing profile (`TWO_WHEELER`).
2. Coordinates represent administrative center points. Metadata records a maximum road-snapping distance of approximately `852.72 m`, meaning exact roadside accessibility should be verified independently.
3. The reference route reflects the dataset's west-to-east ID ordering rather than a strict historical reconstruction of the original Daendels Great Post Road.
4. Genetic Algorithms are heuristic methods; the best solution found does not mathematically guarantee a global optimum.
5. Optimized route distances are intended for analytical benchmarking rather than turn-by-turn navigation. Always verify routes using an active navigation service before traveling.

Results may vary slightly if the distance matrix is regenerated in the future due to OpenStreetMap road network updates or OSRM server response changes.

## References

- Project OSRM. (n.d.). *OSRM HTTP server API documentation*. https://project-osrm.org/docs/v26.4.0/http
- Tsai, C.-W., Tseng, S.-P., Chiang, M.-C., Yang, C.-S., & Hong, T.-P. (2014). A high-performance genetic algorithm: Using traveling salesman problem as a case. *The Scientific World Journal, 2014*, Article 178621. https://doi.org/10.1155/2014/178621
- Xu, J., Pei, L., & Zhu, R.-Z. (2018). Application of a genetic algorithm with random crossover and dynamic mutation on the travelling salesman problem. *Procedia Computer Science, 131*, 937–945. https://doi.org/10.1016/j.procs.2018.04.230

---

**Author:** Anugerah Bintang Matoto Salempang  
**Course:** Optimization Techniques (Teknik Optimalisasi)  
**Satya Wacana Christian University — 2026**
