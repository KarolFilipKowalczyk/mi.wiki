The **Early** depth zone (0.00 → 0.15) covers the first ~15% of a transformer’s layers.  
Across architectures, Early layers perform **surface, structural, and lexical preprocessing** that prepares representations for later reasoning, memory, routing, and safety mechanisms.

They handle token identity, punctuation, boundaries, early instruction cues, and safety keyword detection — but do not perform deep reasoning.

---

## Functional Roles in the Early Zone

### **1. Token-level preprocessing**
- morphology and subword processing  
- capitalization and casing features  
- punctuation interpretation  
- lexical shortcut patterns  

### **2. Structural boundary detection**
- delimiters: parentheses, quotes, brackets  
- sentence and clause boundaries  
- newline or indentation structure  

### **3. Reference initialization**
- early mention detection  
- marking candidate antecedents  
- pronoun → entity hypothesis signals  

### **4. Early instruction & safety cues**
- question-form detection  
- imperative detection  
- surface-level toxicity / danger keyword signals  

These cues are weak individually but accumulate across layers.

---

## Relevant Mechanisms in Early Depth

Mechanisms commonly active in the Early depth zone include:

- [[Mechanisms/Local Pattern Detection]]
- [[Mechanisms/Content Detection]]
- [[Mechanisms/Pattern Completion]]
- [[Mechanisms/Sequential Continuation]]
- [[Mechanisms/Next-Token Structuring]]
- [[Mechanisms/Early Knowledge Activation]]
- [[Mechanisms/Context Selection]]
- [[Mechanisms/Routing Control]]
- [[Mechanisms/Representation Compression]]
- [[Mechanisms/Feature Construction]]
- [[Mechanisms/Semantic Disambiguation]] *(very early stage only)*

---

## Typical Head Types in Early Depth

Early layers contain highly localized or structural heads such as:

- [[Head Types/Previous-Token Head]]
- [[Head Types/Local-Pattern Head]]
- [[Head Types/Reference-Resolution Head]]
- [[Head Types/Instruction Head]]
- [[Head Types/System-Prompt Head]]
- [[Head Types/Delimiter Head]]
- [[Head Types/Boundary Head]]
- [[Head Types/Relative-Position Head]]
- [[Head Types/Sectioning Head]]
- [[Head Types/Content-Detection Head]]
- [[Head Types/Safety-Classification Head]]
- [[Head Types/Topic-Relevance Head]]
- [[Head Types/Focus Head]]
- [[Head Types/Router Head]]

These heads usually attend to nearby tokens, delimiters, or surface markers.

---

## MLP Behaviors in Early Depth

Typical MLP roles include:

- token-feature enrichment  
- normalization of structural punctuation  
- injecting “questionness” / “imperative” signals  
- shallow safety scoring  
- early formatting awareness (e.g., code blocks, lists)

Knowledge-heavy features do **not** usually appear yet.

---

## Circuit Patterns That Begin in Early Depth

Early layers often form the **first step** of multi-layer circuits:

### **Induction Circuit (E → M → L)**
- Early: previous-token structure  
- Middle: induction pattern detection  
- Late: name movement / copying  

### **Coreference Circuit (E → M)**
- Early: candidate mention marking  
- Middle: semantic resolution  

### **Safety Pipeline (E → L → F)**
- Early: keyword-risk detection  
- Late: safety steering  
- Final: refusal / redirection heads  

### **Instruction Pipeline (E → M → F)**
- Early: detection of interrogatives & imperatives  
- Middle: task-mode determination  
- Final: output constraints / formatting  

---

## Notes

- Early layers are surprisingly stable across different model families.  
- They produce **foundational representational scaffolding** for all downstream computation.  
- Even in very large models, Early functions remain similar.

---

## Other Depths

- Depth Model/Early
- [[Depth Model/Middle]]
- [[Depth Model/Late]]
- [[Depth Model/Final]]
