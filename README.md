# Heuristic Optimisation: Playlist Metaheuristics and Goal Programming

Two optimisation projects from the Heuristic Optimisation course (BSc in Data Science, ISCTE, 2025/26).

## 1. Radio playlists with metaheuristics (group project)

> Group project (Beatriz Teixeira, Inês Reis, Leonor Neves and Matilde Valadas)
>
> **My contribution:** wrote most of the code: constructive heuristic, Tabu Search and Genetic Algorithm.

Selecting songs for four radio playlists to **maximise total popularity** while respecting duration limits (35 min), no repeated songs, and genre and audio-feature constraints (e.g. acoustic, live, valence) for each playlist.

- **Constructive heuristic** to build a first feasible solution (popularity 4,736).
- **Neighbourhood structure** based on swapping songs.
- **Tabu Search** (tabu list, aspiration criterion, parameter tuning): best solution with popularity **5,105**.
- **Genetic Algorithm** (tournament selection, crossover, mutation, repair of infeasible chromosomes): best solution 4,850, faster and more stable across runs.
- Conclusion: a trade-off between solution quality (Tabu Search) and running time (GA).

![Convergence of Tabu Search vs. Genetic Algorithm](playlist-metaheuristics/convergencia_comparacao.png)

## 2. Regression with goal programming (individual project)

Fitting a linear regression for the profit of 50 startups (R&D and marketing spend) with **linear goal programming** instead of least squares, and comparing four formulations: weighted sum of percentage deviations, minimax absolute error, proportional amplification with an MAE constraint, and minimax with two groups of companies.

- Weighted percentage deviations gave the best average fit (MAE ≈ 6,941; R² = 0.946).
- Minimax reduced the worst error from 28,988 to 24,419 at the cost of a higher MAE, showing that the two goals cannot both be improved here.

## Repository structure
```
playlist-metaheuristics/
  playlist_metaheuristics.ipynb   heuristics, Tabu Search and Genetic Algorithm
  output_tabu_search.txt          Tabu Search log
  relatorio.pdf                   report (Portuguese)
individual-project/
  individual_project.ipynb        goal programming models (PuLP)
  50_Startups.csv                 data
  relatorio.pdf                   report (Portuguese)
```
The Spotify tracks dataset used for the playlists (about 20 MB) is not included.

## Tech stack
Python · NumPy · pandas · PuLP · scikit-learn · matplotlib · seaborn
