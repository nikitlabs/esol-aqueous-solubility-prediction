# Predicting Aqueous Solubility of Molecules Using the ESOL Dataset



### 

### Project Description:



This project predicts the aqueous solubility of chemical compounds using the ESOL (Delaney) dataset. The dataset contains molecular structures along with their experimentally measured solubility values (log solubility in mols/L) and other molecular properties. The project uses cheminformatics techniques to convert molecular structures (SMILES strings) into numerical representations such as Morgan fingerprints, which are then combined with other numeric molecular descriptors. A Random Forest regression model is trained to estimate solubility values, and its performance is evaluated using metrics such as Root Mean Squared Error (RMSE).



### Dataset Description:



The project uses the ESOL (Estimated Solubility) dataset, originally compiled by Delaney and later included in the MoleculeNet benchmark suite. This widely used regression dataset contains solubility data (in log mols per liter) for 1,128 small organic compounds, each represented by its SMILES string and corresponding experimental aqueous solubility values. MoleculeNet provides standardized benchmark splits and evaluation metrics, making the dataset particularly useful for consistent comparison of molecular machine learning models.





### Requirements and Dependencies:



Make sure the following Python libraries are installed before running the project:



* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* rdkit





### How to run:



* Clone this repository to your local machine
* Navigate to the project directory
* (Optional) Create and activate a virtual environment
* Install dependencies
* Run notebook (solubility\_predictor.ipynb)



### Project Workflow:



The project began with an analysis of the relationship between the available numerical features and the target variable, solubility, while temporarily ignoring the SMILES column. Correlation plots and distributions were examined to identify potentially useful predictors. A baseline model was then built using only these numerical descriptors, testing multiple regression algorithms including Linear Regression, Decision Tree Regressor, and Random Forest Regressor. Among these, the Random Forest Regressor delivered the most accurate predictions and was selected as the baseline model.



Next, the SMILES (Simplified Molecular Input Line Entry System) strings were converted into RDKit molecule objects. From these, Morgan fingerprints (radius=2, 1024-bit) were computed to capture structural information about each molecule. These fingerprints were then combined with the original numerical descriptors, creating a richer feature set. The Random Forest Regressor was retrained on this combined dataset, leading to a more robust and accurate solubility prediction model.



### Result:



Final test RMSE :  0.8110549378734253













