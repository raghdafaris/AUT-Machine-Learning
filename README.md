# Machine Learning Projects: Index

Every project that used to live in this repository now has **its own repository**, with a full README (problem, method, results, how to run), the PDF report, the data and portable paths. Start there. The original folders below are kept unchanged, so existing links keep working.

**Author:** [Raghda Al-Taei](https://www.linkedin.com/in/raghda-merry-al-taei-030738120) · M.Sc. Computer Engineering (AI)

## Imbalanced learning

| Project | What it shows | Language |
|---|---|---|
| [weighted-knn-imbalanced-data](https://github.com/raghdafaris/weighted-knn-imbalanced-data) | Re-implementation of Zang et al. (2016): minority-weighted KNN on 7 benchmark datasets | MATLAB |
| [adaboost-svm-imbalanced-data](https://github.com/raghdafaris/adaboost-svm-imbalanced-data) | AdaBoost-SVM from scratch vs. class-weighted SVM and SMOTE, with G-mean, F1 and AUC | Python |

## Classification

| Project | What it shows | Language |
|---|---|---|
| [knn-distance-metrics-evaluation](https://github.com/raghdafaris/knn-distance-metrics-evaluation) | KNN and 10-fold CV from scratch: 5 K values × 5 distance metrics | MATLAB |
| [logistic-regression-binary-classification](https://github.com/raghdafaris/logistic-regression-binary-classification) | L2-regularized logistic regression on 1,593 features, λ tuned by CV | Python |
| [naive-bayes-classifier](https://github.com/raghdafaris/naive-bayes-classifier) | Gaussian Naive Bayes on the same data, compared with logistic regression | Python |
| [svm-kernels-hyperparameter-tuning](https://github.com/raghdafaris/svm-kernels-hyperparameter-tuning) | Linear, polynomial and RBF kernels, the effect of C, grid search, ROC | Python |
| [decision-tree-vs-random-forest](https://github.com/raghdafaris/decision-tree-vs-random-forest) | Pruned vs. unpruned trees vs. random forest | Weka |
| [bayesian-network-structure-comparison](https://github.com/raghdafaris/bayesian-network-structure-comparison) | Three Bayesian network structures compared with 10-fold CV | Python (pgmpy) |

## Regression and optimization

| Project | What it shows | Language |
|---|---|---|
| [gradient-descent-linear-regression](https://github.com/raghdafaris/gradient-descent-linear-regression) | Batch gradient descent from scratch, with cost convergence | MATLAB |
| [polynomial-regression-regularization](https://github.com/raghdafaris/polynomial-regression-regularization) | Polynomial degree vs. ridge λ, closed-form solution | MATLAB |

## Clustering

| Project | What it shows | Language |
|---|---|---|
| [kmeans-normalization-impact](https://github.com/raghdafaris/kmeans-normalization-impact) | How min-max scaling changes K-means clusters | Python |

## Neural networks

| Project | What it shows | Language |
|---|---|---|
| [perceptron-quadratic-feature-transform](https://github.com/raghdafaris/perceptron-quadratic-feature-transform) | Perceptron from scratch; quadratic features turn a linear model into a curved boundary | Python |

## Applied / production

| Project | What it shows | Language |
|---|---|---|
| [iot-machine-kpi-pipeline](https://github.com/raghdafaris/iot-machine-kpi-pipeline) | Arduino Cloud sensor data → machine states, cycle counts, OEE → Grafana Loki; Docker + cron | Python |

## Research: outlier detection for big data

| Project | What it shows | Language |
|---|---|---|
| [An-Ensemble-Angle-Based-Outlier-Detection-for-Big-Data](https://github.com/raghdafaris/An-Ensemble-Angle-Based-Outlier-Detection-for-Big-Data) | Bagging + LSH + angle-based outlier scores + SVM (Springer, 2019) | MATLAB |
| [Clustering-Outlier-Detection](https://github.com/raghdafaris/Clustering-Outlier-Detection) | Bagging + LSH + K-means entropy scores + SVM, benchmarked against iForest, LOF and OCSVM | MATLAB |

## Folder → repository map

| Original folder | New repository |
|---|---|
| `1- SimplePlot-Overfitting`, `2-PolynomialRegression_AvoidOverFitting` | polynomial-regression-regularization |
| `3-GradientDescent` | gradient-descent-linear-regression |
| `3-KNNEvaluation of Different K Values and Distances` | knn-distance-metrics-evaluation |
| `4-WKNN_Paper_Code` | weighted-knn-imbalanced-data |
| `5-Random Forest Vs Decision Tree` | decision-tree-vs-random-forest |
| `7-Logistic Regression for Binary Classification` | logistic-regression-binary-classification |
| `8- Naive Bayes Classifier` | naive-bayes-classifier |
| `9-Bayes Network` | bayesian-network-structure-comparison |
| `10- Kmeans` | kmeans-normalization-impact |
| `11-SVMandKernals` | svm-kernels-hyperparameter-tuning |
| `12-Handling Imbalanced Data with SVM`, `13-AdaBoost-SVM` | adaboost-svm-imbalanced-data (corrected and extended) |

*These projects began in my M.Sc. at Amirkabir University (2017) and were revisited, documented and published as standalone projects in 2024–2026.*
