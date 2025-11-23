## Canonical Name
**Step-by-Step Head**  
(also: *CoT-head*, *reasoning-structure head*, *step-structure head*)

## Summary
A **Step-by-Step Head** is an attention head that encourages and maintains **explicitly structured, multi-step reasoning or explanation**, often in a “step 1, step 2, …” or “first, second, third” style.  
It does not *perform* the reasoning alone, but shapes how reasoning is **unfolded, segmented, and narrated** in the output.

These heads are the attention-level expression of the **Chain-of-Thought Scaffolding** mechanism.

---

## Functional Description
Step-by-Step Heads:

- reinforce **step markers** and discourse cues (“First”, “Next”, “Then”, “Finally”, “Step 1”, “Step 2”)  
- encourage expansion of reasoning into a sequence of explicit substeps  
- maintain ordering and structure across multi-step explanations  
- stabilize the *format* of reasoning (bullet points, numbered lists, “Reason 1/2/3”)  
- collaborate with Explanation and Tone Heads to keep reasoning readable and pedagogical  
- support CoT-like behavior when prompted (“think step by step”, “show your reasoning”)

They shape *how* reasoning is presented, not whether the model can reason at all.

---

## Attention Pattern
Typical behaviors include:

- strong attention to **discourse markers** and step phrases (“first”, “second”, “in summary”, “therefore”)  
- attention to earlier steps to preserve **ordering and consistency**  
- alignment with structural tokens that indicate list or step boundaries (numbers, bullets, line breaks)  
- attention to instructions that explicitly request step-by-step reasoning  
- light global attention to maintain coherence across all steps in a long explanation  

Step-by-Step Heads often show rhythmic patterns across each step boundary.

---

## Typical Depth Range
These heads tend to occur in:

- [[Depth Model/Middle]] — establishing multi-step structure and segmenting reasoning  
- [[Depth Model/Late]] — maintaining step integrity and closing the reasoning sequence  

Early layers rarely show strong step-specific behavior.

---

## Implementation & MLP Interaction
MLPs collaborating with Step-by-Step Heads:

- encode **step-structure embeddings** (begin-step, inside-step, end-step)  
- expand compact reasoning traces into longer, segmented chains of thought  
- insert connective tissue between steps (“because”, “so”, “as a result”)  
- stabilize the decision to continue or end the reasoning sequence  
- coordinate with formatting mechanisms to choose lists vs paragraphs

MLPs provide the latent “we are doing multi-step reasoning” state; heads project that into explicit structure.

---

## Associated Mechanisms
Step-by-Step Heads support:

- [[Mechanisms/Chain-of-Thought Scaffolding]]  
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Logical Inference]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Formatting Preparation]]

---

## Associated Circuits
They appear in:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  

General directory: [[Circuits]]

---

## Behavioral Examples

**Explicit numbered reasoning**
    
    “There are three main reasons:
    1. First, …
    2. Second, …
    3. Third, …”

**Prompted CoT**
    
    User: “Solve this step by step.”  
    → head promotes multi-line, segmented reasoning.

**Decomposing a task**
    
    “To solve this, we’ll:
    - Identify the variables
    - Apply the formula
    - Compute the result
    - Check the answer”

**Maintaining ordering**
    
    Avoids skipping from “Step 1” directly to “Step 4”, or repeating step labels inconsistently.

**Bridging steps**
    
    Inserts transitional phrases that link one step logically to the next.

---

## Notes
- Step-by-Step Heads often co-activate with Explanation, Tone, and Reasoning-Oversight Heads.  
- They are strongly shaped by instruction-tuning datasets that reward explicit intermediate reasoning.  
- Overactivation can lead to overly verbose outputs; underactivation yields terse, opaque answers.  
- Larger models often specialize multiple heads for different step-by-step styles (bullets, prose, math proofs, code plans).

