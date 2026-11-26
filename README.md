# ArabicSpeech: Arabic Reading Transcription & Comparison (prototype)

> First prototype of an automatic reading evaluator: transcribe an Arabic recording and measure how closely it matches the reference text.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Wav2Vec2-FFD21E?logo=huggingface&logoColor=black)

➡️ **The full version, with LLM scoring, audio quality checks and pronunciation correction, is [Audio_to_text](https://github.com/aya2ait/Audio_to_text).**

## How it works

1. **Speech-to-Text:** Arabic transcription with [`wav2vec2-large-xlsr-53-arabic`](https://huggingface.co/jonatasgrosman/wav2vec2-large-xlsr-53-arabic) (PyTorch, `librosa` at 16 kHz). Diacritics can optionally be removed.
2. **Comparison:** Arabic text cleaning, a similarity score (`difflib`), and a word-level diff showing common, missing and extra words.
3. **Feedback:** a short message based on the similarity score, served by a Flask API with a simple web page.

## Example

The full report is in [`rapports/rapport_comparaison.txt`](rapports/rapport_comparaison.txt).

| Metric | Value |
|---|---|
| Similarity | 76.5 % |
| Common words | 23 |
| Missing / extra words | 10 / 10 |

## Run

```bash
pip install flask torch transformers librosa numpy
cd "flask backend"
python app.py
```

Then open http://localhost:5000, upload a recording and paste the reference text.

## Structure

```text
flask backend/
├── app.py                              # Flask API (/evaluate)
├── arabic_audio_diacritizer_fixed.py   # Wav2Vec2 transcription
├── arabic_text_comparator.py           # cleaning + comparison
├── templates/ · static/                # web UI
Audios/ · textes/ · rapports/           # sample audio, text and report
```

---

**Authors:** Aya Ait Sidi Abdelkrim ([LinkedIn](https://www.linkedin.com/in/aya-ait-sidi-abdelkrim)) · [sabir7achraf](https://github.com/sabir7achraf)
