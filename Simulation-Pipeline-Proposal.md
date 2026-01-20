```mermaid
flowchart TD
  A[CSR / SAP / define.xml / TLF shells] --> B[Layer A: Targets 
Target outputs/logic checks + tolerances]
  B -->|human review gate| B2[Targets approved]

  B2 --> C[Optimizer proposes θ]
  C --> D[Layer B: Simulator 
truth tables from θ + seed]
  D --> E[Layer C: Mapper 
SDTM → ADaM]
  E --> F[Layer D: Scorer 
CSR-like summaries + loss vs targets]

  F --> G[Run Ledger  
log θ, seeds, artifacts, scores]
  G --> C

  subgraph AI_Agents[AI Agents]
    A1[Extract targets from CSRs + config drafts]:::agent
    A2[Gap diagnosis + tuning suggestions]:::agent
    A3[Auto-reporting + test suggestions]:::agent
  end

  A --> A1 --> B
  F --> A2 --> C
  F --> A3 --> G

  classDef agent fill:#f6f6f6,stroke:#999,stroke-dasharray: 3 3;
```