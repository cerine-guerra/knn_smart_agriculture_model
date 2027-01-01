<div align="center">
  <img src="./assets/banner.svg" width="100%" alt="Smart Agriculture Crop Recommendation Model" />
</div>

---

## 1. Project Introduction

A machine learning crop recommendation system and lightweight **Flask** web application that analyzes seven soil and climate parameters (**N, P, K, temperature, humidity, soil pH, and rainfall**) to recommend the most suitable crop for cultivation using the Kaggle [Crop Recommendation Dataset](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset).

## 2. Technology Stack

- **Machine Learning**: Python, Scikit-learn (KNN classifier), Pandas, NumPy, Matplotlib, Joblib
- **Web Serving**: Flask (`app.py`), HTML/CSS (`templates/index.html`, `static/styles.css`)

## 3. Repository Structure

```text
knn_smart_agriculture_model/
├── assets/
│   └── banner.svg                        # Repository header graphic
├── static/
│   └── styles.css                        # Frontend stylesheet
├── templates/
│   └── index.html                        # Crop recommendation input UI
├── app.py                                # Flask prediction server (/ and /predict)
├── Crop_recommendation.csv               # Training dataset (7 features + crop label)
├── knn_Smart_Agriculture_model.ipynb     # Primary KNN exploration & training notebook
├── knn-model.ipynb                       # Additional experimentation notebook
├── smart-agriculture.joblib              # Pre-trained model loaded by app.py
├── requirements.txt                      # Python dependencies
└── .gitignore
```

## 4. Installation & Execution

```bash
git clone https://github.com/cerine-guerra/knn_smart_agriculture_model.git
cd knn_smart_agriculture_model

python -m venv .venv
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000` in your browser, or send a JSON prediction request:

```bash
curl -X POST http://127.0.0.1:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"N": 90, "K": 43, "P": 42, "temperature": 20.8, "humidity": 82.0, "ph": 6.5, "rainfall": 202.9}'
```

## 5. Known Limitations & Future Improvements

- `app.py` expects features in `[N, K, P, temperature, humidity, ph, rainfall]` order to match the serialized `smart-agriculture.joblib` artifact.
- Future iterations can consolidate the duplicate notebooks/artifacts into a single reproducible scikit-learn `Pipeline` with automated input validation.
