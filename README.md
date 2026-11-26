# Huawei HCIA-AI course labs

Hands-on labs for the **AI Training Level 1** course I completed at the Huawei ICT Academy (HCIA-AI V4.0 syllabus, 351 slides).
This repo is *not* the official Huawei certification exam; it is the practical work I did to go with the course.
Every algorithm and both course projects have a notebook here, in the same order as the slides, and every notebook runs end to end
and reports metrics on held-out data. [`COURSE_COVERAGE.md`](COURSE_COVERAGE.md) maps each slide range to its notebook.

## Course map and results

| # | Notebook | Course topic | Dataset | Result (held-out data) |
|---|---|---|---|---|
| 01 | [`01_python_pandas_eda`](notebooks/01_python_pandas_eda.ipynb) | Python, NumPy, pandas, plots | Titanic (GitHub) | 891 passengers; survival 38.4% overall, 63% in 1st class vs 24% in 3rd |
| 02 | [`02_data_cleansing_feature_selection`](notebooks/02_data_cleansing_feature_selection.ipynb) | Data cleansing, conversion, feature selection | Titanic (GitHub) | Logistic regression 5-fold CV accuracy 0.702 (raw numeric) to 0.834 (cleaned + engineered, 16 features); top-8 by mutual information 0.804 |
| 03 | [`03_linear_regression_gradient_descent`](notebooks/03_linear_regression_gradient_descent.ipynb) | Linear regression, batch / stochastic / mini-batch gradient descent, Keras `Dense(1)` | Salary.csv (course lab) | Test R2 0.902 (sklearn); test set is only 6 rows, so indicative only |
| 04 | [`04_polynomial_overfitting_regularization`](notebooks/04_polynomial_overfitting_regularization.ipynb) | Polynomial regression, over/under-fitting, Ridge, Lasso, ElasticNet | Auto-MPG (UCI data, GitHub copy) | Degree-3 polynomial on 6 features (83 terms): test R2 0.791 without regularization vs 0.891 Lasso (50 weights set to 0), 0.887 Ridge |
| 05 | [`05_logistic_and_softmax_regression`](notebooks/05_logistic_and_softmax_regression.ipynb) | Logistic regression, softmax regression | Pima diabetes (UCI/NIDDK, GitHub copy); digits (UCI, bundled) | Pima test accuracy 0.724, ROC-AUC 0.824 (majority-class baseline 0.651); digits accuracy 0.962 |
| 06 | [`06_validation_metrics_hyperparameters`](notebooks/06_validation_metrics_hyperparameters.ipynb) | Metrics, ROC-AUC, cross validation, grid vs random search | Pima diabetes | CV ROC-AUC 0.819 (default SVM) to 0.839 (tuned); test ROC-AUC 0.824, sensitivity 0.478, specificity 0.832 |
| 07 | [`07_decision_tree`](notebooks/07_decision_tree.ipynb) | Decision tree: entropy, information gain, ID3 | Play-tennis table (slides); Palmer penguins (GitHub) | Root split by hand: Outlook (gain 0.247); penguin species test accuracy 0.950 (depth 5 chosen by CV) |
| 08 | [`08_svm_and_knn`](notebooks/08_svm_and_knn.ipynb) | SVM (kernels, C, gamma), KNN | make_moons (toy); digits (UCI, bundled) | digits test accuracy: SVM rbf 0.9911, poly 0.9867, linear 0.9800; KNN (k=1) 0.9844 |
| 09 | [`09_naive_bayes_spam`](notebooks/09_naive_bayes_spam.ipynb) | Naive Bayes (Multinomial, Bernoulli, Gaussian), alpha | SMS Spam Collection (UCI, GitHub copy); penguins | Spam: precision 0.966, recall 0.920, F1 0.942 (alpha 2.0 by CV); Gaussian NB on penguins 0.980 |
| 10 | [`10_ensemble_learning`](notebooks/10_ensemble_learning.ipynb) | Random Forest, Bagging, AdaBoost, GBDT | Pima diabetes | Test ROC-AUC: single tree 0.628; bagging 0.803; Random Forest 0.811; AdaBoost 0.810; GBDT 0.808 |
| 11 | [`11_kmeans_hierarchical_pca`](notebooks/11_kmeans_hierarchical_pca.ipynb) | K-means (elbow), hierarchical clustering, PCA | Palmer penguins; digits | Agreement with true species (adjusted Rand): K-means 0.799, hierarchical 0.913; PCA keeps 95% variance with 29 of 64 features |
| 12 | [`12_neural_network_backprop_optimizers`](notebooks/12_neural_network_backprop_optimizers.ipynb) | Backpropagation by hand, activation functions, optimizers, Dropout / L2 / early stopping | Course 2-2-2 example; digits | Hand-computed forward pass matches the slide (o1 = 0.75136507); digits MLP: Adam 0.9785 vs plain SGD 0.9556 |
| 13 | [`13_cnn_digits`](notebooks/13_cnn_digits.ipynb) | CNN: convolution, pooling | digits (UCI, bundled) | CNN 0.9844 (6,090 parameters) vs dense net 0.9793 (9,610), mean of 3 seeds |
| 14 | [`14_rnn_lstm_time_series`](notebooks/14_rnn_lstm_time_series.ipynb) | RNN and LSTM | Daily births 1959 (GitHub copy) | Test MAE: LSTM 5.17, SimpleRNN 5.2, mean-of-7-days baseline 5.66, yesterday baseline 6.21 births/day |
| 15 | [`15_sklearn_workflow_digits`](notebooks/15_sklearn_workflow_digits.ipynb) | scikit-learn workflow, model persistence | digits (UCI, bundled) | 10/10 on the slide's last-10 check; held-out accuracy 0.9889; pickle and joblib reload verified |
| 16 | [`16_project1_dna_naive_bayes`](notebooks/16_project1_dna_naive_bayes.ipynb) | Project 1: DNA classification with Naive Bayes | Human / chimpanzee / dog DNA (GitHub) | Human held-out accuracy 0.980 (macro-F1 0.977); bag of 6-mers alone only 0.609 macro-F1 in CV, 4 consecutive 6-mers fixes that |
| 17 | [`17_project2_covid_classification`](notebooks/17_project2_covid_classification.ipynb) | Project 2: COVID-19 classification (correlation, ROC-AUC, sensitivity, specificity, report) | Kaggle COVID-19 Dataset (Meir Nizri, CC0), 1,048,575 patients | Test result from history: weak, Random Forest AUC 0.644 (sens 0.45, spec 0.76). Death among 391,979 positive patients: AUC 0.913 (Random Forest, sens 0.87, spec 0.82) without the care-setting column, 0.917 on never-seen patient profiles |

