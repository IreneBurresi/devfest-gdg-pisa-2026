# LLM Testing 101
**Qualità e metriche di valutazione per sistemi GenAI**

*Da assert equality a quality gates.*

Slide e materiali del talk tenuto alla [DevFest Pisa 2026](https://devfest.gdgpisa.it/talk/llm-testing-101-qualita-e-metriche-di-valutazione-per-sistemi-genai/) organizzata dal GDG Pisa.

---

Quando costruisci un sistema GenAI ti rendi conto abbastanza in fretta che `assert result == expected` non funziona. L'output può variare tra un'esecuzione e l'altra, spesso hai bisogno di un confronto semantico e non sintattico, e la qualità del singolo caso è graduale — non binaria.

Questo talk parte da lì e costruisce il toolkit per rispondere a una domanda concreta: **come faccio a sapere se il mio sistema funziona, e come lo integro nel processo di sviluppo?**

---

## Di cosa parlano le slide

**01 — Il problema**
Cosa rende il testing dei sistemi GenAI diverso dal testing tradizionale. L'output non deterministico, la necessità di confronti semantici, il passaggio da verdetti binari a score graduali.

**02 — Il toolkit**
I concetti fondamentali: eval case, evaluator (algoritmico vs LLM-as-Judge), metriche aggregate, quality gate. Come costruire una rubrica che funzioni e come passare dal singolo score alla decisione di deploy.

**03 — Applicazione**
Tre pattern di sistema con complessità crescente: Document AI, RAG, Agenti. Per ognuno: come strutturare l'eval stack in sviluppo, quali metriche usare e come gestire il monitoraggio in produzione.

**04 — Chiusura**
I livelli di maturità — da "sembra funzionare" al flywheel automatizzato — e spunti di discussione aperti.

**Appendice**
Approfondimenti su: LLM-as-Judge (obiezioni e limiti), golden set (quanti casi e da dove), soglie (come si scelgono), costi (eval vs non-eval), meta-evaluation, cambio modello, non-determinismo.

---

## Slide

[slides/llm-testing-101.pdf](slides/llm-testing-101.pdf)

---

## Tools citati

| Tool | Cosa fa |
|------|---------|
| [Pydantic AI](https://ai.pydantic.dev/) | Framework per agenti e valutazione strutturata |
| [Promptfoo](https://promptfoo.dev/) | Testing e red-teaming di prompt |
| [DeepEval](https://deepeval.com/) | Framework di eval con metriche prebuilt |
| [Ragas](https://ragas.io/) | Eval specifico per pipeline RAG |
| [TruLens](https://trulens.org/) | Valutazione e tracciamento per LLM app |
| [AgentDojo](https://github.com/ethz-spylab/agentdojo) | Benchmark per agenti (focus sicurezza) |
| [τ-bench](https://github.com/sierra-research/tau-bench) | Benchmark per tool-agent interaction |
| [Langfuse](https://langfuse.com/) | Observability e eval in produzione |
| [Arize Phoenix](https://phoenix.arize.com/) | Tracing e valutazione per LLM |

---

## Riferimenti

**Foundations**
- Liang et al. — [Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110) (TMLR 2023)
- Ribeiro et al. — [Beyond Accuracy: Behavioral Testing with CheckList](https://arxiv.org/abs/2005.04118) (ACL 2020)

**LLM-as-Judge**
- Zheng et al. — [Judging LLM-as-a-Judge with MT-Bench & Chatbot Arena](https://arxiv.org/abs/2306.05685) (NeurIPS 2023)
- Liu et al. — [G-Eval: NLG Evaluation using GPT-4](https://arxiv.org/abs/2303.16634) (EMNLP 2023)
- Kim et al. — [Prometheus 2: Open-Source LM for Evaluating LMs](https://arxiv.org/abs/2405.01535) (2024)
- Thakur et al. — [Judging the Judges: Alignment & Vulnerabilities in LLMs-as-Judges](https://arxiv.org/abs/2406.12624) (2024)

**RAG**
- Es et al. — [RAGAs: Automated Evaluation of Retrieval-Augmented Generation](https://arxiv.org/abs/2309.15217) (EACL 2024)
- Saad-Falcon et al. — [ARES: Automated Evaluation Framework for RAG](https://arxiv.org/abs/2311.09476) (NAACL 2024)
- Min et al. — [FActScore: Fine-grained Atomic Evaluation of Factual Precision](https://arxiv.org/abs/2305.14251) (EMNLP 2023)
- Thakur et al. — [BEIR: Heterogeneous Benchmark for Zero-shot IR](https://arxiv.org/abs/2104.08663) (NeurIPS 2021)

**Agenti**
- Yao et al. — [τ-bench: Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045) (2024)
- Debenedetti et al. — [AgentDojo: Prompt Injection Attacks & Defenses](https://arxiv.org/abs/2406.13352) (NeurIPS 2024)

**Non-determinismo**
- Song et al. — [The Good, The Bad, and The Greedy](https://arxiv.org/abs/2407.10457) (NAACL 2025)
- Guo et al. — [On Calibration of Modern Neural Networks](https://arxiv.org/abs/1706.04599) (ICML 2017)

---

Irene Burresi — [linkedin.com/in/ireneburresi](https://linkedin.com/in/ireneburresi)
