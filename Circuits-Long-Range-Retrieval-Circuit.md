## Summary
The **Long-Range Retrieval Circuit** is the multi-layer computation that retrieves **information located far back in the context**, often spanning dozens or hundreds of tokens.  
Unlike the [[Circuits/Factual Retrieval Circuit]] (which pulls knowledge from internal MLP memory), Long-Range Retrieval extracts **contextual information explicitly present earlier in the input**.

This circuit supports long-context QA, multi-paragraph understanding, narrative consistency, and multi-turn dialogue memory.

---

## High-Level Flow (E → M → L)

1. **Early (cue detection & query framing)**  
   - [[Head Types/Previous-Token Head]] and [[Head Types/Local-Pattern Head]] identify that the model is about to reference earlier text (questions, “as mentioned above”, “earlier you said…”).  
   - [[Head Types/Instruction Head]] detects prompts like “Based on the text above…” or “From the previous section…”.  
   - [[Head Types/Topic-Relevance Head]] highlight key terms that define what needs to be retrieved.  
   See: [[Depth Model/Early]]

2. **Middle (global scanning & contextual anchoring)**  
   - [[Head Types/Global-Attention Head]] and [[Head Types/Long-Range-Dependency Head]] scan far-back tokens for relevant information.  
   - [[Head Types/Router Head]] choose which distant segments are relevant to the query.  
   - MLPs encode **semantic anchors** that map query tokens to distant context spans, implementing [[Mechanisms/Long-Range Dependency]].  
   - [[Mechanisms/Entity Tracking]] and [[Mechanisms/Bridging Inference]] maintain coherent entity and event links across spans.  
   See: [[Depth Model/Middle]]

3. **Late (localization & output integration)**  
   - [[Head Types/Name-Mover Head]] and related “context-mover” heads move retrieved information (tokens or short spans) into the output stream.  
   - [[Head Types/Output-Schema Head]] and [[Head Types/Format-Consistency Head]] shape the extracted content into the desired format (short answer, explanation, list).  
   - Late MLPs refine the retrieved content and suppress distractors before final generation.  
   See: [[Depth Model/Late]]

The result is reliable retrieval of information from earlier in the prompt, even when it is far away in token space.

---

## Components Involved

### Attention Heads
Key head types in this circuit include:

- [[Head Types/Previous-Token Head]]  
- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Instruction Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Long-Range-Dependency Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Name-Mover Head]]
- [[Head Types/Fact Head]]
- [[Head Types/Implicit-RAG-Routing Head]]

These heads collectively detect retrieval cues, scan the long context, and move the selected content into the output pathway.

### MLP Blocks
MLPs contribute by:

- encoding **contextual anchor vectors** that connect query semantics to earlier spans  
- storing compressed summaries of earlier segments that can be reactivated later  
- scoring and selecting among multiple candidate regions in the long context  
- suppressing irrelevant or distracting sections  
- assisting with long-range [[Mechanisms/Entity Tracking]] and state maintenance  

MLPs provide the semantic glue that lets attention hops become meaningful retrieval.

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (cue detection):**
- [[MLP Types/Instruction-Cue MLP]] (detects retrieval intent and query framing)
- [[MLP Types/Feature-Construction MLP]] (builds query-term semantic features)
- [[MLP Types/Lexical-Feature MLP]] (processes key terms defining retrieval targets)

**Middle Stage (semantic anchoring & scanning):**
- [[MLP Types/Context-Selection MLP]] (scores and selects relevant distant segments)
- [[MLP Types/Entity-Integration MLP]] (maintains entity identity across long spans)
- [[MLP Types/Bridging-Inference MLP]] (connects query to distant context semantically)
- [[MLP Types/Semantic-Transformation MLP]] (adapts distant content to current query)
- [[MLP Types/Representation-Compression MLP]] (compresses long-range information)
- [[MLP Types/Routing-Control MLP]] (directs attention to relevant context regions)

**Late Stage (output integration):**
- [[MLP Types/Relevance-Filtering MLP]] (suppresses distractors from other segments)
- [[MLP Types/Response-Polishing MLP]] (refines retrieved content for output)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes final retrieval)

MLPs create semantic anchors that map queries to distant context, enabling long-range attention to find the right information.

---

## Associated Mechanisms
Long-Range Retrieval relies on and instantiates:

- [[Mechanisms/Long-Range Dependency]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Bridging Inference]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Sequential Continuation]] (in narrative settings)

---

## Implementation Details

### Attention Signatures
Characteristic signatures:

- **long-distance peaks** from query tokens to earlier paragraphs or turns  
- broad, global-attention scanning followed by narrowed focus on one segment  
- repeated links to earlier entity or topic mentions across multiple layers  
- reduced reliance on strictly diagonal (local) attention in relevant heads  
- attention avoidance of irrelevant earlier sections once the correct span is found  

### Residual + MLP Flow
- Early residual states encode local query structure and retrieval intent.  
- Middle-layer MLPs compute semantic anchors and candidate relevance scores.  
- Late-layer residual mixing injects the retrieved content into name-mover and schema heads, enabling direct copying or paraphrasing.

### Multi-Layer Processing
Long-Range Retrieval is a canonical example of **attention-based scanning + MLP-based semantic anchoring** across depth.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Long-context QA**
    
    Input:
      (Paragraph 1) Alice grew up in Warsaw.
      ...
      (Paragraph 7) Where did Alice grow up?
    Circuit: retrieves “Warsaw” from paragraph 1.

**Multi-paragraph reference**
    
    “In the previous section we defined quantum entanglement. Using that definition, explain why…”
    → retrieves the earlier definition to support the explanation.

**Narrative consistency**
    
    “At the start of the story, the hero lost a ring. Much later, where does she find it again?”
    → retrieves early mention and maintains narrative-state coherence.

**Cross-turn conversation**
    
    User: “My favorite color is blue.”  
    ...  
    User: “Remind me what my favorite color is?”
    → retrieves “blue” from a previous turn.

**Multiple candidate spans**
    
    “Earlier, one of the cities mentioned had the largest population. Which one was it?”
    → scans all earlier city mentions and selects the one with the relevant attribute.

---

## Notes
- Long-Range Retrieval capacity is heavily influenced by context window size, number of global-attention heads, and model scale.  
- Failures often arise from **semantic routing errors** (wrong span) or **distractor overload** (too many similar candidates).  
- This circuit interacts tightly with the [[Circuits/Factual Retrieval Circuit]] when answers combine contextual and stored knowledge.

---

## Related pages
- [[Circuits]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Mechanisms/Long-Range Dependency]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Semantic Routing]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Long-Range-Dependency Head]]  
- [[Depth Model]]