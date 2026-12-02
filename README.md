Darb Fares and Refunds Assistant

An educational assistant that answers fare and discount questions in Arabic and English, checks trip status, calculates preliminary refund eligibility, and creates demo complaint tickets after confirmation.

## Technologies

- **LangChain and GPT-4o mini** interpret requests, select tools, and generate responses.
- **Hugging Face and Chroma** use multilingual embeddings to retrieve relevant policy sections for retrieval-augmented generation (RAG).
- **Pydantic and Python** validate extracted fields and apply refund rules.
- **Gradio and pandas** provide the chat interface and summarize evaluation results.

## How It Works

1. Load and index the active policy sections.
2. Screen the rider's message and identify the request. Extract the route and date for trip-related requests.
3. Answer policy questions with section references, or check trip status and apply the refund rules when requested.
4. Create an in-memory demo complaint ticket after the rider confirms the request.

## Run in Google Colab

1. Open `Darb_Fares_Refunds_Capstone (1).ipynb` in Colab.
2. Add `OPENAI_API_KEY` to Colab Secrets and grant the notebook access. This version uses `ChatOpenAI` with `gpt-4o-mini`.
3. Run the cells in order. The setup installs dependencies and downloads the course materials. The last cell launches a temporary public Gradio link. Use demo data only.

Example: `Can I get a refund for a delay on M2 on 2026-11-01? It was not announced in advance.`

## Evaluation Results

In the saved run, the Python refund rules passed 15 of 15 test cases. The assistant passed 3 of 10 cases at both retrieval depths (`k=2` and `k=4`). The synthetic trip data describes route-level conditions for a given day.

## Course

This project was developed as part of Building Applications on Language Models (AE-203) at SDAIA Academy.

[SDAIA ACADEMY GitHub]([https://github.com/SDAIAAcademy/ae-203](https://github.com/SDAIAAcademy))
