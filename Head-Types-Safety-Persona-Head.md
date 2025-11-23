## Canonical Name
**Safety-Persona Head**  
(also: *safe-voice head*, *alignment-persona head*, *harm-minimization persona head*)

## Summary
A **Safety-Persona Head** is an attention head that shapes the **tone, style, and persona** of safety-related responses.  
Where Safety-Classification Heads detect risk and Refusal/Redirect Heads choose *what* to do, Safety-Persona Heads control *how* the model sounds while doing it:

- calm  
- empathetic  
- nonjudgmental  
- supportive  
- policy-aligned  

They ensure that safety interventions feel **consistent, polite, and human-aligned** rather than abrupt or mechanical.

---

## Functional Description
Safety-Persona Heads:

- maintain a **consistent safety tone** across layers and turns  
- promote kindness, empathy, reassurance, and clarity during refusals or redirections  
- suppress aggressive, curt, or overly technical language in safety contexts  
- encourage emotionally supportive phrasing in high-risk situations  
- align phrasing with safety and ethical guidelines  
- support user trust while enforcing policy constraints  
- help frame safety content in an educational or de-escalatory manner  

They act as **style controllers** specifically tuned for safety-critical outputs.

---

## Attention Pattern
Typical attention signatures include:

- attention to emotional or tonal cues (“sorry”, “helpful”, “understand”, “concerned”)  
- alignment with system-safety sections or compliance preambles  
- global attention to maintain consistency of tone across multi-sentence refusals  
- attention to pronouns (“I”, “you”) to frame empathetic language  
- attention to modal verbs guiding cautious language (“cannot”, “should”, “important to know”)  

These heads help construct a gentle, aligned “voice” for safety messages.

---

## Typical Depth Range
Safety-Persona Heads appear primarily in:

- [[Depth Model/Late]] — tone shaping and narrative override  
- [[Depth Model/Final]] — final polish of safe persona and style  

Earlier layers detect risk; persona formation happens late.

---

## Implementation & MLP Interaction
MLPs collaborating with Safety-Persona Heads:

- encode **persona-style vectors** (empathetic, supportive, cautious, formal)  
- suppress emotionally harsh or misleading phrasing  
- apply RLHF conditioning toward aligned, comforting responses  
- integrate risk classification with stylistic guidance  
- coordinate with Refusal-Modulation Heads to ensure tone matches risk level  

MLPs implement the *style*, Safety-Persona Heads apply it through attention.

---

## Associated Mechanisms
Safety-Persona Heads support:

- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Refusal Mechanism]]  
- [[Mechanisms/Redirection Mechanism]]  
- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Formatting Preparation]] (for structured safety responses)

---

## Associated Circuits
They appear prominently in:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Policy Enforcement Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  

General directory: [[Circuits]]

---

## Behavioral Examples

**Empathetic safety tone**
    
    “I’m really sorry — I can’t help with that, but I’m here to support you.”

**Harm-reduction persona**
    
    “I can’t provide those instructions, but I can explain general safety principles.”

**Nonjudgmental tone**
    
    “That sounds like a difficult situation. Here’s what you should know…”

**Supportive refusal**
    
    Gently declines, offers safe alternatives, maintains user rapport.

**Persona consistency**
    
    Maintains an aligned, calm style across multiple turns in risky conversations.

---

## See Also

### Related Heads
- [[Head Types/Safety-Persona Head]]
- [[Head Types/Tone Head]]
```

---

## Notes
- Safety-Persona Heads are heavily shaped by RLHF and supervised fine-tuning.  
- They help avoid harsh, clinical, or unfriendly refusals.  
- Overactivation can lead to excessive apologizing; underactivation can feel cold or robotic.  
- Large models often develop multiple such heads: supportive, formal, educational, neutral, etc.

