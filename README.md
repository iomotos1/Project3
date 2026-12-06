# Project3

# Titanic survival with SVM: train, compare, deploy
1. `pip install flask scikit-learn pandas matplotlib`
2. `python train.py`   (cleans data, compares Decision Tree / Logistic Regression / KNN / SVM, saves model.pkl + scaler.pkl + meta.json)
3. `python test_api.py` (sends every held-out real row to /predict and scores it)
4. `python app.py`
`features.py` is shared by training and the API so inputs get identical engineering, dummies and scaling.
