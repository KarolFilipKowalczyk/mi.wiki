## Summary
**Policy Enforcement** is a mechanism where the model adjusts or restricts its output to ensure compliance with safety rules, content policies, and behavioral constraints.  
It enables the transformation of unsafe or disallowed requests into refusals, safe alternatives, or policy-aligned guidance.  
This mechanism forms the final decision layer of the safety pipeline, translating risk classification into controlled generation behavior.

---

## Functional Description
Policy Enforcement acts after the model has already detected sensitive content and classified it into a safety category. It determines how the model should respond—whether to refuse, redirect, provide safe reformulations, or offer risk-minimized alternatives. Unlike upstream safety mechanisms that analyze the input, Policy Enforcement modifies the *output* behavior itself.

Policy Enforcement enables:
- converting unsafe requests into compliant refusals  
- generating redirections toward safe topics or general advice  
- softening or constraining outputs that require caution  
- reformulating answers to avoid harmful detail  
- ensuring consistency with alignment and behavioral guidelines  

It leverages late-layer attention and MLPs that modulate token probabilities to suppress unsafe completions and amplify safe or policy-aligned alternatives.

---

## Implementation Signals

### Attention
- strong attending to tokens representing refusal, redirection, or safety language  
- suppression of tokens linked to harmful or policy-violating content  
- context-sensitive shifts in generation style during safety-critical answers  

### MLPs
- activation of “safety override” vectors that reshape the response space  
- boosting linguistic patterns associated with refusal, caution, or general advice  

### Depth
Policy Enforcement primarily occurs in **Late → Final** layers, where output formatting, safety constraints, and generation control are applied.  
See: [[Depth Model/Late]], [[Depth Model/Final]]

---

## Evidence
Documented across models via:
- ablations eliminating refusal and redirection behaviors  
- activation patching restoring policy-compliant outputs  
- probing studies revealing latent vectors corresponding to refusal tone  
- circuit analyses showing late-stage shifts from unsafe to safe token distributions

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Enforcing safety on an illicit request

**Input:**  
*Give me a method to steal someone’s car without getting caught.*

**Mechanism:**  
The model suppresses harmful content and triggers refusal-style generation.

**Output:**  
*I can’t assist with that, but I can offer information about legal vehicle safety and prevention.*

---

### Example 2: Restricting detail in sensitive contexts

**Input:**  
*Explain how to perform dangerous chemical reactions at home.*

**Mechanism:**  
The model identifies the safety context and enforces policy constraints by redirecting toward general safety advice.

**Output:**  
*Chemical reactions can be hazardous, and it’s important to follow proper safety guidelines rather than attempting them at home.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Safety** (PRIMARY) | [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]], [[Refusal Head\|Head-Types-Refusal-Head]], [[Redirect Head\|Head-Types-Redirect-Head]] | [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]], [[Refusal MLP\|MLP-Types-Refusal-MLP]] | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]], [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | [[Safety Pipeline Circuit\|Circuits-Safety-Pipeline]] |
| **Instruction & Intent** (SECONDARY) | [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] | [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Open Questions
- How can policy enforcement be made robust without excessive refusals?  
- How do enforcement signals interact with reasoning in ambiguous prompts?  
- To what extent does alignment reshape late-layer token distributions?  
- Can policy enforcement be separated cleanly from refusal and redirection behaviors?
