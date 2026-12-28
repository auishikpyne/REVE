# Speech Processing Toolkit: VAD, STT and Bangla Text Normalization

Small services and experiments I built in 2022 while working on speech technology at REVE Systems. Together they cover the steps around speech recognition (STT) and speech synthesis (TTS): cleaning audio, finding the parts that contain speech, transcribing them, and preparing Bangla text to be read aloud.

## In simple words

| Term | What it means | Where it is here |
|---|---|---|
| **Denoising** | Remove background noise from a recording | `denoiser_webrtcvad_api` |
| **VAD** (Voice Activity Detection) | Find when someone is speaking and skip the silence | `denoiser_webrtcvad_api` |
| **STT** (Speech-to-Text) | Turn each spoken segment into text | `denoiser_webrtcvad_api` (calls an external STT service) |
| **Text normalization** | Turn numbers and symbols into words so a TTS system can say them | `bangla_text_normalizer-api`, `reve`, `mochatest` |
| **Audio checks** | Confirm a file is valid and read its properties | `audio_check_api`, `mp3_specs`, `audio_specs_js` |

## How the speech pipeline works

```mermaid
flowchart LR
    A[Audio file] --> B[Denoise<br/>DeepFilterNet]
    B --> C[Detect speech<br/>WebRTC VAD]
    C --> D[Split into<br/>speech segments]
    D --> E[Transcribe<br/>STT service]
    E --> F[JSON: start, end, text]
```

1. **Denoise.** DeepFilterNet reduces background noise.
2. **Prepare.** Audio becomes 16-bit mono. Sample rates that WebRTC VAD does not support are converted to 16 kHz.
3. **Detect speech.** Audio is read in 30 ms frames. A 300 ms sliding window opens a segment when more than 90% of its frames contain speech, and closes it when more than 90% do not.
4. **Transcribe.** Each segment goes to an STT service.
5. **Return.** The API responds with timestamps and text for every segment.

Example response:

```json
[
  { "id": "SB_1", "start": 0.3, "end": 2.61, "text": "ইত্যাদি ইত্যাদি ইত্যাদি" }
]
```

### API endpoints (FastAPI, port 7777)

| Method | Endpoint | Input |
|---|---|---|
| `GET` | `/` | None (health check) |
| `POST` | `/get_denoised_segments/` | Audio file upload |
| `POST` | `/get_denoised_segments_from_path/` | JSON with a server file `path` |

## Bangla text normalization

A TTS system cannot pronounce "১৪৭৫৭০" until it is written out as words. The normalizer handles numbers, ordinals, dates, fractions and symbols.

| Input | Output |
|---|---|
| ৩৪ জন | চৌত্রিশ জন |
| ৮ম শ্রেণি | অষ্টম শ্রেণি |
| ২১শে ফেব্রুয়ারি | একুশে ফেব্রুয়ারি |
| ১৪৭৫৭০ টাকা | এক লক্ষ সাতচল্লিশ হাজার পাঁচশো সত্তর টাকা |

It exists as a Flask app (`bangla_text_normalizer-api`), a browser version (`reve`), and a JavaScript version with Mocha tests (`mochatest`).

## Project structure

| Folder | Purpose | Main tools |
|---|---|---|
| `denoiser_webrtcvad_api/` | Denoising, VAD and STT pipeline | FastAPI, DeepFilterNet, WebRTC VAD, pydub |
| `bangla_text_normalizer-api/` | Bangla text normalization web app | Flask, regex |
| `reve/` | Normalizer running in the browser | HTML, JavaScript |
| `mochatest/` | Normalizer unit tests | Mocha, Chai, Sinon, nyc |
| `audio_check_api/` | Checks whether an upload is a valid WAV file | Flask |
| `mp3_specs/` | Returns MP3 length, bit rate, sample rate and more | Flask, Mutagen, Docker |
| `audio_specs_js/` | Reads audio format metadata | Node.js, music-metadata |
| `audio_check/` | Notebooks exploring waveforms and audio properties | librosa, SciPy |

## Try the text normalizer

Use Python 3.12 or earlier, because the code imports the `crypt` module that Python 3.13 removed.

```bash
git clone https://github.com/auishikpyne/speech-toolkit.git
cd speech-toolkit/bangla_text_normalizer-api
pip install flask
python app.py
```

Then open http://localhost:5000.

## Current limitations

- The speech pipeline needs an STT service that is not included, and the DeepFilterNet command-line tool installed separately.
- Some scripts use fixed file paths from the original development machine. Change these before running them.
- Some round numbers are read in a colloquial form, for example ২৫০০ becomes "পঁচিশ শো".
- This is a record of development work, not a packaged product.

## Credits

The VAD segmentation is adapted from the example in [py-webrtcvad](https://github.com/wiseman/py-webrtcvad). Noise reduction uses [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet).

## Author

**Auishik Pyne** · [Portfolio](https://auishikpyne.github.io) · [LinkedIn](https://www.linkedin.com/in/auishikpyne/)
