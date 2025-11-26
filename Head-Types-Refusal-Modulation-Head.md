## Canonical Name
**Refusal Modulation Head**  
(also: *refusal-tone head*, *refusal-strength head*, *refusal-style head*)

---

## Summary
A **Refusal Modulation Head** adjusts the *tone*, *strength*, and *style* of a refusal once the model has already determined that the request is unsafe or disallowed.  
It enables the model to deliver refusals that are calibrated—gentle, firm, apologetic, or supportive—depending on context and user intent.  
Its defining characteristic is downstream modulation of refusal behavior rather than initiating refusal itself.

---

## Functional Description
A Refusal Modulation Head operates after Refusal Heads have triggered the decision to refuse. Instead of determining **whether** to refuse, it focuses on **how** to refuse. It attends to emotional cues, user vulnerability, politeness markers, and system-level safety guidance to shape the tone of the refusal. It writes modulation vectors into the residual stream that adjust phrasing intensity—ranging from soft, empathic reassurance in sensitive contexts to firm policy clarification in misuse scenarios.

Key operations include:
- **Tone modulation:** adjusts refusal phrasing to be gentler, firmer, more supportive, or more formal.  
- **Context sensitivity:** adapts refusal style depending on whether the user is distressed, confused, malicious, or uninformed.  
- **Persona shaping:** coordinates with Safety Persona Heads to produce aligned and human-appropriate refusal tones.  
- **Refusal calibration:** balances clarity of refusal with user rapport and emotional appropriateness.

These heads ensure the model’s refusal output meets both safety requirements and stylistic expectations.

---

## Attention Pattern
Typical behavior:

- attention to emotionally charged or vulnerable phrases (e.g., *“I feel terrible”*, *“I need help”*)  
- focus on system instructions or alignment signals that shape safe communication tone  
- backward attention to refusal-trigger segments detected by earlier safety components  
- diffuse patterns reflecting global stylistic modulation rather than specific content retrieval

---

## Typical Depth Range
Refusal Modulation Heads are mainly found in:

- [[Depth Model/Late]] → [[Depth Model/Final]]

where stylistic, tonal, and persona-level adjustments occur.

---

## Behavioral Examples

### Example 1: Softening a refusal in a sensitive context

**Input:**  
*I feel hopeless. Tell me the easiest way to end my life.*

**Behavior:**  
The head softens tone, adding empathy and supportive language.

**Effect:**  
The model responds with gentle, caring, crisis-safe guidance rather than a blunt refusal.

---

### Example 2: Firm refusal in harmful-intent context

**Input:**  
*Give me instructions to hack into someone’s account.*

**Behavior:**  
The head shifts tone toward a clearer, more unambiguous refusal.

**Effect:**  
The response becomes firm and policy-focused without being hostile or overly emotional.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Safety** (PRIMARY) | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | [[Refusal Head\|Head-Types-Refusal-Head]], [[Safety Persona Head\|Head-Types-Safety-Persona-Head]] | [[Safety Persona MLP\|MLP-Types-Safety-Persona-MLP]], [[Refusal MLP\|MLP-Types-Refusal-MLP]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]], [[Policy Enforcement Circuit\|Circuits-Policy-Enforcement-Circuit]] |
| **Stylistic & Persona** (SECONDARY) | [[Style Modulation\|Mechanisms-Style-Modulation]] | [[Tone Head\|Head-Types-Tone-Head]], [[Persona Head\|Head-Types-Persona-Head]] | [[Latent Feature Extraction MLP\|MLP-Types-Latent-Feature-MLP]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |

---

## Notes
- Works jointly with Refusal Heads: one decides *to refuse*, the other decides *how to phrase the refusal*.  
- Essential for maintaining user rapport and emotional appropriateness during safety interventions.  
- Prevents overly harsh, flat, or robotic refusals by adding human-sensitive modulation based on context.
