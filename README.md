# Battery Health Prediction

A small educational regression example that estimates battery health from battery age, charge cycles, and temperature.

## Project overview

The notebook creates a synthetic dataset with 20 rows, explores it, and trains a Linear Regression model to predict the `Health` percentage. It then prompts for age in months, cycle count, and temperature in Celsius and prints a prediction.

## Important dataset note

The data is written directly inside the notebook; it is not a measured battery dataset. Because it contains only 20 synthetic examples, the reported test score (**R² = 0.98**) is not evidence that the model will predict real battery health accurately. The notebook's sample prediction can also exceed 100%, which is a reminder that plain Linear Regression does not enforce physical bounds.

## Features

- `Age` — battery age in months
- `Cycles` — number of charge cycles
- `Temperature` — temperature in Celsius
- `Health` — target health percentage

## Run the notebook

Requirements: Python 3, Jupyter, pandas, and scikit-learn.

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install pandas scikit-learn jupyter
   ```

3. Open `Battery health prediction/battery-health-prediction.ipynb` in Jupyter.
4. Run the cells from top to bottom. The final cell asks for the three input values.

## Repository contents

- `Battery health prediction/battery-health-prediction.ipynb` — synthetic data, preprocessing, model training, and interactive prediction

## Possible next steps

- Replace the toy data with a documented, real battery dataset and cite its source.
- Evaluate with a fixed test set and cross-validation where the dataset supports it.
- Report MAE and RMSE in addition to R².
- Keep predicted health within a sensible range only if the application requirements justify that constraint; document how it is applied.

