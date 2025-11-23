# FAQ – Frequently Asked Questions

This page answers common questions about how to use the MI Wiki, understand its structure, and navigate mechanistic interpretability concepts, circuits, and methods.

---

## **1. What is Mechanistic Interpretability (MI)?**
Mechanistic Interpretability is the field of research focused on **reverse-engineering neural networks**, especially transformers, in order to understand *how* they compute their outputs.  

---

## **2. How is this wiki structured?**
The wiki is divided into several major categories:

- [[Mechanisms]] – building blocks of model behavior  
- [[Circuits]] – multi-component computational pathways  
- [[Head Types]] – taxonomy of attention head behaviors  
- [[Depth Model]] – Early / Middle / Late / Final layer roles  
- [[Methods]] – tools and experimental techniques  
- [[Glossary]] – definitions of terms  

---

## **3. What is a “mechanism” vs. a “circuit”?**
**Mechanism**  
A mechanism is a *local computational pattern*, such as:  
- [[Mechanisms/Semantic-Transformation]]  
- [[Mechanisms/Representation-Compression]]  
- [[Mechanisms/Feature-Construction]]  
- [[Mechanisms/Superposition]]  

**Circuit**  
A circuit is a *multi-layer causal structure*, built from multiple mechanisms. Examples:
- [[Circuits/Induction-Circuit]]  
- [[Circuits/Factual-Retrieval-Circuit]]  
- [[Circuits/IOI-Circuit]]  
- [[Circuits/Dialogue-Coherence-Circuit]]

---

## **4. How do attention heads fit into this?**
Attention heads are categorized into functional head types (see: [[Head Types]]).

Examples:  
- [[Head Types/Name-Mover-Head]]  
- [[Head Types/Duplicate-Token-Head]]  
- [[Head Types/Focus-Head]]  
- [[Head Types/Router-Head]]  

They participate in circuits such as:  
- [[Circuits/Induction-Circuit]]  
- [[Circuits/Reasoning-Circuit]]  
- [[Circuits/Safety-Pipeline]]

---

## **5. What is superposition and why does it matter?**
Superposition is when **multiple features share the same activation dimension**.  
It causes overlapping representations and motivates Sparse Autoencoders (SAEs).

See:  
- [[Mechanisms/Superposition]]  
- [[Methods/Sparse-Autoencoders]]  
- [[Glossary#superposition]]

---

## **6. What are Sparse Autoencoders (SAEs) used for?**
SAEs help uncover latent features and decompose mixed activations.

Relevant pages:
- [[Methods/Sparse-Autoencoders]]  
- [[Methods/Feature-Analysis]]  
- [[Mechanisms/Superposition]]  
- [[Glossary#sparse-autoencoder-sae]]

---

## **7. How do I study a circuit in this wiki?**
Most circuit pages follow a structured template:

See any circuit, e.g.:  
- [[Circuits/Induction-Circuit]]  
- [[Circuits/Factual-Retrieval-Circuit]]  
- [[Circuits/Reasoning-Circuit]]  

Recommended workflow:  
1. Read Summary  
2. Explore Mechanisms (linked inside the page)  
3. Check Validation section  
4. Explore Related Head Types

---

## **8. How do I run experiments like patching or ablation?**
Use the methodological guides:

- [[Methods/Activation-Patching]]  
- [[Methods/Ablation]]  
- [[Methods/Experimental-Design]]  
- [[Methods/Tools]]  
- [[Methods/Sparse-Autoencoders]]  

These explain:
- clean–corrupt experiments  
- intervention design  
- component isolation  
- feature-level analysis

---

## **9. What is the Depth Model and why does it matter?**
The depth model defines four zones of computation inside transformers:

See:  
- [[Depth Model]]
- [[Depth Model/Early]]  
- [[Depth Model/Middle]]  
- [[Depth Model/Late]]  
- [[Depth Model/Final]]  

Depth strongly predicts which mechanisms appear where.

---

## **10. Why do the wiki pages mention “validation” or “evidence”?**
Mechanistic interpretability requires **causal** evidence.

Relevant methods:  
- [[Methods/Activation-Patching]]  
- [[Methods/Ablation]]  
- [[Methods/Sparse-Autoencoders]]  
- [[Methods/Feature-Analysis]]

Look for the **Validation** section on every circuit page:  
e.g. [[Circuits/Induction-Circuit#validation]]

---

## **11. How do I know which method to use for my analysis?**
See the matrix in [[Methods]].

Quick guide:
- *Where does X happen?* → [[Methods/Activation-Patching]]  
- *Is X necessary?* → [[Methods/Ablation]]  
- *What features exist?* → [[Methods/Sparse-Autoencoders]]  
- *Which logits come from where?* → [[Methods/Logit-Lens]]  
- *What is the causal pathway?* → [[Methods/Experimental-Design]]

---

## **12. Can I contribute or propose new pages?**
Yes — see:
- [[About]]  
- [[Changelog]]  
- [[Roadmap]]

Contributions welcome:
- new circuits  
- new mechanisms  
- expanded validation  
- glossary entries  
- tutorials  

---

## **13. Where should I start if I’m new?**
Recommended onboarding path:

1. [[Glossary]]  
2. [[Depth Model]]  
3. [[Mechanisms/Superposition]]  
4. [[Mechanisms/Induction]]  
5. [[Circuits/Induction-Circuit]]  
6. [[Methods/Activation-Patching]]  
7. [[Methods/Sparse-Autoencoders]]

---

## **14. I found a mistake—what should I do?**
Use:
- [[Roadmap]]  
- issue tracker (if GitHub-integrated)  
- or PR workflow  

Provide:
- affected page name  
- description of issue  
- suggested fix  

---

## **15. Where can I learn more?**
See:
- [[Glossary]]  
- [[Methods]]  
- [[Mechanisms]]  
- [[Circuits]]  
- [[Head Types]]  

Most pages also list **Related Pages** at the bottom.

---

If your question isn’t listed here, feel free to open an issue or request new FAQ entries!
