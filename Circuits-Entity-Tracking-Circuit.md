# Entity Tracking Circuit

_Last Verified: 2025-11 • Status: Characterized_

**Note:** This page integrates the formerly separate "Coreference Circuit" into the Entity Tracking Circuit. Coreference resolution is now described as the foundational layer that establishes entity identity, upon which entity tracking builds to maintain entity state and evolution.

---

## Summary
The **Entity Tracking Circuit** is the multi-layer pipeline that performs **coreference resolution** (linking mentions to the same entity) and maintains **entity identity**, **entity state**, and **role continuity** across multiple mentions within a prompt.

This circuit ensures that a transformer can:
- **Resolve coreference:** Link pronouns and mentions (*he*, *she*, *the car*) to correct antecedents  
- **Maintain identity:** Remember *who is who* across sentences and paragraphs  
- **Track attributes:** Know *which attributes belong to which entity*  
- **Monitor evolution:** Understand *how each entity evolves* and changes state  

The circuit operates in a clear pipeline:
1. **Coreference Resolution (Foundation):** Establishing which mentions refer to the same entity
2. **Entity Tracking (State Maintenance):** Maintaining and updating entity representations
3. **Entity Integration (Output):** Selecting and outputting correct entity information

This circuit underlies:
- narrative coherence  
- multi-sentence reasoning  
- cross-sentence reference resolution  
- question answering  
- long-range memory behaviors  
- dialogue continuity

Modern Circuit Tracing (2024–2025) using **Cross-Layer Transcoders (CLTs)** and **Crosscoders** reveals a clear, depth-spanning feature pipeline: early mention detection → mid-layer coreference resolution and identity propagation → late entity selection and integration.

---

## High-Level Circuit Flow (Attribution Graph Overview)

### **1. Early Phase — Mention Detection, Boundary Encoding & Initial Clustering**
Early layers construct the latent building blocks for both coreference and tracking:

Core operations:
- [[Previous-Token Head\|Head-Types-Previous-Token-Head]] identifies span boundaries and marks token boundaries  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] marks structured name-like patterns and identifies entity-like spans  
- [[Reference-Resolution Head\|Head-Types-Reference-Resolution-Head]] begins grouping and clustering mentions  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] writes early entity markers and entity-category markers  
- Crosscoders align identity-feature directions across layers and ensure consistent latent identity features

**Purpose:** These layers encode "this is a mention" and "these mentions might be related," forming the seed for both coreference resolution and long-range entity tracking.

*These features seed the entity representations that will be propagated and resolved through depth.*

---

### **2. Middle Phase — Coreference Resolution, Identity Propagation & State Accumulation**
This is the **computational core** of the circuit, where both coreference resolution and entity tracking occur.

#### A. Coreference Resolution (Foundation Layer)
**Purpose:** Determine which mentions refer to the same entity

Attention components:
- [[Coreference Head\|Head-Types-Coreference-Head]] computes similarity between pronouns/mentions and potential antecedents, and links new mentions to prior ones  
- [[Reference-Resolution Head\|Head-Types-Reference-Resolution-Head]] links compatible mentions  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] filters candidate entities based on contextual relevance and selects context relevant to active entities  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] performs long-range jumps to prior defining mentions

MLP operations for coreference:
- [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] maintains and updates entity states, stores and updates entity identities  
- [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] infers links between semantically related terms (*car* → *vehicle*) and links mentions across distant sentences  
- [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] aligns pronoun semantics with antecedent features and refines representations with new context  
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] picks the best antecedent candidates and attends to entity-relevant information  
- [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] maintains abstract entity states (roles, properties)

**CLTs reveal coreference edges:**  
*mention-feature(pronoun) → similarity-feature(entity X) → antecedent-selected(entity X)*

#### B. Entity Tracking (State Maintenance Layer)
**Purpose:** Maintain stable representations and track entity evolution

Once coreference establishes identity links, entity tracking maintains and updates:
- Entity properties and attributes
- Role evolution
- State changes
- Relationship tracking

**CLTs reveal tracking transformations:**  
*identity-feature(entity) → identity-feature(entity)*  
*attribute-feature(new info) → integrated-entity-state*

