# IOI Circuit (Indirect Object Identification Circuit)

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Indirect Object Identification (IOI) Circuit** computes which entity should fill the indirect-object position in prompts of the form:

*A gave B X. C gave D X. A gave ___*

The circuit must suppress the subject (“A”) and retrieve the correct indirect object (“B”), even in the presence of distractors (“C gave D…”).

Modern analysis (2024–2025) using **Circuit Tracing**, **Cross-Layer Transcoders (CLTs)**, and **Crosscoders** shows that IOI is implemented by a **multi-layer feature-flow pipeline** consisting of:

1. **Entity detection & boundary marking (Early)**  
2. **Role assignment & entity-state tracking (Middle)**  
3. **Role-based suppression & name retrieval (Late)**

The IOI Circuit remains one of the most thoroughly understood circuits in interpretability and serves as a benchmark for Attribution Graphs, CLT-based mapping, and causal ablation workflows.

---

## High-Level Circuit Flow (Attribution Graph Overview)

### **1. Early Phase — Entity Detection & Span Encoding**
CLT attribution shows early layers construct the latent feature basis the circuit will manipulate:

- [[Previous-Token Head\|Head-Types-Previous-Token-Head]] identifies token boundaries.  
- [[Reference-Resolution Head\|Head-Types-Reference-Resolution-Head]] begins forming entity clusters.  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] writes “entity feature packets” into the residual stream.  
- Crosscoder-aligned features ensure entity representations remain stable across layers.

*Upstream features: entity-identity, capitalization, syntactic roles.*

---

### **2. Middle Phase — Role Assignment & Disambiguation**  
This is the computational heart of the circuit. CLTs reveal transformations such as:

- Repeated-name linking via [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]]  
- Subject/indirect-object distinction via [[Coreference Head\|Head-Types-Coreference-Head]]  
- Role encoding strengthened by:  
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  
  - [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]]  
  - [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]]

This phase distinguishes:

- *(A → B)* from *(C → D)*  
- which event the model must track  
- which entity belongs to the queried agent (A)

Cross-Layer Transcoder mappings show the “A→B” role-feature strengthened while “C→D” is backgrounded but preserved.

---

### **3. Late Phase — Suppression, Copying & Output Stabilization**

Late layers implement the decisive steps of the circuit:

- [[S-Inhibition Head\|Head-Types-S-Inhibition-Head]] writes a **negative feature** onto the subject (A), ensuring it does not appear as output.  
- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] attends from the blank position to the correct indirect object (B).  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] ensures coherent continuation and suppresses noisy alternatives.

*role-feature(subject A) suppresses via a negative activation pathway*  
*role-feature(indirect-object B) is amplified and copied into the output logits*

---

## Components Involved

### Attention Heads
- [[Previous-Token Head\|Head-Types-Previous-Token-Head]] — entity boundary detection  
- [[Reference-Resolution Head\|Head-Types-Reference-Resolution-Head]] — early entity linking  
- [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]] — repeated entity identification  
- [[Coreference Head\|Head-Types-Coreference-Head]] — role assignment and disambiguation  
- [[S-Inhibition Head\|Head-Types-S-Inhibition-Head]] — subject suppression  
- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] — entity copying into output logits  

### MLP Blocks
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]  
- [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  
- [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]]  
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]]  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]]  
- [[Cross-Layer Transcoder MLP\|MLP-Types-Cross-Layer-Transcoder]] — new 2025 addition, used in Circuit Tracing

MLPs encode entity roles, propagate entity states, and perform suppress/boost operations needed for correct IOI resolution.

---

## Associated Mechanisms
- [[Induction\|Mechanisms-Induction]] — recognizing repeated structural patterns  
- [[Coreference\|Mechanisms-Coreference]] — linking entities across mentions  
- [[Entity Tracking\|Mechanisms-Entity-Tracking]] — maintaining entity roles over layers  
- [[Semantic Disambiguation\|Mechanisms-Semantic-Disambiguation]] — role resolution  
- [[Pattern Completion\|Mechanisms-Pattern-Completion]] — structural continuation  

These mechanisms cooperate to compute the indirect object.

---

## Implementation Details

### Attention Signatures
- **Duplicate-Token Heads:** connect repeated subject (“Alice”)  
- **S-Inhibition Heads:** negative pattern on subject position  
- **Name-Mover Heads:** sharp pointer to indirect object (Bob)  
- Crosscoder activations show consistent latent directions for entity roles

### Causal Ablation Results
- Removing **S-Inhibition Heads** → model outputs *subject* instead of indirect object  
- Removing **Name-Mover Heads** → 50–70% drop in IOI accuracy  
- Removing **Duplicate-Token Heads** → model cannot track which “A” is relevant  
- CLT replacement experiments show role-mapping MLPs are **causally necessary**

### Residual Stream Flow (CLT-induced mapping)
1. Early layers build entity-identity features  
2. Middle layers construct “A→B” vs “C→D” relational packets  
3. Late layers suppress “A”, amplify “B”  
4. Final heads map B into next-token logits

### Multi-Layer Structure
The IOI Circuit spans ~6–8 layers and is a classical example of **depth-spanning semantic computation**.

See: [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Classic IOI Pattern
*Input:*  
`Alice gave Bob a book. Carol gave Dan a book. Alice gave`  
*Output:*  
`Bob`

### Example 2: Verb/Object Variation  
*Input:*  
`John sent Mary a letter. Tom sent Sarah a package. John sent`  
*Output:*  
`Mary`

### Example 3: Role Reassignment  
*Input:*  
`Emma taught Liam math. Sara taught Noah history. Emma taught`  
*Output:*  
`Liam`

### Example 4: Distractor Case  
*Input:*  
`Tom gave Anna a car. Anna gave Tom a jacket. Tom gave`  
*Output:*  
`Anna`

---

## Notes
- IOI is *not* pure induction; the circuit performs **role-specific semantic reasoning**.  
- Circuit persists in larger models but becomes more distributed.  
- Early papers (2022–2023) used activation patching; modern work uses CLTs and attribution graphs.  
- IOI remains a canonical demonstration of multi-layer entity-role computation.

---

## Related Pages
- [[Circuits]]  
- [[Circuits-Induction-Circuit]]  
- [[Circuits-Entity-Tracking-Circuit]]  
- [[Circuits-Entity-Tracking-Circuit]]  
- [[Depth-Model]]  
- [[Mechanisms-Induction]]  
- [[Mechanisms-Entity-Tracking]]
