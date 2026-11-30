# Hallucination Analysis of a Retrieval-Grounded Educational Literacy Assistant

> **Academic learning activity — not a full research study.** The professor provided the notebook/code and the OpenLearn source materials for this assignment. The goal was to learn retrieval-augmented generation (RAG), document chunking, embeddings, retrieval, prompt grounding, and hallucination analysis by following the supplied workflow. The supplied code is not presented as independently authored.

## Project snapshot

| | |
|---|---|
| **Task** | Build and inspect a RAG assistant that answers English literacy questions from course documents and examine responses to unsupported questions |
| **Algorithm(s)** | Retrieval-augmented generation (semantic vector retrieval with a generative language model); nearest-neighbor retrieval |
| **Data** | Open University OpenLearn weekly PDF materials, identified in the paper as `OU_Source_Wk1.pdf`, `OU_Source_Wk2.pdf`, and `OU_Source_Wk4.pdf`; they are not included in this repository |
| **Target** | No supervised prediction target; the output is a text answer grounded in retrieved document passages |
| **Workflow** | Load PDFs, split text into chunks, embed with `all-MiniLM-L6-v2`, index in ChromaDB, retrieve context, generate answers with Groq-hosted `openai/gpt-oss-20b`, and inspect in-domain/out-of-domain behavior |
| **Reported results** | The paper reports an 80% grounded-response rate and 20% hallucination rate across 10 query runs (baseline and ungrounded configurations); the notebook's saved outputs are a separate run and are not the basis for those percentages |
| **Tools** | Python, Google Colab, LangChain, Hugging Face sentence embeddings, ChromaDB, Groq API, PyPDFLoader |
| **Scope** | Course activity focused on RAG concepts, literacy-document retrieval, prompt grounding, and qualitative hallucination analysis |

**View the activity paper:** [Open the PDF](PT-M1-RAG_BILLONES.pdf)  
**Open the notebook:** [PT_M1_RAG_Billones.ipynb](PT_M1_RAG_Billones.ipynb)

## Abstract

This course activity explores a retrieval-augmented generation pipeline for an educational English literacy assistant. The notebook loads OpenLearn PDF material, splits it into overlapping text chunks, creates sentence embeddings, stores them in ChromaDB, and retrieves relevant passages to provide context to a Groq-hosted language model. The paper reports an 80% grounded-response rate and a 20% hallucination rate across its baseline and ungrounded query sets, with problematic outputs associated with image content in the source materials. The professor supplied the notebook/code and source materials. These reported instructional results have not been independently validated, and the paper's settings do not fully match the notebook or its saved outputs.

## 1. Introduction

Retrieval-augmented generation (RAG) combines information retrieval with text generation. A retriever selects document passages relevant to a user's question and supplies them as context to a language model. This activity applies that pattern to literacy materials covering reading, academic citation, and essay writing. Its learning objective is to understand the stages of a RAG workflow and observe how source quality, chunking, retrieval settings, prompts, and generation parameters can affect answers.

## Materials and attribution

The **professor provided the starter notebook/code and the assignment's source materials**. The supplied code is not claimed as independently authored. The learning objective was to follow the provided workflow, understand the concepts, and interpret the analysis.

The notebook loads PDF files from a folder named `my_data/` using `DirectoryLoader` and `PyPDFLoader`. The paper identifies the source PDFs as `OU_Source_Wk1.pdf`, `OU_Source_Wk2.pdf`, and `OU_Source_Wk4.pdf`. **Those source PDFs are not present in this repository**, so the notebook cannot recreate its document index from the repository contents alone. No XLSX workbook is identified or used by the attached notebook; this activity uses PDF inputs.

## 2. Methods

### Data and features

The materials are Open University OpenLearn course PDFs. They cover literacy skills including understanding vocabulary, using and citing sources, and constructing and summarizing essays. The activity does not use a tabular dataset or labeled examples.

| Data role | Fields / details |
|---|---|
| Retrieved content | Text extracted from source PDF pages and split into chunks |
| Target (`y`) | Not applicable; the system generates a natural-language answer rather than predicting a labeled class or value |
| Source | Open University OpenLearn weekly PDFs (`OU_Source_Wk1.pdf`, `OU_Source_Wk2.pdf`, `OU_Source_Wk4.pdf`), professor-provided for the course activity; files are absent here |

### Preparation and modeling workflow

The notebook's saved workflow performs the following steps:

