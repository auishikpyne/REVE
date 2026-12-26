# Bangla Text Normalizer

A small Flask web app that turns Bangla numbers, ordinals, dates, fractions and symbols into words, so that a text-to-speech (TTS) system can read them aloud.

| Input | Output |
|---|---|
| ৩৪ জন | চৌত্রিশ জন |
| ৮ম শ্রেণি | অষ্টম শ্রেণি |
| ২১শে ফেব্রুয়ারি | একুশে ফেব্রুয়ারি |

## How it works

1. Regular expressions find ordinals, dates, fractions and currency symbols, and a dictionary replaces them.
2. The text is split on punctuation, and remaining known tokens are replaced.
3. Remaining numbers are converted using Bangla place values (শো, হাজার, লক্ষ).

## Run it

Use Python 3.12 or earlier.

```bash
pip install flask
python app.py
```

Then open http://localhost:5000.

| File | Purpose |
|---|---|
| `app.py` | Web routes |
| `extension.py` | Normalization rules |
| `data.py` | Word dictionaries |
