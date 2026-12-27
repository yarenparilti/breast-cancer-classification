# breast-cancer-classification
Breast cancer classification using PyTorch on the Wisconsin Diagnostic Breast Cancer dataset. A guided exploration of neural networks, overfitting and model evaluation.

[Open the Day 12 notebook](Day12.ipynb)

## What did the model get wrong?

The network correctly classified 108 of 114 held-out samples (94.7%). It classified one malignant sample as benign and five benign samples as malignant.

| Actual class | Predicted malignant | Predicted benign |
| --- | ---: | ---: |
| Malignant | 41 | 1 |
| Benign | 5 | 67 |

## Training and evaluation

The stratified split reserved 364 samples for training, 91 for validation and 114 for testing. The scaler was fitted on the training data alone. Validation loss reached its minimum at loop index 380 and rose by the end of training. The test results above come from the saved checkpoint with the lowest validation loss.

These results reflect one split of a benchmark dataset. They do not establish clinical performance.

## Run the notebook

Install Jupyter, PyTorch, scikit-learn, pandas, NumPy and Matplotlib. Restart the kernel and run all cells in order, including the single optimizer update before the training loop. The dataset loads directly from scikit-learn.

This was a guided learning exercise with ChatGPT assistance for code, explanations and editing.
