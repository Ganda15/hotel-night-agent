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

## Multi-agent keyword exact info
```mermaid
flowchart TD
 Keyword[Mot-cle: night audit / incendie / securite / DAE / overbooking] --> Router
 Router -->|A2A| HotelDocAgent[Documents hotel: procedure interne, PMS, journal]
 Router -->|A2A| GeneralAgent[Info generale fiable: reglementation, pompiers, securite]
 Router -->|A2A| AuditAgent[Night audit chiffres]
 Router -->|A2A| SecurityAgent[Securite incendie DAE]
 HotelDocAgent --> Verifier
 GeneralAgent --> Verifier
 AuditAgent --> Verifier
 SecurityAgent --> Verifier
 Verifier --> JEV[JEV: exact, source, urgent]
 JEV --> Human[Validation humaine si risque]
 Human --> Answer[Reponse immediate: quoi faire, numero, ordre, trace]
```
Regle: mot-cle urgent = reponse immediate, sources differentes, hotel + general, jamais inventer numero/procedure, 112/18/15/17 si danger.

## Night Audit 4-5 etoiles redraw
```mermaid
flowchart TD
 PMS[PMS Opera Protel Mews] --> CSV[CSV Excel PDF]
 POS[POS Micros Lightspeed] --> CSV
 PAY[Paiement Ingenico Adyen Stripe] --> CSV
 OTA[OTA Booking Expedia VCC] --> CSV
 CSV --> MATCH[Exception Dashboard match room amount last4]
 MATCH --> ERR[Erreurs: split payment TVA package room move duplicate]
 ERR --> CHECK[Guided Close Checklist reason code]
 CHECK --> HAND[Handover 6h45 FrontDesk Finance Housekeeping]
 CHECK --> SAFE[Safety panic lone worker confirmation voids 3h]
 SAFE --> MULTI[Multilingue FR EN IT ES RU AR DE PT]
 HAND --> FIN[Financial Controller rapport propre]
```
