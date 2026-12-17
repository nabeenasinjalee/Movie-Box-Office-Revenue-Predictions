Predicting Movie Box Office Revenue
Project Overview
•	This project predicts movie box office revenue using machine learning. It uses pre-release information such as budget, runtime, genre, production details and release date to identify factors associated with box office revenue.
•	Audience ratings, vote counts and popularity are explored during EDA but are excluded from the models because they are collected after release and would cause data leakage.
•	The project follows a complete machine learning workflow: data exploration, preprocessing, feature engineering, missing-value comparison, feature selection, hyperparameter tuning and final test-set evaluation.

Technologies and Libraries
•	Python 3
•	Jupyter Notebook / Google Colab
•	Pandas for data manipulation
•	NumPy for numerical computation
•	Matplotlib and Seaborn for visualisation
•	Scikit-learn for pipelines, feature selection, tuning and evaluation


Data
•	Data Source: TMDB Raw Movie Dataset (2010–2025) - 17,978 Records | Zenodo
•	The analysis uses ‘movies_raw.csv’ (17,978 rows × 16 columns). 

Installation and Requirements
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
OR 
create a ‘requirements.txt’ containing:
o	Pandas
o	Numpy
o	Matplotlib
o	Seaborn
o	scikit-learn



Model Evaluation
•	R²: proportion of revenue variation explained.
•	RMSE: average error that penalises large misses more heavily.
•	MAE: average absolute error in dollars.
Training and validation R² are compared to detect overfitting. The final test set also reports R² on the log scale.
Key Results
Final test-set performance:
	R2	RMSE ($)	MAE ($)	R2 (log scale)
Model				
Random Forest	0.5728	1.084545e+08	3.582275e+07	0.5608
Linear Regression	0.4579	1.221758e+08	4.125022e+07	0.5116
Lasso Regression	0.4553	1.224645e+08	4.127771e+07	0.5114


Conclusion
This project applies machine learning to movie box office revenue prediction using only pre-release information. Through EDA, careful handling of missing financial data, feature engineering, feature selection and hyperparameter tuning, it shows that a tuned Random Forest generalises best on unseen movies, while the linear models give a simpler but weaker baseline.
