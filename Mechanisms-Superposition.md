# **Superposition**
*Superposition is the phenomenon where multiple unrelated or partially related features share the same activation dimension, causing representations to overlap. This is a core challenge in mechanistic interpretability and a major reason why Sparse Autoencoders (SAEs) are essential.*

---

## **Summary**
**Superposition** is a representational mechanism in which a model encodes **multiple concepts in the same subspace**, often within the same neuron or activation direction.  
This occurs because the dimensionality of the model's internal activations is insufficient relative to the number of features the model needs to represent simultaneously.

Superposition enables compact, efficient representations — but also obscures the meaning of activations, making the underlying mechanisms difficult to interpret directly.

Transformers rely heavily on superposition:
- MLP neurons represent many unrelated features  
- attention heads read/write from mixed latent directions  
- residual stream vectors combine dozens of overlapping semantics  

Understanding superposition is essential for MI work.

---

## **Functional Description**

Superposition arises because the model must:
- represent **far more features** than the available dimensions  
- encode features **conditionally** depending on context  
- compress diverse information into shared latent spaces  
- maintain multiple concept representations across depth  

A single neuron or activation direction can represent:
- *A when positive*, *B when negative*  
- feature *X in one context*, *feature Y in another*  
- a sparse combination of many weak features  

### **Why this is useful**
- allows models to support thousands of features with limited dimensionality  
- improves parameter efficiency  
- enables distributed representations that generalize well  
- facilitates feature sharing across circuits and tasks  

Superposition is not a flaw — it is a fundamental mechanism of representation in deep networks.

---

## **Implementation Signals**

Superposition emerges in several components:

### **Residual Stream**
- stores many overlapping latent features simultaneously  
- features interact additively, often nonlinearly downstream  
- superposition becomes stronger in deeper layers  

### **MLP Layers**
- neurons fire for multiple unrelated concepts  
- dot products combine meaningfully or destructively  
- highly polysemantic neuron behavior is typical without SAEs  

### **Attention Mechanisms**
- heads read from mixed latent vectors  
- heads output linear combinations of overlapping features  
- certain heads specialize in *disentangling* superposed inputs  

### **Depth**
Superposition increases in:
- **Middle** layers: semantic explosion  
- **Late** layers: safety, tone, persona, formatting intermingle  
- **Final** layers: strong mixing of persona, safety, and formatting features  

See also: [[Depth Model]].

---

## **Evidence**

Superposition is supported by:

### **Feature-level evidence**
- SAEs consistently reveal hundreds of latent directions that replace polysemantic neurons  
- “unmixing” via sparse coding improves interpretability  
- features become monosemantic when superposition is reduced artificially  

### **Behavioral evidence**
- neuron activations correlate with many unrelated concepts  
- ablations affect multiple behaviors simultaneously  
- editing a single neuron or feature changes multiple outputs  

### **Theoretical evidence**
- representational capacity arguments  
- sparse coding theory  
- Anthropic's *Toy Models of Superposition* validates core phenomena  

### **Cross-model evidence**
- present in GPT, LLaMA, Mistral, Claude, Phi, etc.  
- intensity varies with scale, depth, and training objectives  

---

## **Related Mechanisms**

Superposition interacts with:

- [[Mechanisms/Latent Feature Extraction]]  
- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Semantic Transformation]]  
- [[Mechanisms/Abstraction Mapping]]  
- [[Mechanisms/Representation Compression]]  
- [[Mechanisms/Depth-Spanning Coordination]]  
- [[Mechanisms/Feature Construction]]  

SAEs help disentangle these.

---

## **Associated Head Types**

Heads involved in interpreting or resolving superposed representations include:

- [[Head Types/Entity Head]]  
- [[Head Types/Bridging Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Focus Head]]  

These heads frequently read from mixed residual-stream features and help separate or amplify the relevant components.

---

## **Associated Circuits**

Superposition is present in nearly all circuits but is especially critical in:

- [[Circuits/Induction Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Safety Pipeline]]  
- [[Circuits/Reasoning Circuit]]  

Most circuits depend on separating superposed features across depth.

---

## **Behavioral Examples**

### **1. Polysemantic neuron firing**
A single neuron activates for:
- “the Eiffel Tower”  
- “the number 7”  
- “angry tone”  
(Observed in many MLP layers.)

### **2. Feature fusion**
A residual-stream vector encodes:
- entity identity  
- long-range dependency  
- tone modulation  
—all at once.

### **3. Disentangling via SAEs**
A polysemantic neuron splits into several monosemantic SAE features:
- “person name feature”  
- “capital city feature”  
- “apology tone feature”  

### **4. Safety entanglement**
Safety signals and persona tone often overlap in Late → Final layers, requiring SAEs to isolate them.

---

## **Notes**

- Superposition is **not an error state** — it is a fundamental mechanism that allows transformers to represent vast numbers of features compactly.  
- Sparse Autoencoders are currently the strongest tool for understanding and resolving superposition.  
- Many mechanisms (e.g., Semantic Routing, Factual Recall, Safety Classification) depend on reading from mixed latent states.  
- Understanding superposition is essential for model editing, safety analysis, and deep circuit discovery.

---

## **Related Pages**
- [[Methods/Sparse-Autoencoders]]  
- [[Methods/Feature-Analysis]]  
- [[Mechanisms/Latent Feature Extraction]]  
- [[Mechanisms/Representation Compression]]  
- [[Glossary]]  
