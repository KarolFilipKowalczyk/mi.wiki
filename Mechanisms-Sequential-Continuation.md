## Summary
**Sequential Continuation** is a mechanism where the model extends a sequence that has an inherent ordering or progression. Unlike Pattern Completion (which extends local token-level patterns), Sequential Continuation relies on detecting a *semantic or structural sequence* and generating its next element.

Examples include:
- continuing numbered lists  
- extending semantic sequences (“Monday, Tuesday, Wednesday…”)  
- completing structured argument steps (“First…, Second…, Third…”)  
- extending ordinal, temporal, or positional patterns  

It is more abstract than simple Pattern Completion but does not yet rely on deep reasoning or long-range dependencies.

## Functional Description
The mechanism activates when the model recognizes that the input represents:
- an ordered structure  
- a semantic category with known progression  
- a template with an expected next step  
- a conceptual or enumerative sequence  

Sequential Continuation emerges from pretraining on ordered text structures:
- lists  
- instructional sequences  
- procedural text  
- academic outlines  
- chronological narratives  

It reflects the model’s ability to infer **structural next-steps** even when the next token is not locally predictable.

## Implementation Signals

### Attention
- attends to earlier elements with semantic roles (not just adjacent tokens)  
- heads may attend across moderate context distances  
- pattern resembles soft-aggregation rather than pure mimicry  
- sometimes supported by shallow reasoning-oriented heads  

### MLPs
- encode ordinal or step-based latent features (“step-ness”, position in process)  
- support semantic clustering of ordered categories  
- create embeddings for sequence positions or stages  

### Depth Profile
Strongest in:
- [[Depth Model/Middle]]  
- supported by [[Depth Model/Late]] when sequence must be integrated with formatting or schema

## Evidence
Sequential Continuation is supported by:
- structured list completion tasks  
- procedural text generation (e.g., step-by-step instructions)  
- semantic sequence completion (months, days, hierarchy levels)  
- ablations showing dependency on mid-depth heads  
- SAE features that represent ordinal or categorical progression  

See validation techniques under:
- [[Multi-Layer Processing]]
- [[Circuits]]

## Associated Head Types
Likely supported by:
- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Algorithmic-Continuation Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Topic-Relevance Head]] (when sequence depends on context)

---

## Associated MLP Types
MLP types that implement or support structural and semantic sequencing:

- [[MLP Types/Task-State MLP]] (encodes step-stage or ordinal state across the sequence)  
- [[MLP Types/Reasoning-Step MLP]] (supports systematic progression in procedural or enumerative text)  
- [[MLP Types/Semantic-Transformation MLP]] (builds semantic relationships between ordered categories)  
- [[MLP Types/Context-Selection MLP]] (selects the relevant semantic sequence when multiple are present)  
- [[MLP Types/Formatting-Structure MLP]] (reinforces list and step-format patterns that accompany ordered sequences)

Together, these MLPs help represent ordinal structure, semantic category progression, and the latent “next-step” state required for Sequential Continuation.

---

## Associated Circuits
Sequential Continuation can be a stage or component of:
- procedural reasoning circuits (Middle → Late)  
- list-formatting circuits  
- instructional-structure circuits  

Though not as rigid as the Induction Circuit, it forms part of multi-layer processing workflows:
- see [[Circuits]]

## Examples

**Simple ordered sequence continuation**
    
    Input:  "One, two, three,"
    Model:  "four,"

**Semantic category sequence**
    
    Input:  "January, February, March,"
    Model:  "April,"

**Instructional or procedural continuation**
    
    Input:
      Step 1: Preheat the oven.
      Step 2: Mix the dry ingredients.
    Model:
      Step 3: Combine wet and dry mixtures.

## Open Questions
- To what extent does Sequential Continuation rely on semantic vs. symbolic pattern knowledge?  
- How does it interact with deeper reasoning mechanisms that produce step-by-step logic?  
- How well does it transfer across languages with different sequencing conventions?
