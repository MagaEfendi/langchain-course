# LangChain Course

This project uses environment variables from a `.env` file, including `OPENAI_API_KEY` and optional `LANGSMITH_API_KEY`.

## Setup

1. Create or update the `.env` file in the project root.
2. Add your OpenAI key:

   ```env
   OPENAI_API_KEY=sk-REPLACE_WITH_YOUR_OPENAI_API_KEY
   ```

3. If you use LangSmith, also add:

   ```env
   LANGSMITH_API_KEY=lsv2_pt_REPLACE_WITH_YOUR_LANGSMITH_API_KEY
   ```

4. Activate the virtual environment and run your script:

   ```powershell
   & .\.venv\Scripts\Activate.ps1
   & .\.venv\Scripts\python.exe .\main.py
   ```

## Notes

- The `.env` file is included in `.gitignore`, so secrets should not be committed.
- Do not paste secret keys into shared chat or public repositories.
