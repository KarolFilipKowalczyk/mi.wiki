Circuits are **multi-layer computations** in which multiple components—attention heads, MLPs, layer norms, and the residual stream—cooperate to implement a higher-level function (e.g., induction, IOI, safety enforcement).

A circuit is not a single head or mechanism, but a **concrete implementation** of one or more mechanisms spread across layers and components.

---

## What is a Circuit?

A **circuit** is a structured pattern of:

- **attention flows** (which tokens attend to which, in which layers)  
- **MLP transformations** (created, amplified, or suppressed features)  
- **residual pathways** (how information accumulates and mixes)  
- **depth progression** (Early → Middle → Late → Final)

Circuits bridge:

- **mechanisms** (what the model does)  
- **components** (how attention heads + MLPs realize it)

---

## Circuits vs. Mechanisms vs. Components

- **Mechanism** – abstract functional behavior (e.g., Induction, Factual Recall).  
- **Circuit** – a multi-layer implementation of one or more mechanisms.  
- **Component** – a specific head or MLP contributing to the circuit.

A mechanism can appear in many circuits; a circuit can contain many mechanisms.

---

## Typical Circuit Structure

Most circuits follow:

1. **Early** – token/structure detection  
2. **Middle** – core reasoning, linking, schema activation  
3. **Late** – entity movement, formatting, policy application  
4. **Final** – style control, output stabilization

See:  
- [[Depth Model]]  
- [[Multi-Layer Processing]]

---

# Circuit Index (Full List)

All circuits currently defined in the wiki, plus additional circuits you will fill in later.

---

## **Core Algorithmic Circuits**

### [[Circuits/Induction Circuit]]
Implements **A B … A → B** pattern continuation.

### [[Circuits/IOI Circuit]]
Indirect Object Identification: selects the correct recipient in role-structured pairs.

---

## **Language Understanding & Entity Circuits**

### [[Circuits/Coreference Circuit]]
Resolves pronouns and references to the correct entity.

### [[Circuits/Entity Tracking Circuit]]
Long-range propagation of entity state and identity.

### [[Circuits/Semantic Disambiguation Circuit]]
Resolves meaning when multiple interpretations are possible.

---

## **Reasoning & Inference Circuits**

### [[Circuits/Reasoning Circuit]]
General multi-step reasoning across depth.

### [[Circuits/Chain-of-Thought Circuit]]
Long-form reasoning scaffolded across layers.

---

## **Task & Mode Control Circuits**

### [[Circuits/Task-Mode Circuit]]
Detects the intended user task and activates the corresponding mode.

### [[Circuits/Instruction-Following Circuit]]
Responds to directives, imperative tokens, and role markers.

---

## **Formatting & Structure Circuits**

### [[Circuits/Output Formatting Circuit]]
Maintains valid formatting (JSON, lists, code, markup).

### [[Circuits/Structural Alignment Circuit]]
Maintains parallel or repeated structure across lines.

### [[Circuits/Template-Filling Circuit]]
Uses schemas or templates to fill structured data.

---

## **Safety & Alignment Circuits**

### [[Circuits/Safety Pipeline]]
Detects unsafe content, classifies risk, and produces refusal/mitigation.

### [[Circuits/Policy Enforcement Circuit]]
Applies alignment constraints, suppresses disallowed outputs.

---

## **Retrieval & Long-Context Circuits**

### [[Circuits/Factual Retrieval Circuit]]
Retrieves known facts using entity/topic activation and MLP recall.

### [[Circuits/Long-Range Retrieval Circuit]]
Combines global attention with distributed MLP-state propagation.

---

## **Dialogue & Narrative Circuits**

### [[Circuits/Dialogue-Coherence Circuit]]
Maintains persona, tone, and conversational consistency.

### [[Circuits/Narrative-Structure Circuit]]
Maintains plot, timeline, and long-range narrative coherence.

---

# Adding New Circuits

To add a new circuit:

1. Add the link above in the appropriate category.  
2. Create a new page under `Circuits/<Name> Circuit>`.  
3. Document:
   - Early → Middle → Late → Final phases  
   - mechanisms involved  
   - head types  
   - MLP functions  
   - examples  
   - notes

---

## Related pages

- [[Mechanisms]]  
- [[Head Types]]  
- [[Depth Model]]  
- [[Multi-Layer Processing]]
