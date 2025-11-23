Circuits are **multi-layer computations** in which multiple components—attention heads, MLPs, layer norms, and the residual stream—cooperate to implement a higher-level function (e.g., induction, IOI, safety enforcement).

A circuit is not a single head or mechanism, but a **concrete implementation** of one or more mechanisms spread across layers and components.

---

## What is a Circuit?

A **circuit** is a structured pattern of:
- **attention flows** (which tokens attend to which, in which layers)
- **MLP transformations** (which features are created, amplified, or suppressed)
- **residual pathways** (how information accumulates and combines)
- **depth progression** (how the computation evolves across Early → Middle → Late → Final)

Circuits are the bridge between:
- abstract **mechanisms** (what the model is doing), and
- concrete **head types / MLP behaviors** (how it is implemented).

---

## Circuits vs. Mechanisms vs. Components

- **Mechanism** – an abstract functional unit (e.g., Pattern Completion, Factual Recall, Refusal).  
- **Circuit** – a *specific multi-layer realization* of one or more mechanisms in a given model family.  
- **Component** – a single head, MLP, or layer normalization contributing to the circuit.

The same mechanism can appear in:
- multiple circuits (e.g., Pattern Completion in induction and formatting), or  
- multiple models, with slightly different circuits.

---

## Typical Circuit Structure

Most circuits follow a depth-wise pattern:

1. **Early depth** – preprocessing, boundary detection, shallow pattern cues.  
2. **Middle depth** – core computation (reasoning, recall, linking, selection).  
3. **Late depth** – routing, integration, entity movement, formatting.  
4. **Final depth** – safety, policy enforcement, output stabilization.

See also:
- [[Depth Model]]
- [[Multi-Layer Processing]]

---

## Example Circuit Types

These circuits will each have their own subpage:

- [[Circuits/Induction Circuit]]  
  Reproduces in-context patterns like AB…AB by combining previous-token heads, induction heads, and supporting MLPs.

- [[Circuits/IOI Circuit]]  
  The indirect object identification circuit in GPT-2-small, combining duplicate-token heads, S-inhibition heads, name-mover heads, and MLP sharpening.

- [[Circuits/Coreference Circuit]]  
  Uses reference-resolution heads, coreference heads, and MLP features to link pronouns to entities across context.

- [[Circuits/Safety Pipeline]]  
  End-to-end flow from content-detection heads (Early) through policy-enforcement heads (Late) to refusal/redirection heads (Final).

- [[Circuits/Output Formatting Circuit]]  
  Maintains JSON/list/code formats using structural, output-schema, and format-consistency heads across Late and Final layers.

- [[Circuits/Task-Mode Circuit]]  
  Implements task-mode detection and control (summarize, translate, explain, etc.) using instruction and mode-switch heads.

Additional circuits can be added as research progresses.

---

## Circuits and Stacks

Circuits often span multiple stacks:

- A single circuit will typically include heads and mechanisms from:
  - a **primary functional stack** (e.g., Reasoning & Inference, Safety & Policy), and
  - **supporting stacks** (Routing & Context, Output & Quality, Composition & Integration).

The wiki uses:
- mechanism stack pages (e.g., [[Stacks/Reasoning & Inference Mechanisms]])  
- head stack pages (e.g., [[Stacks/Reasoning & Algorithmic Heads]])  

to organize components that participate in circuits.

---

## Multi-Layer Processing

Circuits are the most concrete expression of **multi-layer processing**:

- information is transformed step-by-step across depth,
- different depth zones implement different roles,
- mechanisms are realized through coordinated component activity.

For a deeper discussion, see:
- [[Multi-Layer Processing]]
- [[Stacks/Composition & Integration Mechanisms]]

---

## Related pages

- [[Mechanisms]]  
- [[Head Types]]  
- [[Depth Model]]  
- [[Stacks Overview]]
