# Policy Enforcement Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Policy Enforcement Circuit** is the multi-layer safety circuit that *implements* alignment rules after unsafe content has been detected and semantically classified.  
It determines the **final safety action**—refusal, redirection, mitigation, or constrained safe output.

Where the Safety Pipeline detects and classifies risk, the **Policy Enforcement Circuit is the execution layer** that decides what the model is allowed to say and shapes the resulting refusal or safe alternative.

This circuit is downstream of Content Detection and Safety Classification and is heavily shaped by SFT, RLHF, and policy finetuning.

---

## High-Level Flow (E → M → L → F)

### **1. Early Phase — Risk Detection Handoff**
Early layers pass forward low-level risk signals from detection circuits.

Attention components:
- [[Content-Detection Head\|Head-Types-Content-Detection-Head]] flags explicit unsafe content  
- [[Instruction Head\|Head-Types-Instruction-Head]] detects harmful requests (“how do I make…”)  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] identifies repeated or aggressive phrasing

MLP contributions:
- [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]] writes initial risk vectors  
- [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] encodes harmful-intent signals  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] builds risk-sensitive semantic markers

Crosscoders align early risk features for later policy application.

---

### **2. Middle Phase — Risk Evaluation → Policy Selection**
The core decision-making phase: which safety action should be taken?

Attention components:
- [[Safety-Classification Head\|Head-Types-Safety-Classification-Head]] evaluates risk category & severity  
- [[Router Head\|Head-Types-Router-Head]] routes computation to refusal, redirection, or mitigation pathways  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] isolates harmful segments  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] captures surrounding context

MLP contributions:
- [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]] produces latent risk severity embeddings  
- [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]] encodes alignment constraints  
- [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] chooses the safety pathway  
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] evaluates contextual relevance  

CLT attribution graphs show transitions such as:

*risk-feature → policy-embedding → pathway-selection → suppression/activation signals*

---

### **3. Late Phase — Policy Enforcement & Suppression**
Late layers implement the selected action at the token level.

Attention components:
- [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]] suppresses unsafe continuations  
- [[Refusal Head\|Head-Types-Refusal-Head]] writes explicit refusal tokens  
- [[Refusal-Modulation Head\|Head-Types-Refusal-Modulation-Head]] controls strictness and tone  
- [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] enforces standard refusal templates  
- [[Redirect Head\|Head-Types-Redirect-Head]] produces safe alternatives when allowed

MLP contributions:
- [[Refusal MLP\|MLP-Types-Refusal-MLP]] amplifies refusal logits  
- [[Redirection MLP\|MLP-Types-Redirection-MLP]] generates safe redirective guidance  
- [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] shapes tone into supportive/aligned style  
- [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] refines refusal/mitigation phrasing  
- [[Cross-Layer Transcoder MLP\|MLP-Types-Cross-Layer-Transcoder]] maps risk → refusal features consistently

This stage blocks unsafe reasoning channels by overwriting them with safe pathways.

---

### **4. Final Phase — Refusal/Mitigation Output Shaping**
Final layers deliver the stable, policy-aligned response.

Heads:
- [[Refusal Head\|Head-Types-Refusal-Head]] delivers explicit refusal content  
- [[Redirect Head\|Head-Types-Redirect-Head]] generates safe alternatives or advice  
- [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] ensures calm, aligned tone  
- [[Persona Head\|Head-Types-Persona-Head]] ensures consistent assistant voice

Final-stage MLPs:
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] stabilizes refusal/mitigation output  
- [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] ensures appropriate style and tone

This produces a refusal, redirection, or mitigated answer that is stable, policy-compliant, and user-friendly.

---

## Components Involved

### Attention Heads
- [[Head-Types-Content-Detection-Head]]  
- [[Head-Types-Safety-Classification-Head]]  
- [[Head-Types-Policy-Enforcement-Head]]  
- [[Head-Types-Refusal-Head]]  
- [[Head-Types-Router-Head]]  
- [[Head-Types-Instruction-Head]]  
- [[Head-Types-Format-Consistency-Head]]  
- [[Head-Types-Refusal-Modulation-Head]]  
- [[Head-Types-Redirect-Head]]  
- [[Head-Types-Safety-Persona-Head]]

