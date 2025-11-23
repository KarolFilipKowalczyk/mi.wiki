## Summary
The **Long-Range Retrieval Circuit** is the multi-layer computation that retrieves **information located far back in the context**, often spanning dozens or hundreds of tokens.  
Unlike the Factual Retrieval Circuit (which pulls knowledge from internal MLP memory), Long-Range Retrieval extracts **contextual information** explicitly present earlier in the input.

This circuit supports narrative consistency, long-context QA, multi-turn conversation, and persistent reasoning over extended prompts.

---

## High-Level Flow (E → M → L)

1. **Early (cue detection + query framing)**  
   - Previous-Token and Local-Pattern Heads determine what type of information is being sought.  
   - Instruction Heads detect question or context-reference prompts (“Based on the text above…”, “Earlier you said…”).  
   - Topic-Relevance Heads highlight key terms needing retrieval.  
   See: [[Depth Model/Early]]

2. **Middle (global scanning + contextual anchoring)**  
   - Global-Attention Heads scan far-back tokens for relevant information.  
   - Router Heads select long-range retrieval paths.  
   - MLPs encode semantic anchors that map query tokens to distant context segments.  
   - Entity-Tracking and Semantic-Disambiguation mechanisms maintain coherence across spans.  
   See: [[Depth Model/Middle]]

3. **Late (localization + output integration)**  
   - Name-Mover and contextual-mover heads move retrieved information into the output stream.  
   - Output-Schema Heads shape the extracted content into the appropriate format.  
   - Late MLPs refine and stabilize long-range content before final generation.  
   See: [[Depth Model/Late]]

The result is reliable retrieval of information from long prompts or multi-paragraph contexts.

---

## Components Involved

### Attention Heads
- [[Head Types/Previous-Token Head]]  
- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Instruction Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Name-Mover Head]]  
- (optional) Content-retrieval heads in deeper layers

### MLP Blocks
MLPs contribute by:

- encoding “contextual anchors” linking query semantics to earlier spans  
- determining which part of the long context is relevant  
- suppressing irrelevant or distractor content from other sections  
- refining retrieved content for insertion into the response  
- assisting with entity-state recall and consistency over long spans  

MLPs help resolve ambiguity between multiple distant candidates.

---

## Associated Mechanisms
Long-Range Retrieval relies on:

- [[Mechanisms/Long-Range Dependency]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Bridging Inference]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Sequential Continuation]] (in narrative contexts)  

---

## Implementation Details

### Attention Signatures
- long-distance attention peaks from query tokens to earlier paragraphs  
- global-attention scanning patterns across wide spans  
- cross-span alignment for repeated entity mentions  
- “semantic beacon” patterns: query → relevant earlier token block  
- suppression of irrelevant earlier context  

### Residual + MLP Flow
- residual stream carries context summaries for long distances  
- middle→late MLP transitions refine the selected segment’s representation  
- late-layer mixing moves selected content into name-mover pathways for output  

### Multi-Layer Processing
Long-Range Retrieval integrates attention-based scanning (middle layers) with MLP-based semantic anchoring.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Long-context QA**
    
    "In paragraph 1, Alice said she lived where?"
    → retrieves earlier mention from far back.

**Multi-paragraph reference**
    
    “Earlier you defined quantum entanglement. Repeat the definition.”
    → retrieves definition from earlier text.

**Narrative consistency**
    
    “Where did the main character travel at the beginning of the story?”
    → long-range retrieval across a narrative prompt.

**Cross-turn conversation**
    
    User: “My favorite color is blue.”  
    Later: “What’s my favorite color?”
    → retrieves earlier user preference.

**Multiple potential matches**
    
    “Who was angry earlier in the dialogue?”
    → disambiguates based on narrative clues.

---

## Notes
- Long-Range Retrieval is heavily dependent on model scale and attention-window size.  
- Larger models rely less on positional bias and more on semantic anchors.  
- Retrieval failures often stem from semantic routing errors or distractor overload.  
- Some architectures include explicit memory-augmenting layers that strengthen this circuit.

---

## Related pages
- [[Circuits]]  
- [[Mechanisms/Long-Range Dependency]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Semantic Routing]]  
- [[Head Types/Global-Attention Head]]  
- [[Depth Model]]
