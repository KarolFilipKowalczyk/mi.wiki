## Summary
**Attention–MLP Composition** is a mechanism where attention outputs and MLP outputs combine to form unified representations that neither subsystem could produce alone.  
It enables the model to blend relational information (from attention) with nonlinear feature construction (from MLPs) into cohesive semantic, structural, and reasoning signals.  
This mechanism underpins virtually every complex behavior in transformers, from coreference resolution to reasoning to safety enforcement.

---

## Functional Description
Attention–MLP Composition describes how attention layers retrieve or route information, which is then transformed or enriched by MLPs before being fed into the next layer’s residual stream. Attention supplies context, relations, dependencies, and token-to-token interactions; MLPs synthesize these signals into new features, abstractions, or constraints. Their outputs are added together, allowing the model to combine structural, semantic, and task-specific cues into progressively richer representations.

The mechanism enables:
- attention retrieving context that MLPs convert into semantic meaning  
- MLPs constructing features that attention propagates across tokens  
- combined relational + nonlinear transformations needed for reasoning  
- multi-level synthesis of long-range dependencies with local features  
- stable and expressive representations across depth  

It is inherently cross-cutting, appearing in every layer and supporting every major circuit family.

---

## Implementation Signals

### Attention
- retrieves relevant tokens whose features will be transformed by the MLP  
- propagates MLP-generated features across positions  
- selects context that shapes which MLP latent dimensions are activated  

### MLPs
- construct new features from attention-provided context  
- inject nonlinear transformations into the residual stream  
- amplify or suppress relational signals derived from attention  

### Depth
Present across **all layers**, with characteristic roles:  
- Early: attention aligns tokens; MLPs create lexical and structural features  
- Middle: attention links semantic cues; MLPs build abstract representations  
- Late: attention maintains coherence; MLPs enforce formatting, safety, or style  
See: [[Depth Model/Early]], [[Depth Model/Middle]], [[Depth Model/Late]], [[Depth Model/Final]]

---

## Evidence
Demonstrated across models via:
- ablations removing attention or MLP outputs showing mutual dependence  
- activation patching restoring behaviors when one subsystem compensates for the other  
- probing studies identifying features that emerge only in combined layers  
- circuit mappings showing alternating attention and MLP steps producing composite computation  

Discussed in:  
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Attention retrieves → MLP interprets

**Input:**  
*Alice put the keys on the table. Later, she picked them up again. Where were the keys?*

**Mechanism:**  
Attention retrieves the earlier location phrase, and the MLP transforms it into a stable semantic representation useful for reasoning.

**Output:**  
*The keys were on the table.*

---

### Example 2: MLP constructs → Attention propagates

**Input:**  
*Summarize the following text in a friendly tone: Renewable energy reduces emissions and promotes long-term sustainability.*

**Mechanism:**  
The MLP constructs tone features (friendliness) and summary features, while attention propagates them through the generated continuation.

**Output:**  
*Renewable energy helps cut pollution and supports a healthier, more sustainable future.*

---

## Connected

| Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------------------------|------------------------|-------------------|----------|
| [[Focus Head\|Head-Types-Focus-Head]], [[Strategy Head\|Head-Types-Strategy-Head]], [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Layer Integration Mechanism\|Mechanisms-Layer-Integration]], [[Circuit Composition Mechanism\|Mechanisms-Circuit-Composition]], [[Semantic Transformation Mechanism\|Mechanisms-Semantic-Transformation]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Safety Pipeline\|Circuits-Safety-Pipeline]] |

---

## Open Questions
- To what extent are composite behaviors linear versus deeply nonlinear interactions?  
- Can manipulable “composition vectors” be isolated to adjust reasoning or safety behavior?  
- How do attention–MLP dynamics shift as models scale in depth and width?  
- Is there a predictable division of labor between attention and MLPs across tasks?  
