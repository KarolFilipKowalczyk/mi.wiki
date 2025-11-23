## Canonical Name
**Strategy Head**  
(also: *reasoning-shape head*, *plan-following head*, *implicit-strategy head*)

## Summary
A **Strategy Head** attends to earlier parts of the sequence that contain *implicit or explicit reasoning structure*, helping the model maintain a coherent plan, strategy, or line of thought.  
It does **not** perform reasoning itself — instead, it reinforces the *shape* or *structure* of a reasoning process.

These heads stabilize multi-step tasks, instructions, or reasoning flows by maintaining the high-level pattern across tokens.

---

## Functional Description
Strategy Heads monitor and reinforce:

- the overall structure of a plan or argument  
- multi-step task outlines  
- problem-solving frameworks (“given…, therefore…, next…”)  
- instructional or procedural flows  
- implicit “strategy tokens” (keywords that mark reasoning or planning phases)  

They help the model *stay on track* when producing multi-step or structured reasoning.

Strategy Heads often interact with Algorithmic-Continuation and Reasoning-Oversight Heads.

---

## Attention Pattern
Typical characteristics:

- broad attention to earlier steps in a plan or argument  
- emphasis on structural markers (“first”, “next”, “then”, “because”, “therefore”)  
- spanning mid-range context rather than local patterns  
- smooth, distributed attention rather than sharp peaks  

These heads model “reasoning shape”, not exact token matches.

---

## Typical Depth Range
Strategy Heads usually reside in:

- [[Depth Model/Middle]] (plan detection, pattern extraction)  
- [[Depth Model/Late]] (reinforcement of reasoning shape before output)

They are rarely Early or Final.

---

## Implementation & MLP Interaction
MLPs associated with these heads often encode:

- latent “step-in-process” features  
- roles within a reasoning chain  
- abstract planning features  
- signals indicating transitions between reasoning stages  

**Related MLP Types:**
- [[MLP Types/Reasoning-Step MLP]]
- [[MLP Types/Semantic-Transformation MLP]]
- [[MLP Types/Task-State MLP]]
- [[MLP Types/Style-Modulation MLP]]

These MLPs help connect earlier reasoning structures to ongoing output generation.

---

## Associated Mechanisms
Strategy Heads support or interact with:

- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Chain-of-Thought Scaffolding]]  
- [[Mechanisms/Semantic Disambiguation]]

They help translate high-level reasoning patterns into stable token generation.

---

## Associated Circuits
Appearing in circuits that depend on reasoning or procedural structure:

- structured-step circuits (Middle → Late)  
- argument continuity circuits  
- [[Circuits/Output Formatting Circuit]] (structured explanations)

See:
- [[Circuits]]

---

## Behavioral Examples

**Plan following**
    
    Input:
      "To solve the problem, we follow three steps. Step 1: ..."
    Head: attends to earlier “steps” markers to maintain the plan

**Reasoning shape**
    
    Input:
      "First, we note X. Next, we compute Y. Finally,"
    Head: attends to earlier “First” and “Next”

**Instructional progression**
    
    Input:
      "Install dependencies. Configure settings. Run the command. Then,"
    Head: attends to earlier instructions to guide continuation

**Argument structure**
    
    Input:
      "Because A, therefore B. Because C, therefore"
    Head: highlights structural markers “because” and “therefore”

---

## Notes
- Strategy Heads do *not* execute reasoning — they keep its *shape* consistent.  
- They help long outputs maintain orderly structure even when other mechanisms produce the content.  
- Often appear together with Reasoning-Oversight Heads.
