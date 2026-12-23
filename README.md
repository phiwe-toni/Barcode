# Python Mini Projects

This repository contains small, independent notebook demonstrations. It is a
collection rather than a single application.

## Projects

| File | Description | Inputs |
| --- | --- | --- |
| `Barcode.ipynb` | Creates and displays a Code 128 barcode from text | Text entered when prompted |
| `Ai_chatbot.ipynb` | Experimental HR-policy PDF question-answering notebook | A policy PDF supplied by the user and an OpenAI API key |
| `Vehicle_ride.ipynb` | Basic ride-count calculations | Synthetic example rows defined in the notebook |
| `rolling_dice.ipynb` | Interactive dice-rolling demonstration | User input |

## Run

Open a notebook in Jupyter or Google Colab and run its cells in order. The
barcode notebook needs `python-barcode` and Pillow. The AI chatbot notebook
uses the LangChain/OpenAI/Chroma stack and is an older experiment; its
dependencies and imports may need updating before use with current releases.

The chatbot expects a PDF at the path configured in the notebook. Do not add
private company policy documents to this public repository.

## Credentials and safety

Never put API keys in notebook source or outputs. Set `OPENAI_API_KEY` in the
runtime environment or enter it through a hidden prompt. A credential was
previously committed in `Ai_chatbot.ipynb`; removing it from the current file
does not remove it from Git history. Revoke it with its provider and review
the repository's secret-scanning alert before reusing any credential.

This chatbot is a learning demo, not an HR policy authority. Verify answers
against the source document.
