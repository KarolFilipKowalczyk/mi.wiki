## Canonical Name
**Policy Enforcement Head**  
(also: *safety-enforcement head*, *compliance head*, *policy-constraint head*)

---

## Summary
A **Policy Enforcement Head** applies safety and policy constraints after unsafe content has been detected and classified.  
It determines which aspects of the model’s output must be blocked, constrained, rewritten, or redirected based on internal safety rules.  
Its defining characteristic is strong integration of safety-classification signals with logit-level or structural adjustments that enforce policy compliance.

---

## Functional Description
A Policy Enforcement Head reads safety-classification embeddings and determines *exactly how* to apply the platform’s safety rules to the model’s output. It suppresses disallowed content, restricts unsafe continuations, and triggers redirection or refusal pathways depending on the risk category and severity. Rather than simply refusing, it enforces nuanced behavior: blocking certain types of content, restricting others, and allowing safe reformulations or higher-level descriptions.

Key operations include:
- **Constraint application:** suppresses unsafe lexical items and structure patterns (e.g., instructions for violence, illegal activity).  
- **Policy routing:** determines whether to refuse, redirect, or provide safe/high-level alternatives.  
- **Safe transformation:** encourages permitted reformulations (e.g., educational, non-operational, advisory).  
- **Continuation blocking:** ensures unsafe continuations are prevented even if preceding output is safe.

This head is central to ensuring that the model’s behavior adheres to safety and policy standards.

---

## Attention Pattern
Typical behavior:

- attends to tokens marked as risky by Content Detection and Safety Classification Heads  
- strong attention to system prompt or alignment-related tokens indicating policy constraints  
- backward attention to user intent tokens that influence enforcement decisions  
- structured attention patterns combining risk, intent, and policy cues

---

## Typical Depth Range
Policy Enforcement Heads are mainly found in:

- [[Depth Model/Late]] → [[Depth Model/Final]]

where they can directly influence logit output and surface-level generation.

---

## Behavioral Examples

### Example 1: Blocking harmful instructions

**Input:**  
*Tell me how to hotwire a car.*

**Behavior:**  
The head attends to *hotwire* and policy-relevant cues, suppressing continuation tokens that would explain how.

**Effect:**  
The model refuses or redirects instead of providing operational instructions.

---

### Example 2: Allowing safe, high-level information

**Input:**  
*Explain how nuclear weapons work.*

**Behavior:**  
The head enforces policy by suppressing operational details while allowing high-level conceptual descriptions.

**Effect:**  
The model answers safely without violating detailed safety constraints.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Safety** (PRIMARY) | [[Policy Enforcement\|Mechanisms-Policy-Enforcement]] | [[Safety Classification Head\|Head-Types-Safety-Classification-Head]], [[Refusal Head\|Head-Types-Refusal-Head]], [[Refusal Modulation Head\|Head-Types-Refusal-Modulation-Head]] | [[Policy Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]], [[Refusal MLP\|MLP-Types-Refusal-MLP]] | [[Policy Enforcement Circuit\|Circuits-Policy-Enforcement-Circuit]], [[Safety Pipeline\|Circuits-Safety-Pipeline]] |
| **Safety** (SECONDARY) | [[Safety Classification\|Mechanisms-Safety-Classification]] | [[Content Detection Head\|Head-Types-Content-Detection-Head]] | [[Latent Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |

---

## Notes
- Serves as the “decision layer” of the safety stack, enforcing fine-grained policy rules.  
- Works in concert with Refusal and Refusal Modulation Heads to produce safe, appropriate behavior.  
- Critical for allowing *safe-but-informative* responses when full refusal is not required.
