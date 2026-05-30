# Multimodal RAG - TCS Financial Analysis

This repository contains a Jupyter notebook for a multimodal retrieval-augmented generation (RAG) workflow applied to TCS financial content.

## Overview

The notebook `tcs_finacial.ipynb` demonstrates how to:

- transcribe an earnings call audio file using `whisper`
- convert a PDF press release into images using `pdf2image`
- encode text and images with a CLIP-based `SentenceTransformer`
- perform retrieval using cosine similarity across audio transcript chunks and document images
- build a contextual prompt for a generative model
- query Google Gemini via the OpenAI-compatible API endpoint

## Key Components

- **Audio transcription**: Whisper model `large-v3-turbo`
- **Text embedding**: `sentence-transformers` with `clip-ViT-B-32`
- **PDF processing**: `pdf2image` and `poppler-utils`
- **Retrieval**: cosine similarity across text and image embeddings
- **LLM response**: Gemini 3.5 flash via `openai` Python client

## Files

- `tcs_finacial.ipynb` - main notebook with the complete step-by-step workflow

## Setup

1. Install required packages:

```bash
pip install langchain-community langchain-google-genai langchain sentence-transformers pdf2image Pillow==11.3.0 openai-whisper
```

2. Install `poppler-utils` if needed (Linux/Colab example shown in the notebook):

```bash
sudo apt-get install poppler-utils -y
```

3. Set your Google AI API key:

- The notebook uses `GOOGLE_API_KEY` from the environment.
- You can also enter it interactively with `getpass`.

4. Place your audio and PDF files in the notebook working directory:

- `Archived webcast of TCS Earnings Conference Call Q4 FY26.mp3`
- `Press Release - INR.pdf`

## Usage

Open `tcs_finacial.ipynb` in Jupyter or Colab and execute the cells in order.

1. install dependencies
2. provide `GOOGLE_API_KEY`
3. transcribe the earnings call
4. chunk and embed transcript text
5. convert PDF pages to images and embed them
6. compute similarities for a query
7. prepare the prompt and request Gemini responses

## Notes

- The notebook uses the Colab-style directory change line `cd /content/drive/MyDrive/RAG/capastone_tcs_finacial`; update this path to match your local environment.
- The LLM prompt is built from top retrieved audio/text chunks and image data.
- This project is intended as a prototype for multimodal finance question answering.

## License

This repository is provided as-is for experimental use.