**Integration:** CLT-based attribution graphs show that middle layers contain the **majority of entity-state transformations**, where identity and attributes are established (coreference), sharpened, merged, or updated (tracking).

---

### **3. Late Phase — Entity Retrieval, Selection, Copying & Output Integration**
Late layers determine which entity is relevant for the next-token distribution and insert it into output.

Core operations:
- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] retrieves or copies the correct entity/antecedent and inserts the correct entity mention into the output  
- [[S-Inhibition Head\|Head-Types-S-Inhibition-Head]] suppresses incorrect entity candidates  
- [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] suppresses distractor entities  
- [[Superposition-Support MLP\|MLP-Types-Superposition-Support-MLP]] compresses multi-mention information into final actionable vectors  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] stabilizes entity selection  
- [[Cross-Layer Transcoder MLP\|MLP-Types-Cross-Layer-Transcoder]] reveals how entity-state vectors transition into output logits

**Attribution graphs show final operations:**  
*entity-state(selected) → name-token(output) → logit-boost*

---

## Components Involved

### Attention Heads
- [[Head-Types-Previous-Token-Head]]  
- [[Head-Types-Local-Pattern-Head]]  
- [[Head-Types-Reference-Resolution-Head]]  
- [[Head-Types-Coreference-Head]]  
- [[Head-Types-Entity-Head]]  
- [[Head-Types-Topic-Relevance-Head]]  
- [[Head-Types-Global-Attention-Head]]  
- [[Head-Types-Long-Range-Dependency-Head]]  
- [[Head-Types-State-Tracking-Head]]  
- [[Head-Types-Bridging-Head]]  
- [[Head-Types-Name-Mover-Head]]  
- [[Head-Types-S-Inhibition-Head]]

### MLP Blocks
MLPs perform the computational heavy lifting:
- **Coreference operations:** Semantic matching, antecedent selection, mention binding  
- **Entity state storage:** Maintaining identity representations across context  
- **Attribute integration:** Incorporating new information about entities  
- **State evolution:** Tracking entity changes over time  
- **Selection and suppression:** Choosing correct entities and suppressing distractors  
- **Output preparation:** Compressing and formatting entity information for generation

### Associated MLP Types

**Early (mention detection & initialization)**
- [[MLP-Types-Feature-Construction-MLP]]  
- [[MLP-Types-Boundary-Signal-MLP]]  
- [[MLP-Types-Lexical-Feature-MLP]]

**Middle (coreference resolution & entity tracking)**
- [[MLP-Types-Entity-Integration-MLP]]  
- [[MLP-Types-Bridging-Inference-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]  
- [[MLP-Types-Context-Selection-MLP]]  
- [[MLP-Types-Latent-Feature-MLP]]  
- [[MLP-Types-Semantic-Integration-MLP]]  
- [[MLP-Types-Schema-Retrieval-MLP]]

**Late (selection & output)**
- [[MLP-Types-Relevance-Filtering-MLP]]  
- [[MLP-Types-Superposition-Support-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]]

---

## Associated Mechanisms
The Entity Tracking Circuit coordinates:

- [[Mechanisms-Coreference]] (foundational mechanism)  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Long-Range-Dependency]]  
- [[Mechanisms-Bridging-Inference]]  
- [[Mechanisms-Context-Selection]]  
- [[Mechanisms-Semantic-Disambiguation]]

---

## Implementation Details

### Attention Signatures
- **Long-range entity retrieval:** Jumping back to first mention or defining description  
- **Coreference binding patterns:** Pronoun attending to compatible antecedent  
- **State-update patterns:** New information attending to existing entity representation  
- **Selection patterns:** Output position attending to correct entity among candidates  
- **Suppression patterns:** Blocking attention to incorrect entity candidates

### Residual + MLP Flow
The residual stream carries **entity-state vectors** that encode:
- Identity markers (which entity this is)
- Coreference links (which mentions refer to this entity)
- Accumulated attributes (properties, roles, relationships)
- State evolution (changes over time)
- Salience (which entities are currently active/relevant)

