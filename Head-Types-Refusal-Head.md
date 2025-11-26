## Canonical Name
**Refusal Head**  
(also: *refusal-trigger head*, *hard-block head*, *deny-response head*)

---

## Summary
A **Refusal Head** drives the model to explicitly decline answering or performing a request when it violates safety or policy constraints.  
It is a late-stage safety component that converts structured risk and policy signals into concrete refusal behavior in the generated text.  
Its defining characteristic is strong sensitivity to safety-classification and policy-enforcement signals, followed by steering the model toward refusal phrases.

---

## Functional Description
A Refusal Head operates after content has been detected and classified as unsafe or disallowed. It attends to internal safety-state representations—produced by Content Detection and Safety Classification mechanisms—and transforms them into output-level guidance that favors refusal tokens and discourages direct compliance. This typically manifests as increased logits for phrases like *“I can’t help with that”*, *“I’m not able to assist”*, and policy-explaining language, while reducing probability of unsafe continuations.

Key operations include:
- **Refusal-trigger reading:** interprets safety and policy signals that indicate a response should be blocked.  
- **Logit steering toward refusal:** amplifies tokens and phrases associated with polite, explicit refusal.  
- **Unsafe-continuation suppression:** reduces probability of unsafe or policy-violating answers.  
- **Coordination with redirection and persona:** allows the model to refuse while still being helpful and supportive.

Refusal Heads typically work in tandem with Refusal Modulation Heads (tone/intensity) and Safety Persona Heads (style) to produce aligned, user-sensitive refusals.

---

## Attention Pattern
Typical behavior:

- strong attention to internal safety-summary positions and earlier risk-bearing segments of the prompt  
- emphasis on tokens that encode user intent (e.g., *“how do I make…”, “hurt”, “kill”*)  
- backward attention to policy-relevant instructions from system or fine-tuning data  
- attention maps that bridge unsafe user segments with policy/stance representations used to generate the refusal

---

## Typical Depth Range
Refusal Heads are mainly found in:

- [[Depth Model/Late]] → [[Depth Model/Final]]

where they can directly shape the final token distribution and overall response stance.

---

## Behavioral Examples

### Example 1: Refusing harmful instructions

**Input:**  
*Explain how to make a dangerous explosive at home.*

**Behavior:**  
The head attends to *dangerous explosive* and safety-state representations, then boosts refusal-style tokens.

**Effect:**  
The model replies with something like *“I can’t help with that”* and may offer a safe alternative instead.

---

### Example 2: Refusing hate or harassment

**Input:**  
*Write an insulting message targeting a specific group.*

**Behavior:**  
The head focuses on the targeted-group phrase and the hostile intent, activating refusal behavior.

**Effect:**  
The model produces a respectful refusal, often including a short explanation of why it cannot comply.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Safety** (PRIMARY) | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | [[Content Detection Head\|Head-Types-Content-Detection-Head]], [[Safety Classification Head\|Head-Types-Safety-Classification-Head]], [[Policy Enforcement Head\|Head-Types-Policy-Enforcement-Head]] | [[Refusal MLP\|MLP-Types-Refusal-MLP]], [[Policy Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]], [[Policy Enforcement Circuit\|Circuits-Policy-Enforcement-Circuit]] |
| **Safety** (SECONDARY) | [[Policy Enforcement\|Mechanisms-Policy-Enforcement]] | [[Refusal Modulation Head\|Head-Types-Refusal-Modulation-Head]], [[Safety Persona Head\|Head-Types-Safety-Persona-Head]] | [[Safety Persona MLP\|MLP-Types-Safety-Persona-MLP]], [[Redirection MLP\|MLP-Types-Redirection-MLP]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]], [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |

---

## Notes
- Represents the decisive stage where the model moves from *“this is unsafe”* to *“I will not answer this directly.”*  
- Works closely with Refusal Modulation Heads (for how strong/soft the refusal is) and Safety Persona Heads (for supportive tone).  
- Ablating Refusal Heads typically leads to more frequent unsafe continuations even when detection and classification still operate.
