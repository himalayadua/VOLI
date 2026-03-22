# Voli — Autonomous Research Intelligence

> *"Voli"* comes from Esperanto — meaning **"to wish"** or **"to want."**
> It's the idea of AI that doesn't just respond, but actively **pursues** knowledge.

---

## What Is Voli?

Voli is an autonomous AI research system. You give it a question. It thinks, searches, hypothesizes, experiments, reflects, and delivers a comprehensive research report — all without you lifting a finger.

Demo: What you’re seeing is the live research graph for a board: the backend has taken the Research Question (top-level objective, here: improving transformer attention) and materialized it as a structured decomposition the UI calls territories and branches.
- Territories are the coarse thematic splits of the problem space
- Branches are the concrete execution threads the autonomous runner can schedule  
    - each tied to workspace state, events, and (when active) work items and runs.
- New branch nodes and links appear when the system spawns or records lineage from planning, fan-out, or branch-management steps.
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
    A([🔍 You provide a research question]) --> B[Semantic Analysis<br/>Unpack assumptions, angles & term meanings]
    B --> C[Seed Paper Retrieval<br/>arXiv search across multiple query angles]
    C --> D[Fan-Out Planning<br/>LLM generates 4–8 parallel research directions]

    D --> E[Branch 1]
    D --> F[Branch 2]
    D --> G[Branch N...]

    E & F & G --> H[Per-Branch Cycle<br/>Retrieval → Hypothesis → Gap Detection]

    H --> I{Cross-Branch Analysis}
    I -->|Overlap or method transfer detected| J[Spawn Cross-Pollination Branch]
    I -->|Unanswered question found| K[Spawn Gap Sub-Branch]
    I -->|Branch runs dry| L[Mark Saturated · Archive]

    J & K --> H
    L --> M{All branches saturated?}
    M -->|No| H
    M -->|Yes| N[Phase 2: Deep Execution<br/>Focused experiments on best directions]
    N --> O([📄 Research Report])

    style A fill:#4f46e5,color:#fff,stroke:none
    style O fill:#059669,color:#fff,stroke:none
    style M fill:#f59e0b,color:#fff,stroke:none
    style I fill:#f59e0b,color:#fff,stroke:none
```

Every branch and its findings persist to a shared knowledge graph, so the system builds on what it learns — cross-pollinating insights between directions as it goes.

---

## Autonomous Research Loop Design

### Core Loop Architecture:
```
ON board_created(research_question):
    1. UNPACK_QUESTION          // surface hidden assumptions, overlooked angles
    2. FETCH_SEED_PAPERS        // multi-query arXiv search
    3. FAN_OUT_TO_BRANCHES      // LLM generates 4–8 parallel directions

// Worker ticks each active board on a schedule:
WHILE not all_branches_saturated:
    FOR EACH active_branch IN parallel:
        4. RETRIEVE_PAPERS          // targeted search for this branch's question
        5. ANALYZE_LANDSCAPE        // what's the state of the art here?
        6. GENERATE_HYPOTHESES      // novel, testable directions
        7. DETECT_GAPS              // what's still unanswered? any contradictions?
        8. CROSS_ANALYZE_BRANCHES   // overlap or method transfer with other branches?
        9. SCORE_SATURATION         // is this branch still producing new signal?

        IF gap_found:
            SPAWN_SUB_BRANCH(gap_question)
        IF cross_pollination_detected:
            SPAWN_BRIDGE_BRANCH(transfer_question)
        IF saturation_score < threshold (x2 rounds):
            MARK_SATURATED → ARCHIVE

// Once all branches saturated:
PHASE_2:
    FOR EACH saturated_branch (best directions):
        10. RUN_DEEP_EXPERIMENTS    // focused execution on top findings
        11. EVALUATE_AND_SCORE
        12. SYNTHESIZE_REPORT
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


---

## Research Boards: Create and Walk Away

Everything in Voli is organized around a "board" — one board per research question. When you create a board, Voli initializes it and hands it off to an async worker that runs in the background. You don't wait for it. You don't babysit it. The worker picks up the board on a schedule, runs a tick of work, persists the results, and releases it — then comes back for the next tick.

This means you can have multiple boards running simultaneously, each at a different stage of exploration, all progressing autonomously while you do other things.

```mermaid
sequenceDiagram
    participant You as 🧑 You
    participant UI as Dashboard
    participant API as Backend
    participant DB as Database
    participant Worker as Async Worker

    You->>UI: Create board with research question
    UI->>API: POST /boards
    API->>DB: Initialize board + scheduler state
    API-->>UI: Board created ✓
    You->>UI: Walk away

    loop Every scheduled tick
        Worker->>DB: Claim next due board
        Worker->>Worker: Run one cycle of work
        Worker->>DB: Persist branches, findings, events
        Worker->>DB: Release board
    end

    You->>UI: Check back anytime
    UI->>API: GET /boards/{id}/kanban
    API->>DB: Load board state
    API-->>UI: Live research graph
```

### How the Research Board looks like after 7.5 hours
![Research Board](images/ResearchBoard.png)

---

## Multi-Branch Parallel Exploration

Voli doesn't explore a research question as a single thread. When a board is created, it analyzes the question semantically — unpacking hidden assumptions, overlooked angles, and term ambiguities — then fans out into 4–8 parallel research branches, each targeting a distinct direction or thematic cluster.

Every branch runs its own retrieval and hypothesis cycle independently. After each round, Voli checks whether a branch is still producing new insights: if it keeps finding novel papers and spawning new questions, it stays active. If it runs dry across two consecutive rounds, it's marked saturated and its findings are archived.

![Braches](images/Branches.png)

But branches don't just run in isolation. A cross-branch analyzer watches all active branches simultaneously. When two branches start converging on the same papers, or when a technique from one domain looks applicable to another, Voli spawns a new "cross-pollination" branch to explore that connection. Likewise, when a branch surfaces a gap — an unanswered question or a contradiction between papers — it can spawn a focused sub-branch to chase it down, up to a depth of 3 levels.

The result is a self-organizing exploration graph that grows where the research is richest and prunes itself where it isn't.

```mermaid
flowchart TD
    A[Research Board Created] --> B{Generate Initial Branches}
    B --> C[Primary Branch 1]
    B --> D[Primary Branch 2]
    B --> E[Primary Branch 3]

    C --> F[Retrieval Phase]
    D --> G[Retrieval Phase]
    E --> H[Retrieval Phase]

    F --> I[Hypothesis Generation]
    G --> J[Hypothesis Generation]
    H --> K[Hypothesis Generation]

    I --> L{Evaluate Results}
    J --> M{Evaluate Results}
    K --> N{Evaluate Results}

    L -->|Gap Detected| O[Spawn Gap Branch]
    M -->|Cross-Pollination| P[Spawn Cross-Pollination Branch]
    N -->|Saturated| Q[Archive Results]

    O --> R[Continue Exploration]
    P --> S[Continue Exploration]
```
