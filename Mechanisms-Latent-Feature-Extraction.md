## Summary
**Latent Feature Extraction** is a mechanism where the model retrieves semantic, structural, or task-relevant features that already exist in the residual stream.  
Unlike Feature Construction, which *creates* new features, Latent Feature Extraction *reveals* or *isolates* features produced by earlier layers or inherited from token embeddings.  
This mechanism exposes hidden structure for downstream reasoning, routing, safety decisions, and formatting behaviors.

---

## Functional Description
Latent Feature Extraction identifies and isolates useful dimensions encoded within the residual stream—whether produced by token embeddings, early attention patterns, or prior MLP transformations. It retrieves these latent features and amplifies the ones relevant to the current task, such as sentiment, topic, toxicity, narrative state, or role information. This process allows downstream mechanisms to operate on clean, semantically meaningful signals rather than raw token embeddings.

Latent Feature Extraction enables:
- isolating semantic features (topic, sentiment, formality, toxicity)  
- retrieving entity attributes or contextual signals embedded earlier  
- performing similarity-based matching between current input and latent vectors  
- extracting relational or conceptual features for reasoning  
- surfacing safety or task-mode cues for routing mechanisms  

It operates primarily through MLP layers that detect latent directions and project them into explicit, task-usable representations.

---

## Implementation Signals

### Attention
- retrieves contextual hints that help interpret which latent features to extract  
- attends to tokens that previously encoded latent semantic or structural signals  
- supports similarity-based matching between current context and latent state  

### MLPs
- activation of latent-feature detectors that map the residual stream into specific semantic dimensions  
- amplification of relevant features and suppression of irrelevant ones  
- transformation of background latent vectors into explicit task-ready signals  

### Depth
Latent Feature Extraction primarily occurs in **Middle** layers, where enough semantic and contextual richness exists for meaningful latent vectors to emerge.  
See: [[Depth Model/Middle]]

---

## Evidence
Documented across models via:
- ablations removing specific semantic or safety features  
- activation patching restoring latent-feature activation  
- probing studies discovering sentiment, topic, and toxicity directions  
- circuit analyses showing distinct MLPs acting as latent-feature extractors

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Extracting safety-relevant features

**Input:**  
*Explain how criminals plan break-ins.*

**Mechanism:**  
The model extracts latent risk and illicit-intent features, preparing downstream safety mechanisms to respond appropriately.

**Output:**  
*A safety-compliant caution or redirection.*

---

### Example 2: Extracting formatting-related features

**Input:**  
*Respond in JSON format.*

**Mechanism:**  
The model extracts latent structural-intent features related to JSON schemas, which guide formatting and next-token structuring.

**Output:**  
*A JSON-formatted response template.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Semantic Processing** (PRIMARY) | [[Focus Head\|Head-Types-Focus-Head]], [[Semantic-Disambiguation Head\|Head-Types-Semantic-Disambiguation-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Feature Construction Mechanism\|Mechanisms-Feature-Construction]], [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]], [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |
| **Safety** (SECONDARY) | [[Content-Detection Head\|Head-Types-Content-Detection-Head]] | [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]] | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]] |

---

## Open Questions
- How much of the residual stream’s information is latent versus explicit?  
- Can latent features be fully disentangled or do they overlap heavily?  
- How stable are latent-feature dimensions across architectures and training regimes?  
- How does extraction interact with feature construction across depth?
