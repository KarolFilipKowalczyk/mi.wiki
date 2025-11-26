Multimodal interpretability extends mechanistic interpretability beyond text-only models to **vision**, **vision–language**, and **video** transformers (ViTs, CLIP, VLMs, etc.). The goal is the same as in language models: recover human-understandable internal mechanisms — circuits, features, and subroutines — but now across *multiple modalities* and cross-modal alignment.

Modern work focuses on:
- Vision Transformers (ViT)
- Contrastive vision–language models like CLIP
- Video transformers
- Emerging multimodal LMMs built on these backbones

---

## Why Multimodal Interpretability Is Different

Compared to language models, multimodal models introduce:

- **Spatial structure**  
  Tokens correspond to patches / regions rather than positions in a sentence.

- **Shared text–image spaces**  
  Contrastive models like CLIP align image and text embeddings, enabling *cross-modal labeling* of internal features.

- **Cross-attention and fusion blocks**  
  Vision and text streams interact via cross-attention and joint embeddings.

- **Multiple failure modes**  
  Typographic attacks, spurious background correlations, dataset shortcuts, and demographic biases show up in vision features.

Interpretability methods must therefore handle:
- 2D structure (spatial patterns, receptive fields, objects)
- Cross-modal semantics (image features that correspond to text concepts)
- Temporal structure (for video transformers)

---

## Core Method Families

### 1. Activation & Attention Visualization

Standard tools adapted to images and video:

- **Attention maps**  
  Visualize which patches each head focuses on; useful for finding edge detectors, text-detector heads, object-localizing heads, etc.

- **Token activation maps**  
  For ViTs and VLMs, visualize the activation of a specific feature or neuron across the spatial grid.

- **Saliency / attribution methods**  
  Gradient-based maps, perturbation-based methods (e.g. PixelSHAP), or occlusion to see which pixels / patches drive predictions.

Example: *Visualizing a CLIP head that attends specifically to text regions in the image (e.g. typographic attacks)*.

---

### 2. Sparse Feature Discovery (SAEs, Crosscoders, Transcoders)

Sparse Autoencoders (SAEs), crosscoders, and transcoders are applied to **vision and CLIP models** to discover monosemantic features:

- SAEs on CLIP reveal features for *object categories, textures, specific backgrounds, or demographics* and can be used to steer behavior by suppressing or boosting features.

- SAEs on ViTs find interpretable features like *edge detectors, pose features, or high-level concepts*; interpretability can be validated with feature visualization.

- Multimodal toolkits like Prisma support **SAEs, transcoders, and crosscoders** for many vision/video models, making vision feature discovery systematic rather than ad-hoc.

These tools mirror the language side but must account for:
- Spatial locality  
- Objectness  
- Multiple active features per image (often more than in text)

---

### 3. Exploiting Shared Text–Image Spaces (CLIP-style Models)

A uniquely multimodal technique is to use the *text encoder* to interpret vision features:

- For contrastive models (e.g. CLIP), image and text embeddings share a space.  
- You can *probe image features* by aligning them with text embeddings:
  - Find which text prompts best match a given image feature.
  - Use the text encoder as a labeling oracle for vision features.
  - Automatically describe an attention head; e.g. *“blue sky regions”*, *“cat faces”*, *“stop signs”*.

This enables:
- Semi-automatic labeling of features and heads  
- Discovering bias; e.g. a feature that activates on *police uniforms* or *religious symbols*  
- Connecting vision features to language-side circuits

Tools inspired by this approach show that individual heads and layers in CLIP specialize for distinct visual concepts such as colors, objects, textures, or backgrounds.

---

### 4. Circuit Analysis & Tooling (Prisma and Similar Libraries)

Libraries like **Prisma** generalize transformer-circuits-style analysis to vision and video models.

They provide:

- Activation caching across layers and spatial positions  
- Tools for ablation and patching in ViTs  
- SAE / transcoder / crosscoder training pipelines  
- Visualization utilities for features and heads  
- Support for ViTs, CLIP variants, and video transformers

