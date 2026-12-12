# LINDDUN GO privacy threat model: a university mental-health platform

A **privacy threat model** of *CampuSano*, a (fictional) university platform for
psychological support and suicide prevention, made with **LINDDUN GO**, the card-based
version of the LINDDUN privacy threat modeling framework.

The interesting part of the case is a plan to send a company, DataAnalytics, a
**pseudonymised dataset** that combines students' wellbeing questionnaires with their
academic data, to train a model that predicts who may need support.

What I did:

1. **Modelled the system** with data flow diagrams (level 0 and level 1): 6 external
   entities, 5 processes, 4 data stores, 19 flows, 2 trust boundaries.
2. **Elicited threats** with 10 LINDDUN GO cards covering all 7 categories:
   **5 apply, 4 need clarification, 1 does not apply**.
3. **Prioritised** them by likelihood × impact.
4. **Proposed mitigations** (added after the workshop) using privacy design strategies and the GDPR.

**[docs/handbook.md](docs/handbook.md)** explains the theory from zero (privacy vs
security, DFDs, the LINDDUN categories, GDPR basics) and then the whole analysis step by step.

## The system

```mermaid
flowchart LR
    E1["Student"]
    E6["DataAnalytics<br/>(external company)"]
    subgraph UPM["Trust boundary: university"]
        E2["Administrative staff"]
        E3["Psychologist"]
        E4["Service manager"]
        E5["Academic systems<br/>(records + Moodle)"]
        subgraph APP["Trust boundary: CampuSano"]
            P0(("CampuSano"))
        end
    end
    E1 -->|"profile, help request, questionnaire answers"| P0
    P0 -->|"appointments"| E1
    P0 -->|"everything the student entered"| E2
    P0 -->|"data of assigned students"| E3
    P0 -->|"activity counts"| E4
    E5 -->|"grades, submissions, Moodle activity"| P0
    P0 ==>|"pseudonymised file, repeated deliveries"| E6
    linkStyle 6 stroke:#b03a2e,stroke-width:3px
    style UPM fill:none,stroke:#777777,stroke-dasharray:6 4
    style APP fill:none,stroke:#1f4e79,stroke-dasharray:6 4
```

The full level 0 and level 1 diagrams, with every flow described, are in the
[handbook](docs/handbook.md#step-3-model-the-system-with-dfds).

## Results

| # | Card | Category | Where | Verdict | Risk |
|---|---|---|---|---|---|
| 1 | **I5** Identifiable dataset | Identifying | export to DataAnalytics; activity reports | applies | **High** |
| 2 | **L5** Profiling users | Linking | export + the future prediction model | applies | **High** |
| 3 | **DD5** Overexposure of personal data | Data disclosure | admin staff view; export | applies | **High** |
| 4 | L4 Linkable dataset | Linking | stable code in repeated deliveries | applies | Medium-high |
| 5 | Nc1 Non-compliance with regulations | Non-compliance | whole system, mainly the export | needs clarification | Medium-high* |
| 6 | U1 Insufficient transparency | Unawareness | registration and questionnaires | needs clarification | Medium-high* |
| 7 | D2 Detectable service usage | Detecting | login with the university account | applies | Medium |
| 8 | DD2 Excessive data collected | Data disclosure | fields sent to DataAnalytics | needs clarification | Medium* |
| 9 | DD4 Unnecessary data retention | Data disclosure | all data stores and the copy at DataAnalytics | needs clarification | Medium* |
| — | Nr2 Non-repudiation of sending | Non-repudiation | submissions | does not apply | — |

\* provisional: valid if the open question is answered the wrong way.

Key findings:

- **"Pseudonymised" is not "anonymous".** Age, degree, accommodation, economic
  situation and grades are quasi-identifiers; in small groups they point to one person,
  and the university keeps the key table. The file is still personal (health) data.
- **The model profiles everyone**, including students who never asked for help, by
  inferring mental-health needs from data collected for another purpose.
- **Insiders see too much.** Administrative staff only need contact details and
  availability to book an appointment, but they see the wellbeing and risk answers.
- **Even metadata is sensitive.** Login logs reveal *who* uses a psychological service,
  without reading any content.
- The three highest risks come from **design choices**, not from an external attacker.

The full register, with proposed mitigations, is in
[`threat-model/threat-register.csv`](threat-model/threat-register.csv).

## Repository structure

```text
linddun-go-threat-model/
├── README.md
├── docs/
│   └── handbook.md               # theory + the analysis step by step + interview notes
└── threat-model/
    └── threat-register.csv       # the 10 cards: element, verdict, risk, mitigation
```

## Notes

- Done for a workshop of the course *Ciberseguridad y Protección de Datos*
  (Universidad Politécnica de Madrid, December 2026). The workshop was meant for groups of
  four; I did it individually with the professor's permission. The original deliverable was a
  4-page report in Spanish; this repository is my English version, plus a mitigation step.
- CampuSano is a fictional case provided for the workshop; it is described here in my
  own words and the original brief is not included.
- Card IDs and titles follow the official LINDDUN GO deck (2024 version).
  LINDDUN is developed by the DistriNet group at KU Leuven: <https://linddun.org>.

License: [CC BY 4.0](LICENSE).