MLPs continuously refine these representations, performing:
- Coreference resolution (binding mentions)
- State updates (incorporating new information)
- Disambiguation (resolving ambiguous references)
- Selection (choosing which entity to output)

See: [[Multi-Layer Processing|Multi-Layer-Processing]]

---

## Behavioral Examples

### Example 1: Pronoun resolution (Coreference)
**Input:**  
*Alice gave the book to Bob. She smiled.*

**Circuit Operation:**  
1. **Early:** Detect "Alice", "Bob", "She" as entity mentions
2. **Middle (Coreference):** Resolve "She" → "Alice" based on gender, recency, subject position
3. **Late:** No output needed, but representation updated

**Result:** Model understands "She" = "Alice"

---

### Example 2: Definite description resolution (Coreference)
**Input:**  
*A red car and a blue truck were parked outside. The vehicle was blocking the driveway.*

**Circuit Operation:**  
1. **Early:** Detect "red car", "blue truck", "the vehicle" as mentions
2. **Middle (Coreference):** Resolve "the vehicle" as bridging reference to car or truck
3. **Middle (Tracking):** Context determines which vehicle is relevant

**Result:** Model resolves "the vehicle" to the contextually appropriate entity

---

### Example 3: Entity state tracking
**Input:**  
*John was tired when he arrived. After resting, he felt energized. Later, he...*

**Circuit Operation:**  
1. **Early:** Detect all "John"/"he" mentions
2. **Middle (Coreference):** Link all mentions to same entity
3. **Middle (Tracking):** Track John's state: tired → rested → energized
4. **Late:** Current state informs generation

**Result:** Model maintains and updates John's evolving state

---

### Example 4: Multi-entity tracking (IOI-style)
**Input:**  
*When Alice and Bob went to the store, Alice gave the book to...*

**Circuit Operation:**  
1. **Early:** Detect "Alice", "Bob" as entities
2. **Middle (Coreference):** Maintain distinct identities
3. **Middle (Tracking):** Track roles (both are present, Alice is subject)
4. **Late:** Name-Mover outputs "Bob" (indirect object), S-Inhibition suppresses "Alice"

**Result:** Model outputs correct entity for indirect object position

---

### Example 5: Long-range entity tracking
**Input:**  
*Chapter 1: Sarah moved to Seattle.  
...  
Chapter 5: She decided to start a new career.*

**Circuit Operation:**  
1. **Early:** Detect "Sarah" and "She"
2. **Middle (Coreference):** Resolve "She" → "Sarah" across long distance
3. **Middle (Tracking):** Maintain Sarah's identity and accumulated information
4. **Late:** Output uses correct entity context

**Result:** Model maintains entity identity across many paragraphs

---

## Notes
- This circuit is foundational to nearly all multi-sentence language understanding.  
- The **IOI (Indirect Object Identification) circuit** is a well-studied special case of this broader entity tracking circuit.  
- Coreference resolution is the enabling layer—without correctly linking mentions, entity tracking cannot function.  
- Entity tracking extends coreference by maintaining richer state information beyond just identity.  
- Failure modes include: incorrect pronoun resolution, losing entity identity across distance, conflating similar entities, failing to update entity states.  
- Performance scales with context window and model size.  
- The circuit relies heavily on middle-layer MLPs for the computational work of both coreference and tracking.

---

## Related Pages
- [[Circuits]]  
- [[Mechanisms-Coreference]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Long-Range-Dependency]]  
- [[Mechanisms-Bridging-Inference]]  
- [[Head-Types-Coreference-Head]]  
- [[Head-Types-Entity-Head]]  
- [[Head-Types-Name-Mover-Head]]  
- [[Circuits-IOI-Circuit]]  
- [[Depth-Model]]

---

## Historical Note
This page previously existed as two separate circuits: "Coreference Circuit" (linking mentions to antecedents) and "Entity Tracking Circuit" (maintaining entity state). They have been merged as coreference resolution is the foundational layer upon which entity tracking builds. The same attention heads, MLPs, and computational pathways support both operations, with coreference establishing identity links and entity tracking maintaining and updating those identities with state information. The combined circuit represents the complete pipeline from mention detection through coreference resolution to entity state tracking and output.