## Run it

```bash
pip install -r requirements.txt
cd notebooks && jupyter lab        # run any notebook top to bottom
```
Notebook 16 downloads its DNA files from GitHub on first run. Everything else is in `data/` or bundled with scikit-learn.
Total run time is about 7 minutes on a 2-core CPU.

## Data sources

* **GitHub-hosted CSV files:** Titanic, Auto-MPG, Pima diabetes, SMS Spam Collection, Palmer penguins, daily births, human/chimp/dog DNA.
* **Bundled with scikit-learn:** `digits` (the UCI optical-recognition-of-handwritten-digits test set).
* **Course material:** `Salary.csv` and the play-tennis table from the slides.
* **Kaggle:** COVID-19 Dataset by Meir Nizri (notebook 17). The 58 MB `Covid Data.csv` is not committed; download it from Kaggle and save it as `data/covid.csv`.
* Not used yet: AWS Open Data and web-scraped data. The other datasets are deliberately small so the labs run anywhere.

## Read the numbers with care

* Notebook 03 has only 6 test rows, notebook 04 picks its single-feature polynomial degree by looking at the test split (shown only to illustrate under/over-fitting; the regularization comparison tunes on training folds only).
* In notebook 06 the tuned SVM catches under half of the diabetic patients at the 0.5 threshold (sensitivity 0.48); accuracy alone would hide that.
* In notebook 12 the Dropout, L2 and early-stopping differences on 200 training images are within about one percentage point, which is within seed noise; they are reported, not claimed as wins.
* In notebook 14 the LSTM beats the baselines by a small margin; daily births are mostly noise, so little improvement is possible.
* In notebook 16 chimpanzee DNA is very close to human DNA, so the chimp score is not independent evidence; the dog score is the harder cross-species test.
* In notebook 17 the same table answers two questions very differently: a positive test is hard to predict (AUC about 0.64, exposure is not in the data) while death among positive patients is easy (AUC about 0.91, driven by age and comorbidities). The care-setting column `PATIENT_TYPE` is recorded after admission, so the headline death numbers leave it out (with it: 0.93). The table has only about 30,000 distinct feature combinations, so identical rows are normal; a split on never-seen profiles gives 0.917, which rules out memorising repeats. Data from one national registry, so this is a learning exercise, not a clinical tool.
* Most datasets here are small and classic. They are for learning the algorithms, not production claims.
