# langchain-course

Small LangChain demo that summarizes a biography using Google Gemini.

## Run

1. Install [uv](https://docs.astral.sh/uv/) (Python 3.14 is picked up automatically).
2. Get a free Gemini API key at https://aistudio.google.com/apikey.
3. Create a `.env` file in the project root:
   ```
   GOOGLE_API_KEY=your-key-here
   ```
4. Install dependencies and run:
   ```
   uv sync
   uv run main.py
   ```
