# Voli — Autonomous Research Intelligence

> *"Voli"* comes from Esperanto — meaning **"to wish"** or **"to want."**
> It's the idea of AI that doesn't just respond, but actively **pursues** knowledge.

---

## What Is Voli?

Voli is an autonomous AI research system. You give it a question. It thinks, searches, hypothesizes, experiments, reflects, and delivers a comprehensive research report — all without you lifting a finger.

It's not a chatbot that summarizes things. It's a research engine that ***does science***.


Demo: What you’re seeing is the live research graph for a board: the backend has taken the Research Question (top-level objective, here: improving transformer attention) and materialized it as a structured decomposition the UI calls territories and branches.
- Territories are the coarse thematic splits of the problem space
- Branches are the concrete execution threads the autonomous runner can schedule  
    - each tied to workspace state, events, and (when active) work items and runs.
New branch nodes and links appear when the system spawns or records lineage from planning, fan-out, or branch-management steps.
![](images/ResearchCanvas.jpeg)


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
    A([🔍 You provide a research query]) --> B[Query Enhancement<br/>Chain-of-thought refinement]
    B --> C[Research Planning<br/>LLM generates a structured roadmap]
    C --> D[Information Gathering<br/>Web search + document retrieval<br/>Embedding-based relevance scoring]
    D --> E[Hypothesis Generation<br/>Novel, testable hypotheses<br/>ranked by novelty & priority]
    E --> F{Experiments enabled?}
    F -->|Yes| G[Experimentation<br/>A/B test design<br/>Statistical validation]
    F -->|No| H
    G --> H[Knowledge Synthesis<br/>Theme extraction, gap analysis<br/>Coherent narrative]
    H --> I[Self-Evaluation<br/>Peer review simulation<br/>Quality scoring]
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

### Features we currently have

#### Feature: Core Autonomous Loop
```mermaid
flowchart TD
    A[Assess Current State] --> B[Generate New Hypotheses]
    B --> C[Search Relevant Literature]
    C --> D[Design Experiments]
    D --> E[Execute & Evaluate]
    E --> F[Make Keep/Discard Decision]
    F --> G[Update Research Direction]
    G --> H[Check Termination Criteria]
    H -->|Continue| A
    H -->|Stop| End[Research Complete]
```

#### Feature: Research State Assessment
```mermaid
flowchart LR
    Start --> Gap[Identify Knowledge Gaps]
    Gap --> Metrics[Compute Quality Metrics]
    Metrics --> State[Update ResearchState]
    State --> End
```

#### Feature: Hypothesis Generation Engine
```mermaid
flowchart LR
    State --> Generate[Generate Hypotheses]
    Generate --> Prioritize[Prioritize by Potential Impact]
    Prioritize --> Queue[Add to Hypothesis Queue]
    Queue --> End
```

#### Feature: Adaptive Literature Search
```mermaid
flowchart LR
    Queue --> Query[Form Search Query]
    Query --> Search[Execute Search -arXix]
    Search --> Filter[Novelty Filtering]
    Filter --> Results[Return Relevant Papers]
    Results --> End
```

#### Feature: Experiment Design Module
```mermaid
flowchart LR
    Hypotheses --> Design[Design Experiments]
    Design --> Protocol[Create Protocols]
    Protocol --> Schedule[Schedule Execution]
    Schedule --> End
```

#### Feature: Quality Metrics System
```mermaid
flowchart LR
    Execution --> Collect[Collect Results]
    Collect --> Eval[Multi‑Metric Evaluation]
    Eval --> Score[Compute Quality Score]
    Score --> Report[Generate Report]
    Report --> End
```

#### Feature: Decision Framework (Keep/Discard)
```mermaid
flowchart LR
    Score --> Threshold{Score >= Threshold?}
    Threshold -- Yes --> Keep[KEEP Path]
    Threshold -- No --> Discard[DISCARD Path]
    Keep --> End
    Discard --> End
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