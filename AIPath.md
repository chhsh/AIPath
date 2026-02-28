```mermaid
graph TD
    %% Month 1: The "Brains" (Foundations)
    M1[<b>Month 1: The AI Context</b><br/>Beyond Prompting]
    M1 --> M1_1[Tokenization & Context Windows]
    M1 --> M1_2[System Prompt Engineering & SKILL.md]
    M1 --> M1_3[Model Selection: Cost vs. Latency vs. Reasoning]

    %% Month 2: The "Memory" (Retrieval)
    M2[<b>Month 2: The Memory Layer</b><br/>Advanced RAG]
    M2 --> M2_1[Vector DBs: Pinecone, Weaviate, pgvector]
    M2 --> M2_2[Semantic Chunking & Hybrid Search]
    M2 --> M2_3[Reranking Strategies]

    %% Month 3: The "Surgical" Skills (Fine-Tuning)
    M3[<b>Month 3: The Weights</b><br/>Surgical Fine-Tuning]
    M3 --> M3_1[PEFT/LoRA Fundamentals]
    M3 --> M3_2[Unsloth & QLoRA for Fast Training]
    M3 --> M3_3[Dataset Curation: The Senior Advantage]

    %% Month 4: The "Action" (Agents)
    M4[<b>Month 4: Agentic Design</b><br/>Orchestration]
    M4 --> M4_1[Function Calling & Tool Use]
    M4 --> M4_2[Multi-Agent Frameworks: CrewAI, LangGraph]
    M4 --> M4_3[Planning & Reflection Loops]

    %% Month 5: The "Quality" (Evals)
    M5[<b>Month 5: LLMOps & Evals</b><br/>Senior Leadership]
    M5 --> M5_1[Automated Evals: RAGAS, DeepEval]
    M5 --> M5_2[Guardrails: NeMo, LlamaGuard]
    M5 --> M5_3[Observability: LangSmith, Weights & Biases]

    %% Chain months vertically
    M1 --> M2
    M2 --> M3
    M3 --> M4
    M4 --> M5

    %% Final Transformation
    M5 --> ARCH[<b>AI SYSTEM ARCHITECT</b>]

    style ARCH fill:#f96,stroke:#333,stroke-width:4px
    style M3 fill:#e1f5fe,stroke:#01579b
```
