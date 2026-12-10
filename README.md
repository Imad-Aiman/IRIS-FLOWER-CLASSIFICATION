<h1>Iris Flower Classification</h1>
A machine learning project that classifies Iris flowers into one of three species — Iris-setosa, Iris-versicolor, or Iris-virginica — using measurements of their sepals and petals. The project uses the K-Nearest Neighbors (KNN) classification algorithm.


Project Overview
The objective of this project is to build and evaluate a machine learning model that predicts the species of an Iris flower from four numerical features:

Sepal length
Sepal width
Petal length
Petal width
The notebook follows a basic machine learning workflow: loading and exploring the dataset, separating features and target labels, splitting the data into training and testing sets, training a KNN classifier, and evaluating its predictions.

Dataset
The notebook loads the dataset from a file named IRIS.csv.

The dataset contains 150 rows and 5 columns:

Column	Description
sepal_length	Length of the sepal
sepal_width	Width of the sepal
petal_length	Length of the petal
petal_width	Width of the petal
species	Iris flower species (target label)
The dataset contains three target classes:

Iris-setosa
Iris-versicolor
Iris-virginica
The notebook's initial inspection reports no missing values in any of the five columns.

Technologies and Libraries
Python – Programming language
Pandas – Dataset loading and manipulation
Matplotlib – Data visualization
Seaborn – Exploratory data analysis and pair plot
Scikit-learn – Train/test splitting, KNN model, and evaluation metrics
Jupyter Notebook / Google Colab – Development environment
Project Workflow
Import libraries – Import Pandas, Matplotlib, Seaborn, and the required Scikit-learn tools.
Load the dataset – Read IRIS.csv into a Pandas DataFrame.
Explore the data – Inspect the first records, dataset information, dimensions, missing values, and descriptive statistics.
Visualize the data – Create a Seaborn pair plot, using species to distinguish the three flower classes.
Separate features and target
X: the four sepal and petal measurements.
Y: the species column.
Split the dataset – Use train_test_split with test_size=0.2 and random_state=42. This creates 120 training records and 30 testing records.
Train the model – Fit a K-Nearest Neighbors classifier with n_neighbors=3.
Evaluate the model – Predict the test labels and calculate accuracy and a classification report.
Test a new entry – Pass a new flower's measurements to the trained model and predict its species.
Machine Learning Model
The project uses K-Nearest Neighbors (KNN) from sklearn.neighbors.

m = KNeighborsClassifier(n_neighbors=3)
m.fit(X_train, Y_train)

Y_pred = m.predict(X_test)
The classifier uses the three nearest training samples to determine the predicted flower species.

Results
The notebook reports the following results on the 30-record test set:

<details> <summary><strong>Test accuracy and classification report</strong></summary>
Accuracy: 100% (1.00)

Species	Precision	Recall	F1-score	Support
Iris-setosa	1.00	1.00	1.00	10
Iris-versicolor	1.00	1.00	1.00	9
Iris-virginica	1.00	1.00	1.00	11
Overall accuracy			1.00	30
</details>
These are the results recorded in the uploaded notebook for the specified train/test split. Results may vary if the dataset or split configuration changes.

Example Prediction
The notebook tests the trained model with this sample:

Feature	Value
Sepal length	6.1
Sepal width	2.8
Petal length	4.7
Petal width	1.2
Predicted species: Iris-versicolor

Installation and Usage
1. Clone the repository
Replace the repository URL below if you are uploading this project to a different repository.

git https://github.com/Imad-Aiman/IRIS-FLOWER-CLASSIFICATION
cd IRISFLOWERCLASSIFICATION
2. Install the required libraries
pip install pandas matplotlib seaborn scikit-learn jupyter
3. Add the dataset
Place IRIS.csv in the project directory. The uploaded notebook currently reads the dataset from /content/IRIS.csv, a path commonly used in Google Colab.

If you are running the notebook locally, change the loading statement to:

i = pd.read_csv("IRIS.csv")
4. Run the notebook
Open the notebook in Jupyter:

jupyter notebook
Then open IRISFLOWERCLASSIFICATION.ipynb and run the cells in order. You can also upload the notebook and dataset to Google Colab.

Repository Structure
.
├── IRISFLOWERCLASSIFICATION.ipynb
├── IRIS.csv
└── README.md

Make sure the dataset file is included in your repository if its source and license allow redistribution.

Future Improvements
Compare KNN with other classification algorithms.
Experiment with different values of n_neighbors.
Use cross-validation to assess model performance more robustly.
Add a confusion matrix to visualize classification results.
Explore feature scaling and its effect on KNN performance.
Project: Iris Flower Classification
Algorithm: K-Nearest Neighbors (KNN)
## Author

**Imad Aiman**

GitHub: [Imad-Aiman](https://github.com/Imad-Aiman)

---

**If you find this project interesting, feel free to explore the notebook and suggest improvements!**





