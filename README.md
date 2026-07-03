<a name="top"></a>
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3c72,100:2a5298&height=220&section=header&text=Software%20Engineering&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=32&desc=Semester%20III%20Course%20Material%20%7C%20BS%20Information%20Technology%20%7C%20FCIT&descAlignY=54&descSize=15" width="100%"/>

<img src="https://readme-typing-svg.demolab.com/?font=Poppins&weight=600&size=20&duration=2800&pause=900&color=F4C95D&center=true&vCenter=true&width=680&lines=Concepts+%F0%9F%93%98+Diagrams+%F0%9F%93%8A+Models+%F0%9F%A7%A9+Practice+%F0%9F%92%BB;A+Complete+Semester+III+SE+Knowledge+Base;From+SDLC+to+GRASP+to+a+Playable+Java+Game" alt="Typing SVG" />

<br/>

<img src="https://img.shields.io/badge/University-Punjab%20University%2C%20Lahore-1E3C72?style=for-the-badge" />
<img src="https://img.shields.io/badge/Faculty-FCIT-2A5298?style=for-the-badge" />
<img src="https://img.shields.io/badge/Program-BS%20Information%20Technology-00599C?style=for-the-badge" />
<img src="https://img.shields.io/badge/Semester-III-FFD700?style=for-the-badge&logoColor=black" />
<img src="https://img.shields.io/badge/License-MIT-2ECC71?style=for-the-badge" />

</div>

<br/>

> A single, organized knowledge base covering everything from Semester III's Software Engineering course — process models, requirement engineering, OOAD patterns, UML, system simulation, programming paradigms, and a full playable Java project — explained with diagrams, tables, and models rather than just raw file dumps.

<br/>

## 📑 Table of Contents

<table>
<tr>
<td valign="top">

