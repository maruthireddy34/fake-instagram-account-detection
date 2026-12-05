# Fake Instagram Account Detection Using ML

Detects fake Instagram accounts from behavioral data, with a Flask web app to test accounts.

## Tech Stack
Python, Pandas, NumPy, scikit-learn, TensorFlow, Flask

## Models Used
- Random Forest
- SVM
- Deep Neural Network (DNN)

## Results
- Best model: Random Forest
- Accuracy: 97%

## Project Files
- `fake_account_detection.ipynb`: model training and evaluation
- `app.py`: Flask web app
- `fakeuseridentificatio.csv`: dataset
- `spam_detection.pkl`: trained model
- `templates/`, `static/`: web app pages and assets

## How to Run
1. Clone the repo
2. pip install pandas numpy scikit-learn tensorflow flask
3. Open the notebook and run all cells
4. Run `python app.py` to start the web app
