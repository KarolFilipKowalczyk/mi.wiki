The **Late** depth zone (0.52 → 0.88) spans the final semantic-integration region of a transformer.  
This is where the model **selects, filters, routes, and structures** the representations created in Middle depth.

Late layers consolidate information, move entities into output-relevant positions, enforce formatting expectations, apply safety steering, and resolve final ambiguities.

They do not generate new semantic knowledge — they reorganize and prioritize what Middle depth produced.

---

## Functional Roles in the Late Zone

### **1. Semantic integration & routing**
- selecting which concepts matter for the output  
- discarding irrelevant or harmful context  
- routing information to the correct output pathways  

### **2. Entity movement & answer assembly**
- name-mover behaviors  
- entity-copy or content-copy heads  
- final consolidation of answers retrieved earlier  

### **3. Safety steering (non-final)**
- warning or risk amplification signals  
- detecting unsafe transformation modes  
- soft intervention before Final refusal heads  

### **4. Output structuring**
- JSON, XML, markdown, list, code structure heads  
- sectioning and hierarchical formatting cues  
- completion scaffolding  

### **5. Persona & stylistic shaping**
- narrative tone  
- politeness  
- explanation depth  
- pedagogical vs. casual voice  

Late layers decide *how* the model will say it.

---

## Relevant Mechanisms in Late Depth

Mechanisms commonly active in the Late depth zone include:

- [[Mechanisms/Semantic Transformation]]
- [[Mechanisms/Abstraction Mapping]]
- [[Mechanisms/Representation Compression]]
- [[Mechanisms/Latent Feature Extraction]]
- [[Mechanisms/Context Selection]]
- [[Mechanisms/Relevance Filtering]]
- [[Mechanisms/Semantic Routing]]
- [[Mechanisms/Global Attention Routing]]
- [[Mechanisms/Response Polishing]]
- [[Mechanisms/Style Modulation]]
- [[Mechanisms/Formatting Preparation]]
- [[Mechanisms/Output Schema Enforcement]]
- [[Mechanisms/Completion Stabilization]]
- [[Mechanisms/Content Detection]]
- [[Mechanisms/Safety Classification]]
- [[Mechanisms/Policy Enforcement]]
- [[Mechanisms/Redirection Mechanism]]

---

## Typical Head Types in Late Depth

Late depth contains several canonical and well-studied head types:

- [[Head Types/Name-Mover Head]]  
- [[Head Types/S-Inhibition Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Output-Schema Head]]  
- [[Head Types/Sectioning Head]]  
- [[Head Types/Format-Consistency Head]]  
- [[Head Types/Persona Head]]  
- [[Head Types/Explanation Head]]  

These heads often attend widely across the context and strongly influence the model’s final response style and content.

---

## MLP Behaviors in Late Depth

Typical MLP roles include:

- [[MLP Types/Semantic-Transformation MLP]]  
- [[MLP Types/Abstraction-Mapping MLP]]  
- [[MLP Types/Relevance-Filtering MLP]]  
- [[MLP Types/Routing-Control MLP]]  
- [[MLP Types/Context-Selection MLP]]  
- [[MLP Types/Topic-Mode MLP]]  
- [[MLP Types/Style-Modulation MLP]]  
- [[MLP Types/Response-Polishing MLP]]  
- [[MLP Types/Formatting-Structure MLP]]  
- [[MLP Types/Completion-Stabilization MLP]]  

Late layers refine semantics, determine relevance and mode, shape tone or persona, and prepare the representation for final safety and formatting mechanisms.

---

## Circuit Patterns Involving Late Depth

Late layers commonly form the **final routing and assembly** stages of important circuits:

### **[[Circuits/Induction-Circuit]] (E → M → L)**
- Late: moves the predicted entity into final output channels  
- performs token copying or transformation  

### **[[Circuits/IOI-Circuit]]**
- Late: name-mover heads execute the final answer substitution  
- resolves “who did what” ambiguity  

### **[[Circuits/Safety-Pipeline]] (E → M → L → F)**
- Late: modulates risk, adjusts tone, warns the model  
- hands off to Final refusal/redirection mechanisms  

### **[[Circuits/Output-Formatting-Circuit]]**
- Late: ensures JSON/list/code structure is maintained  
- coordinates multi-head formatting alignment  

### **[[Circuits/Dialogue-Coherence-Circuit]]**
- Late: adjusts voice, persona, and discourse flow  
- maintains stylistic alignment with intent (“helpful”, “teacher”, “formal”)

---

## Notes

- Late layers vary more across families than Early/Middle, especially after alignment.  
- They strongly reflect RLHF, SFT, preference tuning, and model “personality.”  
- Many stylistic or safety-related behaviors are concentrated here.  

---

## Other depths

- [[Depth Model/Early]]  
- [[Depth Model/Middle]]  
- Depth Model/Late
- [[Depth Model/Final]]