This enables:
- Adapting **Circuit Tracing** and **Crosscoders** to image/video backbones  
- Feature-level ablation (e.g. removing typographic-attack features improves robustness)  
- Mapping circuits responsible for:
  - Object recognition  
  - Shortcut reliance (e.g., backgrounds or watermarks)  
  - Safety-related filtering in vision encoders

---

### 5. Head-level Mechanistic Interpretability in ViTs

Some work applies head-level mechanistic analysis to ViTs:

- Ablate individual heads and measure performance drop on specific tasks.  
- Characterize which heads attend to *relevant vs. irrelevant regions* (e.g. spectrogram signal vs. axis labels).

Findings show:
- Early heads: low-level features (edges, corners, text regions)  
- Middle layers: monosemantic, task-relevant heads  
- Late layers: global integration and decision-making

This mirrors the Early → Middle → Late → Final depth pattern known from language models.

---

## Typical Workflows

### Workflow A — Interpreting Vision Features

1. *Choose a model and dataset* (e.g. ViT or CLIP on ImageNet-like data).  
2. *Collect activations* at several layers for many images.  
3. *Train SAEs or crosscoders* on patch embeddings or the residual stream.  
4. *Rank features* by activation or mutual information with labels.  
5. *Visualize top images* and attention maps for a feature.  
6. *Use text prompts* to propose candidate labels.  
7. *Validate semantics* via counterfactuals (e.g. swapping backgrounds).

Example: *A feature that responds to “land vs water backgrounds” can be validated by replacing backgrounds and observing activation changes.*

---

### Workflow B — Analyzing a CLIP Safety / Robustness Circuit

1. *Pick a target behavior*: e.g. typographic attacks.  
2. *Identify SAE or crosscoder features* that distinguish robust vs. attacked inputs.  
3. *Patch or ablate* these features to test causal influence.  
4. *Trace feature activation across depth*.  
5. *Use circuit tracing* to understand how visual features affect final logits.

Example: *Suppressing CLIP features responsive to overlaid text typically reduces vulnerability to typographic attacks.*

---

### Workflow C — Multimodal Cross-Attention Circuits (Text–Image)

1. *Choose a multimodal model* with cross-attention.  
2. *Identify a phenomenon*: e.g. hallucinated objects in image captioning.  
3. *Inspect cross-attention maps* to see how text queries attend to patches.  
4. *Train SAEs or crosscoders* for both modalities.  
5. *Leverage shared embeddings* to align image features with text descriptors.  
6. *Perform causal tests* (feature patching, swap tests, cross-attention edits).  
7. *Construct a multimodal circuit diagram* highlighting key components.

---

## Challenges & Open Problems

- **Feature polysemanticity**  
  Vision features often encode multiple concepts simultaneously.  

- **Labeling at scale**  
  Automatic feature labeling is imperfect and can inherit dataset biases.  

- **Temporal structure**  
  Video transformers introduce new temporal circuits (motion detection, persistence).  

- **Modality-specific vs shared circuits**  
  Unclear which circuits generalize across modalities and which are domain-specific.  

- **Safety and alignment**  
  Vision and multimodal models fail in ways language-only models cannot.

---

## When to Use Multimodal Methods

Use multimodal interpretability methods when:

- You work with **ViTs, CLIP, or multimodal LMMs**  
- Questions involve **image–text interactions**  
- You study **visual robustness**, shortcut learning, or bias  
- You want to transfer **SAEs, crosscoders, circuit tracing** into the vision domain  

---

## Related Pages

- [[Methods-Circuit-Tracing]]  
- [[Methods-Crosscoders]]  
- [[Methods-Sparse-Autoencoders]]  
- [[Methods-Activation-Patching]]  
- [[Methods-Benchmarks-and-Evaluation]]  
- [[Head-Types]]  
- [[Mechanisms]]
