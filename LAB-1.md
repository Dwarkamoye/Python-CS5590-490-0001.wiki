Team Members:

Kruthika Basvankote channappa(4)

Dwarkamoye Mohanty (25)

Bhavaz Akula (2)

Source Code : [View Source Code](https://github.com/Dwarkamoye/Python-CS5590-490-0001/tree/master/Lab-1)

Vedio Link: 

**Introduction:**

The assignment is targeted to cover python fundamentals and trying hands on machine learning models with different dataset. Python is a deciphered, abnormal state, universally useful programming language. Made by Guido van Rossum and first discharged in 1991, Python's plan reasoning stresses code intelligibility with its outstanding utilization of critical whitespace. Supervised learning is the place you have input factors (x) and a yield variable (Y) and you utilize a calculation to take in the mapping capacity from the contribution to the yield. Unsupervised learning is the place you just have input information (X) and no relating yield factors.

**Objectives:**

* Creating list, tuple, dictionaries to do operations.
* Training classifier or model with different dataset and check the accuracy score for each model.
* Creating multiple regression and evaluating the model with R2 and RMSE score.
* Using a clustering algorithm on a dataset to find the distribution of data across clusters i.e. Unsupervised approach.

**Methods:**

* Created Python file using PyCharm IDE.
* Downloaded the dataset from Kaggle.
* Trained model with that dataset.
* Plotted using matplotlib. 

Workflow:

1. Create a dictionary with keys as names and values as list of (subjects, marks)in sorted order.

Code:[view code](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/1.py)

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/1_1.PNG?raw=true)

Output:

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/1_2.PNG?raw=true)

2. Given a string, find the longest substrings without repeating characters along with the length as a tuple 

   code:[view code](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/2.py)

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/2_1.PNG?raw=true)

    output:

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/2_2.PNG?raw=true)

3. Write a python program to create Library Management System(eg: Student, Book, Faculty, Department etc.)

   code:[view code](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/library.py)

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/3_1.PNG?raw=true)

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/3_2.PNG?raw=true)

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/3_3.PNG?raw=true)

   output:

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/3_4.PNG?raw=true)

4.  Create Multiple Regression by choosing a dataset of your choice (again beforeevaluating, clean the data set with the 
    EDA learned in the class). Evaluate the model using RMSE and R2 and also report if you saw any improvement before and 
    after the EDA.

   code:[view code](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/MultipleRegression.py)

   Datasets used: [50_Startups.csv](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Datasets/50_Startups.csv)

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/4_1.PNG?raw=true)
![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/4_2.PNG?raw=true)
![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/4_3.PNG?raw=true)

output: RMSE and R2 score is defined.

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/4_4.PNG?raw=true)

5. Perform exploratory data analysis on the data set (like Handling null values, removing the features not correlated to 
   the target class, encoding the categorical features, ...) and apply the three classification algorithms Naïve Baye’s, 
   SVM and KNN on the chosen data set and report which classifier gives better result.  

   code:[view code](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/classifier.py)

  Dataset used: [cancer.csv](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Datasets/cancer.csv)

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/5_1.PNG?raw=true)
![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/5_2.PNG?raw=true)
![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/5_3.PNG?raw=true)

  output: **clearly KNN gives better accuracy for the dataset used**

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/5_4.PNG?raw=true)

6. Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn.Report which K is the best using 
   the elbow method.Evaluate with silhouette score or other scores relevant for unsupervised approaches (before                          
   applying clustering clean the data set with the EDA learned in the class)

  code:[view code](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/kmeans.py)

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/6_1.PNG?raw=true)
![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/6_2.PNG?raw=true)


 output:

  plotter view:

  Elbow method:

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/6_3.PNG?raw=true)

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/6_4.PNG?raw=true)

siloutte score: clearly the silhoutte score improves with the cluster number

![](https://github.com/Dwarkamoye/Python-CS5590-490-0001/blob/master/Lab-1/Documentation/screenshot/6_5.PNG?raw=true)

**Conclusion:**

We have completed the assignments covering fundamentals of python and have trained classifier with models like SVM, KNN, Naïve Byes. We have also applied Kmeans clustering and plotted the clusters successfully. We have also created Multiple regression and evaluated R2, RMSE scores successfully.

**References:**

* https://www.kaggle.com/








   

