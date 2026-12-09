# NLP Lab — Interactive Natural Language Processing, in English & Persian

**Learn NLP one idea — and one experiment — at a time.**
A calm, bilingual (**English LTR / فارسی RTL**) course with **12 concept-first lessons**, **25 live algorithm labs**
that run immediately in your browser, **37 topic guides**, **119 bilingual glossary terms**, and **172 optional
self-check questions** with rendered math and explanations.

- **Live site:** `https://sinamajidi.github.io/nlp_course/` · Persian mirror: `/nlp_course/fa/`


---

## Why it feels different

- **Concept first, clutter never.** Each lesson opens with a concrete example and three clear takeaways. Extra
  outcomes, prerequisites, deep dives, detailed outlines, and self-checks unfold only when you want them.
- **Labs that are already running.** No launch gate, no API keys, no notebooks to configure: open any lab, change one
  input, and step through the algorithm's real internal state (trellises, merge tables, gradients, attention maps, charts).
- **Real-world framing in plain language.** Every lab includes *Real-world use*, *Try this first*, and *What to notice*
  in natural English and native Persian.
- **True EN ⇄ FA parity.** Every route, lesson, topic guide, quiz, glossary definition, lab guide, and UI string exists
  in both languages with proper `dir`, Vazirmatn typography (`line-height: 2.02` body / `2.1` prose), and isolated LTR math/code.


## What's inside

| Content | Count | Notes |
| --- | ---: | --- |
| Guided lessons | **12** | 4 progressive parts, ~20–30 min each, with embedded labs & optional self-checks |
| Interactive labs | **25** | 12 pure TypeScript NLP engines; auto-mounted, code-split per lab |
| Topic guides | **37** | Neutral concept library |
| Glossary terms | **119** | Bilingual EN ⇄ FA definitions, aliases, cross-language search, `DefinedTermSet` JSON-LD |
| Optional self-checks | **172** | Instant feedback + KaTeX (HTML + MathML) explanations; best score kept locally |
| Static HTML pages | **167** | 83 EN + 83 FA + `404.html`; canonical, `hreflang` (`en`/`fa`/`x-default`), sitemap & robots |

## The 12-lesson path

| # | Part | Lesson | Time |
| ---: | ---: | --- | ---: |
| 1 | Part 1 | **What Is NLP? Modalities, Applications & Ambiguity** — How computers represent, interpret, and generate human language across text and speech — and why ambiguity makes it hard. | 22 min |
| 2 | Part 1 | **Levels of Linguistic Processing** — Trace a sentence from acoustic waves and morphemes through syntax and semantics to pragmatics and discourse. | 24 min |
| 3 | Part 1 | **Words, Unicode & Subword Tokenization (BPE)** — Why models tokenize into subwords, how Unicode normalization prevents silent bugs, and how BPE learns merges. | 26 min |
| 4 | Part 1 | **Regular Expressions, ELIZA & Minimum Edit Distance** — Pattern matching with capture groups, how ELIZA simulated conversation, and dynamic programming for string similarity & spelling correction. | 26 min |
| 5 | Part 2 | **N-gram Language Models, Perplexity & Smoothing** — Estimate next-word probabilities from counts, evaluate with perplexity, and handle unseen events with smoothing and Kneser–Ney. | 28 min |
| 6 | Part 2 | **Text Classification with Naive Bayes & Evaluation** — Build a generative bag-of-words classifier, work a five-review example by hand, and evaluate with micro/macro F1. | 26 min |
| 7 | Part 2 | **Logistic Regression, Softmax & Gradient Descent** — Learn feature weights directly from data with sigmoid/softmax, cross-entropy loss, and stochastic gradient descent. | 28 min |
| 8 | Part 2 | **Sequence Labeling: POS Tagging, HMMs & NER** — Assign a tag to every token jointly: Hidden Markov Models, Viterbi vs. Forward decoding, and span-level BIO named entity recognition. | 28 min |
| 9 | Part 3 | **Lexical Semantics, WordNet & Word Sense Disambiguation** — Senses, homonymy vs. polysemy, taxonomic relations, WordNet synsets, Simplified Lesk WSD, and pointwise mutual information. | 24 min |
| 10 | Part 3 | **Distributional Semantics, TF-IDF & Word2Vec** — Represent meaning as geometry: count matrices, cosine similarity, Skip-gram with negative sampling, analogies, and embedding bias. | 28 min |
| 11 | Part 3 | **Neural Networks, Backpropagation & RNN/LSTMs** — Non-linear hidden layers solve XOR, computation graphs automate gradients, and gated recurrence models sequences. | 30 min |
| 12 | Part 4 | **Transformers, Pretraining, Post-training & RAG** — Self-attention and pre-norm residual blocks, causal decoding, SFT/LoRA/DPO/RLVR alignment, masked encoders (BERT), interpretability, and retrieval-augmented generation. | 42 min |

