## Canonical Name
**Brand-Compliance Head**  
(also: *guideline-enforcement head*, *style-guide head*, *brand-style head*)

---

## Summary
A **Brand-Compliance Head** aligns the model’s output with organization-specific terminology, tone, and stylistic guidelines.  
It enables enforcement of house style, preferred vocabulary, and consistent messaging across responses.  
Its defining role is performing final-stage style corrections to ensure outputs remain on-brand.

---

## Functional Description
Brand-Compliance Heads monitor generation for violations of brand guidelines—such as disallowed terminology, incorrect phrasing, tone mismatches, or style inconsistencies. They then rewrite or modulate tokens to match predefined organizational voice. These heads operate late in the forward pass, overriding previous stylistic choices when necessary to maintain brand uniformity.

Key operations include:
- **Brand Term Enforcement**: ensures use of approved vocabulary and phrasing.  
- **Tone Alignment**: adjusts politeness, formality, or sentiment to match brand identity.  
- **Terminology Correction**: substitutes off-brand terms with preferred alternatives.  
- **Style Normalization**: harmonizes punctuation, structure, or rhetorical patterns.

These heads integrate into final layers where stylistic and persona adjustments converge.

---

## Attention Pattern
Typical behavior:

- strong attention to brand-relevant keywords or unacceptable terms  
- selective attention to prior tokens to maintain consistent stylistic tone  
- reduced attention to semantic content when enforcing strict branding  
- sharp late-stage attention spikes on disallowed or off-brand phrasing

---

## Typical Depth Range
Brand-Compliance Heads are mainly found in:

- [[Depth Model/Final]]

making them late-stage enforcers of stylistic constraints.

---

## Behavioral Examples

### Example 1: Terminology correction
**Input:**  
*Our users love this dashboard.*

**Behavior:**  
The head identifies “users” as off-brand.

**Effect:**  
The output rewrites it as “customers” or another brand-aligned term.

---

### Example 2: Tone enforcement
**Input:**  
*A casual, slang-heavy message despite brand requiring formality.*

**Behavior:**  
The head adjusts tone to formal corporate voice.

**Effect:**  
The final text sounds professional and polished.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|--------|-----------|------------|-----------|----------|
| **Stylistic & Persona** (PRIMARY) | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Persona Head\|Head-Types-Persona-Head]], [[Tone Head\|Head-Types-Tone-Head]] | [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]] |
| **Output Formatting & Rewrite** (SECONDARY) | [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]] | [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] | [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |
---

## Notes
- Designed for enterprise deployments where consistent brand identity is required.  
- Overrides earlier stylistic signals when contradictions appear.  
- Often paired with tone and persona heads for cohesive voice control.
