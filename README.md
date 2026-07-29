# Assignment 8: Handwritten Digit Recognition using Artificial Neural Networks (ANN)

## Details

- Name : Shubhdeep Singh
- Application No. : IN26011804
- College Reg. No. : 23BCE11460
- Batch No. : 1(A)
- Email Id : shubhdeep.23bce11460@vitbhopal.ac.in

## Objective
Automate the recognition of handwritten digits (0–9) on postal codes for a postal service organization by building and evaluating an Artificial Neural Network (ANN) trained on the MNIST dataset.

## Dataset Link
- [MNIST in CSV — Kaggle](https://www.kaggle.com/datasets/oddrationale/mnist-in-csv)
- Files used: `mnist_train.csv`, `mnist_test.csv` (not included in this repository — download separately and place inside a local `data/` folder before running the notebook)

## Libraries Used
- `pandas` — data loading and exploration
- `numpy` — numerical operations
- `matplotlib`, `seaborn` — visualization
- `scikit-learn` — train/test split, evaluation metrics (confusion matrix, classification report)
- `tensorflow` / `keras` — building, compiling, and training the ANN

## Methodology
1. **Data Understanding** — loaded the MNIST CSV data with Pandas, inspected structure, dimensions, and a sample digit image.
2. **Data Preprocessing** — checked for missing values, separated features (784 pixel columns) from the target (`label`), normalized pixel values to [0, 1], split into 80% train / 20% test, and one-hot encoded the labels.
3. **Model Development** — built a fully connected ANN in Keras and trained it for 10 epochs using the Adam optimizer and categorical crossentropy loss.
4. **Model Evaluation** — assessed performance using test accuracy, a confusion matrix, a classification report, and accuracy/loss curves across epochs.
5. **Conclusion** — summarized findings, the role of hidden layers, a key advantage of Deep Learning over traditional ML, and a limitation of ANNs for image data.

## Model Architecture
| Layer | Type | Units | Activation |
|---|---|---|---|
| Input | — | 784 (28×28 flattened pixels) | — |
| Hidden Layer 1 | Dense | 128 | ReLU |
| Hidden Layer 2 | Dense | 64 | ReLU |
| Output Layer | Dense | 10 | Softmax |

- **Optimizer:** Adam
- **Loss Function:** Categorical Crossentropy
- **Metric:** Accuracy
- **Epochs:** 10

## Results
*(Fill in after running the notebook on the actual Kaggle dataset)*

| Metric | Value |
|---|---|
| Test Accuracy | _e.g. 0.97xx_ |
| Test Loss | _e.g. 0.0xxx_ |

See `Assignment-8.ipynb` for the confusion matrix, full classification report, and accuracy/loss vs. epoch plots.

## Conclusion
See the Conclusion section at the end of `Assignment-8.ipynb`.

## How to Run
1. Download `mnist_train.csv` and `mnist_test.csv` from the [Kaggle dataset](https://www.kaggle.com/datasets/oddrationale/mnist-in-csv).
2. Place both files in a `data/` folder in the repository root.
3. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
   ```
4. Open and run `Assignment-8.ipynb` top to bottom in Jupyter Notebook / JupyterLab / VS Code.
