# Predicting Fat Level in Canadian Cheeses

Final project for UBC's Introduction to Machine
Learning course.

This project predicts whether a Canadian cheese is
higher fat or lower fat, so an online shop could
fill in missing fat levels in its product listings.
Using 1,042 cheeses, I compared six models against a
baseline. The final model, a tuned support vector
classifier, found 59 of the 73 higher fat cheeses in
the test set (recall of 0.808, f1 of 0.747), while
the baseline found none. Moisture and cheese category
were useful clues, but the model also relied on
producer names, which may not carry over to cheeses
from new producers.

## Repository Structure

- `cheese_analysis.ipynb`: contains the full analysis,
  from exploration to the final model and discussion
- `data/cheese_data.csv`: contains the 1,042 Canadian
  cheeses used to train and test the models
- `environment.yml`: contains the conda environment
  needed to run the notebook

## How to Run

1. Set up the environment (see below).
2. Open `cheese_analysis.ipynb` in JupyterLab.
3. Run all cells in order.

## Environment

```bash
conda env create -f environment.yml
conda activate iml-final
jupyter lab
```

## Data

The data comes from the Government of Canada's
Canadian Cheese Directory, obtained via Kaggle and
modified by the course creators. It is licensed
under the Open Government Licence (Canada).

## License

The code in this project is licensed under the
MIT License.