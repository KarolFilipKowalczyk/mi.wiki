# **Spec**
*Standards for naming, evidence, and proposal quality across mi-wiki.org.*

This page defines the core conventions used throughout the wiki.  
It ensures internal consistency, clarity, and scientific rigor when documenting new Mechanisms, Head Types, Circuits, or interpretability findings.

---

# **1. Naming Conventions**

Naming in mi-wiki follows principles from the papers:

- **Transformer Mechanisms** (2025)  
- **Attention Head Naming Convention** (2025)

These conventions are applied consistently across all pages.

---

## **1.1 Mechanisms**

Mechanisms describe *what the model does*.

### **Rules**
- Names use **Title Case** (e.g., *Pattern Completion*, *Semantic Routing*).  
- Avoid capability-style names (e.g., “memory,” “reasoning”) unless scoped.  
- Prefer **behavioral specificity** over vague terms.  
- Mechanisms are **model-agnostic** (not tied to specific architectures).

### **Examples**
- ☑ **Coreference**  
- ☑ **Factual Recall**  
- ☑ **Long-Range Dependency**  
- ☑ **Output Schema Enforcement**

---

## **1.2 Head Types**

Head Types categorize recurrent attention head behaviors found across models.

### **Rules**
- Name format: **Noun Phrase + “Head”**  
- Use hyphens for multi-word head names (e.g., *Mode-Switch Head*).  
- Describe observable behavior, not implementation details.  
- Avoid overloading names used in literature unless well-established.

### **Examples**
- ☑ **Name-Mover Head**  
- ☑ **Copy-Suppression Head**  
- ☑ **Safety-Persona Head**  
- ☑ **Relative-Position Head**

---

## **1.3 Circuits**

Circuits describe multi-layer computations.

### **Rules**
- Name format: **<Function> Circuit**  
- Must reflect the **primary mechanism** being implemented.  
- Circuit pages should not require specific model versions.

### **Examples**
- ☑ **Induction Circuit**  
- ☑ **IOI Circuit**  
- ☑ **Narrative-Structure Circuit**

---

## **1.4 Depth Zones**

Depth names correspond to emergent layer clusters:

- **Early**  
- **Middle**  
- **Late**  
- **Final**

Only these terms should be used in taxonomy and pages.

---

## **1.5 File & Page Naming**

### **Paths**
- Mechanisms: `Mechanisms/<Name>`  
- Head Types: `Head Types/<Name> Head>`  
- Circuits: `Circuits/<Name> Circuit>`  
- Meta pages: root level (`About`, `Methods`, `Glossary`, `Spec`, `License`)

### **Do not:**
- include punctuation in file names  
- pluralize folder names  
- use abbreviations in file names (only inside text)

---

# **2. Evidence Tiers**

Mechanistic interpretability requires clear evidence to justify taxonomy entries.  
Each page should indicate the highest tier of evidence available.

---

## **Tier 0 — Hypothesis**
- Conceptual idea  
- No experiments yet  
- Can be added only as a **proposal**, not a full page  

---

## **Tier 1 — Observational**
- Attention patterns observed  
- Behavior reproducible in outputs  
- Weak evidence  
- Typical for early head type hypotheses

---

## **Tier 2 — Correlational**
- Ablation or probing changes model behavior  
- Strong clusters of attention behavior  
- SAE feature correlation  
- Not yet causally validated

---

## **Tier 3 — Causal (Preferred Minimum)**
- Activation patching identifies component responsibility  
- Causal scrubbing confirms circuit structure  
- SAE directions validated with interventions  
- Multiple prompt pairs used

---

## **Tier 4 — Cross-Model Evidence (Gold Standard)**
- Behavior found across multiple model families  
- Consistent head type roles across GPT / LLaMA / Mistral / etc.  
- Circuit structure partially invariant across architectures  
- Strongest evidence tier

---

## **Required Tier by Page Type**
| Page Type | Minimum Tier |
|-----------|--------------|
| Mechanism | Tier 3 |
| Head Type | Tier 2 (Tier 3 preferred) |
| Circuit | Tier 3 |
| Depth Model | Tier 3 |
| Meta Pages | N/A |

---

# **3. Proposal Guidelines**

Contributors proposing new pages should follow these guidelines.

---

## **3.1 Proposal Categories**

A proposal may add:

- a new **Mechanism**  
- a new **Circuit**  
- a new **Head Type**  
- a new **Feature Class** (if using SAEs)  
- a new **Meta Page** (Methods, Tools, etc.)  
- an expansion of an existing page  

---

## **3.2 Proposal Requirements**

Each proposal must include:

### **1. Name**
Following naming conventions.

### **2. Category**
Mechanism / Head Type / Circuit / Feature Class / Other.

### **3. Description**
1–3 paragraphs describing the behavior or concept.

### **4. Evidence Tier**
State the current evidence level (0–4).  
Pages added below Tier 2 should be clearly marked as provisional.

### **5. Minimal Reproduction**
Provide a simple set of prompts or cases where the behavior is observed.

### **6. Motivation**
Why does this belong in the taxonomy?  
Is it distinct from existing mechanisms/head types?

### **7. Expected Interactions**
At least 3 links to:
- mechanisms  
- circuits  
- head types  
- depth zones  

### **8. Sources / References**
If applicable: TLens notebooks, SAE features, MI papers.

---

# **4. Review Standards**

When reviewing a proposal:

### **Accept** if:
- follows naming conventions  
- evidence ≥ required tier  
- behavior is distinct from existing concepts  
- page can be written consistently with the wiki style  

### **Revise** if:
- naming inconsistent  
- concept partially overlaps with an existing mechanism  
- unclear or insufficient evidence  
- lacks reproduction example  

### **Reject** if:
- redundant with existing page  
- insufficient evidence over repeated revisions  
- too capability-focused (“intelligence”, “understanding”)  
- overly speculative (Tier 0 with no path to Tier 2+)  

---

# **5. Style Consistency Requirements**

All pages must follow:

- **section structure** (Summary → Functional Description → Implementation → Depth → Evidence → Related → Associated Heads → Circuits → Examples → Notes)  
- **Title Case headings**  
- **cross-linking** to relevant pages  
- **evidence-minded tone**  
- **model neutrality**

Use the format established by existing pages as templates.

---

# **6. Related pages**

- [[Methods]]  
- [[Mechanisms]]  
- [[Head Types]]  
- [[Circuits]]  
- [[Depth Model]]  
- [[Glossary]]  
