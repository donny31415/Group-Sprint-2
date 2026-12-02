# Set vs Graphical Neural Networks for Expected Goals (xG)

Data Science Toolbox Group Sprint 2 - Data at Scale.

**Question:** does modelling the players around a shot as a graph predict goals better than treating them as an
unordered set? 

## Project group
- Don: Built the data pipeline (StatsBomb download → cleaned CSVs → model-ready shot and player tables with a match-level split)
- Dylan: Trained and evaluated the models, handled the noise, ran the aggregation experiment (5.3) and the final test (6), and measured and modelled the scaling (7.1, 7.5 and 7.6).
- Luke: Researched GNNs in order to plan our project structure and model pipeline.
- Pietro: Built the graph neighbourhood and edges, designed importance features and trialed them on an experimental model and in turn decided which were to be added to the final model.
  
Each member also undertook an experiment to explore and fine tune the graph model. This is combined together in `02-Analysis.ipynb` successively to build the 'best' version of the graph model. Each experiment is discussed in depth by its respective member in `combined_project_report.pdf`.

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

We took ideas and general approaches from existing public work, namely Rowlinson's expected-goals thesis repository (https://github.com/andrewRowlinson/expected-goals-thesis) for downloading the StatsBomb open data and building freeze-frame features, and PyTorch Geometric / torch_scatter (https://github.com/pyg-team/pytorch_geometric) for the message-passing and aggregation structure of the graph model.

We used AI assistance to tailor this code and procedure to our project and assessment goals: adapting the data pipeline to our set-vs-graph question, structuring the experiments and statistical comparisons, and debugging and explaining code. All code was run, checked and understood by the group. `combined_project_report.pdf` was written entirely by the group members by hand and we take responsibility for the final analysis and write-up.