1. Installs the LangChain, ChromaDB, PDF parsing, and Groq integration packages.
2. Reads PDF files from `my_data/` and splits document text into 500-character chunks with a 60-character overlap.
3. Creates embeddings using `all-MiniLM-L6-v2` and stores them in ChromaDB.
4. Configures retrieval with `k=4` and sends retrieved context to `openai/gpt-oss-20b` through Groq.
5. Runs example queries and prints the generated answer and retrieved source paths.
6. Compares paper-reported baseline and ungrounded query outcomes, including grounded and hallucinated responses.

### Technologies

- **Python** for document processing and pipeline orchestration.
- **Jupyter Notebook / Google Colab** for the guided workflow; the notebook mounts Google Drive and requests a Groq API key.
- **LangChain** for PDF loading, text splitting, embeddings/vector-store integration, prompts, and RAG chains.
- **Hugging Face `all-MiniLM-L6-v2`** for text embeddings and **ChromaDB** for vector storage and retrieval.
- **Groq API** with `openai/gpt-oss-20b` for answer generation.

## 3. Results

The following percentages are **reported in the paper**, not independently recalculated from the repository. The paper's comparison table describes five baseline and five ungrounded queries and labels one query in each group as hallucinated.

| Run / measure | Grounded responses | Hallucinated responses |
|---|---:|---:|
| Baseline and ungrounded runs combined (paper-reported) | 8/10 (80%) | 2/10 (20%) |

The paper attributes the problematic outputs to image content in the source documents that was not adequately represented in extracted text. These results describe the small instructional query set and should not be treated as a general performance estimate.

### Reproducibility note

The paper and notebook do not describe one fully consistent configuration. The paper reports chunk overlap of 60–70 characters, top-k of 3–5, and temperature 0.3 for its selected configuration. The notebook's visible code sets overlap to 60, retrieval `k=4`, and temperature 1.0. The notebook's saved output also shows 177 loaded documents and 458 chunks, with example outputs that do not match the paper's 10-query evaluation table. Reproducing the paper's percentages would require the missing source PDFs, the exact query set and configurations, and the corresponding execution environment and API/model availability.

## 4. Discussion and limitations

The activity demonstrates how retrieved passages can provide context for an educational language model and how prompt design and generation settings can influence responses. It also illustrates that source documents containing images or otherwise difficult-to-extract content may leave gaps in the text available to retrieval.

This is a **course learning activity**, not a fully fledged research study. The professor supplied the source materials and starter code, and the assignment focused on learning the concepts and following the workflow. The source PDFs are missing from this repository; the paper's reported percentages come from a small set of queries; saved notebook outputs do not reproduce the paper's reported experiment; and model/API behavior may vary over time. The results have not been independently validated.

## Reproduction

Open [`PT_M1_RAG_Billones.ipynb`](PT_M1_RAG_Billones.ipynb) in Google Colab or a compatible Jupyter environment. Place the required OpenLearn PDF files in a `my_data/` directory so the notebook can load them. **The required PDFs are not included in this repository.** The notebook also requires a Groq API key; enter it through the notebook's hidden prompt and do not commit or share the key.

The notebook installs its dependencies in its first code cell. Its listed packages include `langchain`, `langchain-classic`, `langchain-community`, `langchain-groq`, `langchain-huggingface`, `chromadb`, `pypdf`, `unstructured`, and `opentelemetry-sdk` / `opentelemetry-api`. Run cells in order. Results can differ from the paper because the visible notebook settings, saved outputs, source availability, and external model/API behavior differ or may have changed.

## Repository files

| File | Purpose |
|---|---|
| [`PT_M1_RAG_Billones.ipynb`](PT_M1_RAG_Billones.ipynb) | Professor-provided notebook used for the learning activity |
| [`PT-M1-RAG_BILLONES.pdf`](PT-M1-RAG_BILLONES.pdf) | Activity paper describing the workflow and reported results |
| `OU_Source_Wk1.pdf`, `OU_Source_Wk2.pdf`, `OU_Source_Wk4.pdf` | Required source materials identified by the paper; **not included** |
| `README.md` | Activity overview, methods, results, attribution, and limitations |

Links above are relative to the repository root and use the actual filenames present in this repository. They will work on GitHub when the README and linked files are committed in the same directory.

## Citation and academic integrity

When reusing this repository, retain the attribution that the professor supplied the starter notebook/code and source materials. Do not present supplied code or data as independently authored. The student's work documented here is the course activity, execution and interpretation of the workflow, and this explanatory documentation.

## License

No license is specified for this repository or the professor-provided course materials. Obtain permission from the instructor and respect the OpenLearn source terms before redistributing or reusing those materials outside the intended academic context.
