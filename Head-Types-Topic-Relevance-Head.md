## Canonical Name
**Topic-Relevance Head**  
(also: *relevance head*, *focus head*, *context-selector head*)

## Summary
A **Topic-Relevance Head** identifies which parts of the context are most relevant to the current token prediction.  
It filters out irrelevant information and emphasizes tokens that match the ongoing topic, question, entity, or narrative.  
These heads help the model stay “on topic” and maintain contextual coherence across long spans.

---

## Functional Description
Topic-Relevance Heads:

- highlight contextually relevant sentences, entities, or clauses  
- downweight unrelated or distracting parts of the prompt  
- reinforce narrative or conversational focus  
- support question answering by isolating relevant information  
- help maintain topic continuity in longer outputs  

They do not compute new information — they **select** the information that matters.

---

## Attention Pattern
Typical characteristics:

- broad attention to semantically relevant regions of the prompt  
- strong preference for tokens defining topic or question  
- weak or no attention to irrelevant spans  
- may attend across long distances when the topic is set early in the prompt  

These heads often produce “semantic focus maps.”

---

## Typical Depth Range
Topic-Relevance Heads commonly appear in:

- [[Depth Model/Middle]] (semantic selection)  
- [[Depth Model/Late]] (reinforcing selected topic before output)

They rarely appear early.

---

## Implementation & MLP Interaction
MLPs in the same layers often encode:

- topic embeddings  
- query intent or question type  
- latent semantic clusters  
- reinforcement signals for selected content  
- suppression weights for irrelevant material  

The combination creates a “topic lens” for downstream mechanisms.

---

## Associated Mechanisms
Topic-Relevance Heads contribute to:

- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Sequential Continuation]] (topic-steering)  
- [[Mechanisms/Next-Token Structuring]] (topic-consistent tokens)

---

## Associated Circuits
They appear in circuits where **selecting the right information** is critical:

- QA-style circuits (Middle → Late)  
- [[Circuits/Coreference Circuit]] (focusing on the correct entity)  
- [[Circuits/Output Formatting Circuit]] (topic-consistent formatting)  
- long-context retrieval circuits  

More circuits: [[Circuits]]

---

## Behavioral Examples

**Topical filtering**
    
    Input: "The Eiffel Tower is in Paris. The Great Wall is in China. Where is the Eiffel Tower?"
    Head: attends strongly to the first sentence

**Narrative focus**
    
    Input: "Alice met Bob. They talked for hours about her new project."
    Head: focuses on Alice’s earlier mention

**Conversation focus**
    
    Input: "User: I need help with Python.\nAssistant: Sure! What Python topic?"
    Head: reinforces “Python” tokens

**Long-range selection**
    
    In long contexts, the head often jumps back to the earliest topic-defining sentence.

---

## Notes
- Topic-Relevance Heads are crucial for answering questions and staying coherent.  
- They vary widely in specificity — some track entities, others track broader semantic domains.  
- They often co-occur with Coreference Heads and Reference-Resolution Heads.