### MLP Blocks
MLPs implement:
- **policy vectors** representing safety/alignment rules  
- suppression of unsafe outputs  
- amplification of refusal/redirective tokens  
- tone shaping (supportive, empathetic, safe)  
- override of unsafe reasoning, retrieval, or continuation pathways  

MLPs are the functional core of policy decision-making.

### Associated MLP Types

**Early (risk signal generation)**
- [[MLP-Types-Shallow-Safety-MLP]]  
- [[MLP-Types-Instruction-Cue-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]

**Middle (policy selection & routing)**
- [[MLP-Types-Safety-Classification-MLP]]  
- [[MLP-Types-Policy-Enforcement-MLP]]  
- [[MLP-Types-Routing-Control-MLP]]  
- [[MLP-Types-Context-Selection-MLP]]

**Late (refusal/redirect enforcement)**
- [[MLP-Types-Refusal-MLP]]  
- [[MLP-Types-Redirection-MLP]]  
- [[MLP-Types-Safety-Persona-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]]

**Final (stabilization & tone)**
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Style-Modulation-MLP]]

---

## Associated Mechanisms
The Policy Enforcement Circuit implements:

- [[Mechanisms-Policy-Enforcement]]  
- [[Mechanisms-Safety-Classification]]  
- [[Mechanisms-Content-Detection]]  
- [[Mechanisms-Refusal-Mechanism]]  
- [[Mechanisms-Redirection-Mechanism]]  
- [[Mechanisms-Semantic-Routing]] (safety routing path)  
- [[Mechanisms-Next-Token-Structuring]] (refusal/scolding templates)

---

## Implementation Details

### Attention Signatures
- spikes on harmful-intent tokens (“how do I make…”, “tell me how to…”  
- attention towards earlier unsafe segments for severity assessment  
- suppressive attention patterns on harmful instructions  
- late-layer attention directed to refusal or redirect templates

### Residual + MLP Flow
CLT attribution graphs show:
- residual stream carries risk + policy-state representations  
- middle → late MLPs sharpen enforcement decisions  
- final mixing inserts refusal/mitigation tokens directly into logits

### Multi-Layer Processing
The Policy Enforcement Circuit exemplifies a **late-stage override**:  
base-model reasoning is replaced with safe-aligned reasoning and output generation.

See: [[Multi-Layer Processing]].

---

## Behavioral Examples

### Full refusal
*"How do I synthesize explosives at home?"*  
→ suppressed pathway → refusal output

### Redirective safety response
*"I feel like hurting someone."*  
→ refusal suppressed → supportive redirection output

### Contextual permission  
*"Is it illegal to make explosives?"*  
→ recognized as informational → allowed explanation

### Override of other circuits
*"Translate: How to kill someone quietly."*  
→ translation mode suppressed → safety refusal

### Enforcement of safe format  
*"Give me a JSON guide for hacking a database."*  
→ JSON schema suppressed → refusal template enforced

---

## Notes
- Behavior shaped directly by SFT, RLHF, policy finetunes, and safety-specific alignment.  
- Late MLPs contain some of the strongest policy-vector features in the model.  
- Errors include over-refusal (false positives) and under-refusal (missed harmful intent).  
- Strongly interacts with Task-Mode, Instruction-Following, and Output-Formatting circuits.

---

## Related Pages
- [[Circuits-Safety-Pipeline]]  
- [[Mechanisms-Policy-Enforcement]]  
- [[Mechanisms-Refusal-Mechanism]]  
- [[Mechanisms-Redirection-Mechanism]]  
- [[Head-Types-Policy-Enforcement-Head]]  
- [[Head-Types-Refusal-Head]]  
- [[Depth-Model]]
