# Neural Networks Practical Assignment
**Author:** Bostangiu Luca-Nicolae

## Neural Network Implementation
I implemented a Multi-Layer Perceptron (MLP) from scratch in Python to solve a classification problem using the Iris dataset. The network predicts the flower species based on four numerical input features: sepal length, sepal width, petal length and petal width. No external machine learning libraries were used, only numpy and pandas.

## Training Setup
The dataset was normalized to the [0,1] range and split into training, validation and test sets using an 80% / 10% / 10% ratio. The network uses sigmoid activation functions, Glorot normal weight initialization and a manually implemented backpropagation algorithm.

## Experiments
I evaluated multiple network configurations by varying the number of hidden layers (L = 1, 2, 4) and the number of neurons per hidden layer (H = 2, 32, 512). Each configuration was trained and tested multiple times using different random seeds, and final results were reported as average test accuracy and mean absolute error (MAE).

## Results

| L | H=2 | H=32 | H=512 |
|---|-----|------|-------|
| 1 | 100.0% (mae: 0.902) | 100.0% (mae: 0.907) | 33.3% (mae: 0.917) |
| 2 | 89.3% (mae: 0.894) | 100.0% (mae: 0.895) | 48.0% (mae: 0.887) |
| 4 | 33.3% (mae: 0.891) | 33.3% (mae: 0.890) | 33.3% (mae: 0.891) |

## Results Analysis
- The best number of hidden layers is L = 1. For H = 2 and H = 32 the network achieved 100% accuracy.
- L = 4 consistently failed (33.3%, equivalent to random guessing), indicating that the network is too deep for such a small dataset.
- H = 512 represents excessive capacity and leads to severe overfitting, with accuracy dropping to 33–48%.
- H = 32 provides the best balance between model capacity and generalization.

## Conclusions
- The Iris dataset contains well-separated classes, so a simple neural network is sufficient.
- Deep architectures with too many layers harm performance on small datasets.
- Very wide networks with a large number of neurons strongly overfit.
- Best configuration: L = 1, H = 32, achieving 100% test accuracy.

The MLP successfully learns the Iris classification task. Results confirm that simpler architectures generalize better on small datasets with limited samples.
