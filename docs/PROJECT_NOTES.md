# Project Notes

- Team: 7
- Project: Neural Machine Translation for English, Bato Bikol, and Caramoran Bikol
- Base model: facebook/nllb-200-distilled-600M
- Fine-tuning method: LoRA
- Supplied corpus workbook: 2,000 rows; columns English, Bato, Caramoran
- Notebook: notebooks/inflation_final.ipynb
- Backend: main.py (FastAPI)
- Frontend: index.html
- Adapter: artifacts/final_lora_adapter/

Before final submission, confirm the dataset row-count statement and the language-code mapping in the notebook/API are consistent with the intended experiment.
