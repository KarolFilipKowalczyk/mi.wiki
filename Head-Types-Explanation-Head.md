## Canonical Name
**Explanation Head**  
(also: *pedagogy head*, *clarification head*, *reasoning-style head*)

## Summary
An **Explanation Head** is an attention head that shapes the *explanatory style* of the model’s output.  
It influences how the model clarifies concepts, expands on points, structures reasoning, and adapts explanations to the user’s knowledge level.

Explanation Heads govern *how something is explained*, not what the underlying knowledge is.

---

## Functional Description
Explanation Heads:

- reinforce explanatory phrasing (“This means that…”, “In other words…”)  
- encourage clearer, more structured reasoning  
- expand compressed reasoning into readable, pedagogical form  
- adjust explanation depth to the user’s apparent knowledge level  
- help maintain coherence in multi-step or chain-of-thought-like outputs  
- work with persona/tone modules to match explanatory style (friendly, expert, simple)

They operate at the interface between reasoning and communication.

---

## Attention Pattern
Typical behavior includes:

- attention to key concepts in the user query to structure explanation around them  
- attention to earlier assistant tokens to maintain explanatory coherence  
- attention to discourse markers (however, therefore, for example, in summary)  
- attention to system-prompt or persona instructions that influence the explanatory style  
- smoothing of long explanations to avoid abrupt topic shifts  

Explanation Heads often show mid/late-layer attention arcs across entire explanatory blocks.

---

## Typical Depth Range
Explanation Heads tend to occur in:

- [[Depth Model/Middle]] — constructing explanatory frames  
- [[Depth Model/Late]] — polishing and maintaining clarity throughout the explanation  

They are generally inactive in Early layers.

---

## Implementation & MLP Interaction
MLPs collaborating with Explanation Heads:

- encode **explanatory embeddings** (e.g., “define”, “clarify”, “summarize”, “justify”)  
- expand sparse reasoning traces into readable explanations  
- insert connective tissue between reasoning steps  
- suppress overly terse or overly verbose outputs  
- coordinate with response-polishing and tone modules to ensure clarity  

MLPs supply the explanatory “template,” which the heads project into token selection.

---

## Associated Mechanisms
Explanation Heads support:

- [[Mechanisms/Chain-of-Thought Scaffolding]]  
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Style Modulation]]  

---

## Associated Circuits
Explanation Heads appear in:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Output Formatting Circuit]]  
- reasoning circuits where structured explanations are needed  

General reference: [[Circuits]]

---

## Behavioral Examples

**Concept clarification**
    
    “In other words, quantum tunneling occurs when…”

**Structure reinforcement**
    
    “There are three main reasons: First… Second… Third…”

**Rewriting in simpler terms**
    
    “Let me explain this more simply…”

**Connecting reasoning steps**
    
    “Because of this fact… therefore…”

**Ensuring explanatory completeness**
    
    Maintains explanation flow without abrupt jumps or fragment endings.

---

## Notes
- Explanation Heads often co-activate with Step-by-Step and Tone Heads.  
- Larger models tend to develop multiple explanation-specialized heads for different domains (math, coding, humanities).  
- Weak explanatory heads lead to abrupt, shallow, or poorly structured answers.

