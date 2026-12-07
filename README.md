# Place Name Identification from Natural-Language Sentences

Finds the place names (cities, states, countries) mentioned in a sentence, including **Hindi–English code-mixed** text and **misspelled** names, and shows the result in a Streamlit app.

Example: *"Which has higher average temperature in June, AHmedabad or Gandhinagar"* → `Ahmedabad`, `Gandhinagar`

## How it works
1. **Named Entity Recognition**
   - Spark NLP pipeline with a pretrained BERT token classifier for Hindi/English NER (`bert_token_classifier_hi_en_ner`)
   - A fine-tuned Hugging Face token-classification model
2. **Fuzzy matching:** detected names are matched against a list of Indian cities, states and countries (`Data/*.csv`) with Levenshtein distance, so spelling mistakes like "amdavad" still resolve.
3. **Streamlit UI:** type a sentence, see the places found.

## Repository
| File | Purpose |
|---|---|
| `app.py` | Streamlit app (NER + fuzzy matching) |
| `main.ipynb` | End-to-end pipeline experiments |
| `dataGeneration.ipynb` | Builds training/eval data |
| `fuzziness.ipynb` | Fuzzy-matching experiments |
| `streamlit.ipynb` | Running the app from Colab |
| `Data/` | cities, states, countries lists |

## Tech
Python · Spark NLP / PySpark · Hugging Face Transformers · python-Levenshtein · Pandas · Streamlit

## Run it
The project was built in Google Colab. `app.py` loads a fine-tuned model checkpoint from Google Drive (`checkpoint` path in `load_spark_nlp_model`), so point that path to your own trained checkpoint first.
```bash
pip install streamlit spark-nlp pyspark transformers python-Levenshtein pandas
streamlit run app.py
```

## License
GPL-3.0 (see [LICENSE](LICENSE)).
