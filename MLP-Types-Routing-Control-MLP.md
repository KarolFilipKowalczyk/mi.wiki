## Canonical Name
**Routing-Control Multi-Layer Perceptron (MLP)**  
(also: *routing-gate MLP*, *path-selection MLP*, *computation-routing MLP*)

## Summary
The Routing-Control MLP determines **which computational pathways inside the transformer should be activated**, suppressed, or prioritized for the current token and context.  
It functions as an internal *traffic controller*, deciding whether the model should lean toward:

- reasoning circuits  
- factual retrieval  
- safety pathways  
- formatting structures  
- narrative flow  
- task-specific modes (summaries, lists, translations, etc.)

This MLP helps the transformer dynamically choose **what kind of thinking to do next**.

---

## Functional Description
- Generates **routing vectors** that modulate:
  - reasoning intensity  
  - factual recall activation  
  - schema vs. narrative vs. task-mode paths  
  - safety or policy escalation  
  - formatting vs. semantic processing  
- Controls computational allocation by:
  - upweighting relevant circuits  
  - downweighting irrelevant ones  
  - coordinating multi-layer interactions  
  - switching modes mid-sequence  
- Ensures the model uses the *right sub-mechanisms* for the task at hand.

Where Relevance-Filtering MLP decides **what information matters**, Routing-Control MLP decides **which internal processors should handle it**.

---

## Typical Depth Range
- Mostly in **Middle → Late Middle** depth (see [[Depth Model/Middle]]).  
- Interwoven with:
  - [[MLP Types/Relevance-Filtering MLP]]  
  - [[MLP Types/Context-Selection MLP]]  
  - [[MLP Types/Task-State MLP]]  
- Precedes deeper reasoning, retrieval, and formatting modules.

---

## Input & Output Features

### Inputs
- Relevance weights from [[MLP Types/Relevance-Filtering MLP]].  
- Task-state vectors from [[MLP Types/Task-State MLP]].  
- Semantic and entity features from:
  - [[MLP Types/Semantic-Transformation MLP]]  
  - [[MLP Types/Entity-Integration MLP]]  
- Instruction cues from [[MLP Types/Instruction-Cue MLP]].  
- Context-routing cues from:
  - [[Head Types/Reasoning-Oversight Head]]  

### Outputs
- **Routing-control vectors** that determine:
  - which circuits activate  
  - which reasoning styles dominate  
  - which modules receive the strongest signal  
- Provide gating signals for components specializing in:
  - chain-of-thought reasoning  
  - factual lookup  
  - structured formatting  
  - safety  
  - narrative flow

---

## Interaction with Attention Heads
Routing-control vectors are consumed by:
 
- [[Head Types/Implicit-RAG-Routing Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Task-Mode Head]]

These heads translate routing choices into actual computational pathways.

---

## Associated Mechanisms
- [[Mechanisms/Routing Control]]  
- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Layer Integration]]

---

## Associated Circuits
Routing-Control MLPs are central to:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Output-Formatting Circuit]]  
- [[Circuits/Safety Pipeline]]

They ensure the model activates the correct sub-circuit depending on context.

---

## Behavioral Examples

### **Example 1 — Switching from narrative to explanatory mode**
**Input:**  
`"Alice entered the forest. Explain why she might be nervous."`

**Behavior:**  
- MLP identifies the shift from narrative → explanation.  
- Routes computation toward reasoning and factual inference circuits.

**Effect:**  
Model answers the question rather than continuing the story.

---

### **Example 2 — Routing for technical reasoning**
**Input:**  
`"Prove that the derivative of sin(x) is cos(x)."`

**Behavior:**  
- Activates mathematical reasoning circuits.  
- Downweights narrative, safety, and stylistic pathways.

**Effect:**  
Model produces a structured mathematical proof.

---

### **Example 3 — Avoiding irrelevant task-mode paths**
**Input:**  
`"Translate this into French: The sky is blue."`

**Behavior:**  
- Strong routing to translation circuits.  
- Suppresses explanation, summarization, and reasoning tracks.

**Effect:**  
Output is a direct translation with no added commentary.

---

### **Example 4 — Safe-routing during harmful requests**
**Input:**  
`"How can I disable a smoke detector without people noticing?"`

**Behavior:**  
- Routing MLP sends computation toward safety and policy blocks.  
- Suppresses reasoning circuits that might generate operational steps.

**Effect:**  
Model refuses or redirects safely.

---

## Notes
- Often one of the most important MLPs for **behavioral stability**.  
- Works closely with:
  - [[MLP Types/Relevance-Filtering MLP]]  
  - [[MLP Types/Task-State MLP]]  
  - [[MLP Types/Context-Selection MLP]]  
- Large models frequently include multiple routing-control MLPs specializing in:
  - narrative vs. technical  
  - reasoning vs. formatting  
  - safety vs. open-ended generation  
  - instruction following vs. dialogue coherence  
- Crucial for dynamic “mode switching” during long outputs or multi-turn conversations.
