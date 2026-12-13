# Crop Recommendation

Suggests a crop from soil and weather readings.

## How it works

- Data: `Data/Crop_recommendation.csv` (2,200 samples)
- Inputs: nitrogen, phosphorus, potassium, temperature, humidity, pH, rainfall
- Model: logistic regression, served by a Streamlit app (`deployment.py`)

## Run it

```bash
pip install pandas scikit-learn streamlit streamlit-option-menu
streamlit run deployment.py
```
