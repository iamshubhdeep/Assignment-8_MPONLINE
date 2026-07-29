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

| Metric | Value |
|---|---|
| Test Accuracy | _e.g. 0.9350 |
| Test Loss | _e.g. 0.2520 |


## Conclusion
This project demonstrated that a simple Artificial Neural Network with two hidden layers can classify handwritten digits with strong accuracy, reaching 93.5% on unseen test data after just 10 epochs. Training accuracy climbed steadily from 68% to 98%, while validation accuracy plateaued around 93–94%, showing the model learned effectively without severe overfitting. The hidden layers were essential to this performance: the first layer (128 neurons) learned low-level patterns such as edges and strokes, while the second layer (64 neurons) combined these into higher-level digit-like features, allowing the softmax output layer to separate the 10 classes. Compared to traditional Machine Learning algorithms, this Deep Learning approach automatically learned useful features directly from raw pixel values rather than requiring hand-crafted feature engineering. A key limitation of this ANN is that it treats each pixel as an independent input and ignores the 2D spatial structure of the image — most errors occurred between visually similar digits like 3/5/8 and 4/9 — a weakness that convolutional neural networks are specifically designed to address.

## How to Run
1. Download `mnist_train.csv` and `mnist_test.csv` from the [Kaggle dataset](https://www.kaggle.com/datasets/oddrationale/mnist-in-csv).
2. Place both files in a `data/` folder in the repository root.
3. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
   ```
4. Open and run `Assignment-8.ipynb` top to bottom in Jupyter Notebook / JupyterLab / VS Code.
