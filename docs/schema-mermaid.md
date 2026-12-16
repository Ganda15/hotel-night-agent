# Schema Mermaid — Hotel Night Agent
```mermaid
flowchart TD
 U["Client nuit"] --> F["Frontend"]
 F --> API["API FastAPI"]
 API --> R["Router"]
 R --> RES["Reservations"]
 R --> AUD["Night Audit"]
 R --> SEC["Securite DAE"]
 R --> CON["Conflits"]
 RES --> MCP["MCP Tools"]
 AUD --> SQL["SQL Read Only"]
 MCP --> WA["Writer FR"]
 MCP --> WB["Writer EN"]
 WA --> V["Verifier"]
 WB --> V
 V --> JEV["JEV Judge"]
 JEV --> H["Validation"]
 H --> OUT["Journal nuit"]
 API --> DB[("PostgreSQL")]
 API --> LF["Langfuse"]
```
## A2A + Metrics
```mermaid
flowchart LR
 Router -->|A2A| Reservation
 Router -->|A2A| Audit
 Router -->|A2A| Security
 Reservation --> Writer
 Audit --> Writer
 Security --> Writer
 Writer --> JEV
 JEV --> Metrics["Metrics"]
```
## Guardrails + RGPD
```mermaid
flowchart TD
 Input --> G1["PII urgence"]
 G1 --> Agents
 Agents --> G2["Sources PMS"]
 G2 --> G3["SQL allowlist"]
 G3 --> JEV
 JEV --> Human
 Data --> RGPD["RGPD UE droits"]
```
## 21 competences
```mermaid
mindmap
  root((21 competences))
    Data
      Collecte
      SQL
      Pipelines
    IA
      RAG
      Agents
      MCP A2A
    Produit
      FastAPI
      Docker
      Tests
    Confiance
      Guardrails
      RGPD
      Presentation
```
## Multi-agent keyword
```mermaid
flowchart TD
 Keyword["Mot-cle urgent"] --> Router
 Router -->|A2A| HotelDocs["Docs hotel"]
 Router -->|A2A| General["Info generale"]
 Router -->|A2A| Audit
 Router -->|A2A| Security
 HotelDocs --> Verifier
 General --> Verifier
 Audit --> Verifier
 Security --> Verifier
 Verifier --> JEV
 JEV --> Human
 Human --> Answer["Reponse immediate"]
```
## Night Audit redraw
```mermaid
flowchart TD
 PMS["PMS"] --> CSV["CSV Excel"]
 POS["POS"] --> CSV
 PAY["Paiement"] --> CSV
 OTA["OTA VCC"] --> CSV
 CSV --> MATCH["Exceptions"]
 MATCH --> ERR["Erreurs TVA"]
 ERR --> CHECK["Checklist"]
 CHECK --> HAND["Handover 6h45"]
 CHECK --> SAFE["Safety"]
 SAFE --> MULTI["8 langues"]
 HAND --> FIN["Rapport finance"]
```
