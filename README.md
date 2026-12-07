# Mushroom-Knn-Classification
A machine learning project which explores K-nn classification using the UCI mushroom dataset to classify mushrooms as poisonous or edible. This repository includes a model with and a model without the odour feature


research question:

How does k-nearest neighbour classification distinguish between poisonous and edible mushrooms based on visual characteristics compared to baseline rules, measured by recall?



-Model B used the K-NN classification algorithm from Scikit-learn an 21 attributes, including odour as a feature. The model's K value and results served as the internal baseline while we investigated the effects of relying solely on visual features. We cross-validated this model to calculate the baseline K. 


-Model A used the same code, the only difference being was the removal of the odour attribute. This model formed the main experiment, it  provided evidence on whether visual features alone could produce reliable, accurate results.

Requierments:

-Pandas library 

-NumPy library 
 
-Matplotlib library version 3.11.2 

-SciKit-Learn library 

- The agaricus-lepiota.data and the agaricus-lepiota.name files



references: 

GeeksforGeeks (2020). Splitting data for machine learning models. [online] GeeksforGeeks. Available at: https://www.geeksforgeeks.org/machine-learning/splitting-data-for-machine-learning-models/ [Accessed 6 Dec. 2026].

scikit-learn (n.d.-a). Sklearn.Neighbors.KNeighborsClassifier — Scikit-learn 0.22.1 documentation. [online] Scikit-learn.org. Available at: https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html [Accessed 3 Dec. 2026].


scikit learn (n.d.-b). 3.1. Cross-validation: Evaluating estimator performance — Scikit-learn 0.21.3 documentation. [online] Scikit-learn.org. Available at: https://scikit-learn.org/stable/modules/cross_validation.html [Accessed 5 Dec. 2026].

Scikit-learn (n.d.-c). 6.1. Pipelines and composite estimators. [online] scikit-learn. Available at: https://scikit-learn.org/stable/modules/compose.html [Accessed 5 Dec. 2026].

Scikit-learn (n.d.-d). Sklearn Preprocessing OneHotEncoder — Scikit-learn 0.22 documentation. [online] Scikit-learn.org. Available at: https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.OneHotEncoder.html [Accessed 5 Dec. 2026].

Scikit-learn (n.d. -e). 5.2. Permutation feature importance. [online] skikit-learn. Available at: https://scikit-learn.org/stable/modules/permutation_importance.html [Accessed 5 Decc. 2026]