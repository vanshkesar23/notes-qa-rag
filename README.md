# Notes Q&A — TF-IDF RAG in your browser

Ask questions from **your own notes** and get answers extracted from them, with
citations. If the answer isn't in your notes, it says so instead of making
something up.

**Live demo:** open `index.html` in any browser (or enable GitHub Pages).
No build step, no server, no API key.

> **Honest note:** this is *not* an LLM and doesn't pretend to be one. It's
> classic information retrieval — chunking + TF-IDF vectors + cosine
> similarity — with extractive answers. That's the same retrieval half that
> real RAG (Retrieval-Augmented Generation) systems use, minus the neural
> embeddings and the generative model. The trade-off: no fluent paraphrase,
> but also no hallucination. Every answer sentence is copied from your notes.

## Features

- 📋 Paste notes or upload / drag-and-drop a `.txt` file
- ✂️ Automatic chunking (~500 words, 50-word overlap)
- 🔎 TF-IDF + cosine-similarity retrieval, with similarity scores shown
- 📌 Extractive answers with **chunk + approximate page citations**
- 🚫 **"Not in your notes"** refusal below a similarity threshold (adjustable)
- 🧠 Quiz generator — fill-in-the-blank MCQs built from key terms in your notes
- 💾 Notes, question history and last quiz score saved in `localStorage`
- 🔒 100% client-side — your notes never leave your browser

## How it works

### 1. Chunking
Retrieval works on pieces, not whole documents: a 10,000-word note as one
vector would match everything weakly and cite nothing precisely. So the text
is split into **~500-word chunks with a 50-word overlap**. The overlap means a
sentence sitting on a boundary still appears whole in at least one chunk.
Each chunk keeps its word range, and an approximate page number is derived
assuming ~500 words per page (`page ≈ chunk start / 500 + 1`).

### 2. TF-IDF vectors (the embedding idea)
Real RAG embeds text with a neural model: text → a vector of numbers where
similar *meaning* points in a similar *direction*. TF-IDF is the classic,
transparent version of the same idea — the vector dimensions are vocabulary
words instead of learned features:

- **TF (term frequency):** how often a word appears in a chunk, dampened with
  `1 + log(count)` so repetition has diminishing returns.
- **IDF (inverse document frequency):** `log((N+1)/(df+1)) + 1`, where `df`
  is how many chunks contain the word. Words in every chunk ("the", "is" —
  also removed via a stopword list) carry no signal; rare, specific words
  ("chlorophyll") carry a lot.
- Light suffix stemming (`-ing`, `-ed`, `-es`, `-s`) so "respire" and
  "respiration"-style variants get closer. (Deliberately simple — not Porter.)

### 3. Cosine similarity retrieval
The question is vectorised the same way, then compared against every chunk:

```
cosine(A, B) = (A · B) / (|A| × |B|)
```

Cosine measures the *angle* between vectors, so it's about which words a chunk
emphasises, not how long it is. Scores run 0 (nothing in common) to 1
(identical term profile). Chunks are ranked, and the top-k (default 3) above
the threshold are retrieved.

### 4. Extractive answer + citations
From each retrieved chunk, the sentences containing the question's highest-IDF
terms are selected and shown verbatim, each tagged with its source:
`Chunk 4 · ~p.4`. The full retrieved chunks and their cosine scores are shown
underneath so you can verify the answer yourself.

### 5. The "not in your notes" threshold
This is the most important honesty feature. If the best chunk scores below the
threshold (default **0.06**, adjustable 0.01–0.35), the app refuses to answer
and shows the best score it found. Why so low? A short question vector against
a 500-word chunk vector naturally produces small cosines even for a genuinely
relevant chunk — typically 0.05–0.35. Raise the threshold for stricter,
higher-precision answers; lower it if relevant material is being missed. If
*none* of the question's key words appear in the notes at all, it refuses
regardless of threshold.

### 6. Quiz generator
Key terms are ranked by their maximum TF-IDF weight across chunks. The quiz
picks sentences containing a key term, blanks that term out, and uses other
key terms as distractors — so wrong options are at least on-topic. Each
question cites its source chunk.

## Limitations (by design)

- **Lexical, not semantic:** "car" won't match "automobile" the way neural
  embeddings would. Synonyms and paraphrased questions can miss.
- **Extractive answers:** sentences are quoted, not synthesised across chunks.
- **`.txt` only** for uploads (paste works for anything). No PDF parsing.
- Page numbers are estimates from word count, not real pagination.

These are exactly the gaps an embedding model + LLM would fill — this project
is the retrieval foundation underneath that stack, built transparently.

## Run it

```bash
# just open it
open index.html
# or serve it
python3 -m http.server 8000
```

## Tech

Single-file vanilla HTML/CSS/JS. No dependencies, no build, no backend.

Built by [vanshkesar23](https://github.com/vanshkesar23).
