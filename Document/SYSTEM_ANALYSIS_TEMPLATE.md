# 🧭 System Analysis & Documentation Template

A structured checklist to understand, analyze, and document a software system — from user-level behavior to internal architecture.

---

## 1. User-Level Exploration
**Goal:** Understand what the system does before inspecting the code.

- [ ] Install or run the system.  
- [ ] Test main user functions.  
- [ ] List what tasks can be performed.  
- [ ] Note inputs and outputs (files, UI, CLI, API, etc.).  
- [ ] Observe patterns or peculiar behaviors (“slow on X”, “logs activity”, “uses DB”).  

**Deliverable:**  
A brief *functional summary* of what the system does and how the user interacts with it.

---

## 2. Use Cases
**Goal:** Understand the system from a functional perspective.

- [ ] Draw a general Use Case Diagram (main flows).  
- [ ] Add 2–3 less common or error-related use cases.  
- [ ] Include short textual descriptions for each use case.

**Deliverable:**  
A clear picture of how users interact with the system.

---

## 3. Domain Concepts
**Goal:** Identify the key ideas the system represents internally.

- [ ] List core entities (e.g., `File`, `Folder`, `Hash`, `Result`).  
- [ ] Sketch their relationships (simple domain diagram).  
- [ ] Note each entity’s responsibilities and main data.  

**Deliverable:**  
A conceptual model of the system’s domain.

---

## 4. Code Structure (Modules & Components)
**Goal:** Understand how the system is organized internally.

- [ ] Explore the project’s folder or namespace structure.  
- [ ] Identify entry points (`main`, controllers, services, etc.).  
- [ ] Categorize files by layer (UI, logic, persistence, utilities…).  
- [ ] Draw a high-level diagram of modules and dependencies.  

**Deliverable:**  
A structural view of the code and its main responsibilities.

---

## 5. Linking Functional and Technical Views
**Goal:** Connect use cases with actual code components.

- [ ] Pick 1–2 key use cases and list which modules participate.  
- [ ] Draw a simple *Component* or *C4 Container* diagram showing relationships.  

**Deliverable:**  
A combined view: what the system does and how it is implemented.

---

## 6. Key Internal Flows
**Goal:** Understand how critical operations are executed internally.

- [ ] Choose 1–2 important flows (e.g., “scan files”, “save configuration”).  
- [ ] Represent them with a simple Sequence or Activity diagram.  
- [ ] Describe what data flows between modules.  

**Deliverable:**  
A clear picture of system behavior at runtime.

---

## 7. Technical Decisions & Observations
**Goal:** Capture insights and architectural reasoning.

- [ ] Record observed design decisions (frameworks, libraries, algorithms).  
- [ ] Add possible motivations (“SHA-1 used for simplicity”, “sequential for safety”).  
- [ ] Note assumptions, limitations, or risks.  

**Deliverable:**  
A list of architectural or implementation notes (can be stored as ADRs).

---

## 8. Final Summary
**Goal:** Consolidate understanding into a concise document.

- [ ] Write a 1–2 page summary including:
  - System purpose  
  - High-level architecture  
  - Main functional flows  
  - Key decisions and potential improvements  

**Deliverable:**  
A short, high-value documentation file that summarizes the entire system.

---

### 📁 Suggested structure in your repository

docs/
├── SYSTEM_ANALYSIS_TEMPLATE.md
├── use_cases/
├── diagrams/
├── adr/
└── summaries/

---

**Recommended tools**
- **Diagrams:** Mermaid, PlantUML, Excalidraw, or Draw.io  
- **Text & notes:** Markdown in VS Code or Obsidian  
- **Version control:** Git + GitHub  
- **Decision tracking:** ADR format (`docs/adr/`)

---
