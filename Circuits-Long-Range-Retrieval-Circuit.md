# Long-Range Retrieval Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Long-Range Retrieval Circuit** is the multi-layer computation that retrieves **information located far back in the context window**, often dozens or hundreds of tokens away.  
Unlike the [[Circuits-Factual-Retrieval-Circuit]], which draws on internal memory stored in MLP representations, Long-Range Retrieval extracts **explicit information** from earlier in the prompt.

This circuit supports:
- long-context question answering  
- multi-paragraph reading comprehension  
- multi-turn conversational memory  
- narrative consistency  
- cross-section referencing in documents  

It is the backbone of context-window utilization in LLMs.

---

## High-Level Flow (E → M → L)

### **1. Early Phase — Cue Detection & Query Framing**
Early layers detect that the model is about to reference earlier content.

Heads:
- [[Previous-Token Head\|Head-Types-Previous-Token-Head]]  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]]  
- [[Instruction Head\|Head-Types-Instruction-Head]]  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]]

These heads identify signals like:
- “as mentioned earlier”, “from the section above”, “earlier you said…”  
- question formats that imply retrieval  
- key terms defining what must be found in distant context

MLPs:
- [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] detects retrieval intent  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] builds semantic query features  
- [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]] processes query-specific keywords

---

### **2. Middle Phase — Global Scanning & Contextual Anchoring**
Middle layers perform the core retrieval work.

Heads:
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] scans the entire context  
- [[Long-Range-Dependency Head\|Head-Types-Long-Range-Dependency-Head]] retrieves distant relevant tokens  
- [[Router Head\|Head-Types-Router-Head]] selects which distant spans are relevant

MLPs:
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] scores and prioritizes relevant spans  
- [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] maintains entities across long spans  
- [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] links query semantics to distant content  
- [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] adapts meaning across context distance  
- [[Representation-Compression MLP\|MLP-Types-Representation-Compression-MLP]] compresses far-back context into reactivatable vectors  
- [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] directs the scanning process  

Attribution graphs via CLTs typically show:
*distant-span → anchor-feature → retrieval-pathway → output integration*

---

### **3. Late Phase — Localization & Output Integration**
Late layers bring the retrieved information into the answer.

Heads:
- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] and similar context-mover heads copy or localize distant tokens  
- [[Output-Schema Head\|Head-Types-Output-Schema-Head]] shapes the answer format  
- [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] ensures stylistic alignment

MLPs:
- [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] suppresses distractor spans  
- [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] smooths the retrieved content  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] stabilizes final output  
- [[Cross-Layer Transcoder MLP\|MLP-Types-Cross-Layer-Transcoder]] ensures consistent retrieval-state propagation

The result is the accurate extraction of far-back information and its integration into a coherent response.

---

## Components Involved

### Attention Heads
- [[Head-Types-Previous-Token-Head]]  
- [[Head-Types-Local-Pattern-Head]]  
- [[Head-Types-Instruction-Head]]  
- [[Head-Types-Topic-Relevance-Head]]  
- [[Head-Types-Global-Attention-Head]]  
- [[Head-Types-Long-Range-Dependency-Head]]  
- [[Head-Types-Router-Head]]  
- [[Head-Types-Name-Mover-Head]]  
- [[Head-Types-Fact-Head]]  
- [[Head-Types-Implicit-RAG-Routing-Head]]

### MLP Blocks
MLPs enable:
- semantic anchoring (mapping queries → relevant distant spans)  
- long-range entity tracking  
- suppressing noise from irrelevant earlier sections  
- reactivating compressed long-context summaries  
- gating which segments are retrieved

### Associated MLP Types

**Early**
- [[MLP-Types-Instruction-Cue-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]  
- [[MLP-Types-Lexical-Feature-MLP]]

**Middle**
- [[MLP-Types-Context-Selection-MLP]]  
- [[MLP-Types-Entity-Integration-MLP]]  
- [[MLP-Types-Bridging-Inference-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]  
- [[MLP-Types-Representation-Compression-MLP]]  
- [[MLP-Types-Routing-Control-MLP]]

**Late**
- [[MLP-Types-Relevance-Filtering-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]]

---

## Associated Mechanisms
Long-Range Retrieval relies on:

- [[Mechanisms-Long-Range-Dependency]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Bridging-Inference]]  
- [[Mechanisms-Semantic-Routing]]  
- [[Mechanisms-Sequential-Continuation]]

---

## Implementation Details

### Attention Signatures
- strong long-distance attention spikes from query tokens to earlier paragraphs  
- broad global-attention “scan phase” followed by sharply localized focus  
- repeated linking to earlier entity mentions or definitions  
- reduced diagonal/self-attention patterns in retrieval-focused heads  
- avoidance of irrelevant earlier spans once the correct one is identified

### Residual + MLP Flow
- early residuals encode retrieval intent  
- middle residuals represent candidate spans and semantic anchors  
- late residuals propagate the final retrieved content into output-shaping pathways  

CLTs show clear long-range attribution chains across many layers.

### Multi-Layer Processing
Long-Range Retrieval exemplifies **attention-based scanning + MLP-based semantic anchoring**.  
See: [[Multi-Layer Processing]].

---

## Behavioral Examples

*Retrieving “Warsaw” from paragraph 1 when asked about Alice’s hometown in paragraph 7.*

*Using a definition from “the previous section” when asked to apply it later.*

*Maintaining narrative consistency by recalling an early plot detail.*

*Remembering a user preference (e.g., “My favorite color is blue”) many turns later.*

*Choosing the correct city from several earlier candidates when asked “Which had the largest population?”*

---

## Notes
- Retrieval quality scales with context window size, number of global-attention heads, and model depth.  
- Errors often arise from **semantic routing failures** or **distractor overload**.  
- Interacts heavily with the [[Circuits-Factual-Retrieval-Circuit]] when answers combine retrieved context and internal knowledge.  
- Larger models show more stable and explicit long-range anchor features.

---

## Related Pages
- [[Circuits]]  
- [[Circuits-Factual-Retrieval-Circuit]]  
- [[Circuits-Entity-Tracking-Circuit]]  
- [[Mechanisms-Long-Range-Dependency]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Semantic-Routing]]  
- [[Head-Types-Global-Attention-Head]]  
- [[Head-Types-Long-Range-Dependency-Head]]  
- [[Depth-Model]]
