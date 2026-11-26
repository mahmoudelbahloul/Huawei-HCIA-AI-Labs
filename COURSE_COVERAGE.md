# Course coverage: AI Training Level 1 (Huawei ICT Academy, HCIA-AI V4.0)

The course deck has 351 slides. This file lists every technique it teaches, in the deck's own order, with
slide numbers, and shows which notebook in this repo practises it.

| # | Slides | Topic / algorithm | Notebook |
|---|--------|-------------------|----------|
| **Chapter 1.1: Python** | | | |
| 1 | 7-14 | Anaconda, Jupyter Notebook | (environment, `requirements.txt`) |
| 2 | 16-29 | Python syntax, keywords, multi-line statements | `01` |
| 3 | 30-34 | NumPy, SciPy, pandas, matplotlib, seaborn, scikit-learn | `01` |
| 4 | 35-62 | pandas: read, explore, select, filter, slice, loc/iloc, sort, groupby, aggregation, describe | `01` |
| 5 | 63-71 | Histogram, bar plot, scatter plot, box plot | `01` |
| **Chapter 2: Introduction to AI** (concepts only, no algorithm) | | | |
| 6 | 72-118 | AI vs ML vs DL, schools of thought, sub-fields, applications, trends | none |
| **Chapter 3.1: Machine Learning** | | | |
| 7 | 120-137 | Supervised (regression, classification), unsupervised (clustering), semi-supervised, reinforcement learning | `03`-`11` |
| **Chapter 3.2: Data cleansing** | | | |
| 8 | 141-147 | Dirty data, data conversion, feature selection | `02` |
| **Chapter 3.3: Model structure** | | | |
| 9 | 149-150 | Linear regression | `03` |
| 10 | 151 | Polynomial regression | `04` |
| 11 | 152-153 | Logistic regression | `05` |
| 12 | 154-158 | Softmax regression | `05` |
| 13 | 159, 169-171 | Gradient descent (batch, stochastic, mini-batch) | `03` |
| 14 | 160-164 | Model capacity, over/under-fitting, bias vs variance | `04`, `06` |
| 15 | 165-168 | Metrics: MAE, MSE, R2, accuracy, precision, recall, F1, confusion matrix | `06` |
| 16 | 172-176 | Hyperparameters, grid search, random search | `06` |
| 17 | 177-178 | Cross validation (K-fold) | `06` |
| 18 | 179-193 | Neural network: forward pass, backpropagation, chain rule | `12` |
| 19 | 194-200 | Activation functions: sigmoid, tanh, softsign, ReLU, softplus, softmax | `12` |
| 20 | 202-213 | Optimizers: SGD, Momentum, AdaGrad, RMSProp, Adam | `12` |
| 21 | 214-227 | Regularization: L1, L2, Ridge, Lasso, ElasticNet | `04` |
| 22 | 228-232 | Dataset expansion, Dropout, Early stopping | `12`, `13` |
| **Chapter 4.1: Machine learning algorithms** | | | |
| 23 | 235-256 | Decision tree (entropy, information gain, ID3 "play tennis") | `07` |
| 24 | 257-265 | SVM: linear, non-linear, kernels, C, gamma | `08` |
| 25 | 266-268 | KNN | `08` |
| 26 | 269-274 | Naive Bayes: Gaussian, Multinomial, Bernoulli, alpha smoothing | `09` |
| 27 | 275-280, 303 | Ensembles: bagging / Random Forest, boosting / GBDT, AdaBoost | `10` |
| 28 | 281-287 | K-means, choosing k with the elbow method | `11` |
| 29 | 288 | Hierarchical clustering | `11` |
| 30 | 289-299 | PCA (mean normalisation, explained variance, choosing k) | `11` |
| 31 | 304-311 | CNN: convolution, pooling, fully connected layer | `13` |
| 32 | 312-317 | RNN, BPTT | `14` |
| 33 | 318-322 | LSTM (forget / input / update / output gates) | `14` |
| **Chapter 4.2: Python for machine learning** | | | |
| 34 | 324-333 | scikit-learn workflow on `digits`: load, fit, predict, save with pickle | `15` |
| **Chapter 5: Projects** | | | |
| 35 | 335-341 | Project 1: DNA sequence classifier with Naive Bayes (micro / macro / weighted F1) | `16` |
| 36 | 342-351 | Project 2: COVID-19 classification (correlation, ROC-AUC, sensitivity, specificity, classification report) | see README, status |

Note: the deck's agenda (slide 2) calls chapter 4.2 "Deep Learning", but the slides under 4.2 are the
scikit-learn workflow. CNN, RNN and LSTM sit at the end of 4.1.
