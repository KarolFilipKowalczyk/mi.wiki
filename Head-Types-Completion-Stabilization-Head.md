## Canonical Name
**Completion-Stabilization Head**  
(also: *closing head*, *drift-suppression head*, *end-of-output stabilizer head*)

## Summary
A **Completion-Stabilization Head** helps the model maintain **coherent structure, tone, formatting, and topical stability** during the final stages of generation.  
These heads prevent drift, repetition, malformed endings, or abrupt stylistic shifts by reinforcing stable closing patterns.

They operate as the head-level expression of the **Completion Stabilization** mechanism.

---

## Functional Description
Completion-Stabilization Heads:

- keep the model aligned with the ongoing structure (lists, braces, code blocks, sections)  
- prevent topic drift or sudden shifts at the end of a response  
- enforce natural, clean endings in sentences, lists, or paragraphs  
- suppress repeated loops or degenerative patterns  
- support stable persona/tone expression during final tokens  
- prevent unexpected insertion of unrelated content near the end  

These heads act as *stability correctors* when the model is concluding an output.

---

## Attention Pattern
Typical signatures include:

- strong attention to **recent assistant tokens** to maintain continuity  
- attention to **open structural markers** (unclosed `{`, `[`, `"`, list markers)  
- soft attention to system-prompt or persona cues to preserve tone  
- attention to previously generated schema tokens  
- suppression of attention to distractor or irrelevant earlier text  

These heads heavily favor “stay consistent with what you were just doing” signals.

---

## Typical Depth Range
Completion-Stabilization Heads mainly appear in:

- [[Depth Model/Late]] — stabilizing structural/semantic drift  
- [[Depth Model/Final]] — shaping clean endings  

They rarely appear earlier in the model.

---

## Implementation & MLP Interaction
Associated MLP roles:

- encode **stability vectors** used to correct or suppress unstable transitions  
- amplify closing markers when needed (punctuation, braces, list termination)  
- suppress tokens that indicate drift, loops, or off-topic continuations  
- maintain tone/persona and structural consistency until the end  
- interact with Output-Schema and Format-Consistency Heads to finalize structure  

MLPs carry the latent “completion state,” and these heads project it into attention-driven token control.

---

## Associated Mechanisms
Completion-Stabilization Heads support:

- [[Mechanisms/Completion Stabilization]]  
- [[Mechanisms/Output Schema Enforcement]]  
- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Next-Token Structuring]]  

---

## Associated Circuits
Completion-Stabilization Heads appear in:

- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Task-Mode Circuit]]  

General reference: [[Circuits]]

---

## Behavioral Examples

**Prevents drift at the end**
    
    Without head → “…and another thing about the topic…”  
    With head → clear, concise ending.

**Closes structural elements**
    
    Keeps track of `{`, `[`, `"`, markdown fences, list markers.

**Stabilizes tone near the end**
    
    Avoids abrupt switch to casual or unrelated tone.

**Prevents repetition loops**
    
    Stops sequences like: “and also… and also… and also…”

**Ensures complete sentences**
    
    Avoids cutoff fragments by reinforcing punctuation and closure.

---

## Notes
- Completion-Stabilization Heads are heavily influenced by RLHF and instruction-tuning datasets.  
- Larger models tend to have more distinct stabilization heads.  
- They often work in tandem with MLPs that encode closing structures or tone vectors.  
- Weak stabilization can cause repetitive or rambling endings in long outputs.

