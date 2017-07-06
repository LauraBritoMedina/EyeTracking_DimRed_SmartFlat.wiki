Here we used 3 dimensionality reduction methods:

1. Random Forest
2. PCA
3. ICA

And 2 options of classifiers:

1. LDA
2. SVM

It was done this way with the aim of studying the characteristics of the features and their effect in classifiers of different complexity. The values of the hyperparamenters were selected from the iterative analysis of the classification results over the data WHITOUT dimensionality reduction (see lda_clf.py and svm_clf.py).

Ps: To modufy the hyperparamenters of the classifiers check Main_ICA, Main_PCA and Main_RF.
