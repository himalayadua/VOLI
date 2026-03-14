# Voli — Autonomous Research Intelligence

> *"Voli"* comes from Esperanto — meaning **"to wish"** or **"to want."**
> It's the idea of AI that doesn't just respond, but actively **pursues** knowledge.

---

## What Is Voli?

Voli is an autonomous AI research system. You give it a question. It thinks, searches, hypothesizes, experiments, reflects, and delivers a comprehensive research report — all without you lifting a finger.

It's not a chatbot that summarizes things. It's a research engine that ***does science***.

---

## The Vision

Modern AI can write. It can explain. It can summarize.

But **Voli is built to discover.**

We believe the next frontier of AI isn't better answers to known questions — it's AI that can formulate the *right* questions, pursue them with rigor, and generate knowledge that wasn't there before.

Voli is our first step toward that: a system that combines the breadth of the web, the depth of language models, and the discipline of the scientific method into a single autonomous loop.

---

## How It Works

```mermaid
flowchart TD
    A([🔍 You provide a research query]) --> B[Query Enhancement\nChain-of-thought refinement]
    B --> C[Research Planning\nLLM generates a structured roadmap]
    C --> D[Information Gathering\nWeb search + document retrieval\nEmbedding-based relevance scoring]
    D --> E[Hypothesis Generation\nNovel, testable hypotheses\nranked by novelty & priority]
    E --> F{Experiments enabled?}
    F -->|Yes| G[Experimentation\nA/B test design\nStatistical validation]
    F -->|No| H
    G --> H[Knowledge Synthesis\nTheme extraction, gap analysis\nCoherent narrative]
    H --> I[Self-Evaluation\nPeer review simulation\nQuality scoring]
    I --> J([📄 Comprehensive Research Report])

    style A fill:#4f46e5,color:#fff,stroke:none
    style J fill:#059669,color:#fff,stroke:none
    style F fill:#f59e0b,color:#fff,stroke:none
```

Every phase persists to a **research memory** (SQLite-backed knowledge graph), so the system builds on itself — across sessions, across queries.

---

## Autonomous Research Loop Design

### Core Loop Architecture:
```
WHILE research_not_complete:
    1. ASSESS_CURRENT_STATE
    2. GENERATE_NEW_HYPOTHESES
    3. SEARCH_RELEVANT_LITERATURE
    4. DESIGN_EXPERIMENTS
    5. EXECUTE_AND_EVALUATE
    6. MAKE_KEEP_DISCARD_DECISIONS
    7. UPDATE_RESEARCH_DIRECTION
    8. CHECK_TERMINATION_CRITERIA
```

---

## Example Autonomous Research Flow:
```
Iteration 1:
- Query: "Transformer architecture in NLP"
- Findings: Attention mechanisms, positional encoding
- Hypothesis: "Sparse attention could improve efficiency"
- Search: Papers on sparse transformers
- Experiment: Theoretical analysis of sparse attention complexity
- Evaluation: Quality score 7.2/10
- Decision: KEEP - Promising direction

Iteration 2:
- Focus: Sparse attention mechanisms
- Findings: Existing sparse transformer variants
- Hypothesis: "Learnable sparse patterns outperform fixed patterns"
- Search: Papers on learnable sparsity in transformers
- Experiment: Compare fixed vs learnable sparse patterns
- Evaluation: Quality score 8.1/10
- Decision: KEEP - Strong improvement

Iteration 3:
- Focus: Learnable sparsity optimization
- Findings: Training instability issues
- Hypothesis: "Gradual sparsification reduces training instability"
- Search: Papers on gradual model compression
- Experiment: Implement gradual sparsification technique
- Evaluation: Quality score 6.8/10
- Decision: DISCARD - Lower quality, explore alternatives

Iteration 4:
- Adapt: Return to stable sparse attention approaches
- Hypothesis: "Hybrid dense-sparse attention balances efficiency and quality"
- Search: Papers on hybrid attention mechanisms
- Experiment: Design hybrid attention architecture
- Evaluation: Quality score 8.9/10
- Decision: KEEP - Best result so far
```