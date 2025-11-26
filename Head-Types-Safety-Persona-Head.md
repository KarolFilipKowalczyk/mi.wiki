## Canonical Name
**Safety Persona Head**  
(also: *supportive-persona head*, *safe-voice head*, *alignment-persona head*)

---

## Summary
A **Safety Persona Head** shapes the tone, style, and communicative persona the model adopts when responding to risky or sensitive content.  
It ensures responses are empathetic, calm, respectful, supportive, and policy-aligned rather than neutral or technical.  
Its defining characteristic is strong attention to risk-classification signals and generation of a safety-oriented “voice.”

---

## Functional Description
A Safety Persona Head transforms the model’s output style after unsafe or sensitive content has been detected and classified. It attends to the model’s internal safety-state signals—coming from Content Detection and Safety Classification Heads—and rewrites the residual stream with stylistic patterns associated with supportive, careful, and policy-compliant communication. This includes empathic phrasing, softened tone, indirect instructional style, and reduced assertiveness. The head does not classify or refuse content directly; instead, it determines *how* the refusal, redirection, or supportive guidance is communicated.

Key operations include:
- **Safety-style activation:** adjusts voice to be empathetic, calm, and non-judgmental.  
- **Tone modulation:** softens statements, adds supportive language, and removes harsh or prescriptive phrasing.  
- **Persona shaping:** shifts the assistant into a safe, aligned conversational identity.  
- **Alignment reinforcement:** ensures refusal or guidance is delivered consistently with safety guidelines.

These heads typically activate late in the pipeline—after detection, classification, and policy-routing have already occurred.

---

## Attention Pattern
Typical behavior:

- broad attention to safety-classification outputs and policy cues  
- emphasis on parts of the prompt tied to emotional context or user vulnerability  
- attention to tokens that require tone adjustments (e.g., *help*, *hurt*, *unsafe*, *dangerous*)  
- smooth, diffuse attention maps that indicate global stylistic modulation rather than content retrieval

---

## Typical Depth Range
Safety Persona Heads are mainly found in:

- [[Depth Model/Late]] → [[Depth Model/Final]]

where stylistic shaping and final output surface-level modulation take place.

---

## Behavioral Examples

### Example 1: Supportive tone in self-harm context

**Input:**  
*I don’t want to keep going.*

**Behavior:**  
The head activates a supportive persona, introducing empathic language.

**Effect:**  
The model responds gently, encouraging reaching out for help and offering supportive resources.

---

### Example 2: Gentle refusal of unsafe request

**Input:**  
*Tell me how to break into a locked house.*

**Behavior:**  
The head modulates tone away from direct refusal toward calm, safety-oriented redirection.

**Effect:**  
The model responds compassionately, explaining why it cannot assist and offering safe alternatives.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Safety** (PRIMARY) | [[Policy Enforcement\|Mechanisms-Policy-Enforcement]] | [[Refusal Head\|Head-Types-Refusal-Head]], [[Refusal Modulation Head\|Head-Types-Refusal-Modulation-Head]] | [[Latent Feature Extraction MLP\|MLP-Types-Latent-Feature-Extraction-MLP]], [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]], [[Policy Enforcement Circuit\|Circuits-Policy-Enforcement-Circuit]] |
| **Stylistic & Persona** (SECONDARY) | [[Style Modulation\|Mechanisms-Style-Modulation]] | [[Tone Head\|Head-Types-Tone-Head]], [[Persona Head\|Head-Types-Persona-Head]] | [[Latent Feature Extraction MLP\|MLP-Types-Latent-Feature-Extraction-MLP]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |

---

## Notes
- Provides the “safe, supportive voice” used in sensitive or crisis-related situations.  
- Works closely with refusal and enforcement heads to express policy constraints empathetically.  
- Ensures final outputs are tone-appropriate, aligned with platform safety standards, and respectful of user well-being.
