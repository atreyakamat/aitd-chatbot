# College feedback classifier

Sorts student feedback automatically. Each message goes through three small machine learning models.

1. **Validity:** is it real feedback?
2. **Category:** which of 11 topics is it about?
3. **Sentiment:** is it positive, neutral or negative?

## Stack

Python, scikit-learn (SVM) and FastAPI. The trained models are in `models/`.

## Run it

```bash
pip install -r requirements.txt
```

`feedback_predictor_svm.py` holds the classifier that matches the trained files in `models/`. It loads them if they are there and trains new ones from `data/training_data.csv` if not:

```bash
python feedback_predictor_svm.py
```

The data file has the columns `id`, `feedback_message`, `valid_invalid`, `category` and `sentiment`.

## The API is not ready yet

There are two unfinished API versions:

- `src/api.py` (`POST /analyze`) loads files named `*_svm.pkl`, but the ones in `models/` are named `*_model.pkl`. The training scripts in `src/` create the `*_svm.pkl` files when you run them from inside `src/`.
- `api/main.py` (`POST /predict`) imports `feedback_predictor`, but the file is called `feedback_predictor_svm.py`.

`demo/` holds a small web page for trying the classifier through an API.
