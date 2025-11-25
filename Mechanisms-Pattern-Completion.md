## Summary
**Pattern Completion** is a mechanism where the model extends short, surface-level regularities found in recent tokens.  
It enables continuation of simple sequences, lists, syntactic frames, and formatting patterns without requiring deep reasoning or long-range memory.  
This mechanism defines the model’s most basic predictive behavior, forming the foundation that more advanced mechanisms build upon.

---

## Functional Description
Pattern Completion detects shallow regularities in the immediately preceding context and continues them using local cues such as repetition, parallel structure, or simple enumeration. It operates on short horizons and relies primarily on surface-level token statistics rather than semantic or conceptual understanding.

Pattern Completion enables:
- extending simple lists and enumerations  
- continuing rhythmic or repetitive token sequences  
- maintaining syntactic or structural frames  
- preserving formatting or stylistic regularities  
- predicting the next element in short, shallow patterns  

It operates in early and middle layers where attention heads focus on recent tokens and MLPs generate lightweight structural or formatting cues, forming the base layer of predictive behavior before more complex mechanisms activate.

---

## Implementation Signals

### Attention
- strong attention to the immediately preceding tokens  
- diagonal patterns attending to neighbor positions  
- preference for tokens that share structural or formatting similarity  

### MLPs
- production of shallow structural cues (list markers, rhythm features)  
- lightweight reinforcement of repetitive or patterned token dimensions  

### Depth
Pattern Completion primarily occurs in **Early → Middle** layers, where short-range attention and simple structural features dominate before deeper semantic mechanisms engage.  
See: [[Depth Model/Early]], [[Depth Model/Middle]]

---

## Evidence
Documented across models via:
- ablation studies showing loss of simple list and repetition continuation  
- attention pattern analysis revealing strong neighbor-token bias  
- probing experiments identifying shallow structural features  
- activation patching restoring local-pattern continuation behavior

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Simple sequence continuation

**Input:**  
“One, two, three,”

**Mechanism:**  
The mechanism detects the local numeric sequence and extends it based on shallow repetition patterns.

**Output:**  
*four*

---

### Example 2: Formatting continuation

**Input:**  
“- apple  
- banana”

**Mechanism:**  
The mechanism extends the shallow list structure by repeating formatting and parallel syntax.

**Output:**  
*- cherry*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Previous-Token Head\|Head-Types-Previous-Token-Head]], [[Local Pattern Head\|Head-Types-Local-Pattern-Head]] | [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]], [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Induction Mechanism\|Mechanisms-Induction]], [[Sequential Continuation Mechanism\|Mechanisms-Sequential-Continuation]] | [[Induction Circuit\|Circuits-Induction-Circuit]] |
| **Structural & Boundary** (SECONDARY) | [[Delimiter Head\|Head-Types-Delimiter-Head]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] | [[Next-Token Structuring Mechanism\|Mechanisms-Next-Token-Structuring]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |

---

## Open Questions
- How do deeper mechanisms override or refine basic Pattern Completion?  
- How robust is this mechanism across tokenizers and multilingual settings?  
- To what extent does formatting continuation originate from pretraining versus alignment?