## All 25 interactive labs

| # | Lab | What you explore | Level |
| ---: | --- | --- | --- |
| 1 | **Shannon Next-Token Game** | Guess masked next words as context grows; watch surprisal and entropy fall. | Intro |
| 2 | **Ambiguity & Parse Explorer** | Compare lexical, PP-attachment, quantifier-scope, and coreference readings. | Intro |
| 3 | **Linguistic Pipeline Tracer** | Follow one utterance from speech/bytes through syntax, semantics, and discourse. | Intro |
| 4 | **Unicode & UTF-8 Inspector** | Inspect grapheme clusters, code points, UTF-8 bytes, and NFC/NFKC normalization. | Intro |
| 5 | **BPE Tokenizer Studio** | Train byte-pair merges step by step and compare English vs. Persian token fertility. | Intermediate |
| 6 | **Regex Workbench & ELIZA** | Test capture groups, backreferences, and rule-based ELIZA-style conversation. | Intro |
| 7 | **Minimum Edit Distance & Noisy Channel** | Step Levenshtein DP tables and rank noisy-channel spelling corrections. | Intermediate |
| 8 | **N-gram LM, Perplexity & Kneser-Ney** | Train MLE / Laplace / add-k / interpolated n-grams, perplexity, and generation. | Intermediate |
| 9 | **Naive Bayes Classifier & Metrics** | Score documents with log-probabilities and compute precision, recall, and F1. | Intermediate |
| 10 | **Logistic Regression & SGD Trainer** | Watch gradient descent move the sigmoid decision boundary; tune learning rate & L2. | Intermediate |
| 11 | **HMM Forward & Viterbi Trellis** | Contrast Forward (sum) vs. Viterbi (max) trellises for POS and ice-cream sequences. | Intermediate |
| 12 | **NER, BIO Spans & Exact F1** | Label BIO spans in English & Persian and see why entity-level F1 is strict. | Intro |
| 13 | **Lexical Relations & Lesk WSD** | Explore synset relations and disambiguate word senses by gloss overlap (Lesk). | Intro |
| 14 | **PPMI, TF-IDF & Cosine Space** | Weight co-occurrence matrices with PPMI / TF-IDF and compare cosine angles. | Intermediate |
| 15 | **Word2Vec SGNS & Bias Lab** | Train a real tiny SGNS model, inspect unigram^0.75 sampling, analogies & debiasing. | Advanced |
| 16 | **XOR Folding & Backpropagation** | Trace a hand-verified ReLU XOR network and train an MLP decision boundary. | Intermediate |
| 17 | **RNN Unrolling & LSTM Gates** | Unroll an RNN through time and watch LSTM gates fight vanishing gradients. | Advanced |
| 18 | **Self-Attention & Pre-Norm Block** | Inspect QK^T attention, causal masks, RoPE rotation, and pre-norm Transformer blocks. | Advanced |
| 19 | **Sampling & Beam Search Decoding** | Compare greedy, temperature, top-k, nucleus (top-p) sampling, and beam search. | Intermediate |
| 20 | **LoRA, SFT & DPO Alignment** | Count exact LoRA trainable parameters r(d+k) and evaluate DPO preference loss. | Advanced |
| 21 | **BERT MLM 80/10/10 & Fine-Tuning** | Simulate the 15% / 80-10-10 masking recipe and swap fine-tuning task heads. | Intermediate |
| 22 | **BM25, Dense Retrieval & RAG** | Rank mini-corpora with TF-IDF, BM25 variants, dense cosine & RRF; compute MAP/MRR/nDCG. | Intermediate |
| 23 | **Speech Formants, MFCC, WER & CTC** | Synthesize vowel formants, extract mel/MFCC features, and collapse CTC alignments. | Advanced |
| 24 | **CKY Constituency & Dependency Parser** | Fill a probabilistic CKY chart and run arc-standard dependency transitions (UAS/LAS). | Advanced |
| 25 | **chrF, Coreference & Dialogue Studio** | Score MT with chrF & BLEU, resolve pronouns, and tag dialogue acts / entity grids. | Intermediate |