- [📘 Reference Textbook](#reference-textbook)
- [🔎 Noun Hunting](#noun-hunting)
- [🧩 GRASP Patterns](#grasp-patterns)
- [🧪 Activities](#activities)
- [🎭 Use Case Modeling](#use-case-modeling)
- [🗓️ Week Notes](#week-notes)

</td>
<td valign="top">

- [📈 System Model & Simulation](#system-model--simulation)
- [🧠 Advance Programming Paradigms](#advance-programming-paradigms)
- [🎮 Final Project — Spawn Saver Simulator](#final-project--spawn-saver-simulator)
- [📂 Repository Structure](#repository-structure)
- [🎓 Author & Academic Info](#author--academic-info)
- [📜 License](#license)

</td>
</tr>
</table>

---

## 📘 Reference Textbook

<div align="center">

<img src="https://img.shields.io/badge/SWEBOK%20Guide-V4.0%20(2024)-1E3C72?style=for-the-badge&logoColor=white" />
<img src="https://img.shields.io/badge/Publisher-IEEE%20Computer%20Society-00599C?style=for-the-badge&logoColor=white" />

</div>

This repository references the **Guide to the Software Engineering Body of Knowledge (SWEBOK Guide), Version 4.0**, published by the IEEE Computer Society, edited by **Hironori Washizaki** (Waseda University — IEEE Computer Society 2024 President-Elect, 2025 President).

| | |
|---|---|
| **Editor** | Hironori Washizaki, Waseda University |
| **Publisher** | IEEE Computer Society |
| **Edition** | Version 4.0 (2024) |
| **Scope** | 18 Knowledge Areas covering the full discipline of software engineering |
| **What's New in V4** | Agile & DevOps integrated across knowledge areas; 3 new Knowledge Areas added — *Software Architecture*, *Software Engineering Operations*, and *Software Security* |

<br/>

## 🔎 Noun Hunting

**Noun Hunting** (also called *noun-phrase analysis*) is a lightweight technique for extracting **candidate classes and objects** directly from a written problem description or use case — a bridge between plain-English requirements and an object-oriented model.

```mermaid
flowchart LR
    A[📄 Problem Statement] --> B[🔍 Identify Nouns & Noun Phrases]
    B --> C[🧹 Filter Irrelevant / Duplicate Terms]
    C --> D[🏷️ Map Remaining Nouns to Candidate Classes]
    D --> E[✅ Refine into a Conceptual Class Model]

    style A fill:#1E3C72,color:#fff
    style E fill:#2ECC71,color:#fff
```

| File | Covers |
|---|---|
| `1_Introduction_to_Noun_Hunting.pdf` | What noun hunting is and why it's used in requirements analysis |
| `2_Solution_to_Noun_Hunting.pdf` | A worked solution applying the technique end-to-end |
| `3_Techniques_for_Noun_Hunting.pdf` | Refinement techniques for filtering weak/irrelevant candidate nouns |

<br/>

## 🧩 GRASP Patterns

**GRASP** (General Responsibility Assignment Software Patterns) is a set of guidelines for deciding *which class should be responsible for what* in object-oriented design.

| Pattern | Answers the Question |
|---|---|
| 🏗️ **Creator** | Who should be responsible for creating a new instance of a class? |
| 🧠 **Information Expert** | Which class has the information needed to fulfill a responsibility? |
| 🔗 **Low Coupling** | How do we reduce dependency between classes? |
| 🎯 **High Cohesion** | How do we keep a class's responsibilities focused and related? |
| 🕹️ **Controller** | Who should handle a system event outside the UI layer? |
| 🔄 **Polymorphism** | How do we handle behavior variants based on type? |
| 🏭 **Pure Fabrication** | What if no domain class fits a responsibility well? |
| 🧭 **Indirection** | How do we avoid direct coupling between two components? |
| 🛡️ **Protected Variations** | How do we shield elements from the impact of variation elsewhere? |

<br/>

## 🧪 Activities

| Activity | Focus |
|---|---|
| `Software_Evolution_Based_on_Structure.pdf` | Hands-on exercise analyzing how a system's structure changes as software evolves over time |
| `Shopping_Mall_Solution.pdf` | Case-study solution applying course concepts to a shopping mall management scenario |

<br/>

## 🎭 Use Case Modeling

| UML Element | Meaning |
|---|---|
| 🧍 **Actor** | A user or external system interacting with the system |
| ⭕ **Use Case** | A single unit of functionality the system delivers |
| ➡️ **Association** | A link connecting an actor to a use case |
| ⤷ **Include** | A mandatory sub-behavior always executed as part of the base use case |
| ⤸ **Extend** | An optional sub-behavior that only runs under certain conditions |
| 🔺 **Generalization** | An actor/use case inheriting behavior from a more general one |

**Example structure** *(illustrative — matches the pattern covered in the notes):*

```mermaid
flowchart LR
    Actor(["🧍 Customer"]) --> UC1(("🛒 Place Order"))
    Actor --> UC2(("🔍 Search Product"))
    UC1 -. include .-> UC3(("💳 Make Payment"))
    UC2 -. extend .-> UC4(("⭐ Apply Filter"))

    style Actor fill:#1E3C72,color:#fff
    style UC1 fill:#2A5298,color:#fff
    style UC2 fill:#2A5298,color:#fff
    style UC3 fill:#00599C,color:#fff,stroke-dasharray: 3 3
    style UC4 fill:#00599C,color:#fff,stroke-dasharray: 3 3
```

| File | Covers |
|---|---|
| `Use_Case_Basics.pdf` | Core concepts — actors, use cases, scope, and goals |
| `Use_Case_Diagram_Basics_UML.pdf` | UML notation for drawing use case diagrams |

<br/>

## 🗓️ Week Notes

| Week | Batch | Key Topics |
|---|---|---|
| **Week 3** | IT | Software process, process models, Software Development Life Cycle (SDLC) |
| **Week 4** | IT | Rapid Application Development, Spiral Model, V-Model, Prototype Model, Big Bang Model, Iterative Model |
| **Week 6** | IT | Software Requirements, Requirement Engineering Lifecycle — Elaboration, Specification, Management |
| **Week 3** | 2022 | SDLC — its need and requirements |
| **Week 4** | 2022 | RAD — advantages and disadvantages |

**Generic SDLC flow** referenced across these weeks:

```mermaid
flowchart LR
    R[📋 Requirements] --> D[🎨 Design]
    D --> I[💻 Implementation]
    I --> T[🧪 Testing]
    T --> DP[🚀 Deployment]
    DP --> M[🔧 Maintenance]
    M -. feedback .-> R

    style R fill:#1E3C72,color:#fff
    style T fill:#FFD700,color:#000
    style DP fill:#2ECC71,color:#fff
```

**Process model quick-reference:**

| Model | Best Suited For |
|---|---|
| **Waterfall** | Well-understood, stable requirements |
| **RAD** | Fast delivery with reusable components |
| **Spiral** | Large, high-risk projects needing repeated risk analysis |
| **V-Model** | Projects demanding strict verification & validation |
| **Prototype** | Requirements that are unclear or evolving |
| **Big Bang** | Very small projects with minimal planning |
| **Iterative** | Incremental delivery with continuous refinement |

<br/>

## 📈 System Model & Simulation

*Authored by Talha Yaseen*

| Concept | Description |
|---|---|
| 🏗️ **Investigation Hierarchy** | Structured levels of analyzing a system, from broad system behavior down to fine-grained components |
| 🧮 **Mathematical Modeling** | Representing real-world system behavior using mathematical relationships |
| 📖 **Fundamental Terminology** | Core simulation vocabulary — entities, state variables, events, and time |
| 🔬 **Applied System Analysis** | Practical application of modeling techniques to analyze real system behavior |

<br/>

## 🧠 Advance Programming Paradigms

*Authored by Talha Yaseen*

```mermaid
graph TD
    P[["💻 Programming Paradigms"]]
    P --> IMP["⚙️ Imperative Family<br/>Directing State Mutation"]
    P --> DEC["🧮 Declarative Family<br/>Defining the Outcome"]

    IMP --> PROC["Procedural"]
    IMP --> OOP["Object-Oriented"]

    DEC --> FUNC["Functional"]
    DEC --> LOGIC["Logic"]
    DEC --> QUERY["Query-Based (SQL)"]

    classDef fam fill:#1E3C72,color:#fff,stroke:#FFD700,stroke-width:1px;
    classDef leaf fill:#2A5298,color:#fff;
    class IMP,DEC fam;
    class PROC,OOP,FUNC,LOGIC,QUERY leaf;
```

| Family | Core Idea |
|---|---|
| ⚙️ **Imperative** | Explicitly directs *how* the program changes state, step by step |
| 🧮 **Declarative** | Describes *what* outcome is wanted, leaving the "how" to the system |

Covers: Control Flow & Memory Management • Executive Summary • Master Architecture Flowchart • Comprehensive Comparative Analysis

<br/>

## 🎮 Final Project — Spawn Saver Simulator

<div align="center">

<img src="https://img.shields.io/badge/Language-Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/Type-2D%20Arcade%20Game-2A5298?style=for-the-badge" />

</div>

An egg-catcher style arcade game built in Java — the semester's capstone project, applying the course's software engineering principles (modular design, structured logic, event handling) to a real, playable build.

```mermaid
flowchart TD
    S([🎮 Start Game]) --> SP[🥚 Spawn Egg at Random Position]
    SP --> MV[🧺 Player Moves Basket]
    MV --> CH{Egg Caught?}
    CH -- Yes --> SC[⭐ Increase Score]
    CH -- No --> MS[💥 Egg Missed — Lives -1]
    SC --> LP{Lives Remaining?}
    MS --> LP
    LP -- Yes --> SP
    LP -- No --> GO([🏁 Game Over])

    style S fill:#1E3C72,color:#fff
    style GO fill:#E74C3C,color:#fff
    style SC fill:#2ECC71,color:#fff
```

**Run it:**
```bash
javac *.java
java Main
```
*(Replace `Main` with your actual entry-point class name if different.)*

<br/>

## 📂 Repository Structure

```text
Software-Engineering-Semester-3/
│
├── 📘 Software-Engineering-Book/
│   └── SWEBOK_Guide_V4.pdf
│
├── 🔎 Noun-Hunting/
│   ├── 1_Introduction_to_Noun_Hunting.pdf
│   ├── 2_Solution_to_Noun_Hunting.pdf
│   └── 3_Techniques_for_Noun_Hunting.pdf
│
├── 🧩 GRASP/
│   └── GRASP_Patterns.pdf
│
├── 🧪 Activities/
│   ├── Software_Evolution_Based_on_Structure.pdf
│   └── Shopping_Mall_Solution.pdf
│
├── 🎭 Use-Case/
│   ├── Use_Case_Basics.pdf
│   └── Use_Case_Diagram_Basics_UML.pdf
│
├── 🗓️ Week-Notes/
│   ├── Notes-Week-Three-IT.pdf
│   ├── Notes-Week-Four-IT.pdf
│   ├── Notes-Week-Six-IT.pdf
│   ├── Notes-Week-3-Batch2022.pdf
│   └── Notes-Week-4-Batch2022.pdf
│
├── 📈 System-Model-and-Simulation/
│   └── System_Model_and_Simulation_by_Talha.pdf
│
├── 🧠 Advance-Programming-Paradigms/
│   └── Advance_Programming_Paradigms_by_Talha.pdf
│
├── 🎮 Final-Project-SpawnSaver/
│   └── SpawnSaverSimulator/  (Java source)
│
└── LICENSE
```

<br/>

## 🎓 Author & Academic Info

<div align="center">

### Talha Yaseen

🎓 BS Information Technology &nbsp;•&nbsp; 🏫 FCIT, Punjab University &nbsp;•&nbsp; 📚 Semester III &nbsp;•&nbsp; 🗓️ Batch 2024

<a href="mailto:talhavectorarts@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
</a>
<a href="https://www.linkedin.com/in/talha-yaseen-44a41a341">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<a href="https://github.com/Talha-Yaseen-Hub">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

</div>

<br/>

## 📜 License

<div align="center">

<img src="https://img.shields.io/badge/License-MIT-FFD700?style=for-the-badge&labelColor=1E3C72" />

This repository is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for full details.

</div>

<br/>

<div align="center">

[⬆ Back to Top](#top)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2a5298,100:1e3c72&height=100&section=footer" width="100%"/>

</div>
