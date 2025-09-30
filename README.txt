Support Bot Agent - README

How to run:
1. Install dependencies:
   pip install transformers sentence-transformers PyPDF2 torch

2. Run the notebook (or these cells) in order.
   The first time you run the QA and embedding models they will download weights.

3. Provide your document:
   - For PDF: set document_path to 'yourfile.pdf'
   - For TXT: set document_path to 'yourfile.txt'
   The notebook includes a sample 'faq.txt' to test immediately.

Outputs:
- Console shows initial & updated responses for sample queries.
- Log file: support_bot_log.txt (detailed actions, decisions & feedback).

Notes:
- Out-of-scope detection: uses cosine similarity threshold (default 0.20).
- Feedback is simulated randomly; adjust `get_feedback` for deterministic testing.

