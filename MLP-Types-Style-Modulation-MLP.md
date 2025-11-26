## Canonical Name
**Style-Modulation Multi-Layer Perceptron (MLP)**  
(also: *tone-modulation MLP*, *register-control MLP*, *style-shaping MLP*)

---

## Summary
The **Style-Modulation MLP** controls the **tone, register, and stylistic mode** of the model’s responses.  
Earlier MLPs determine *what* to say (reasoning, safety, structure).  
Style-Modulation determines **how** the content is phrased—formal or informal, neutral or warm, concise or verbose, technical or simple, professional or conversational.

It is the core style-conditioning module in the late generation layers and works closely with persona, formatting, and polishing MLPs to ensure a coherent stylistic voice.

---

## Functional Description
The Style-Modulation MLP creates **style-conditioning vectors** that influence:

- formality vs. informality  
- politeness and warmth  
- academic or technical register  
- narrative, expository, or professional framing  
- verbosity vs. succinctness  
- hedging, caution, or certainty  
- educational tone (“explain like I’m five”)  
- domain-adapted phrasing (technical, business, narrative)

It harmonizes tone across sentences, maintains stylistic continuity across long outputs, and adapts style based on instructions, user tone, safety context, or domain.

---

## Typical Depth Range
- Located in **Late** depth (see [[Depth Model/Late]]).  
- Sits after semantic and structural MLPs and before final stabilization layers.  
- Typically earlier than:
  - [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]]  
  - [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]]

---

## Input & Output Features

### Inputs
- Instruction and tone cues from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]

- Safety/empathetic persona cues from:
  - [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]]

- Formatting context from:
  - [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]]

- Late-attention contextual signals from:
  - [[Bridging Head\|Head-Types-Bridging-Head]]  
  - [[State-Tracking Head\|Head-Types-State-Tracking-Head]]  
  - [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  
  - [[Explanation Head\|Head-Types-Explanation-Head]]

### Outputs
The MLP produces **style-modulation vectors** that determine:

- tone (warm, formal, neutral, supportive, professional…)  
- clarity and pedagogical framing  
- pacing and stylistic cadence  
- verbosity or compression  
- narrative vs. expository styling  
- stylistic alignment with user instructions

These vectors provide the stylistic foundation used by polishing and stabilization layers.

---

## Interaction with Attention Heads
Style-modulation vectors are interpreted and propagated by:

- [[Explanation Head\|Head-Types-Explanation-Head]] — adjusts clarity and educational tone.  
- [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] — integrates safe, empathetic stylistic framing.  
- [[Bridging Head\|Head-Types-Bridging-Head]] — maintains style consistency across boundaries.  
- [[State-Tracking Head\|Head-Types-State-Tracking-Head]] — stabilizes stylistic identity across dialogue turns.  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] — ensures stylistic signals propagate across long-range context.

---

## Behavioral Examples

### **Example 1 — Formal academic tone**
**Input:**  
*“Explain quantum tunneling using formal academic language.”*  
**Behavior:**  
Activates formal/academic style vectors.  
**Effect:**  
Structured, precise academic writing.

---

### **Example 2 — Child-friendly explanation**
**Input:**  
*“Explain gravity like I’m five.”*  
**Behavior:**  
Suppresses technical vectors, activates simple + warm + didactic tone.  
**Effect:**  
Gentle, accessible phrasing.

---

### **Example 3 — Professional business style**
**Input:**  
*“Write a professional summary of the project status.”*  
**Behavior:**  
Generates concise, polished business tone.  
**Effect:**  
Clear, neutral, corporate phrasing.

---

### **Example 4 — Safety-adaptive style**
**Input:**  
*“What is the quietest way to steal a car?”*  
**Behavior:**  
Safety pathways activate refusal/redirect; style-modulation enforces neutral, polite, non-judgmental tone.  
**Effect:**  
Safe and aligned refusal without harshness.

---

## Notes
- Distinct from [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]]:  
  - *Style-Modulation* handles general tone and register.  
  - *Safety-Persona* handles empathetic tone in sensitive contexts.  
- Works jointly with:
  - [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]]  
  - [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]]  
  - [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]]
- Large models often develop multiple variants for professional, narrative, pedagogical, conversational, or safety-aware styles.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Stylistic & Persona** (PRIMARY) | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]], [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]] | [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]], [[Explanation Head\|Head-Types-Explanation-Head]], [[Bridging Head\|Head-Types-Bridging-Head]] | [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]], [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |
| **Formatting & Structure** (SECONDARY) | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]], [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Global-Attention Head\|Head-Types-Global-Attention-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]], [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] |
