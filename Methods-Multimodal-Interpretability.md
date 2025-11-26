# Methods: Multimodal Interpretability

Multimodal interpretability extends mechanistic interpretability beyond text-only models to **vision**, **vision–language**, and **video** transformers (ViTs, CLIP, VLMs, etc.). The goal is the same as in language models: recover human-understandable internal mechanisms — circuits, features, and subroutines — but now across *multiple modalities* and cross-modal alignment.

Modern work focuses on:
- Vision Transformers (ViT)
- Contrastive vision–language models like CLIP
- Video transformers
- Emerging multimodal LMMs built on these backbones :contentReference[oaicite:0]{index=0}

---

## Why Multimodal Interpretability Is Different

Compared to language models, multimodal models introduce:

- **Spatial structure**  
  Tokens correspond to patches / regions rather than positions in a sentence.

- **Shared text–image spaces**  
  Contrastive models like CLIP align image and text embeddings, enabling *cross-modal labeling* of internal features. :contentReference[oaicite:1]{index=1}

- **Cross-attention and fusion blocks**  
  Vision and text streams interact via cross-attention and joint embeddings.

- **Multiple failure modes**  
  Typographic attacks, spurious background correlations, dataset shortcuts, and demographic biases show up in vision features. :contentReference[oaicite:2]{index=2}

Interpretability methods must therefore handle:
- 2D structure (spatial patterns, receptive fields, objects)
- Cross-modal semantics (image features that correspond to text concepts)
- Temporal structure (for video transformers) :contentReference[oaicite:3]{index=3}

---

## Core Method Families

### 1. Activation & Attention Visualization

Standard tools adapted to images and video:

- **Attention maps**  
  Visualize which patches each head focuses on; useful for finding edge detectors, text-detector heads, object-localizing heads, etc. :contentReference[oaicite:4]{index=4}

- **Token activation maps**  
  For ViTs and VLMs, visualize the activation of a specific feature or neuron across the spatial grid. Some recent work proposes “token activation maps” tailored to multimodal LLMs. :contentReference[oaicite:5]{index=5}

- **Saliency / attribution methods**  
  Gradient-based maps, perturbation-based methods (e.g. PixelSHAP), or occlusion to see which pixels / patches drive predictions. :contentReference[oaicite:6]{index=6}

Example: *Visualizing a CLIP head that attends specifically to text regions in the image (e.g. typographic attacks)*.

---

### 2. Sparse Feature Discovery (SAEs, Crosscoders, Transcoders)

Sparse Autoencoders (SAEs), crosscoders, and transcoders are applied to **vision and CLIP models** to discover monosemantic features:

- SAEs on CLIP reveal features for *object categories, textures, specific backgrounds, or demographics* and can be used to steer behavior by suppressing or boosting features. :contentReference[oaicite:7]{index=7}

- SAEs on ViTs find interpretable features like *edge detectors, pose features, or high-level concepts*; interpretability can be validated with feature visualization. :contentReference[oaicite:8]{index=8}

- Multimodal toolkits like Prisma support **SAEs, transcoders, and crosscoders** for many vision/video models, making vision feature discovery systematic rather than ad-hoc. :contentReference[oaicite:9]{index=9}

These tools mirror the language side but must account for:
- Spatial locality
- Objectness
- Multiple active features per image (often more than in text)

---

### 3. Exploiting Shared Text–Image Spaces (CLIP-style Models)

A uniquely multimodal technique is to use the *text encoder* to interpret vision features: :contentReference[oaicite:10]{index=10}

- For contrastive models (e.g. CLIP), image and text embeddings share a space.  
- You can *probe image features* by aligning them with text embeddings:
  - Find which text prompts best match a given image feature.
  - Use the text encoder as a labeling oracle for vision features.
  - Automatically describe an attention head; e.g. *“blue sky regions”*, *“cat faces”*, *“stop signs”*.

This enables:
- Semi-automatic labeling of features and heads
- Discovering bias; e.g. a feature that activates on *police uniforms* or *religious symbols*
- Connecting vision features to language-side circuits

Tools like CLIP-InterpreT and related CLIP interpretability projects show that individual heads and layers in CLIP specialize for *colors, locations, objects, animals, or backgrounds*. :contentReference[oaicite:11]{index=11}

---

### 4. Circuit Analysis & Tooling (Prisma and Similar Libraries)

Libraries like **Prisma** generalize transformer-circuits-style analysis to vision and video models: :contentReference[oaicite:12]{index=12}

They provide:

- Activation caching across layers and spatial positions  
- Tools for ablation and patching in ViTs  
- SAE / transcoder / crosscoder training pipelines  
- Visualization utilities for features and heads  
- Support for dozens of pretrained ViTs, CLIP variants, and video transformers

