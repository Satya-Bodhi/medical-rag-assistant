# Medical Assistant RAG: grounded, cited and still wrong

A retrieval-augmented generation (RAG) assistant that answers clinical questions from the *Merck Manual of Diagnosis & Therapy* (19th edition), and an evaluation of where it holds up and where it doesn't.

Built for the Generative AI project in the UT Austin Post Graduate Program in AI & Machine Learning.

📝 **Write-up:** [Six lessons from testing a medical RAG assistant]([(https://www.linkedin.com/pulse/grounded-cited-still-wrong-what-testing-medical-rag-real-mookherjee-sj7cc/)) · 📑 **Slides:** [docs/medical-rag-lessons.pdf](docs/medical-rag-lessons.pdf)

> **Not for clinical use.** This is a learning project. The source is a 2011 edition, and several of its recommendations have since been revised.

## What it does

| Step | Implementation |
|---|---|
| Load | 4,114-page PDF loaded with `PyMuPDFLoader` |
| Chunk | `RecursiveCharacterTextSplitter` with tiktoken (`cl100k_base`): 512 tokens, 64 overlap → 8,379 chunks |
| Embed | `thenlper/gte-large` (1,024 dimensions, normalised) |
| Store | ChromaDB, persisted to disk |
| Retrieve | Similarity search, top-k = 3 (5–6 tested) |
| Generate | `gpt-4o-mini`, temperature 0; answers only from context, cites page numbers, flags what the context doesn't cover |
| Evaluate | `gpt-4o` as a separate LLM judge, scoring groundedness and relevance from 1 to 5 |

Five clinical questions (sepsis, appendicitis, patchy hair loss, traumatic brain injury, leg fracture) were run through three setups:

1. **Plain LLM**, with no system prompt and no context
2. **LLM with a clinical system prompt**, across five parameter combinations (temperature, top_p, max_tokens)
3. **Full RAG**, with five tuning runs (temperature, top_p, max_tokens, k) and a chunk-size experiment (512 vs 256 tokens)

## Six lessons

1. **Grounding prevented a harmful error. Prompting only softened it.** The plain LLM suggested corticosteroids for brain injury, which the manual advises against. A system prompt made it call them "controversial" but still suggest them. RAG left them out.
2. **Grounded is not the same as current.** RAG faithfully reproduced 2011 sepsis guidance that has since changed. On that question the plain LLM was closer to current practice.
3. **Retrieval was the bottleneck.** Temperature and top_p never changed which pages were retrieved. Smaller chunks recovered a missed symptoms page but lost the surgical detail; raising k from 3 to 6 gave the most complete fracture answer.
4. **A cited answer can still be wrong.** Advice from a wound-care page ended up in the fracture answer, with page citations, and still scored 5/5 for groundedness.
5. **Generation settings changed wording, not facts.** But a low `max_tokens` cut answers mid-sentence and removed their only citation.
6. **The LLM judge scored every answer 5/5** for both metrics, including answers with missed pages, omitted causes and wrong-condition advice. It only sees the retrieved context, so it can't detect retrieval misses.

<p align="center">
  <img src="docs/images/grounding-vs-prompting.png" width="32%" alt="Grounding vs prompting on the brain injury question">
  <img src="docs/images/retrieval-experiments.png" width="32%" alt="Chunk size and k experiments">
  <img src="docs/images/ai-judge-scores.png" width="32%" alt="LLM judge scores compared with manual review">
</p>

## Run it yourself

The notebook is designed for **Google Colab with a T4 GPU** (Runtime → Change runtime type → T4 GPU).

1. Open `Medical_Assistant_RAG.ipynb` in Colab.
2. Upload your **own licensed copy** of the Merck Manual PDF to `/content/medical_diagnosis_manual.pdf`. The manual is not included in this repository.
3. Copy `config.example.json` to `config.json`, add your OpenAI-compatible API key and base URL, and upload it to `/content/`. **Never commit `config.json`.**
4. Run the install cell, restart the runtime, then run all cells in order.

Embedding all 8,379 chunks takes a few minutes on a T4. The notebook is committed with outputs cleared.

Dependencies are listed in [`requirements.txt`](requirements.txt).

## What I'd change for production

- Use a current, versioned knowledge base and show the source edition with every answer
- Use medium chunks (about 300–400 tokens), k of 5–6, hybrid keyword and semantic search, and re-ranking; filter out non-content pages such as the table of contents
- Keep temperature at 0 and control answer length in the prompt, not with `max_tokens`
- Make the judge reason per sub-question before scoring, add retrieval metrics such as context recall, use a judge from a different model family, and benchmark against clinician-reviewed answers
- Treat it as decision support with clinician review, and keep patient-identifiable data out of prompts

## Source

Porter RS, Kaplan JL, eds. *The Merck Manual of Diagnosis and Therapy*. 19th ed. Whitehouse Station, NJ: Merck Sharp & Dohme Corp.; 2011.

The manual's content is not redistributed here. Answers and observations in the notebook paraphrase it for analysis.

## License

Code is released under the [MIT License](LICENSE). The Merck Manual is the property of its publisher and is not covered by this license.
