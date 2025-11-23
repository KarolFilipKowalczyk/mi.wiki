## Canonical Name
**Reference-Resolution Head**  
(also: *shallow-coreference head*, *mention-matching head*)

## Summary
A **Reference-Resolution Head** links a reference expression (pronoun or noun phrase) to an earlier mention primarily using **surface-form and shallow semantic cues**.  
It is an earlier, simpler counterpart to the deeper and more semantic **Coreference Head**.

These heads narrow down potential antecedents before mid-depth Coreference Heads perform final resolution.

---

## Functional Description
Reference-Resolution Heads perform:

- **mention matching** based on lexical or structural similarity  
- **coarse semantic comparison** (“man” ↔ “John”, “the city” ↔ Any location)  
- **antecedent candidate filtering**  
- **role-agnostic linking** (not yet considering grammatical structure)  
- **support for early entity identity propagation**

They act as the “first pass” in linking references to prior mentions.

---

## Attention Pattern
Typical characteristics:

- attends from the reference → set of candidate mentions  
- multiple moderate attention peaks rather than a single strong one  
- sensitivity to capitalization, subword structure, or nearby descriptive tokens  
- less discriminative than Coreference Heads  

These heads often scatter attention over all entity mentions before deeper layers refine the selection.

---

## Typical Depth Range
Reference-Resolution Heads tend to appear in:

- [[Depth Model/Early]] (mention detection and lexical cues)  
- [[Depth Model/Middle]] (shallow semantic filtering)

They operate **before** Coreference Heads, providing candidate sets.

---

## Implementation & MLP Interaction
Associated MLPs often:

- encode surface mention features (capital letters, tokens following determiners)  
- compute shallow semantic similarity  
- create entity-type embeddings (person, location, object)  
- forward candidate information to mid-depth layers  

This helps downstream Coreference Heads resolve the correct antecedent.

---

## Associated Mechanisms
Reference-Resolution Heads support:

- [[Mechanisms/Coreference]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Local Pattern Detection]]  
- [[Mechanisms/Sequential Continuation]] (when references appear in structured lists)  

They are the first mechanism stage before semantic disambiguation.

---

## Associated Circuits
Reference-Resolution Heads contribute to:

- [[Circuits/Coreference Circuit]] — early candidate filtering  
- [[Circuits/Structural Alignment Circuit]] — for repeated noun-phrase structures  

More circuits: [[Circuits]]

---

## Behavioral Examples

**Lexical matching**
    
    Input: "Alice met Bob. She smiled."
    Head: attends to “Alice” and “Bob” (early-stage candidate detection)

**Shallow semantic linking**
    
    Input: "John bought a car. The vehicle was red."
    Head: attends to both “car” and nearby descriptive tokens

**Mention-type clustering**
    
    Input: "The man entered. The woman followed. The person"
    Head: attends to both earlier mentions of people

**Capitalization-based matching**
    
    Input: "Paris is beautiful. The city"
    Head: highlights “Paris” due to pattern of entity capitalization

---

## Notes
- Reference-Resolution Heads produce *candidate sets*; Coreference Heads make the final choice.  
- They provide essential information to the Coreference Circuit.  
- Their behavior is strongly influenced by tokenization and surface patterns.

