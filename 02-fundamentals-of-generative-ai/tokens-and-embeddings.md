# Tokens, Embeddings and RAG

Study date: **December 26, 2026**  
Exam: AWS Certified AI Practitioner (AIF-C01)

## Embeddings

An embedding is a numerical vector that represents features of an input, such as a word, document or image. In a suitable embedding space, similar inputs tend to be close to one another.

Embeddings are useful for semantic search, recommendation systems, similarity comparison, clustering and retrieval-augmented generation (RAG).

| Type | What it represents |
| --- | --- |
| Text embeddings | Meaning and context of words, sentences or documents |
| Image embeddings | Visual features, shapes, textures or objects |
| Multimodal embeddings | Information from different modalities in a shared representation space |

For example, a multimodal embedding model can represent the phrase "sunrise at the beach" and a related image with vectors that are close in the same vector space. This allows a text query to retrieve relevant images.

## Multimodal Generation

Multimodal AI can work with different types of inputs or outputs. Examples include:

- Generating an image from a text description.
- Describing the contents of an image using text.
- Generating or transforming audio and video.

Multimodal generation creates content; multimodal embeddings represent content numerically for tasks such as retrieval and similarity comparison.

## Tokenization

Tokenization splits text into smaller units that a language model processes. A token may be a word, part of a word, a number or a punctuation mark.

For example, a long word might be split into several smaller tokens. The exact split depends on the tokenizer.

Many generative language models predict output tokens one at a time. Tokenization can affect how text is represented, the number of tokens consumed and the effective amount of context.

### Context Window

The context window is the amount of tokenized information a model can consider in a single request or sequence. Depending on the model, this includes the input and generated output, subject to the model's specific limits.

### Bag of Words and TF-IDF

**Bag of Words (BoW)** represents a document using word occurrences or counts. It ignores word order and does not directly capture meaning.

**TF-IDF** assigns more weight to terms that are important within a document but less common across the document collection.

These approaches are useful for lexical search and classical ML. Unlike semantic embeddings, they do not directly represent contextual meaning.

## Chunks

Documents can be split into smaller sections known as chunks. In a text retrieval pipeline, each chunk is converted into an embedding and stored with its text and relevant metadata.

Chunking is important for RAG. Chunks that are too small may lose context; chunks that are too large may introduce irrelevant content. The right size depends on the documents and retrieval task.

## Vector Databases

Vector databases store and index embeddings so that similar vectors can be searched efficiently.

### AWS Example: Amazon Aurora PostgreSQL with pgvector

Amazon Aurora PostgreSQL supports the `pgvector` extension, which adds vector data types and similarity search to PostgreSQL. This makes it possible to store traditional structured data and embeddings within the same database.

Aurora PostgreSQL can also serve as a vector store for Amazon Bedrock Knowledge Bases.

## Retrieval-Augmented Generation (RAG)

RAG combines retrieval of relevant information with generation by a foundation model.

### Indexing

```text
Documents -> Chunking -> Embedding model
          -> Vector database
```

### Retrieval and generation

```text
User question -> Query embedding -> Similarity search
              -> Relevant chunks -> Foundation model
              -> Generated answer
```

The retrieved information is provided to the foundation model as context. RAG can help a model answer questions based on external or organizational documents, without changing its trained weights.

For example, a company could use its internal documentation to answer employee questions. When the documentation changes, the knowledge base can be updated rather than retraining the foundation model every time.

Not every AI or ML application needs embeddings, a vector database or RAG. These are components of certain retrieval-based AI applications, not a required pipeline for all AI systems.

## Key Takeaways

- Tokens are units of text processing; embeddings are numerical representations.
- Embeddings support semantic similarity, while BoW and TF-IDF rely on lexical information.
- Chunking and vector search are important components of many RAG pipelines.
- RAG retrieves useful context at inference time; retrieval does not itself retrain the model.

## Learning Resources

- [AWS Skill Builder](https://skillbuilder.aws/)
- [Balaio de Gatos – Interactive AI lessons](https://brianmonteiro54.github.io/Balaio-de-Gatos/)
- [Amazon Bedrock Knowledge Bases and vector stores](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-build.html)
- [Aurora PostgreSQL as a knowledge base for Amazon Bedrock](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.VectorDB.html)
