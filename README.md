# LLM-based Sentiment Classifier for News Comments (Gemini)

This project uses Google AI Studio's Gemini API to classify the sentiment of
news article comments (positive, neutral, negative) and logs results to a CSV.

## What it does

- Reads comments from `data/news_comments_real.csv` (must have at least a `comment_text` column).
- Uses a Gemini model (e.g., `gemini-2.0-flash`) to:
  - Assign a sentiment label: `positive`, `neutral`, or `negative`
  - Estimate a confidence score between 0 and 1
- Writes results to `data/news_comments_with_sentiment_gemini.csv` with:
  - `sentiment`
  - `sentiment_confidence`
  - `model_used`
  - `classified_at`

## Setup

1. Create a virtual environment and install dependencies:

   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   pip install jupyter google-genai python-dotenv pandas tqdm
