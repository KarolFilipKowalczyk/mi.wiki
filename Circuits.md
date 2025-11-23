# Circuits

Circuits are **multi-layer computations** in which many components—attention heads, MLPs, layer norms, and the residual stream—cooperate to implement a higher-level function (e.g., induction, IOI, safety enforcement).

A circuit is not a single head or mechanism. It is a **concrete implementation** of one or more mechanisms, realized through coordinated activity across depth.

See also:  
- [[Mechanisms]]  
- [[Head Types]]
- [[MLP Types]]
- [[Multi-Layer Processing]]  
- [[Depth Model]]

---

## What is a Circuit?

A **circuit** is a structured pattern of:

- **attention flows** — which tokens attend to which, and when  
- **MLP transformations** — what features are created, amplified, or erased  
- **residual pathways** — how information accumulates and is mixed  
- **depth progression** — how computation is staged Early → Middle → Late → Final

Circuits bridge:

- **Mechanisms** (functional behaviors)  
- **Components** (the heads and MLPs performing the work)

A mechanism may appear in many circuits; a given circuit usually contains multiple mechanisms.

---

## How to Read a Circuit

Every circuit page follows four aspects:

1. **Early layers** — lexical cues, formatting markers, entity and task detection  
2. **Middle layers** — core reasoning, retrieval, disambiguation, composition  
3. **Late layers** — routing, persona/tone, entity movement, formatting  
4. **Final layers** — quality control, refusal/safety, stabilization

This mirrors the standard transformer depth model.

---

## Circuits vs. Mechanisms vs. Components

- **Mechanism** — abstract pattern of behavior (Induction, Coreference, Factual Recall).  
- **Circuit** — multi-layer *realization* of one or more mechanisms.  
- **Component** — a specific head or MLP participating in the circuit.

A mechanism is *what* the model does.  
A circuit is *how* it does it.  
A component is *what executes it*.

---

## How Circuits Are Discovered

Circuits are identified using methods such as:

- **attention visualization** (q-k similarity patterns)  
- **activation patching**  
- **feature-level SAE analysis**  
- **logit lens + residual stream tracing**  
- **linear probing**  
- **distributed ablations (drop-head / drop-MLP)**  
- **causal scrubbing**

Knowing these tools helps interpret the pages in this section.

---

# Circuit Index

All circuits currently defined in the wiki.

---

## **Core Algorithmic Circuits**

### [[Circuits/Induction Circuit]]
Implements **A B … A → B** pattern continuation.

### [[Circuits/IOI Circuit]]
Indirect Object Identification: selects the correct referent in role-structured pairs.

---

## **Entity & Semantic Interpretation Circuits**

### [[Circuits/Coreference Circuit]]
Resolves pronouns and references.

### [[Circuits/Entity Tracking Circuit]]
Maintains long-range entity state.

### [[Circuits/Semantic Disambiguation Circuit]]
Resolves meaning under ambiguity.

---

## **Reasoning & Inference Circuits**

### [[Circuits/Reasoning Circuit]]
General multi-step reasoning across depth.

### [[Circuits/Chain-of-Thought Circuit]]
Long-form reasoning scaffolded across layers.

---

## **Task & Mode Control Circuits**

### [[Circuits/Task-Mode Circuit]]
Detects the intended user task and activates the corresponding reasoning path.

### [[Circuits/Instruction-Following Circuit]]
Activates pathways responsive to directives and role markers.

---

## **Formatting & Structure Circuits**

### [[Circuits/Output Formatting Circuit]]
Maintains valid JSON, lists, code blocks, and other schemas.

### [[Circuits/Structural Alignment Circuit]]
Enforces multi-line structural parallelism.

### [[Circuits/Template-Filling Circuit]]
Fills structured templates with contextual data.

---

## **Safety & Alignment Circuits**

### [[Circuits/Safety Pipeline]]
Detects unsafe content, classifies risk, and generates mitigation/refusal.

### [[Circuits/Policy Enforcement Circuit]]
Applies alignment constraints and suppresses disallowed output.

---

## **Retrieval & Long-Context Circuits**

### [[Circuits/Factual Retrieval Circuit]]
Retrieves facts from latent semantic memory.

### [[Circuits/Long-Range Retrieval Circuit]]
Uses global attention + mid-layer state propagation.

---

## **Dialogue & Narrative Circuits**

### [[Circuits/Dialogue-Coherence Circuit]]
Maintains persona, tone, and multi-turn continuity.

### [[Circuits/Narrative-Structure Circuit]]
Maintains plot integrity, timeline, and narrative coherence.

---

# Adding New Circuits

To add a new circuit:

1. Add the link in the relevant category above.  
2. Create the page at `Circuits/<Name> Circuit`.  
3. Describe:  
   - Early → Middle → Late → Final stages  
   - mechanisms involved  
   - head types  
   - MLP roles  
   - attention signatures  
   - examples  
   - notes or limitations

---

## Notes

- Circuits are **not universal**: different model families implement similar mechanisms with different circuits.  
- Circuit boundaries are fuzzy; they represent *typical patterns*, not absolute structures.

---

## Related pages

- [[Mechanisms]]  
- [[Head Types]]
- [[MLP Types]]
- [[Depth Model]]  
- [[Multi-Layer Processing]]