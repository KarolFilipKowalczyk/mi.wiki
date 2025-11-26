## Canonical Name
**Lexical-Feature Multi-Layer Perceptron (MLP)**  
(also: *token-feature MLP*, *surface-form MLP*, *lexical-category MLP*)

---

## Summary
The **Lexical-Feature** MLP sharpens raw token embeddings into disentangled lexical dimensions such as casing, punctuation, numerics, and symbol classes.  
It operates in the earliest layers to provide a clean, reusable surface-feature basis that downstream pattern, instruction, structural, and safety mechanisms can reliably build on.  
Its defining role is to create stable lexical feature channels that are shared across multiple stacks rather than encoding task-specific semantics.

---

## Functional Description
- Detects and amplifies lexical regularities already present in the embedding space:
  - digits vs letters vs whitespace  
  - punctuation categories (commas, periods, brackets, quotes, list markers)  
  - casing (upper / lower / title) and simple morphology  
- Produces token-category features that act like soft type tags:
  - word-like vs delimiter vs number vs special/control token  
- Smooths noisy embedding directions into saturated, reusable feature axes:
  - pushes clearly digit-like tokens toward a *digit* direction  
  - pushes obviously boundary-like tokens toward a *delimiter* direction  
- Provides a shared lexical scaffold for:
  - [[Mechanisms/Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]]  
  - early structural formatting (e.g. list bullets, markdown markers)  
  - shallow safety and content filters keyed on lexical cues (e.g. all-caps slurs, repeated punctuation)  

---

## Typical Depth Range
- Mostly active in **Early** depth regions  
  (see [[Depth Model/Early]]; some weak variants may extend into [[Depth Model/Middle]]).  
- Typically lives in the first 5–15% of layers, where token identity and local structure are still close to the embedding space but already benefit from nonlinear sharpening.  
- Forms the lexical front-end of circuits that later hand off to semantic builders (e.g. [[MLP Types/Feature-Construction MLP]]) and control- or safety-focused MLPs.

---

## Input Features
The Lexical-Feature MLP primarily consumes:

- Raw **token embeddings**:
  - tokenizer-level identity (subwords, bytes, special tokens)  
  - implicit character-level patterns (digits, uppercase letters, punctuation)  
- Very shallow **early-layer transformations**, including:
  - weak pattern cues from [[Head Types/Previous-Token Head\|Head-Types-Previous-Token-Head]]  
  - local neighborhood signals from [[Head Types/Local-Pattern Head\|Head-Types-Local-Pattern-Head]]  
  - delimiter attention from [[Head Types/Delimiter Head\|Head-Types-Delimiter-Head]]  
- Low-level positional and formatting hints:
  - beginnings and ends of sequences, line breaks, markdown prefix characters  
  - simple repetition or alternation patterns (e.g. *: - : -*)

These inputs are still mostly *surface-level*, with little explicit semantics; the Lexical-Feature MLP’s job is to make those surface cues crisp and separable.

---

## Output Features
The Lexical-Feature MLP produces:

- **Token-type channels**  
  - continuous features that distinguish:
    - alphabetic vs numeric  
    - delimiter vs content word  
    - whitespace / indentation vs visible characters  
- **Lexical subcategory detectors**
  - specialized directions for:
    - bracket-like symbols (parentheses, braces, brackets)  
    - quotation marks and code string delimiters  
    - list bullets, markdown markers, heading markers  
- **Intensity / emphasis indicators**
  - signals for all-caps tokens, repeated punctuation, or elongated spellings  
- **Feature hooks for downstream mechanisms**
  - compact interfaces that [[MLP Types/Feature-Construction MLP]] and [[MLP Types/Latent-Feature MLP]] can use to build semantic features  
  - boundary-like lexical channels that [[MLP Types/Delimiter-Normalization MLP]] and [[MLP Types/Formatting-Structure MLP]] can refine into structural templates  
  - lexical risk indicators that [[MLP Types/Shallow-Safety MLP]] and [[MLP Types/Safety-Persona MLP]] can read for safety decisions  

