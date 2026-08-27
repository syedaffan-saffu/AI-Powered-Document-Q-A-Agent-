# AI-Powered Document Q&A Agent

A basic retrieval-augmented generation (RAG) application that allows a user to upload a PDF or text document and ask questions about its contents. The application searches the document for relevant passages and uses a language model to prepare an answer with source context.

## Project Objective

The goal was to understand and demonstrate the basic RAG workflow:

- Load user documents.
- Divide large documents into smaller text sections.
- Convert the sections into searchable embeddings.
- Retrieve the sections most relevant to a question.
- Generate a clear answer based on the retrieved content.

## Tools and Technologies

- Python
- LangChain
- FAISS
- OpenAI API
- Streamlit
- PDF and text document loaders

## Basic Methodology

1. Accepted a PDF or text file through a Streamlit upload interface.
2. Extracted readable text from the uploaded document.
3. Split the text into smaller overlapping chunks so long documents could be searched effectively.
4. Created vector embeddings for the chunks.
5. Stored the embeddings in a local FAISS vector index.
6. Converted the user's question into an embedding and searched for related chunks.
7. Passed the question and retrieved context to the language model.
8. Displayed the generated answer together with the supporting source sections.
9. Used simple conversation memory to maintain context between follow-up questions.

## Application Flow

```text
Upload Document -> Extract Text -> Split into Chunks -> Create Embeddings
        -> Store in FAISS -> Ask Question -> Retrieve Context -> Generate Answer
```

## What I Achieved

- Built a complete basic RAG pipeline from document upload to answer generation.
- Used FAISS to perform local similarity searches over document content.
- Added conversational memory for follow-up questions.
- Displayed source context to make answers easier to verify.
- Created a simple Streamlit interface for non-technical users.

## Basic Setup

1. Install Python 3.9 or later.
2. Create and activate a virtual environment.
3. Install the required packages.
4. Set the API key as an environment variable.
5. Run the Streamlit application.

Example installation:

```bash
pip install streamlit langchain faiss-cpu openai pypdf
```

Set the API key without placing it directly in the source code:

```bash
# PowerShell
$env:OPENAI_API_KEY="your-key"
```

Run the application:

```bash
streamlit run app.py
```

## Limitations

- Answer quality depends on the uploaded document and retrieval results.
- Scanned PDFs require OCR before their text can be searched.
- Large documents may require more processing time and memory.
- The model can still make mistakes, so users should check the cited source text.

## Possible Improvements

- Support multiple documents in one knowledge base.
- Add OCR for scanned files.
- Save and reload FAISS indexes.
- Improve source citations with page numbers.
- Add authentication and conversation history.

## Author

**Syed Affan Ali**  
Mobile Application Developer | Embedded Systems | IoT | Applied AI
