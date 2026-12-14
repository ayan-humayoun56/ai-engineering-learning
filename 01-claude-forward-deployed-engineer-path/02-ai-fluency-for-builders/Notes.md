# AI Fluency for Builders
 
**Track:** Claude Forward Deployed Engineer (FDE) Path | **Course:** 2 of the path
**Provider:** Claude Academy | **Completed:** [add date]
 
---
 
## The Big Idea
 
> **The main role of a builder is now delegation.**
 
Delegation means being able to tell apart:
 
| Type of task | Who handles it |
|---|---|
| Tasks the AI should do | **AI** |
| Tasks that require my judgment | **Human** |
| Tasks that work best together | **AI and human, collaboratively** |
 
Getting this split right is what maximizes the output.
 
---
 
## 1. What Generative AI Actually Is
 
Generative AI is powered by three pillars:
 
```mermaid
flowchart LR
    A["Architecture<br/>Neural networks and transformers"] --> G(("Generative AI"))
    B["Data<br/>Code repos, websites, articles"] --> G
    C["Computation<br/>TPUs, GPUs, computing clusters"] --> G
```
 
- **Architecture:** neural networks and transformers. The transformer breakthrough was a game changer in the AI field.
- **Data:** the things the AI is actually trained on, such as code repositories, websites and articles.
- **Computation:** TPUs, GPUs and computing clusters that let LLMs learn from this massive amount of data.
 
With these foundations, the course also covered what AI can actually do and is good at, as well as what it cannot do and where its limitations are.
 
---
 
## 2. The Builder's Toolkit
 
The toolkit helps builders delegate tasks to AI more effectively. It involves **six competencies**:
 
```mermaid
flowchart LR
    E["Empathy"] --> D["Design"] --> A["Architecture"] --> I["Implementation"] --> J["Judgment"] --> S["Shipping"]
 
    style E fill:#fde2e2,stroke:#c0392b
    style S fill:#fde2e2,stroke:#c0392b
    style D fill:#fff4d6,stroke:#d4a017
    style J fill:#fff4d6,stroke:#d4a017
    style A fill:#e0f5e4,stroke:#27ae60
    style I fill:#c6efce,stroke:#1e8449,stroke-width:3px
```
 
| Zone | Competencies | AI strength |
|---|---|---|
| **Middle** | Implementation, and parts of Architecture | **Strongest.** Implementation (writing code) is the part I can delegate most freely and comfortably |
| **Edges** | The two ends of the chain | **Weakest** |
 
---
 
## 3. Writing a Good Description
 
A good description is what enables AI to write and build effectively. It follows a **description chain**:
 
```mermaid
flowchart LR
    U["User voice"] --> P["Product requirements"] --> T["Technical spec"] --> AI["AI instructions"]
```
 
**The more thoughtful the description, the better the output.**
 
---
 
## 4. Discernment for Code
 
There are **five lenses** for evaluating AI-written code:
 
| # | Lens | What it means |
|---|---|---|
| 1 | **Functional integrity** | Run all the functional testing: unit, integration, regression, stress and end-to-end tests |
| 2 | **Production readiness** | Ask the AI to explicitly list the assumptions it made in the code, then run production scenarios and see how the code behaves |
| 3 | **Problem fit** | |
| 4 | **Experience quality** | |
| 5 | **Responsible impact** | |
 
**Habit to take away:** instruct the AI to write test cases alongside the code, and to test it.
 
### Building Responsible Code
 
The most important question in the AI software-development era is *how do I build responsible code?*
 
- Build **guardrails**
- Ask the AI to **name its biases**
- **Question all the assumptions** in the code
- Ask about the **approach**, and **why** that approach was chosen
 
---
 
## 5. Discernment for User Experience
 
Four things to check:
 
1. **Clarity**
2. **Hierarchy and progressive disclosure**
3. **Accessibility as a baseline**
4. **Feedback and responsiveness**
 
> **Design literacy** is translating your taste into something executable.
 
---
 
## 6. Diligence and Sharing Your Work
 
- **Understand the code I haven't written**, and use AI to help me understand it
- **Write good PR descriptions**
- **Disclose AI use responsibly**, so the reviewer knows where AI can make mistakes
 
```mermaid
flowchart LR
    V["Verification"] --> T["Transparency"] --> U["Understanding"]
```
 
---
 
## Key Takeaways
 
- The builder's main role is **delegation**: knowing what to give to AI, what needs my judgment, and what we do together.
- AI is strongest at **implementation** and weakest at the edges of the toolkit.
- **A better description gives a better output.**
- Evaluate AI-written code through **five lenses**, and have the AI write tests alongside the code.
- Responsible building means guardrails, named biases and questioned assumptions.
- Share work with **verification, transparency and understanding**.
 
