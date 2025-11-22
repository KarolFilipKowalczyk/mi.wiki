# Mechanistic Interpretability Wiki

**mi wiki** is a community-driven encyclopedia of **Mechanistic Interpretability (MI)** – how transformer models *actually* implement capabilities like reasoning, memory, safety, and formatting.

Think of it as:

> *“My wiki for Mechanistic Interpretability”*  
> and  
> *“the MI wiki”*  

both at once.

---

## What lives here?

I aim to document, in a reusable and model-agnostic way:

- **Mechanisms** – function-level descriptions of what the model is doing  
  (e.g. induction, factual recall, schema retrieval, safety enforcement)
- **Components** – attention head types, MLP behaviors, circuits, depth patterns
- **Circuits** – multi-layer computations combining many heads + MLPs
- **Methods** – practical workflows for MI research (activation patching, SAEs, causal scrubbing, etc.)
- **Standards & naming** – shared vocabulary for mechanisms, heads, and circuits

This wiki is tightly connected to the **mi-wiki.org** site, where the same content will be rendered as a public encyclopedia.

---

## High-level structure

These sections will gradually fill out as we port content and add new work:

- [[Depth Model]] – Early / Middle / Late / Final layers as functional zones  
- [[Stacks Overview]] – major functional stacks (reasoning, memory, routing, safety, output, etc.)
- [[Mechanisms]] – mechanism-first taxonomy (pattern completion, factual recall, …)
- [[Head Types]] – catalog of attention head types with canonical names
- [[Circuits]] – IOI, induction, safety pipeline, formatting pipeline, and more
- [[Methods]] – how to actually study a model (tools, workflows, best practices)
- [[Spec]] – naming conventions, evidence tiers, and proposal guidelines
- [[Glossary]] – terms, abbreviations, and cross-references

If a link is red or 404s – that just means the page is waiting to be created.

---

## Status

- 🚧 **Early alpha.**  
- Two initial reference documents are being turned into wiki pages:
  - A functional taxonomy of transformer mechanisms  
  - A naming convention for attention heads

Expect a lot of stubs and rough edges at first; structure comes before polish.

---

## How to contribute

I’d love contributions from anyone doing or using MI work:

- Fix or improve explanations
- Add examples from real models
- Document new mechanisms, head types, or circuits
- Add links to papers, repos, and tools
- Propose refinements to the taxonomy

Start with: [[How to Contribute]]

---

## Design principles

- **Mechanism-first.** Name *what* the model is doing, not just *where* it happens.
- **Model-agnostic, evidence-based.** Same concepts should apply across architectures, with links to concrete studies.
- **Composable.** Mechanisms, heads, and circuits should link together cleanly.
- **Beginner-welcoming, expert-usable.** Clear intros on top, technical detail underneath.

Welcome to the mi wiki 💫
