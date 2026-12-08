# Noor Academy RAG Assistant

A Google Colab project that answers questions about Noor Academy and
machine learning notes by searching uploaded PDFs. The assistant uses
Gemini and LangGraph, with MCP tools for PDF search, document listing,
and library late fee calculations.

## Run in Google Colab

1. Open `noor_academy_rag.ipynb` in Google Colab.
2. Run the cells from top to bottom.
3. Upload your PDFs when prompted.
4. Enter your Gemini API key when prompted.

## Example questions

- What is overfitting? The assistant searches the uploaded notes and can
  cite the PDF name and page number.
- What is the fine for returning 2 books 3 days late? The fee calculator
  returns 120 rupees.
