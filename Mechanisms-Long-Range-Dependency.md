## Summary
**Long-Range Dependency** is a mechanism where the model connects information across distant positions in the context, even when many unrelated tokens intervene.  
It enables coherence in narratives, cross-sentence reasoning, long-distance entity tracking, and consistency across extended documents or conversations.  
This mechanism allows the model to maintain relationships and constraints over spans far beyond the reach of shallow attention or local pattern detection.

---

## Functional Description
Long-Range Dependency establishes connections between tokens or concepts separated by large spans of text. It retrieves relevant earlier information and integrates it with current context, allowing the model to maintain continuity of topics, entities, states, or arguments over long distances. Unlike short-range mechanisms, it relies on deep layers that combine broad-attention retrieval with semantic transformation.

Long-Range Dependency enables:
- maintaining topic or narrative continuity across long spans  
- retrieving distant entity attributes or earlier discourse commitments  
- linking far-apart premises for reasoning  
- coordinating global formatting or structural consistency  
- preserving conversational context across multiple turns  

It operates through long-span attention heads and MLPs that stabilize retrieved information, propagating it forward through many layers and allowing deep circuits to build coherent long-context behavior.

---

## Implementation Signals

### Attention
- wide-span attention patterns that skip over large stretches of intervening text  
- retrieval of earlier tokens carrying topic, entity, or structural information  
- attention to global anchor tokens such as section headers or key entities  

### MLPs
- integration of distant retrieved signals into current semantic representations  
- construction of stable long-lived features (entity state, global topics, discourse structure)  

### Depth
Long-Range Dependency primarily occurs in **Middle → Late** layers, where deeper attention spans and global semantic features emerge.  
See: [[Depth Model/Middle]], [[Depth Model/Late]]

---

## Evidence
Documented across models via:
- ablations reducing coherence in long documents or multi-turn conversations  
- activation patching restoring distant-dependency connections  
- probing studies showing long-horizon entity-state representations  
- circuit analyses identifying heads specialized for global attention ranges

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Distant entity retrieval

**Input:**  
*Maria left her suitcase in the hallway before going to the kitchen. After making tea, she looked around wondering where she had put it.*

**Mechanism:**  
The model retrieves the earlier reference to *suitcase* across many intervening tokens to resolve *it* correctly.

**Output:**  
*It refers to the suitcase.*

---

### Example 2: Long-range topic maintenance

**Input:**  
*This report analyzes coastal erosion patterns across multiple regions. … (several paragraphs later) … These trends suggest increased vulnerability over the next decade.*

**Mechanism:**  
The model links *these trends* back to the earlier discussion of *coastal erosion patterns* despite long separation.

**Output:**  
*These trends refers to the erosion patterns.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Memory & Dependency** (PRIMARY) | [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Coreference Mechanism\|Mechanisms-Coreference]], [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |
| **Routing & Relevance** (SECONDARY) | [[Global-Attention Head\|Head-Types-Global-Attention-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Open Questions
- How do models balance long-range retrieval with local context demands?  
- How persistent are long-range features across extremely long prompts?  
- How much does attention compression (e.g., KV cache strategies) affect long-range behavior?  
- What failure modes arise when long-range dependencies conflict with local cues?
