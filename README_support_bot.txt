
Support Bot - README

How to run:
1. Install dependencies: pip install transformers sentence-transformers PyPDF2 torch
2. Run this script in a Python environment (Jupyter or plain Python).
3. When prompted, provide the path to your PDF or TXT file.
4. Ask questions interactively. Type 'exit' to quit.

Output:
- The script writes logs to support_bot_log.txt in the current directory.

Notes:
- If sentence-transformers or transformers aren't available, the agent falls back to keyword search and returning the matched section.
- The bot returns 'sorry i dont have answer for this question' if the document does not contain relevant information.
