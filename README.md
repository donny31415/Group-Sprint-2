# Set vs Graphical Neural Networks for Expected Goals (xG)

Data Science Toolbox Group Sprint 2 - Data at Scale.

**Question:** does modelling the players around a shot as a graph predict goals better than treating them as an
unordered set? 

## Project group
- Don: Built the data pipeline (`01-Data.ipynb`), ran the training data experiment (`5.5` in `02-Analysis`) and explored scaling to 1000x the data (`7.2, 7.3, 7.4`).
- Dylan: Trained and evaluated the models, handled the noise, ran the aggregation experiment (`5.3`) and the final test (`6`), and measured and modelled the scaling (`7.1, 7.5, 7.6`).
- Luke: Researched graph neural network theory to plan the project structure and model pipeline (`3`). Converted freeze frame JSON files into visual graphs. Tested permutation invariance, variable input size and message passing on small examples (`Luke/`).
- Pietro: Designed the graph neighbourhood and edge rules (`2`) and the geometry features measuring how much each defender matters. Trialled them on an experimental goalpost-aware model (`Pietro/`) and decided which to add to the final model.

The experiments are combined in `02-Analysis.ipynb`, where each one keeps the best setting for the next to build the final graph model. Each experiment is discussed by the member who ran it in `combined_project_report.pdf`.

## Preparation
Python 3.9+ with:

```
pip install numpy pandas matplotlib requests tqdm scikit-learn torch
```

No GPU is needed. `02-Analysis.ipynb` runs in about 25–45 minutes on a laptop CPU.

## Reading order
1. `01_Report` is the natural starting point. It summarises the project and each member of the group discusses in depth about their individual contributions. Specificially, it breaks down the notebooks in `03-Supplements` (ideally the report should be read alonside the notebooks)
2.  `01-Data.ipynb` downloads the StatsBomb open data from GitHub (a few minutes on the first run, cached after
   that), builds `shot_table.csv`, `player_table.csv` and `feature_columns.json`.
3. `02-Analysis.ipynb`: graph construction, the set and graph models, tuning experiments, the final set-vs-graph
   test, and the scaling analysis. Must be run after `01-Data.ipynb`.
4. All the data (raw and processed) which are used throughout this project can be found in `02_Data`.
5. All the results and figures from this project are collected in `01-Report` and are discussed in `combined_project_report`.
   

## Notes on the data
Most matches come from four complete 2015/16 seasons (Premier League, La Liga, Serie A, Ligue 1). The remaining
seasons contain only one club's matches (for example Barcelona in the Messi era and Arsenal's 2003/04 "Invincibles"
season), so they are a biased sample. The notebooks flag these and use the complete 2015/16 matches for evaluation.

**Data:** StatsBomb open-data freeze frames from the men's top-5 European leagues. Available at https://github.com/hudl/open-data.git. (attribution required).

## AI usage statement

The ideas and general approaches in this project come from existing public work. These sources are cited where they are used in the notebooks and the report.

AI was used in the supplement to implement these ideas and adapt them to our project. All AI assisted code is in
`01-Data.ipynb` and `02-Analysis.ipynb`, and each notebook carries its own AI usage statement.

We used AI assistance to tailor this code and procedure to our project and assessment goals: adapting the data pipeline to our set-vs-graph question, structuring the experiments and statistical comparisons, and debugging and explaining code. All code was run, checked and understood by the group. `combined_project_report.pdf` was written entirely by the group members by hand.
