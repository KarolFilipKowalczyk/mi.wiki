## Summary
**Bridging Inference** is a mechanism where the model fills in unstated connections between pieces of text by inferring the implicit relation that links them.  
It enables understanding of implied causes, motivations, relationships, and event connections that are not explicitly stated.  
This mechanism supports coherent narrative interpretation, contextual reasoning, and resolution of gaps in discourse structure.

---

## Functional Description
Bridging Inference identifies when two pieces of text imply an underlying relationship and constructs the missing connection. Unlike coreference or explicit logical inference, bridging deals with information that is not written but must be supplied by world knowledge, expectations, or discourse structure.

Bridging Inference enables:
- inferring causal or temporal links between events  
- identifying implicit relationships (owner, container, part–whole, motivation)  
- resolving referents that require background knowledge  
- filling gaps in narrative or dialogue coherence  
- constructing missing premises needed for downstream reasoning  

It operates through attention that retrieves contextual hints and MLPs that generate the implicit relational or causal representation required to connect otherwise disjoint segments.

---

## Implementation Signals

### Attention
- attention to context segments that provide implicit relational cues  
- retrieval of earlier events or entities related by unstated links  
- focus on tokens signaling causality, possession, or enabling conditions  

### MLPs
- construction of latent relational features (cause, purpose, possession, part–whole)  
- integration of inferred links into a coherent semantic representation  

### Depth
Bridging Inference primarily occurs in **Middle** layers, where semantic relations and inferred connections are formed before higher-level reasoning.  
See: [[Depth Model/Middle]]

---

## Evidence
Documented across models via:
- ablations disrupting inference of implied causes or relations  
- activation patching restoring correctly inferred connections  
- probing studies identifying relational-inference subspaces  
- circuit-level analyses showing multi-step retrieval and integration of unstated links

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Inferring ownership

**Input:**  
*Lena walked into the room. The keys were on the table.*

**Mechanism:**  
The model infers that the keys likely belong to Lena, even though the text does not state this explicitly.

**Output:**  
*The keys are Lena’s keys.*

---

### Example 2: Inferring causal connection

**Input:**  
*The power went out. The neighbors were using a chainsaw all afternoon.*

**Mechanism:**  
The model infers a plausible causal link between the chainsaw activity and the power outage.

**Output:**  
*The power outage was likely caused by the chainsaw activity.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Memory & Dependency** (PRIMARY) | [[Bridging Head\|Head-Types-Bridging-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]], [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[Coreference Mechanism\|Mechanisms-Coreference]], [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Strategy Head\|Head-Types-Strategy-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] | [[Logical Inference Mechanism\|Mechanisms-Logical-Inference]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |

---

## Open Questions
- How does the model prioritize among multiple possible bridging inferences?  
- How dependent is bridging on world knowledge versus statistical association?  
- How are bridging representations maintained across long contexts?  
- How does alignment influence the strength of bridging inferences?
