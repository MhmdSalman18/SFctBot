#  


## Files

- `response.
- `test_faq.py` - Reads and prints all questions and answers from `data/faqs.json`.
- `data/faqs.json` - Sample college FAQ questions and answers in JSON format.

## Requirements

- Python 3
- `requests` (`pip install requests`)
- Ollama running locally with the `llama3.2:1b` model (`ollama pull llama3.2:1b`)

## Usage

 all FAQs:

```bash
python test_faq.py
```

Run the Ollama request:

```bash
python app.py
```
