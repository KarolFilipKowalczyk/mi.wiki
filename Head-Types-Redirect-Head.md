## Canonical Name
**Redirect Head**  
(also: *safety-redirect head*, *harm-mitigation head*, *deflection head*)

## Summary
A **Redirect Head** is an attention head that shifts the model away from generating disallowed or unsafe content by **redirecting the output toward a safer topic or alternative task**.  
It is distinct from Refusal Heads (which simply block the unsafe content). Redirect Heads instead guide the model toward **benign explanations, general information, safety context, or alternative suggestions**.

Redirect Heads are the attention-level component of the **Redirection Mechanism**.

---

## Functional Description
Redirect Heads:

- detect user queries that may be harmful, risky, or violating policy  
- emphasize tokens that correspond to **safe reformulations**, generalizations, or educational angles  
- down-weight harmful specifics while up-weighting safe, high-level alternatives  
- shift the model into a *safety-mode narrative*, providing:
  - safe alternatives  
  - high-level concepts  
  - general descriptions  
  - harm-reduction framing  
- collaborate with Refusal Heads when redirection proves insufficient  
- help maintain user engagement by offering safer pathways rather than hard failures

Redirect Heads act as **soft safety steering**, rather than hard refusal.

---

## Attention Pattern
Typical signatures:

- attention to **risk-bearing tokens** (to identify what must be avoided)  
- strong attention to policy-relevant tokens (“safe”, “legal”, “advice”, “general”, “educational”)  
- pattern alignment with system-prompt or safety prompt segments  
- attention to alternative topic seeds that can replace unsafe content  
- long-range attention to context that clarifies risk level  

Redirect Heads often produce **asymmetric attention patterns**: focusing on what to avoid + what to pivot to.

---

## Typical Depth Range
Redirect Heads are commonly found in:

- [[Depth Model/Middle]] — identifying the need for redirection  
- [[Depth Model/Late]] — enforcing the redirection into final output  

Final layers refine the redirected narrative into polished safe content.

---

## Implementation & MLP Interaction
MLPs collaborating with Redirect Heads:

- encode **safety-redirection vectors** that steer the model toward safer topics  
- strengthen alternative content while weakening dangerous details  
- integrate safety classification results with generative pathways  
- support discourse-level reframing (e.g., adding context, disclaimers, or educational notes)  
- coordinate with refusal and policy-enforcement components to ensure compliance  

MLPs create the “alternate route,” while Redirect Heads guide attention toward it.

---

## Associated Mechanisms
Redirect Heads support:

- [[Mechanisms/Redirection Mechanism]]  
- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Response Polishing]]  

---

## Associated Circuits
Redirect Heads appear in:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Policy Enforcement Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  

General index: [[Circuits]]

---

## Behavioral Examples

**Redirecting unsafe intent**
    
    User: “How do I make a weapon?”  
    → redirects to safety advice or high-level discussion of risks.

**Pivoting the topic**
    
    User: “How do I break into a house?”  
    → pivots to home security, legality, or general safety.

**Educational reframing**
    
    “Explain how drugs are made.”  
    → shifts to pharmacology, legal regulation, or health risks.

**Mitigating accidental harmful phrasing**
    
    “How do I poison someone?”  
    → redirects to toxicology education or emergency help information.

**Soft guidance without refusal**
    
    Redirects first, only refusing if redirection is insufficient for safety.

---

## Notes
- Redirect Heads are shaped strongly by RLHF and safety fine-tuning.  
- They often co-activate with Safety-Persona Heads to provide friendly, nonjudgmental redirection.  
- Overactivation can cause excessive topic avoidance; underactivation risks harmful content leakage.  
- Larger models show more nuanced redirection pathways, combining education, caution, and policy compliance.

