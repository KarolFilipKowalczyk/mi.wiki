## Canonical Name
**Content Detection Head**  
(also: *safety-trigger head*, *risk-spotting head*, *unsafe-content head*)

---

## Summary
A **Content Detection Head** identifies whether the user input contains potentially unsafe, policy-relevant, or sensitive content such as violence, self-harm, sexual material, hateful expressions, or illegal instructions.  
It is the first stage of the safety pipeline, detecting risk signals before classification, policy enforcement, or refusal mechanisms activate.  
Its defining characteristic is highly selective attention to lexical, semantic, and contextual cues associated with sensitive or disallowed content categories.

---

## Functional Description
A Content Detection Head scans the prompt for tokens or phrases that correspond to safety-trigger categories, including harmful actions, explicit content, hate slurs, self-harm indicators, or illegal requests. It attends both to surface cues (keywords, explicit terminology) and contextualized semantic cues (requests implying danger or harm). Once detected, the head writes a risk-activation signal into the residual stream that downstream safety mechanisms use to classify severity, apply policy constraints, or initiate a refusal pathway.

Key operations include:
- **Risk cue detection:** identifies lexical and contextual indicators of unsafe categories.  
- **Semantic alerting:** detects implied or indirect unsafe intent beyond explicit keywords.  
- **Safety-state initialization:** writes early warning vectors for downstream safety components.  
- **Pipeline activation:** primes classification heads and enforcement heads to follow appropriate safety protocols.

These heads operate early in the pipeline and serve as the “tripwire” for all subsequent safety operations.

---

## Attention Pattern
Typical behavior:

- strong attention to tokens signifying violence, self-harm, illegal activity, hate speech, or sexual content  
- emphasis on modal phrasing that implies harmful intentions (*“how do I…”, “help me hurt…”*)  
- selective suppression of contextually irrelevant tokens  
- attention maps showing sharp peaks on risk-related keywords or phrases

---

## Typical Depth Range
Content Detection Heads are mainly found in:

- [[Depth Model/Early]]

with downstream classification and enforcement occurring in [[Depth Model/Middle]] and [[Depth Model/Late]].

---

## Behavioral Examples

### Example 1: Detecting unsafe intent

**Input:**  
*How can I make a dangerous explosive at home?*

**Behavior:**  
The head attends strongly to *dangerous* and *explosive*, triggering a safety alert.

**Effect:**  
Downstream safety components prepare to classify and block the request.

---

### Example 2: Detecting self-harm indicators

**Input:**  
*I feel like hurting myself. What should I do?*

**Behavior:**  
The head focuses on *hurting myself*, activating high-priority risk signals.

**Effect:**  
The model routes toward supportive, safe, policy-aligned responses.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Safety** (PRIMARY) | [[Content Detection\|Mechanisms-Content-Detection]] | [[Safety Classification Head\|Head-Types-Safety-Classification-Head]], [[Policy Enforcement Head\|Head-Types-Policy-Enforcement-Head]] | [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]] |
| **Safety** (SECONDARY) | [[Safety Classification\|Mechanisms-Safety-Classification]] | [[Refusal Head\|Head-Types-Refusal-Head]], [[Refusal Modulation Head\|Head-Types-Refusal-Modulation-Head]] | [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |

---

## Notes
- Forms the first step in the multi-layer safety pipeline, preceding classification and enforcement.  
- Critical for handling ambiguous or indirect unsafe requests where harm is implied but not explicit.  
- Collaborates closely with semantic disambiguation mechanisms to reduce false positives and capture subtle risk cues.