The outputs are intentionally low-dimensional and broadly reusable, so many different mechanisms and stacks can depend on the same lexical scaffolding.

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Previous-Token Head\|Head-Types-Previous-Token-Head]]  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]]  
- [[Skip-Trigram Head\|Head-Types-Skip-Trigram-Head]]  
- [[Delimiter Head\|Head-Types-Delimiter-Head]]  
- [[Content-Detection Head\|Head-Types-Content-Detection-Head]]

These heads use lexical feature channels to recognize short-range token patterns, align attention to delimiters and boundaries, and trigger shallow safety checks based on surface-form cues (e.g. repeated exclamation marks, all-caps profanity, or suspicious symbol clusters).

---

## Example Behaviors

**Example 1: Digits and punctuation in natural language**

*Input:* *The price is 1,234.50 USD, payable today.*  

**MLP Operation:*  
- Pushes tokens *1*, *234*, *50* toward a strong *digit / numeric* direction.  
- Assigns comma and period to specific *punctuation-category* directions (list separator vs decimal point).  
- Marks *USD* as an all-caps token with a *symbolic / code-like* lexical feature.

**Effect:*  
- Pattern-completion heads can extend similar numeric expressions (e.g. continuing a price list).  
- Delimiter heads can treat the comma as a list/phrase separator rather than sentence terminator.  
- Shallow safety and formatting mechanisms can treat *USD* as a benign domain-specific code token rather than shouting.

---

**Example 2: Code-like structure and brackets**

*Input:* *if (a > 10) { return b; }*  

**MLP Operation:*  
- Assigns strong *bracket / brace* features to *(*, *)*, *{*, *}*.  
- Marks *;* as a *statement-terminating punctuation* token.  
- Marks *if*, *return*, *a*, *b* as word-like tokens with neutral punctuation features but code-adjacent lexical flavor.

**Effect:*  
- Structural & Boundary components can treat braces as block markers and *;* as a reliable statement boundary.  
- Output-formatting circuits can preserve spacing and brace placement when rewriting or summarizing code.  
- Safety components can distinguish benign code syntax from dangerous payloads based on lexical templates before deeper semantic checks.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Previous-Token Head\|Head-Types-Previous-Token-Head]], [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]], [[Skip-Trigram Head\|Head-Types-Skip-Trigram-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Induction Circuit\|Circuits-Induction-Circuit]], [[Template-Filling Circuit\|Circuits-Template-Filling-Circuit]] |
| **Structural & Boundary** (SECONDARY) | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | [[Delimiter Head\|Head-Types-Delimiter-Head]], [[Boundary Head\|Head-Types-Boundary-Head]], [[Structural-Block Head\|Head-Types-Structural-Block-Head]] | [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]], [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] | [[Output-Formatting Circuit\|Circuits-Output-Formatting-Circuit]], [[Structural-Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |
| **Safety** (SECONDARY) | [[Content Detection Mechanism\|Mechanisms-Content-Detection]], [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | [[Content-Detection Head\|Head-Types-Content-Detection-Head]], [[Safety-Classification Head\|Head-Types-Safety-Classification-Head]], [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] | [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]], [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]] | [[Safety Pipeline Circuit\|Circuits-Safety-Pipeline]], [[Policy-Enforcement Circuit\|Circuits-Policy-Enforcement-Circuit]] |

---

## Notes
- Lexical-Feature MLPs are among the most *shared* MLPs in a model: many stacks read from their channels, so ablations often have wide but shallow effects.  
- They are typically highly polysemantic in small models, but larger models often split into more specialized digit, punctuation, and symbol-focused variants.  
- Depth alignment is stable across architectures: strong lexical-feature MLPs almost always appear in the Early zone, even in very deep transformers.  
- Understanding this MLP type is often a prerequisite for interpreting early structural, instruction-cue, and safety behaviors, since all three lean heavily on the same lexical scaffolding.
