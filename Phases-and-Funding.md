[← Home](Home) | [Project Overview](Project-Overview) | [Implementation Plan](Implementation-Plan) | [Stakeholders](Stakeholders)

---

# Phases & Funding Flowchart — Mitsue Project

<p align="right">Version: v3.0 &nbsp;|&nbsp; Last modified: 2026-08-14</p>

*Derived from `mitsue_phases_funding_flowchart.md` — v3.0, Aug 2026*

> **Nothing is secured yet.** Target/pipeline funding stack (Baseline Rev 1): **¥192M** across five layers vs. a **¥220M** project budget baseline (BAC) plus ¥25M management reserve (¥245M total) — **¥0 raised or committed to date** in any layer, including founder capital. Figures below are planning targets.

---

## Diagram 1 — Phase Spine with Funding Gates

```mermaid
%%{init: {'theme':'base','flowchart':{'htmlLabels':true},'themeVariables':{
  'background':'#404040',
  'primaryColor':'#6796e6','primaryTextColor':'#FFFFFF','primaryBorderColor':'#3655b5',
  'lineColor':'#A8A8A8','textColor':'#DEDEDE',
  'edgeLabelBackground':'#FCEB6C',
  'fontFamily':'Segoe UI, Helvetica, sans-serif'
}}}%%
flowchart LR
    P0["Phase 0<br/>Pre-Foundation<br/>M 1–3"]
    P1["Phase 1<br/>Foundation<br/>M 4–9"]
    P2["Phase 2<br/>Pilot Design<br/>M 10–18"]
    P3["Phase 3<br/>Pilot Build<br/>M 19–30"]
    P4["Phase 4<br/>Operate &amp; Scale<br/>M 31+"]

    G1{{"Gate 1<br/>¥3–8M"}}
    G2{{"Gate 2<br/>¥30–50M"}}
    G3{{"Gate 3<br/>¥120–290M"}}
    G4{{"Gate 4<br/>Revenue<br/>online?"}}

    H1["Hold &amp; Re-pitch"]
    H2["Hold / Descope"]
    H3["Stage Build"]

    P0 --> G1
    G1 -->|Pass| P1
    P1 --> G2
    G2 -->|Pass| P2
    P2 --> G3
    G3 -->|Pass| P3
    P3 --> G4
    G4 -->|Yes| P4

    G1 -->|Short| H1 -.-> G1
    G2 -->|Short| H2 -.-> G2
    G3 -->|Short| H3 -.-> G3
    G4 -->|Partial| P3

    classDef phase fill:#6796e6,stroke:#3655b5,stroke-width:1px,color:#FFFFFF,font-weight:bold
    classDef gate  fill:#e58520,stroke:#A85C10,stroke-width:1px,color:#FFFFFF,font-weight:bold
    classDef hold  fill:#353535,stroke:#FCEB6C,stroke-width:1px,color:#DEDEDE,stroke-dasharray:4 3
    class P0,P1,P2,P3,P4 phase
    class G1,G2,G3,G4 gate
    class H1,H2,H3 hold

    linkStyle default stroke:#A8A8A8,stroke-width:1.4px,color:#000000
    linkStyle 1,3,5,7 stroke:#FCEB6C,stroke-width:2.5px,color:#000000
```

---

## Diagram 2 — Funding Sources Feeding Each Gate

```mermaid
%%{init: {'theme':'base','themeVariables':{
  'background':'#404040',
  'primaryColor':'#6796e6','primaryTextColor':'#FFFFFF','primaryBorderColor':'#3655b5',
  'lineColor':'#A8A8A8','textColor':'#DEDEDE',
  'fontFamily':'Segoe UI, Helvetica, sans-serif',
  'edgeLabelBackground':'#FCEB6C'
}}}%%
flowchart TB
    P0["Phase 0<br/>Pre-Foundation"] --> G1{{"Gate 1<br/>¥3–8M"}}
    G1 --> P1["Phase 1<br/>Foundation"] --> G2{{"Gate 2<br/>¥30–50M"}}
    G2 --> P2["Phase 2<br/>Pilot Design"] --> G3{{"Gate 3<br/>¥120–290M"}}
    G3 --> P3["Phase 3<br/>Pilot Build"] --> G4{{"Gate 4<br/>Revenue"}}
    G4 --> P4["Phase 4<br/>Operate &amp; Scale"]

    F1["L1 — Founders<br/>¥3M"]
    F2["L2 — Government<br/>Grants"]
    F3["L3 — Foundations"]
    F4["L4 — Corporate<br/>Partners"]
    F5["L5 — Operating<br/>Revenue"]

    F1 --> G1
    F2 --> G2
    F3 --> G2
    F2 --> G3
    F3 --> G3
    F4 --> G3
    F5 --> G4

    P1 -.->|Feasibility studies<br/>unlock grants| F2
    P1 -.->|Legal entity<br/>unlocks foundations| F3
    P3 -.->|Working pilot<br/>unlocks corporates| F4
    P3 -.->|Operations begin<br/>generate revenue| F5

    classDef phase fill:#6796e6,stroke:#3655b5,stroke-width:1px,color:#FFFFFF,font-weight:bold
    classDef gate  fill:#e58520,stroke:#A85C10,stroke-width:1px,color:#FFFFFF,font-weight:bold
    classDef fund  fill:#505050,stroke:#6796e6,stroke-width:1.4px,color:#DEDEDE
    class P0,P1,P2,P3,P4 phase
    class G1,G2,G3,G4 gate
    class F1,F2,F3,F4,F5 fund

    linkStyle default stroke:#A8A8A8,stroke-width:1.4px,color:#000000
    linkStyle 1,3,5,7 stroke:#FCEB6C,stroke-width:2.5px,color:#000000
```

