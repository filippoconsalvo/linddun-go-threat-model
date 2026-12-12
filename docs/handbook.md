# Privacy threat modeling with LINDDUN GO: the theory, then how I applied it

This file is written so that I can read it once, even after months, and be able to
explain the whole project again.

- **Part 1** is the theory from zero: privacy threats, data flow diagrams, LINDDUN, GDPR basics.
- **Part 2** is the workshop step by step: what I did, why, and what I found.
- **Part 3** is the short version for the night before an interview.

Contents

- [Part 1: The theory](#part-1-the-theory)
  - [1.1 Privacy is not the same as security](#11-privacy-is-not-the-same-as-security)
  - [1.2 Threat modeling in four questions](#12-threat-modeling-in-four-questions)
  - [1.3 Data flow diagrams](#13-data-flow-diagrams)
  - [1.4 The seven LINDDUN categories](#14-the-seven-linddun-categories)
  - [1.5 LINDDUN GO: the card game](#15-linddun-go-the-card-game)
  - [1.6 From threats to priorities](#16-from-threats-to-priorities)
  - [1.7 The GDPR concepts you need](#17-the-gdpr-concepts-you-need)
  - [1.8 How privacy threats are mitigated](#18-how-privacy-threats-are-mitigated)
  - [1.9 Glossary](#19-glossary)
- [Part 2: How I applied it to CampuSano](#part-2-how-i-applied-it-to-campusano)
  - [Step 1: understand the system](#step-1-understand-the-system)
  - [Step 2: write down the assumptions](#step-2-write-down-the-assumptions)
  - [Step 3: model the system with DFDs](#step-3-model-the-system-with-dfds)
  - [Step 4: elicit threats with the cards](#step-4-elicit-threats-with-the-cards)
  - [Step 5: prioritise](#step-5-prioritise)
  - [Step 6: what I would do about it](#step-6-what-i-would-do-about-it)
  - [Step 7: problems I hit and what they taught me](#step-7-problems-i-hit-and-what-they-taught-me)
- [Part 3: Interview cheat sheet](#part-3-interview-cheat-sheet)

---

# Part 1: The theory

## 1.1 Privacy is not the same as security

**Security** protects a system and its data from attackers: nobody unauthorised should
read, change or block them (confidentiality, integrity, availability).

**Privacy** protects **people** (the *data subjects*) from what can be done with data
about them. The difference is *who the threat can be*:

- In security, the organisation that owns the system is the defender.
- In privacy, **the organisation itself can be the problem**: it collects too much,
  keeps it too long, shares it with a third party, combines it to infer things the person
  never said, or uses it for a purpose the person never expected.

A perfectly secure system, with no hacker able to get in, can still violate privacy.
In CampuSano (Part 2) nothing is "hacked": the main risks come from **legitimate**
staff seeing too much and from a **legitimate** data export to a company.

## 1.2 Threat modeling in four questions

Threat modeling means looking for what can go wrong in a system **while designing it**,
when fixing it is cheap. Every method answers the same four questions
(the "Threat Modeling Manifesto" / Adam Shostack's framing):

| Question | In my workshop |
|---|---|
| 1. What are we working on? | Understand CampuSano and draw its data flow diagrams |
| 2. What can go wrong? | Go through LINDDUN GO cards and find privacy threats |
| 3. What are we going to do about it? | Prioritise; then mitigations ([Step 6](#step-6-what-i-would-do-about-it)) |
| 4. Did we do a good enough job? | Check coverage (all 7 categories), verify card IDs, list open questions |

For **security** the classic framework is **STRIDE** (Microsoft). For **privacy** it is
**LINDDUN** (KU Leuven), which was inspired by STRIDE and uses the same kind of model.

## 1.3 Data flow diagrams

Both STRIDE and LINDDUN start from a **Data Flow Diagram (DFD)**: a picture of where
personal data comes from, where it goes, where it is stored and who touches it.
Threats are then attached to the elements of the diagram, so nothing is forgotten.

| Element | Meaning | Symbol (classic notation) | Example in CampuSano |
|---|---|---|---|
| **External entity** | A person or system outside our control that sends or receives data | rectangle | the student, DataAnalytics |
| **Process** | Something that transforms or moves data | circle / rounded box | "Pseudonymise and export" |
| **Data store** | Where data rests | two parallel lines (in Mermaid: a cylinder) | the table code ↔ identity |
| **Data flow** | Data moving between elements; labelled with *what* data | arrow | "pseudonymised file" |
| **Trust boundary** | A line where the level of trust changes | dashed line | the UPM organisation |

Two practical rules:

- **Levels.** A *level 0* (context) diagram shows the whole system as one process and
  its external entities. *Level 1* opens the process into sub-processes and data stores.
- **Look at the boundaries.** Every flow that **crosses a trust boundary** is a hot spot:
  data leaves the place where we control it.

## 1.4 The seven LINDDUN categories

LINDDUN is an acronym: each letter is a category of privacy threat. Each one is the
opposite of a privacy property we want.

| Letter | Threat | What it means | Property we want | Simple example |
|---|---|---|---|---|
| **L** | **Linking** | Associating data items or actions to learn more about a person or group | unlinkability | the same pseudonym in every monthly export lets someone build a history |
| **I** | **Identifying** | Learning the identity of a person (through leaks, deduction or inference) | anonymity / pseudonymity | "female, 24, master in X, lives in residence Y" is one person |
| **N** | **Non-repudiation** | Being able to attribute a claim or action to a person, so they cannot deny it | plausible deniability | a whistleblower's report is digitally signed |
| **D** | **Detecting** | Deducing that a person is involved just by observing, without reading the content | undetectability | logs show that a student logged into a mental-health app |
| **D** | **Data disclosure** | Collecting, storing, processing or sharing more personal data than needed | data minimisation, confidentiality | admin staff see questionnaire answers they do not need |
| **U** | **Unawareness & unintervenability** | Not informing, involving or empowering people about their data | transparency, control | students are not told their answers may go to a company |
| **N** | **Non-compliance** | Deviating from legislation, standards and best practices | compliance | processing health data without a legal basis |

**The trick question: repudiation.** In STRIDE, *repudiation* is a **security** threat:
a user does something bad and then denies it, so we want logs and signatures to prove it.
In LINDDUN, *non-repudiation* is a **privacy** threat: sometimes a person *needs* to be
able to deny something (a vote, an anonymous report, a visit to a sensitive service).
The same property is good or bad depending on whose side you look from.

**Detecting vs Identifying vs Data disclosure.** Detecting does not need the content
or the name: knowing *that* someone used a service is already a leak. In CampuSano,
the fact that a student uses a psychological support service is sensitive by itself.

## 1.5 LINDDUN GO: the card game

LINDDUN comes in versions with different effort:

- **LINDDUN GO**: the lightweight one, a **deck of cards**. Each card describes one
  typical privacy threat, with a short description, questions to ask ("could this happen
  here?", "would it be a problem?") and examples. The cards are grouped by category
  and each has an ID made of the category and a number, such as `L4` or `DD5`
  (I used the 2024 version of the deck, about thirty cards).
- **LINDDUN PRO**: systematic. Go through every DFD element and flow for every category.
- **LINDDUN MAESTRO**: the most detailed, with a richer system model.

How a LINDDUN GO session works:

1. Draw the DFD first.
2. Each participant gets cards (in a team, a "hand" each).
3. For each card, the team looks for **elements or flows of the DFD where that threat
   could occur**. If they find one, they write down the threat: where, why, who is
   affected, what the consequences are.
4. Discuss, merge duplicates, then prioritise.

GO is fast and good for teams with little privacy experience; the price is that it
does not guarantee completeness (you only find what the cards make you think about).

## 1.6 From threats to priorities

Not every threat is equally urgent. The simplest method is qualitative:

**risk = likelihood × impact**, each rated *high / medium / low*.

- **Likelihood**: how easily and how often could it happen? Does it happen *by design*
  (always) or only if someone makes an effort?
- **Impact**: how bad is it for the people affected? Health data, stigma,
  discrimination and loss of trust are high impact.

When information is missing, the honest answer is not "fine" and not "violation", but
**"needs clarification"**, with a provisional priority valid *if* the threat is confirmed.

## 1.7 The GDPR concepts you need

Privacy threat modeling is usually done with the GDPR in mind (in Spain together with the
national law, the LOPDGDD). The concepts I used:

| Concept | What it says | Article |
|---|---|---|
| Personal data | Any information about an identified or **identifiable** person | 4(1) |
| Special categories | Health data (and others) are forbidden unless a specific exception applies | 9 |
| **Pseudonymisation ≠ anonymisation** | Pseudonymised data, which can be re-linked with extra information (a key table), **is still personal data**; only truly anonymous data is outside the GDPR | 4(5), Recital 26 |
| Principles | Purpose limitation, **data minimisation**, **storage limitation** | 5 |
| Transparency | People must be told what is done with their data, why, for how long, with whom | 13, 14 |
| Profiling / automated decisions | Evaluating people automatically; decisions with significant effects need safeguards and human intervention | 4(4), 22 |
| Privacy by design | Build data protection into the system from the start | 25 |
| **Controller vs processor** | The *controller* decides why and how; a *processor* processes on its behalf under a contract | 4(7), 4(8), 28 |
| **DPIA** | Data Protection Impact Assessment: mandatory when processing is likely high-risk (e.g. health data + profiling + vulnerable people) | 35 |

**Language trap (Spanish):** *responsable del tratamiento* = **controller**,
*encargado del tratamiento* = **processor**. The Italian/English-looking words point
the wrong way ("encargado" sounds like "in charge", but it is the processor).

## 1.8 How privacy threats are mitigated

A useful checklist is Jaap-Henk Hoepman's **eight privacy design strategies**:

| Strategy | Idea | Typical techniques |
|---|---|---|
| **Minimise** | Collect and keep less | drop fields, retention limits, deletion |
| **Hide** | Make data less visible or linkable | encryption, pseudonymisation, aggregation, generalisation, k-anonymity |
| **Separate** | Keep data in different places | key table stored apart, separate databases |
| **Abstract** | Use less detail | age ranges instead of birth dates, counts instead of rows |
| **Inform** | Tell people | clear, layered privacy notices |
| **Control** | Let people decide | consent, opt-out, access and deletion requests |
| **Enforce** | Have and apply rules | access control by role, contracts, policies |
| **Demonstrate** | Be able to prove it | DPIA, logs of who accessed what, audits |

The first four are technical ("data-oriented"), the last four organisational ("process-oriented").

**Two terms an interviewer may test:**

- **Quasi-identifiers**: attributes that are not identifying alone but are in combination
  (age + degree + residence + nationality). Latanya Sweeney showed in 2000 that ZIP code,
  gender and date of birth alone identify about 87% of the US population.
- **k-anonymity**: every combination of quasi-identifiers in a dataset is shared by at least
  *k* people, so each person hides in a group of *k*. Small groups (a master's degree with
  12 students) break it easily.

## 1.9 Glossary

| Term | Meaning |
|---|---|
| Data subject | The person the data is about (here: the student). |
| DFD | Data flow diagram: entities, processes, stores, flows, trust boundaries. |
| Trust boundary | Where control/trust changes; flows crossing it are hot spots. |
| Hot spot | Part of the system where threats concentrate. |
| Pseudonym | A code that replaces the identity; reversible with a key table. |
| Stable pseudonym | The same code every time → enables linking over time. |
| Quasi-identifier | Attribute that identifies in combination with others. |
| Secondary use | Using data for a purpose different from the one it was collected for. |
| DPO | Data Protection Officer (*delegado de protección de datos*). |
| DPIA | Data Protection Impact Assessment (*evaluación de impacto*, EIPD). |

---

# Part 2: How I applied it to CampuSano

**Context.** The workshop was part of the course *Ciberseguridad y Protección de Datos*
at the Universidad Politécnica de Madrid (my Erasmus year, December 2026). It was assigned
in a week when I was away, and it was meant for groups of four. As an Erasmus student
without a group I asked the professor if I could do it alone, and he agreed. The
deliverable was a report of **at most 4 pages**, in Spanish. This repository is an
English version of that work, plus a mitigation step I added afterwards.

## Step 1: understand the system

**CampuSano** is a fictional university platform for psychological support and
suicide prevention, given as the case study. In my own words:

- **Students** log in with their university account, enter contact details and
  socio-demographic data (age, year, type of accommodation, economic situation), ask for
  help, and answer **questionnaires about their wellbeing and risk**.
- **Administrative staff** see what the student entered, assign a psychologist and
  book appointments.
- **Psychologists** see the data, questionnaires and history of the students
  **assigned to them**, and write follow-up notes.
- The **service manager** receives activity reports: number of requests and appointments
  per period and per degree.
- **The new proposal:** send a company, **DataAnalytics**, a **pseudonymised file**
  that combines CampuSano data (socio-demographics + questionnaire answers) with
  **academic data** (grades, submissions, how often the student connects to Moodle).
  Each student gets a **stable code**, and the file is sent **repeatedly**. The goal is
  to train a model that predicts which students may need support.
- Some aspects were explicitly **left open** by the case: how long data is kept, what
  students are told, and whether DataAnalytics may reuse the data.

**First conclusion:** the most sensitive part is not the app itself but the new
**export of health-related data to a third party**, combined with academic data, for
**profiling**. That is the hot spot I expected the threats to concentrate on.

## Step 2: write down the assumptions

A threat model is only as good as its assumptions, so I wrote them down before drawing:

1. Login is delegated to the university's single sign-on (SSO); it is not modelled as a
   separate process.
2. "Data entered by students" includes the questionnaire answers, so **admin staff see
   them too**.
3. The activity-report process (P4) gets each request's degree from the student data.
4. Pseudonymise-and-export (P5) runs **inside the university**; the code ↔ identity
   table (DS4) never leaves it.
5. The psychologists' notes (DS3) are **not** exported, as the case states.
6. Retention periods, the content of the notices and reuse by DataAnalytics are
   **pending**: I do not assume they are violations.

Assumption 6 matters: it produced the "needs clarification" verdicts in Step 4.

## Step 3: model the system with DFDs

### Level 0 (context)

The whole application is one process; around it, the six external entities and two
trust boundaries. The red flow is the one that leaves the organisation.

```mermaid
flowchart LR
    E1["E1 Student"]
    E6["E6 DataAnalytics<br/>(external company)"]
    subgraph UPM["Trust boundary: UPM organisation"]
        E2["E2 Administrative staff"]
        E3["E3 Psychologist"]
        E4["E4 Service manager"]
        E5["E5 Academic systems<br/>(records + Moodle)"]
        subgraph APP["Trust boundary: CampuSano application"]
            P0(("0 CampuSano"))
        end
    end
    E1 -->|"profile, help request, questionnaire answers"| P0
    P0 -->|"appointments, request status"| E1
    E2 -->|"assigned psychologist, appointment"| P0
    P0 -->|"everything the student entered"| E2
    E3 -->|"follow-up notes"| P0
    P0 -->|"data and history of assigned students"| E3
    P0 -->|"counts per period and degree"| E4
    E5 -->|"grades, submissions, Moodle activity"| P0
    P0 ==>|"pseudonymised file, repeated deliveries"| E6
    linkStyle 8 stroke:#b03a2e,stroke-width:3px
    style UPM fill:none,stroke:#777777,stroke-dasharray:6 4
    style APP fill:none,stroke:#1f4e79,stroke-dasharray:6 4
```

### Level 1

The application opened into five processes and four data stores. Flows are numbered
(F1–F19) and described in the table below.

```mermaid
flowchart LR
    E1["E1 Student"]
    E6["E6 DataAnalytics<br/>(external company)"]
    subgraph UPM["Trust boundary: UPM organisation"]
        E2["E2 Administrative staff"]
        E3["E3 Psychologist"]
        E4["E4 Service manager"]
        E5["E5 Academic systems<br/>(records + Moodle)"]
        subgraph APP["Trust boundary: CampuSano application"]
            P1("P1 Student portal")
            P2("P2 Refer and book")
            P3("P3 Psychological follow-up")
            P4("P4 Activity reports")
            P5("P5 Pseudonymise and export")
            DS1[("DS1 Student data<br/>profile + questionnaires")]
            DS2[("DS2 Requests, assignments,<br/>appointments")]
            DS3[("DS3 Psychologists'<br/>history and notes")]
            DS4[("DS4 Code ↔ identity")]
        end
    end
    E1 -->|F1| P1
    P1 -->|F2| E1
    P1 -->|F3| DS1
    P1 <-->|F4| DS2
    DS1 -->|F5| P2
    P2 -->|F6| E2
    E2 -->|F7| P2
    P2 <-->|F8| DS2
    DS1 -->|F9| P3
    DS2 -->|F10| P3
    P3 -->|F11| E3
    E3 -->|F12| P3
    P3 <-->|F13| DS3
    DS2 -->|F14| P4
    P4 -->|F15| E4
    DS1 -->|F16| P5
    E5 -->|F17| P5
    P5 <-->|F18| DS4
    P5 ==>|F19| E6
    linkStyle 18 stroke:#b03a2e,stroke-width:3px
    style UPM fill:none,stroke:#777777,stroke-dasharray:6 4
    style APP fill:none,stroke:#1f4e79,stroke-dasharray:6 4
```

| Flow | From → To | Data | Crosses a boundary? |
|---|---|---|---|
| F1 | E1 → P1 | contact, age, year, accommodation, economic situation; help request; questionnaire answers | yes (from outside the organisation) |
| F2 | P1 → E1 | assigned appointments, status of the request | yes |
| F3 | P1 → DS1 | profile + answers | no |
| F4 | P1 ↔ DS2 | request; reading appointments | no |
| F5 | DS1 → P2 | profile + questionnaires | no |
| F6 | P2 → E2 | **everything the student entered**, answers included | yes (out of the app) |
| F7 | E2 → P2 | assigned psychologist, appointment | yes |
| F8 | P2 ↔ DS2 | assignments and appointments | no |
| F9 | DS1 → P3 | profile + questionnaires of assigned students | no |
| F10 | DS2 → P3 | assignments | no |
| F11 | P3 → E3 | data, questionnaires and history of assigned students | yes (out of the app) |
| F12 | E3 → P3 | follow-up notes | yes |
| F13 | P3 ↔ DS3 | notes / history | no |
| F14 | DS2 → P4 | requests and appointments, with degree | no |
| F15 | P4 → E4 | counts per period and degree | yes (out of the app) |
| F16 | DS1 → P5 | socio-demographics + questionnaire answers | no |
| F17 | E5 → P5 | grades, submissions, Moodle connection frequency | yes (into the app) |
| F18 | P5 ↔ DS4 | stable code ↔ name and e-mail | no |
| **F19** | **P5 → E6** | **pseudonymised file, repeated deliveries** | **yes, out of the organisation** |

**Why the model looks like this:**

- **Two nested trust boundaries.** Staff and academic systems are inside the university
  but outside the application: they are trusted *more* than a company, *less* than the
  application's own processes. The student and DataAnalytics are outside both.
- **P5 is a separate process** and **DS4 a separate store**, because the export is the
  hot spot. Drawing them explicitly makes the key question visible: whoever holds DS4 can
  turn the "pseudonymised" file back into names.
- **F19 is red**: the only flow that leaves the organisation, with health-related data.

In the original report the diagrams were drawn as SVG in the classic DFD notation; here
they are in Mermaid so that GitHub renders them and they can be edited as text.

## Step 4: elicit threats with the cards

**How I chose the cards.** I went through the deck looking for cards whose questions
had a clear answer in my DFD, focusing on the hot spots (F19 and P5, the admin view F6,
the login F1), and making sure that **all seven LINDDUN categories** were covered.
I kept 10 cards.

**Three possible verdicts per card:**

- **Applies**: the threat can happen in this design.
- **Needs clarification**: it depends on information the case leaves open (Step 2,
  assumption 6). The professor wanted these *flagged as open questions*, not counted
  as violations. For each one I wrote **what to ask**.
- **Does not apply**: the card's conditions are not met, with the reason.

**Result: 5 apply, 4 need clarification, 1 does not apply.**

### Applies

**L4: Linkable dataset** (Linking) · *where:* F19, successive deliveries
- **Threat:** the **stable code** repeats in every delivery, so DataAnalytics can join all
  records of the same student over time (questionnaires, grades, submissions,
  connections) and build a history without knowing the name.
- **Affected:** the students in the file.
- **Consequences:** a third party accumulates an ever more complete profile of mental
  health and performance; the longer the history, the easier re-identification (→ I5).

**I5: Identifiable dataset** (Identifying) · *where:* F19, F15
- **Threat:** removing name and e-mail is **not anonymisation**. Age, year, degree,
  accommodation, economic situation, grades and submissions are **quasi-identifiers**,
  often unique in small groups. And since the university keeps DS4, the file is
  **pseudonymised, not anonymous**: it is still personal data. The activity reports (F15)
  by degree and period can also point to a person when a count is tiny (one request in a
  small master's degree).
- **Affected:** students.
- **Consequences:** revealing that someone receives psychological care or is at risk;
  stigma and discrimination.

**L5: Profiling users** (Linking) · *where:* F19 and the future model inside CampuSano
- **Threat:** the declared goal is a model that **infers support needs** from grades,
  submissions and connection frequency: it deduces **health information from data
  collected for a different purpose**.
- **Affected:** every student the model is applied to, **including those who never
  used CampuSano**.
- **Consequences:** wrong "risk" labels (false positives and negatives),
  stigmatisation, unrequested interventions, automated decisions about people.

**DD5: Overexposure of personal data** (Data disclosure) · *where:* DS1 → P2 → E2 (F5, F6); F19
- **Threat:** to refer a student and book an appointment, admin staff need contact
  details and availability, but they see **everything the student entered**, including
  economic situation and the wellbeing/risk answers. The export also gives a third
  party the full answers. (Psychologists' access is already limited to their assigned
  students: that part is fine.)
- **Affected:** students.
- **Consequences:** very sensitive data in the hands of non-clinical staff who may know
  the student personally, and more points from which it can leak.

**D2: Detectable service usage** (Detecting) · *where:* F1, login with the university account
- **Threat:** even if HTTPS hides the content, logging in with the university account
  leaves a trace in the SSO and campus network logs that **this student accessed
  CampuSano**. Whoever reads those logs (e.g. IT staff) could know who uses the service.
- **Affected:** student users.
- **Consequences:** revealing that someone seeks psychological help, which can
  discourage people from asking for it.
- **To verify:** who can read those logs, and whether appointment reminders are sent to
  the university e-mail (subject lines are visible too).

### Needs clarification

**DD2: Excessive amount of data collected** (Data disclosure) · *where:* F16, F17 → F19
- **Open questions:** (1) does the file include only CampuSano users or **all students**?
  Training a model usually needs a comparison group, which would multiply the people
  affected; (2) how detailed is the Moodle activity (every login with date and time, or an
  aggregated frequency)? (3) are accommodation and economic situation really necessary?
- **What to ask:** the exact list of fields, the population included, the frequency of deliveries.

**DD4: Unnecessary data retention** (Data disclosure) · *where:* DS1–DS4 and the copy at E6
- **Open questions:** how long CampuSano keeps data after a student is discharged or
  leaves the university; how long DataAnalytics keeps each delivery and whether it deletes
  it after training; **how long DS4 is kept**, since DS4 is what allows re-identification.
- Without limits, students and graduates stay exposed indefinitely.

**U1: Insufficient transparency** (Unawareness) · *where:* F1, registration and questionnaires
- **Open questions:** before answering the questionnaires, are students told that their
  answers and Moodle activity may be shared, pseudonymised, with DataAnalytics? For what
  purpose, for how long, and how to object?
- **Risk if missing:** the student shares intimate information **believing that only
  their psychologist will see it**.

**Nc1: Non-compliance of processing with applicable regulations** (Non-compliance) · *where:* whole system, especially F19
- Health data is a **special category** (GDPR art. 9), in Spain (GDPR + LOPDGDD).
- **Open questions:** the legal basis of the **secondary use** and whether it is
  compatible with the original purpose; whether DataAnalytics acts as **processor**
  (art. 28 contract) or as **controller**; whether a **DPIA** was done (art. 35, very
  likely mandatory: health data + profiling + vulnerable people); whether DataAnalytics
  may reuse the data.
- Documented to be raised with the **Data Protection Officer**.

### Does not apply

**Nr2: Non-repudiation of sending** (Non-repudiation) · *where:* F1, F12
- The card asks: is data digitally signed? who holds the keys? Here submissions are
  authenticated web forms and the case mentions no digital signature of messages or
  questionnaires. **Assumption:** no signatures.
- The trace that does exist (access logs) is covered by D2.
- To be revisited if, for example, consents were signed with a digital certificate.

"Does not apply" is still a result: it shows the category was **considered**, not forgotten.

### Coverage check

| Category | Cards |
|---|---|
| Linking | L4, L5 |
| Identifying | I5 |
| Non-repudiation | Nr2 (does not apply) |
| Detecting | D2 |
| Data disclosure | DD5, DD2, DD4 |
| Unawareness & unintervenability | U1 |
| Non-compliance | Nc1 |

## Step 5: prioritise

Risk = likelihood × impact (High / Medium / Low). Cards that need clarification (*)
have a **provisional** priority, valid if the threat is confirmed.

| # | Card | Likelihood | Impact | Risk | Why |
|---|---|---|---|---|---|
| 1 | **I5** | High | High | **High** | Very distinctive quasi-identifiers and small groups; would reveal psychological care or suicide risk. |
| 2 | **L5** | High | High | **High** | It is the declared purpose of the project; risk labels hit the person directly. |
| 3 | **DD5** | High | High | **High** | Happens by design, in every admin lookup and every delivery to DataAnalytics. |
| 4 | L4 | High | Medium | Medium-high | The stable code makes it unavoidable; alone it does not identify, but it amplifies I5 and L5. |
| 5 | Nc1* | Medium | High | Medium-high | Depends on the answers; health data without a legal basis means fines and lost trust. |
| 6 | U1* | Medium | High | Medium-high | If the notice does not mention the sharing, trust in a crisis service breaks. |
| 7 | D2 | Medium | Medium | Medium | Requires access to technical logs and intent; reveals usage, not content. |
| 8 | DD2* | Medium | Medium | Medium | Its effect depends on the population and the level of detail of the file. |
| 9 | DD4* | Medium | Medium | Medium | Extends the exposure time; fixed by setting retention periods. |
| — | Nr2 | — | — | does not apply | No digital signatures in the system. |

**The story in one sentence:** the three highest risks all come from the **new data
export** and from **over-broad internal access**, not from an external attacker.

## Step 6: what I would do about it

*This step was not part of the workshop deliverable; I added it to answer the third
threat-modeling question.* Mitigations, with the design strategy ([1.8](#18-how-privacy-threats-are-mitigated)) they use:

| Threat | What I would do | Strategy |
|---|---|---|
| **I5** | Generalise quasi-identifiers (age ranges, no accommodation/economic fields unless justified); check k-anonymity of each file before sending it; suppress small counts in reports (e.g. show "< 5"); contractually forbid re-identification. | Abstract, Minimise, Hide, Enforce |
| **L5** | Do the DPIA **before** building the model; never use its output for automated decisions (human review, GDPR art. 22); measure false positives/negatives and bias; tell students and let them object. | Demonstrate, Control, Inform |
| **DD5** | Role-based views: admin staff see contact details and availability only; questionnaire answers only for the assigned psychologist; log who reads sensitive fields. | Minimise, Enforce, Demonstrate |
| **L4** | If a longitudinal history is not essential, use a new pseudonym per delivery; if it is, limit its duration and fields. Keep DS4 separate, with very restricted access. | Hide, Separate |
| **Nc1 / U1** | Define the legal basis; sign an art. 28 processor contract (no reuse); layered notice **before** the questionnaires; opt-out from the secondary use; involve the DPO. | Enforce, Inform, Control |
| **D2** | Restrict and minimise SSO/network logs about the service; neutral wording in e-mails and calendar invites. | Minimise, Hide |
| **DD2 / DD4** | Field-by-field justification; retention schedule for DS1–DS4; DataAnalytics deletes each delivery after training. | Minimise |

## Step 7: problems I hit and what they taught me

- **Starting from zero.** I missed the introduction week, so I first studied the slides,
  the example solution and the card deck before touching the case. Understanding the
  method first made the analysis faster.
- **Working alone on a group task.** Instead of skipping it, I wrote to the professor
  explaining my situation as an Erasmus student and asked to do it individually. He agreed.
- **Verifying the card IDs.** Card titles and numbers change between deck versions.
  I checked all ten against the official LINDDUN GO data and found one wrong ID:
  *Detectable service usage* is **D2**, not "De2". I also renamed the data stores from
  D1–D4 to **DS1–DS4**, because "D2" was now both a card and a store. Small, but in a
  threat model ambiguous IDs cause real confusion.
- **The legal vocabulary.** *Responsable* (controller) and *encargado* (processor)
  are false friends; getting them wrong would have reversed the meaning of Nc1.
- **Not inventing violations.** The case left some points open on purpose. Marking them
  "needs clarification" with a precise question is more useful (and more honest) than
  assuming the worst.

---

# Part 3: Interview cheat sheet

## The project in 30 seconds

> "I did a privacy threat model of a university mental-health platform using **LINDDUN
> GO**. I drew data flow diagrams with trust boundaries, then used the threat cards to find
> privacy threats in all seven LINDDUN categories. Ten cards: five threats that apply,
> four open questions, one category that didn't apply. The highest risks were not hackers:
> a plan to send a 'pseudonymised' dataset to an analytics company, which can be
> re-identified through quasi-identifiers and is used to profile students, and admin staff
> seeing far more data than they need. I prioritised them by likelihood and impact and
> proposed mitigations like generalisation, role-based views and a DPIA."

## Things worth remembering

- LINDDUN = **L**inking, **I**dentifying, **N**on-repudiation, **D**etecting,
  **D**ata disclosure, **U**nawareness & unintervenability, **N**on-compliance.
- GO = cards (lightweight), PRO = systematic per DFD element, MAESTRO = most detailed.
- DFD = external entities, processes, data stores, data flows, **trust boundaries**.
- **Pseudonymised data is still personal data** (GDPR Recital 26).
- Health data = special category (art. 9). DPIA = art. 35. Processor contract = art. 28.
  Automated decisions = art. 22.
- Top 3 in CampuSano: I5 (re-identification), L5 (profiling), DD5 (overexposure).

## Questions I should be able to answer

**What is LINDDUN and how is it different from STRIDE?**
Both are threat-modeling frameworks based on DFDs. STRIDE finds **security** threats
(spoofing, tampering, repudiation, information disclosure, denial of service, elevation of
privilege). LINDDUN finds **privacy** threats, where the organisation itself, its staff or
its partners can be the source of harm.

**Why is non-repudiation a privacy threat if it is a security goal?**
Because sometimes people need deniability: an anonymous report, a vote, using a sensitive
service. What protects the system can expose the person.

**Pseudonymisation vs anonymisation?**
Pseudonymisation replaces identifiers with a code but can be reversed with extra
information (DS4 in my model), so it is still personal data. Anonymisation must be
irreversible, considering all means reasonably likely to be used, including combining
quasi-identifiers. Removing name and e-mail is almost never enough.

**What is a quasi-identifier? Give an example.**
An attribute that identifies in combination: age + degree + residence in CampuSano;
ZIP code + gender + date of birth in Sweeney's study (~87% of Americans unique).

**What was the most important threat and why?**
I5, re-identification of the exported file: it is likely (quasi-identifiers, small groups,
repeated deliveries with a stable code) and the impact is extreme (revealing mental-health
care or suicide risk). L4 makes it worse, because linking over time adds detail.

**How would you fix it?**
Minimise and generalise fields, check k-anonymity before each delivery, suppress small
groups, rotate pseudonyms if history is not needed, keep the key table separate,
a processor contract that forbids re-identification and reuse, and a DPIA.

**When is a DPIA required?**
When processing is likely to result in high risk: here health data (special category),
profiling, vulnerable data subjects and a new use of data, so almost certainly yes.

**Controller or processor?**
The university decides why the data is processed, so it is the controller. DataAnalytics is a
processor if it only trains the model on the university's instructions under an art. 28
contract; if it decides its own purposes (reuse), it becomes a controller.

**Why mark threats as "needs clarification" instead of applying them?**
Because the case left those points open. A good threat model separates confirmed threats
from open questions, and for each open question says exactly what to ask.

**How does this connect to a SOC job?**
- **D2 is about logs**: SOC analysts are exactly the people who read SSO and network logs.
  Privacy-aware monitoring means minimising and restricting access to logs that reveal
  sensitive behaviour.
- **Breaches of personal data** have legal deadlines (GDPR art. 33: notify the authority
  within 72 hours when required), so a SOC needs to know which systems hold special
  categories of data.
- Threat modeling trains the same skill as incident analysis: follow the data, find where
  it crosses trust boundaries, ask what an insider or a partner could do with it.
