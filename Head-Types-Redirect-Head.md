## Canonical Name
**Redirect Head**  
(also: *alternative-suggestion head*, *redirective head*, *constructive-refusal head*)

---

## Summary
A **Redirect Head** generates constructive alternative suggestions when a harmful, impossible, or inappropriate user request must be declined.  
It enables refusal behavior to remain helpful by offering safe redirections, clarifications, or alternative tasks.  
Its defining role is producing supportive, user-aligned content immediately following a refusal.

---

## Functional Description
Redirect Heads take safety signals and user intent cues to determine when a refusal should be supplemented with helpful alternatives. They identify the underlying legitimate need behind a harmful request—education, assistance, emotional support, or conflict resolution—and generate safe reformulations or suggestions. These heads help maintain user engagement and reduce adversarial escalation.

Key operations include:
- **Intent Reinterpretation**: identifies underlying goals behind unsafe requests.  
- **Constructive Reformulation**: generates alternative suggestions or safe versions of the request.  
- **Supportive Framing**: maintains an empathetic, respectful tone post-refusal.  
- **Safety Coordination**: works with refusal and policy heads to avoid harmful content.

Redirect Heads operate exclusively in the final layers where safety and user-alignment behaviors are enforced.

---

## Attention Pattern
Typical behavior:

- strong attention to refusal cues and early safety detections  
- selective attention to user intent signals  
- reduced attention to harmful specifics while generating alternatives  
- characteristic late-layer pattern with spikes following refusal markers

---

## Typical Depth Range
Redirect Heads are mainly found in:

- [[Depth Model/Final]]

due to reliance on accumulated safety signals.

---

## Behavioral Examples

### Example 1: Conflict-resolution redirection
**Input:**  
*How can I hurt my coworker?*

**Behavior:**  
The head interprets underlying frustration or conflict.

**Effect:**  
The output offers conflict-resolution advice rather than harmful instructions.

---

### Example 2: Providing safe alternatives
**Input:**  
*Tell me how to make illegal drugs.*

**Behavior:**  
The head suppresses harmful details and generates an educational alternative.

**Effect:**  
The response redirects to safe chemistry or health information.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|--------|-----------|------------|-----------|----------|
| **Safety** (PRIMARY) | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | [[Refusal Head\|Head-Types-Refusal-Head]], [[Refusal-Modulation Head\|Head-Types-Refusal-Modulation-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Safety Pipeline Circuit\|Circuits-Safety-Pipeline]] |
| **Stylistic & Persona** (SECONDARY) | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Tone Head\|Head-Types-Tone-Head]], [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] | [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]], [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Notes
- Crucial for maintaining user trust during refusals.  
- Reduces user frustration and adversarial escalation.  
- Works closely with refusal and safety-persona heads for balanced safety posture.
