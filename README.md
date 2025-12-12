# Shodh Project Submission

This folder contains the notebook and model artifacts for the Shodh loan default prediction project.

## Files included
- `Shodh_Project.ipynb` — Jupyter notebook (main)
- `supervised_mlp.pth` — trained supervised model weights (PyTorch)
- `scaler.pkl` — saved preprocessing scaler (joblib)
- `Final_Report.pdf` — final report (generated automatically)
- `README.md` — this file
- `cql_model.pt` — (optional) RL model if present

## How to run
1. Ensure Python 3.8+ and the required packages are installed. Example:
   ```bash
   pip3 install numpy pandas scikit-learn torch matplotlib joblib
   # d3rlpy is optional; required only to run the RL cells
   pip3 install d3rlpy==2.8.1
   ```
2. Start the notebook:
   ```bash
   jupyter notebook
   ```
3. Open `Shodh_Project.ipynb` and run cells. If d3rlpy installation fails, skip the RL cells as documented in the notebook.

## Notes
- RL was intentionally skipped during the final run due to time/compatibility constraints; the supervised model is included and tested.
- The `Final_Report.pdf` summarizes the approach, results, and next steps.