This enables:
- Adapting **Circuit Tracing** and **Crosscoders** to image/video backbones
- Feature-level ablation; e.g. *removing “typographic attack” features improves robustness* :contentReference[oaicite:13]{index=13}
- Mapping circuits responsible for:
  - Object recognition
  - Shortcut reliance (e.g., backgrounds or watermarks)
  - Safety- or policy-related filters in vision encoders

---

### 5. Head-level Mechanistic Interpretability in ViTs

Some work explicitly applies head-level mechanistic analysis to ViTs:

- Ablate individual heads and measure performance drop on specific tasks.  
- Characterize which heads attend to *relevant vs. irrelevant regions* (e.g. spectrogram signal vs. axis labels). :contentReference[oaicite:14]{index=14}

Findings show:
- Early heads: low-level features (edges, text regions, corners).  
- Middle layers: monosemantic, task-relevant heads (e.g. focusing only on chirp regions).  
- Later layers: global integration and decision-making.

This parallels the Early/Middle/Late/Final depth patterns in language models.

---

## Typical Workflows

### Workflow A — Interpreting Vision Features

1. *Choose a model and dataset*  
   Example: ViT or CLIP on ImageNet-like data.

2. *Collect activations* at several layers for many images.

3. *Train SAEs or crosscoders* on the residual stream or patch embeddings.

4. *Rank features* by activation or mutual information with labels.

5. *Visualize top images* and attention maps for a feature.

6. *Use text prompts* (e.g. CLIP text encoder) to generate candidate labels.

7. *Confirm semantics* via counterfactuals (e.g. paste object into new backgrounds).

Example: *A feature that fires on “land vs water backgrounds” can be tested by swapping backgrounds and checking activation changes.* :contentReference[oaicite:15]{index=15}

---

### Workflow B — Analyzing a CLIP Safety / Robustness Circuit

1. *Pick a behavior*: e.g. typographic attacks or adversarial text overlays.

2. *Find SAE features* that strongly distinguish robust vs. attacked inputs.

3. *Patch or ablate* these features to see if robustness improves.

4. *Trace where these features live in depth* (early vs. middle vs. late layers).

5. *Use circuit tracing / attribution graphs* to understand how features influence logits.

Example: *Suppressing CLIP features that respond strongly to overlaid text reduces typographic attack success while preserving normal performance.* :contentReference[oaicite:16]{index=16}

---

### Workflow C — Multimodal Cross-Attention Circuits (Text–Image)

1. *Choose a multimodal model* with cross-attention (e.g., vision–text LMM).

2. *Identify a target behavior*: e.g. captioning bias or hallucinated objects.

3. *Inspect cross-attention maps* to see how text queries attend to image patches.

4. *Train SAEs / crosscoders* separately on vision and text streams.

5. *Use shared embedding tricks* (CLIP-style) to align vision features with text descriptors.

6. *Perform causal tests*:
   - Patch vision features while holding text fixed.
   - Swap text descriptions for same images.
   - Patch cross-attention patterns.

7. *Construct a multimodal circuit sketch*: which vision features, heads, and cross-attention blocks are responsible.

---

## Challenges & Open Problems

Recent surveys and position papers highlight open problems for multimodal interpretability: :contentReference[oaicite:17]{index=17}

- **Feature polysemanticity**  
  Vision features often encode multiple visual concepts (e.g. “cat + grass”) more than language counterparts.

- **Labeling at scale**  
  Even with shared text–image spaces, automatic labeling can be noisy and biased.

- **Temporal structure**  
  Video models add another dimension (time) and new circuit motifs (motion, persistence, temporal binding).

- **Modality-specific vs shared circuits**  
  It is unclear which circuits are shared between language and vision, and which remain modality-specific.

- **Safety & alignment in multimodal models**  
  Multimodal systems can fail in ways that purely textual models cannot (e.g. misinterpreting diagrams, symbols, or photos), making mechanistic multimodal safety an active research area.

---

## When to Use Multimodal Methods

Use the methods on this page when:

- You analyze **ViTs, CLIP, or multimodal LMMs** rather than text-only models.  
- Your questions involve **images, video, or text–image interactions**.  
- You care about **robustness to visual attacks**, shortcut learning, or demographic bias in visual features.  
- You want to **transfer language-side methods** (SAEs, crosscoders, circuit tracing) into the vision domain with appropriate adaptations.

---

## Related Pages

- [[Methods-Circuit-Tracing]]  
- [[Methods-Crosscoders]]  
- [[Methods-Sparse-Autoencoders]]  
- [[Methods-Activation-Patching]]  
- [[Methods-Benchmarks-and-Evaluation]]  
- [[Head-Types]] (for adapting head taxonomies to ViTs and CLIP)  
- [[Mechanisms]] (e.g. Content Detection, Semantic Routing, Safety Classification in multimodal models)
