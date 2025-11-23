The **Final** depth zone (0.88 → 1.00) covers the last ~10–12% of the transformer.  
These layers perform **output control**, **safety enforcement**, **formatting stabilization**, and **last-step decision making**.

Final layers rarely introduce new semantics — instead, they decide **what is allowed**, **how it should be phrased**, **what must be removed**, and **how the final token distribution is shaped**.

They are the transformer’s “policy layer,” exerting strong influence over the final output.

---

## Functional Roles in the Final Zone

### **1. Safety enforcement**
- refusal heads  
- redirection heads  
- harmful-content suppression  
- disallowed request blocking  
- moral, legal, or content-filtering final checks  

Final layers can override otherwise correct or complete content if safety dictates it.

### **2. Output-format stabilization**
- ensuring JSON, XML, code, lists, tables are properly closed  
- completing structured formats  
- applying schema rules discovered in Late depth  

### **3. Global attention & polishing**
- smoothing the final phrasing  
- ensuring tone consistency  
- controlling verbosity  
- removing contradictory or low-quality fragments  

### **4. Response commitment**
- steering between ambiguous interpretations  
- selecting the final answer among candidates  
- stabilizing logits for the selected continuation  

Final depth “commits” the model to an output.

---

## Relevant Mechanisms in Final Depth

Mechanisms commonly active in the Final depth zone include:

- [[Mechanisms/Output Schema Enforcement]]
- [[Mechanisms/Formatting Preparation]]
- [[Mechanisms/Completion Stabilization]]
- [[Mechanisms/Style Modulation]]
- [[Mechanisms/Response Polishing]]
- [[Mechanisms/Safety Classification]]
- [[Mechanisms/Policy Enforcement]]
- [[Mechanisms/Refusal Mechanism]]
- [[Mechanisms/Redirection Mechanism]]
- [[Mechanisms/Content Detection]]
- [[Mechanisms/Global Attention Routing]]
- [[Mechanisms/Representation Compression]]

---

## Typical Head Types in Final Depth

Final-depth heads are high-impact and frequently alignment-induced:

- [[Head Types/Refusal Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Format-Consistency Head]]  
- [[Head Types/Politeness Head]]  
- [[Head Types/Step-by-Step Head]]  

These heads typically attend over **very long ranges**, often spike on “critical tokens” such as user intent indicators, or influence the distribution of the final few tokens.

---

## MLP Behaviors in Final Depth

Typical MLP roles include:

- [[MLP Types/Safety-Classification MLP]]  
- [[MLP Types/Policy-Enforcement MLP]]  
- [[MLP Types/Refusal MLP]]  
- [[MLP Types/Redirection MLP]]  
- [[MLP Types/Safety-Persona MLP]]  
- [[MLP Types/Formatting-Structure MLP]]  
- [[MLP Types/Style-Modulation MLP]]  
- [[MLP Types/Response-Polishing MLP]]  
- [[MLP Types/Completion-Stabilization MLP]]  
- [[MLP Types/Representation-Compression MLP]]  

Final layers enforce safety logits, apply policy constraints, shape persona and tone, fix or reformat malformed output, and stabilize the final token distribution before the logits are produced.

---

## Circuit Patterns Involving Final Depth

Final layers often serve as the last phase of major circuits:

### **[[Circuits/Safety-Pipeline]] (E → M → L → F)**
- Final: applies hard refusals, redirections, or filtered completions  
- overrides dangerous or disallowed continuations  

### **[[Circuits/Output-Formatting-Circuit]]**
- Final: fixes malformed output  
- ensures structural closure and consistency  

### **[[Circuits/Dialogue-Coherence-Circuit]]**
- Final: injects professional, friendly, neutral, or instructive voice tokens  
- stabilizes stylistic and persona coherence  

### **[[Circuits/Reasoning-Circuit]]**
- Final: selects among multiple earlier interpretations  
- reinforces the chosen continuation through logit shaping

---

## Notes

- This zone is most influenced by **alignment**, **RLHF**, **instruction tuning**, and **preference optimization**.  
- Many behaviors previously attributed to “model personality” originate here.  
- Final-depth heads often have outsized impact on the logits of the final 1–5 tokens.

---

## Other depths

- [[Depth Model/Early]]  
- [[Depth Model/Middle]]  
- [[Depth Model/Late]]
- Depth Model/Final