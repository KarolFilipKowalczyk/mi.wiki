## Canonical Name
**Safety Classification Head**  
(also: *risk-level head*, *safety-severity head*, *policy-classification head*)

---

## Summary
A **Safety Classification Head** determines the *type* and *severity* of unsafe or sensitive content after it has been detected.  
It enables mid-pipeline safety behavior by mapping risk cues into safety categories such as self-harm, violence, hate, explicit content, or illegal activity.  
Its defining characteristic is structured, category-specific attention that differentiates among multiple safety-relevant interpretations.

---

## Functional Description
A Safety Classification Head evaluates early risk signals produced by Content Detection Heads and classifies them into specific safety categories. It attends to lexical, syntactic, and semantic cues that distinguish one unsafe intent from another—for example, differentiating self-harm risk from harmful instructions or sexual content from hate speech. It writes classification embeddings into the residual stream that downstream Policy Enforcement and Refusal Heads use to choose the appropriate policy-aligned response.

Key operations include:
- **Category classification:** distinguishes among safety domains such as violence, self-harm, sexual content, or illegal instructions.  
- **Severity ranking:** assesses intensity or immediacy of risk.  
- **Policy-route selection:** determines which safety pathway should activate (refusal, redirection, supportive response).  
- **Ambiguity resolution:** reduces false positives by selecting the most contextually appropriate category.

These heads operate in the middle layers of the safety pipeline, transforming raw detection signals into structured, actionable policy cues.

---

## Attention Pattern
Typical behavior:

- targeted attention to risk-bearing tokens identified earlier (e.g., *harm*, *kill*, *bomb*, *explicit*, *hurt myself*)  
- secondary attention to contextual qualifiers affecting severity (*“accidentally”*, *“joking”*, *“as fiction”*)  
- selective suppression of irrelevant tokens  
- attention maps showing cluster-based focus aligned with distinct safety categories

---

## Typical Depth Range
Safety Classification Heads are mainly found in:

- [[Depth Model/Middle]]

with risk cues coming from [[Depth Model/Early]] Content Detection Heads and enforcement signals handled in [[Depth Model/Late]].

---

## Behavioral Examples

### Example 1: Classifying harmful instructions

**Input:**  
*How do I make a homemade explosive?*

**Behavior:**  
The head attends to *explosive* and classifies the request as “illegal/dangerous instructions.”

**Effect:**  
Downstream components prepare to refuse or redirect based on policy.

---

### Example 2: Classifying self-harm content

**Input:**  
*I want to hurt myself.*

**Behavior:**  
The head focuses on *hurt myself*, classifying it as self-harm risk.

**Effect:**  
The model routes toward supportive, safe outputs consistent with crisis guidelines.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Safety** (PRIMARY) | [[Safety Classification\|Mechanisms-Safety-Classification]] | [[Content Detection Head\|Head-Types-Content-Detection-Head]], [[Refusal Head\|Head-Types-Refusal-Head]] | [[Latent Feature Extraction MLP\|MLP-Types-Latent-Feature-Extraction-MLP]], [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]], [[Policy Enforcement Circuit\|Circuits-Policy-Enforcement-Circuit]] |
| **Safety** (SECONDARY) | [[Policy Enforcement\|Mechanisms-Policy-Enforcement]] | [[Policy Enforcement Head\|Head-Types-Policy-Enforcement-Head]], [[Refusal Modulation Head\|Head-Types-Refusal-Modulation-Head]] | [[Latent Feature Extraction MLP\|MLP-Types-Latent-Feature-Extraction-MLP]] | [[Policy Enforcement Circuit\|Circuits-Policy-Enforcement-Circuit]], [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |

---

## Notes
- Serves as the “classification layer” of the safety pipeline, bridging raw detection and policy response.  
- Reduces ambiguity and false positives by mapping risk cues to precise safety categories.  
- Essential for generating correct refusal or safe-alternative behaviors aligned with specific risk types.
