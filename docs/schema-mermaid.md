# Schema Mermaid — Hotel Night Agent
```mermaid
flowchart TD
 U[Client / Reception nuit] --> F[Frontend]
 F --> API[API FastAPI]
 API --> R[Router Agent]
 R --> RES[Reservations Overbooking]
 R --> AUD[Night Audit]
 R --> SEC[Securite Incendie DAE]
 R --> CON[Conflits]
 RES --> MCP[MCP Tools PMS CRM Paiement]
 AUD --> SQL[Text-to-SQL Read-Only]
 MCP --> WA[Writer FR]
 MCP --> WB[Writer EN]
 WA --> V[Verifier]
 WB --> V
 V --> JEV[JEV Judge]
 JEV --> H[Validation Humaine]
 H --> OUT[Action + Journal nuit]
 API --> DB[(PostgreSQL)]
 API --> LF[Langfuse Traces]
```
## A2A + Metrics
```mermaid
flowchart LR
 Router -->|A2A| ReservationAgent
 Router -->|A2A| AuditAgent
 Router -->|A2A| SecurityAgent
 ReservationAgent --> Writer
 AuditAgent --> Writer
 SecurityAgent --> Writer
 Writer --> JEV
 JEV --> Metrics[Metrics: resolution, escalade, satisfaction, erreurs audit, temps reponse, cout, latence]
```
## Guardrails + RGPD
```mermaid
flowchart TD
 Input --> G1[PII masquage, injection, urgence]
 G1 --> Agents
 Agents --> G2[Sources PMS, citations, pas promesse fausse]
 G2 --> G3[Paiement securise, SQL SELECT allowlist]
 G3 --> JEV
 JEV --> Human
 Data --> RGPD[Consentement, minimisation, UE, droits, suppression, audit]
```
## 21 competences RNCP37827
Data, IA, Produit, Confiance: 21/21 validees decembre 2026.

## Mes 21 competences RNCP37827 — mindmap
```mermaid
mindmap
  root((21 competences))
    Data
      Collecte
      Nettoyage
      SQL PostgreSQL
      Pipelines
      Parquet PySpark
    IA
      Machine learning
      Deep learning bases
      LLM prompts
      RAG embeddings
      Agents LangGraph
      MCP A2A
    Produit
      API FastAPI
      Frontend
      Docker
      Git GitHub Actions
      Tests evaluation
      Langfuse
    Confiance
      Guardrails
      RGPD securite
      Documentation
      Presentation metier
```
