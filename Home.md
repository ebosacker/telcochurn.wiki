# Project for SEIS 763 - Machine Learning - St. Thomas University - Data Science Master's Program - Instructor: Dr. Manjeet Rege

## Telco Churn Classification Project

### Requirements
This is a data science project to determine the classification of customer churn in an anonymous telecommunications company provided by IBM.

### We were tasked to:
Create a model which accurately determines whether or not a customer will leave the company. My specific tasks included:
* Researching solutions to the target class imbalance problem and exploring different sampling proportions using imbalanced-learn from sci-kit learn.
* Writing all the python code with the exception of the loop and pyplot visualization for the PCA dimensionality reduction technique.

### Approach
* Collect and import data from the provided CSV.
* Encode the 15 categorical features using one-hot-encoding.
* Combat the imbalanced distribution of the dependent feature (Churn- Yes/No) by creating two additional samples of the dataset and testing with a total of three datasets; original dataset, oversampled dataset, and undersampled dataset.
* Apply PCA, LDA, and Kernel-PCA dimensionality reduction techniques to each of the sampling techniques.
   - Determining the best value for n-components in PCA and Kernel-PCA by looping through values and testing with a logistic regression model.
* Run classification models on each combination of sampling and dimensionality reduction techniques.
   - Models used: Logistic Regression, Kernel SVM, k-NN, Decision Tree, and Random Forest Regression.
* Compare the classification rates and confusion matrices, and find the highest k-Fold Cross Validation mean to determine the optimum model.

### Observations
The following are the results of the highest classification rates per model.
* **Logistic Regression:** Original sample, no dimension reduction. Classification rate: .8041
* **Kernel SVM:** Original sample, LDA dimension reduction. Classification rate: .8012
* **k-NN:** Original sample, LDA dimension reduction. Classification rate: .8015
* **Decision Tree:** Oversampled, LDA dimension reduction. Classification rate: .8411
* **Random Forest Regression:** Oversampled, PCA dimension reduction. Classification rate: .8682

### Documents
* TelcoChurn.csv - The comma separated file containing attributes that describe customers in the anonymous telecommunications company.
* TelcoChurn_EB.ipynb - The python code for the project which produced the analyses used in the subsequent report.
* Telco Churn Prediction Report.pdf - The PDF of the project report describing the process of the project from start to finish.