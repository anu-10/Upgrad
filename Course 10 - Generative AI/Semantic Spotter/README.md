<h1>Semantic Spotter</h1>

## Table of Contents
* [General Info](#general-information)
* [Technologies Used](#technologies-used)
* [How to Run](#how-to-run)


## General Information
Problem Statement<br><br>
Legal professionals and citizens face challenges in quickly navigating the dense Indian Penal Code (IPC). This project will build an intelligent query system to solve this. We will extract and transform the IPC into semantic vector embeddings. An efficient RAG pipeline, featuring a cache layer to speed up common queries, will be developed. This system will integrate with an LLM, allowing users to ask questions in natural language and receive accurate, context-aware answers sourced directly from the legal code, making legal information more accessible.

Why LangChain is Useful?<br>
LangChain is ideal for this project because it provides a modular "building block" framework. It has ready-to-use components for every step: document loaders to ingest the IPC, text splitters, and integrations with embedding models.

Crucially, its LangChain Expression Language (LCEL) allows us to easily chain these components into a coherent RAG pipeline. It simplifies connecting the vector database to the LLM and supports adding a cache layer with just a few lines of code, directly fulfilling a key project goal and improving efficiency.


## Technologies Used
| Library | Version |
|---|---|
| `langchain` | 0.3.0 |
| `langchain-community` | 0.3.0 |
| `langchain-openai` | 0.2.0 |
| `openai` | 1.40.2 |
| `numpy` | 2.1.1 |
| `pandas` | 2.2.2 |
| `chromadb` | 0.5.4 |
| `kagglehub` | 0.2.2 |
| `sentence-transformers` | 3.0.1 |
| `pypdf` | 4.3.1 |

## How to Run
- Run the jupyter notebook on colab
- Place the OpenAI API key in the basedir folder
- Install langchain langchain-openai langchain-community chromadb pypdf using pip
- Setup Chromadb
- Download the dataset and add it to path
- Run all cells