---

## Legend

| Shape / Colour | Meaning |
|---|---|
| **Light-blue box** (`#6796e6`) | Project phase — what gets done |
| **Orange diamond** (`#e58520`) | Funding gate — checkpoint between phases |
| **Slate box, light-blue border** (`#505050` / `#6796e6`) | Funding source / layer |
| **Dark dashed box, yellow border** | Hold or descope action when a gate fails |
| **Solid arrow** | Sequential flow / funding inflow |
| **Dotted arrow** | Feedback loop — phase deliverables unlock the next funding layer |

---

## How to Read It

1. **Read the top row left-to-right** — that is the project's forward path through the five phases.
2. **Yellow diamonds are decision gates.** Each one asks: *"Have we secured enough funding to begin the next phase?"* If yes → proceed; if short → loop into a grey hold/descope box and re-pitch.
3. **The bottom row is the funding stack.** Arrows go *upward* into the gate that each funding source unlocks.
4. **Dotted arrows close the loop.** Completing a phase produces deliverables (feasibility studies, legal entity, working pilot) that themselves *unlock the next layer* of funding. This is the engine of the project.

---

## Phase Summary Table

| Phase | Months | Focus | Indicative Budget | Funding Gate |
|-------|--------|-------|-------------------|--------------|
| 0. Pre-Foundation | 1–3 | Local trust, founding team, draft charter | ¥0–0.5M (self-funded) | Gate 1: ¥3–8M |
| 1. Foundation | 4–9 | Legal entity, feasibility studies, advisors | ¥3–8M | Gate 2: ¥30–50M |
| 2. Pilot Design | 10–18 | Engineering, partnerships, permits | ¥15–30M | Gate 3: ¥120–290M |
| 3. Pilot Build | 19–30 | First-stage construction, commissioning | ¥120–290M | Gate 4: Revenue online |
| 4. Operation & Scale | 31+ | Operations, monitoring, replication | Variable | — |

---

## Funding Layer Details

### Layer 1 — Founders (Gate 1)
- Self-funded / founder contributions: ¥0.5–2M
- Friends-and-family / advisor support: ¥1–3M
- Small private donations: ¥1–3M
- **Target for Gate 1: ¥3–8M**

### Layer 2 — Government Grants (Gates 2 & 3)
Unlocked by: Legal entity (Phase 1) + completed feasibility studies

- 地方創生関係交付金 (Regional Revitalization Grants) — Cabinet Office
- 林野庁 forestry subsidies
- NEDO renewable energy R&D grants
- METI green technology subsidies
- Nara Prefecture rural development grants
- Mitsue village subsidies

### Layer 3 — Foundations (Gates 2 & 3)
Unlocked by: Legal entity (Phase 1)

- Nippon Foundation (日本財団)
- Japan Fund for Global Environment (地球環境基金)
- Toyota Foundation
- Japan Foundation Global Partnerships
- MacArthur Foundation / Rockefeller Foundation (Joi Ito network)

### Layer 4 — Corporate Partners (Gate 3)
Unlocked by: Working pilot (Phase 3)

- Dutch corporates: Philips, ASML, Heineken, Royal HaskoningDHV, Arcadis
- Japanese corporates: NTT, SoftBank, Sumitomo Forestry, Mitsui Bussan, Hitachi

### Layer 5 — Operating Revenue (Gate 4)
Generated by: Pilot operations (Phase 3 onwards)

- Data center hosting fees
- Electricity sales (FIT/FIP)
- Heat sales to greenhouses or community
- EV charging fees
- Carbon credits (J-Credit)
- Forestry products (timber, lumber)
- Educational tourism / consulting

---

## Realistic Funding Scenario (First 3 Years)

| Source | Year 1 | Year 2 | Year 3 |
|--------|--------|--------|--------|
| Founder/private | ¥3M | ¥2M | ¥1M |
| Government grants | ¥5M | ¥30M | ¥80M |
| Foundations | ¥3M | ¥10M | ¥20M |
| Corporate partnerships | ¥0 | ¥5M | ¥30M |
| Revenue | ¥0 | ¥0 | ¥3M |
| **Total** | **¥11M** | **¥47M** | **¥134M** |

These are illustrative targets, not commitments. Actual funding mix depends on grant outcomes and partnership negotiations during Phases 1 and 2.

---
*Mitsue AI Data Center Project — [codeberg.org/YR-Design/mitsue-ai-data-center](https://codeberg.org/YR-Design/mitsue-ai-data-center)*
