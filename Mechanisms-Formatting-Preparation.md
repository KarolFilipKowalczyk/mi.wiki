## Summary
**Formatting Preparation** is a mechanism where the model primes its internal representations for producing structured, well-formatted output before generation begins.  
It anticipates the required layout—such as lists, paragraphs, code blocks, tables, or dialogue turns—and configures the next-token distribution accordingly.  
This mechanism sits between semantic interpretation and final output formatting, ensuring that the model transitions smoothly into the required structure.

---

## Functional Description
Formatting Preparation activates when the prompt signals that a specific output structure will be needed. It begins organizing spacing, punctuation, indentation, and structural markers even before the first token of the formatted output is produced. Unlike Output Schema Enforcement, which ensures strict schema validity, Formatting Preparation handles the *setup phase*, preparing the internal “format frame.”

Formatting Preparation enables:
- anticipating list, table, bullet, or code-block structure  
- preparing indentation, prefix markers, or line breaks  
- organizing latent formatting vectors that downstream layers convert into text  
- smoothing transitions from plain text into structured formatting  
- setting up the “formatting context” for complex outputs  

It operates through mid-layer attention to formatting instructions and MLPs that generate early formatting embeddings used by Later formatting-specific heads.

---

## Implementation Signals

### Attention
- attention to instruction cues such as *list*, *bullet points*, *table*, *format as JSON*, or *write code*  
- retrieval of previous formatting lines (e.g., in multi-step answers)  
- strong focus on delimiters or structural tokens that indicate upcoming formatting patterns  

### MLPs
- generation of latent “format-intent” vectors  
- activation of indentation, bracket, bullet, or table-column expectations  
- suppression of narrative or free-form outputs when a structured format is expected  

### Depth
Formatting Preparation primarily occurs in **Middle → Late** layers, before Output Schema Enforcement finalizes structure.  
See: [[Depth Model/Middle]], [[Depth Model/Late]]

---

## Evidence
Observed across models via:
- ablations causing incorrect initial formatting or missing first-line structure  
- activation patching restoring correct formatting transitions  
- probing studies identifying format-intent latent spaces  
- circuit analyses showing preparation steps before full schema enforcement  

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Preparing list formatting

**Input:**  
*Provide three benefits of renewable energy in bullet-point format.*

**Mechanism:**  
The model activates bullet-list formatting expectations before generating the first dash.

**Output:**  
*- Reduced carbon emissions.  
- Lower long-term energy costs.  
- Improved energy resilience.*

---

### Example 2: Preparing code-block formatting

**Input:**  
*Write a Python function that returns the square of a number.*

**Mechanism:**  
The model prepares indentation, code-block markers, and language-specific syntax before generating the function.

**Output:**  
*def square(x):  
    return x * x*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Structural & Formatting** (PRIMARY) | [[Formatting Head\|Head-Types-Formatting-Head]], [[Delimiter Head\|Head-Types-Delimiter-Head]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]], [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]] | [[Next-Token Structuring Mechanism\|Mechanisms-Next-Token-Structuring]], [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Open Questions
- How does Formatting Preparation decide between multiple possible formats?  
- How early in the model’s depth does format-intent become stable?  
- How does formatting preparation interact with safety constraints on structured outputs?  
- Can formatting preparation be leveraged to improve reliability in strict-format tasks?
