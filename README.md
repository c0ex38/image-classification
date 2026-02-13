# Image Classification with SVM

This project implements a simple image classifier using Support Vector Machines (SVM) with the `scikit-learn` library.

## Project Structure

- **`main.py`**: The main script that:
    1.  Loads images from the `clf-data/` directory.
    2.  Preprocesses them (resize to 15x15, flatten).
    3.  Splits data into training and testing sets.
    4.  Trains an SVM classifier using `GridSearchCV` for hyperparameter tuning.
    5.  Evaluates the model accuracy.
    6.  Saves the best model to `model.p`.
- **`clf-data/`**: Directory containing the dataset organized by category (`empty`, `not_empty`).
- **`requirements.txt`**: List of Python dependencies.
- **`model.p`**: The trained SVM model (pickled).

## Installation

1.  Clone the repository.
2.  Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Usage

1.  Ensure you have your data in the `clf-data/` directory with subdirectories for each category.
2.  Run the training script:

```bash
python main.py
```

3.  The script will output the accuracy score and save the model to `model.p`.

## Dependencies

- Python 3.x
- scikit-learn
- scikit-image
- numpy
