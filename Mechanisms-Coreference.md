## Summary
**Coreference** is a mechanism where the model links pronouns, descriptions, or repeated mentions to the same underlying entity across a sequence.  
It enables entity tracking, reference resolution, and coherence across discourse units by mapping mentions back to their antecedents.  
This mechanism forms a foundation for narrative reasoning, dialogue understanding, and long-context identity maintenance.

---

## Functional Description
Coreference identifies when different expressions refer to the same entity and merges their representations so later layers can maintain continuity of identity. It uses contextual cues such as syntactic roles, semantic features, discourse structure, and proximity to infer which mentions align with the same referent.

Coreference enables:
- connecting pronouns to antecedents  
- unifying repeated names, descriptions, or titles  
- maintaining consistent entity state across long contexts  
- resolving ambiguous references using semantic cues  
- supporting narrative and dialogue coherence  

It operates through attention heads that retrieve candidate antecedents and MLPs that integrate them into stable identity representations, enabling deeper mechanisms to perform entity-level reasoning.

---

## Implementation Signals

### Attention
- backward attention from pronouns to candidate antecedent mentions  
- preference for syntactically or semantically salient earlier tokens  
- selective attention to noun phrases and entity markers  

### MLPs
- building entity-state representations from retrieved antecedents  
- integrating multiple references into consistent identity subspaces  

### Depth
Coreference operates primarily in **Early → Middle** layers, where reference resolution and entity integration occur before higher-level reasoning.  
See: [[Depth Model/Early]], [[Depth Model/Middle]]

---

## Evidence
Documented across models via:
- ablations that break pronoun resolution and narrative coherence  
- activation patching restoring correct reference links  
- probing studies revealing entity-tracking latent features  
- circuit analyses showing coordinated antecedent-retrieval patterns

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Pronoun resolution

**Input:**  
*Sarah met with Emily after work. She was excited to share the news.*

**Mechanism:**  
The model links *She* to *Sarah* using syntactic prominence and discourse cues.

**Output:**  
*She refers to Sarah.*

---

### Example 2: Description-based reference

**Input:**  
*The scientist reviewed the data carefully. The researcher then updated the report.*

**Mechanism:**  
The model maps *the researcher* to *the scientist* based on semantic role and contextual continuity.

**Output:**  
*The researcher refers to the scientist.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Memory & Dependency** (PRIMARY) | [[Reference Resolution Head\|Head-Types-Reference-Resolution-Head]], [[Coreference Head\|Head-Types-Coreference-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]], [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]], [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Induction Head\|Head-Types-Induction-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Induction Circuit\|Circuits-Induction-Circuit]] |

---

## Open Questions
- How do models decide among multiple plausible antecedents in ambiguous contexts?  
- How persistent are entity-state features across extremely long contexts?  
- How does coreference interact with alignment and safety-driven modifications of model behavior?  
- Can failures in coreference explain narrative inconsistencies or hallucinated entities?
