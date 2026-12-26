# ResearchLens

**AI-powered research paper learning and literature review assistant**

ResearchLens uses Retrieval-Augmented Generation (RAG) to help researchers understand and compare PDF research papers through evidence-grounded answers and page-level citations.

## Features

- Upload and process multiple research papers.
- Ask focused questions about individual papers.
- Compare two papers using evidence retrieved from both.
- Inspect retrieved passages, page references and similarity scores.
- View processed papers and text chunk statistics in the research library.

## Architecture

```mermaid
flowchart TD
    A[PDF research papers] --> B[PyMuPDF text extraction]
    B --> C[Page-aware chunking]
    C --> D[SentenceTransformer embeddings]
    D --> E[FAISS index]
    Q[User question] --> F[Query embedding]
    F --> G[Similarity search]
    E --> G
    G --> H[Retrieved evidence and page labels]
    H --> I[OpenRouter LLM]
    Q --> I
    I --> J[Answer with citations]
    H --> K[Evidence inspection]
    J --> L[Streamlit interface]
    K --> L
```

## Technology stack

| Component | Technology |
| --- | --- |
| Language | Python |
| User interface | Streamlit |
| PDF extraction | PyMuPDF |
| Embeddings | SentenceTransformers — all-MiniLM-L6-v2 |
| Vector search | FAISS IndexFlatIP |
| LLM access | OpenRouter API |
| Development environment | Google Colab |

## Implementation details

| Parameter | Configuration |
| --- | --- |
| Embedding dimension | 384 |
| Chunk size | 120 words |
| Chunk overlap | 30 words |
| Similarity | Inner product of normalized embeddings (cosine similarity) |
| Single-paper retrieval | Top 4 chunks |
| Paper comparison | Top 3 chunks per paper |
| LLM routing | openrouter/auto |
| Answer temperature | 0.2 |
| Maximum answer tokens | 1024 |

Page-aware chunking preserves source references. Normalized embeddings support semantic retrieval, and the retrieved evidence is supplied to the language model with instructions to cite the corresponding paper and page. The system uses pretrained models rather than training a new model.

## Getting started

1. Open the ResearchLens notebook in this repository using Google Colab.
2. Connect to a Python runtime (CPU is sufficient for small collections).
3. Create an API key at [OpenRouter](https://openrouter.ai/keys).
4. Run the complete notebook cell. Dependencies are installed automatically.
5. Enter your API key when prompted. Do not commit credentials.
6. Open the generated Streamlit application link.
7. Upload PDFs and select **Process Research Papers**.
8. Use Research Chat, Compare Papers or Research Library.

Internet access, valid API credentials and sufficient API credits are required. Colab proxy access depends on runtime availability; the notebook is a demonstration environment, not a production deployment.

## Application screenshots

### Dashboard
![ResearchLens dashboard](screenshots/01_dashboard.png)

### Research Chat
![Evidence-grounded research chat](screenshots/02_research_chat.png)

### Compare Papers
![Research paper comparison](screenshots/03_paper_comparison.png)

### Research Library
![Research paper library](screenshots/04_research_library.png)

## Limitations and future work

- Scanned PDFs without extractable text require OCR, which is not currently implemented.
- Figures, equations and complex tables may not be faithfully represented by text extraction.
- Retrieved passages may be incomplete or irrelevant; citations are prompted rather than independently validated.
- Paper indexes are held in session state and are not persisted across runtime resets.
- Automatic model routing can affect response consistency and cost.
- Planned evaluation: retrieval Hit@k and MRR, citation correctness, answer faithfulness and latency. Formal benchmark results are not yet reported.

## Academic context

Developed as an M.Tech research project at Delhi Technological University (DTU), Department of Information Technology, to explore practical applications of RAG in research paper understanding and literature review.
