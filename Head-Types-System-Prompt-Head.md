## Canonical Name
**System-Prompt Head**  
(also: *role-conditioning head*, *system-instruction head*, *meta-context head*)

## Summary
A **System-Prompt Head** is an attention head that specializes in processing **system-level instructions**, role definitions, and meta-context that guide the assistant’s behavior throughout an entire conversation.  
These heads interpret cues like “You are a helpful assistant,” persona declarations, tool-use instructions, or guardrails injected before the user message.

They serve as the architectural bridge between **system prompt conditioning** and token-level behavior across the dialogue.

---

## Functional Description
System-Prompt Heads:

- attend strongly to system instructions at the beginning of the prompt  
- propagate role constraints (“You are an assistant…”, “Your goal is…”, “Follow these rules…”)  
- activate long-lived behavioral modes (helpfulness, tone, persona)  
- determine boundaries between system → user → assistant messages  
- bias downstream layers toward system-defined objectives  
- cooperate with policy and persona heads to maintain safety and style

They are essential for the *persistent conditioning* that shapes all subsequent turns.

---

## Attention Pattern
Typical signatures include:

- extremely strong attention to **system-prompt tokens**, even far later in the sequence  
- recognition of role markers like `<system>`, “Assistant:”, “User:”, special tokens, or formatting cues  
- distributed attention to high-level constraints (tone, persona, allowed behaviors)  
- stabilization of role boundaries to avoid speaker confusion  
- selection of specific persona/tone embeddings conditioned by the system prompt  

System-Prompt Heads often play a role similar to long-range dependency heads *focused on meta-context*.

---

## Typical Depth Range
System-Prompt Heads appear in:

- [[Depth Model/Early]] — detection of system-prompt structure  
- [[Depth Model/Middle]] — propagation of role constraints across depth  

They may also appear lightly in Late layers when persona enforcement is needed, but their main role is early global conditioning.

---

## Implementation & MLP Interaction
Associated MLP contributions:

- encode **persona/role embeddings** initialized by system tokens  
- inject “assistant-mode” vectors that persist across turns  
- adjust tone or safety baselines depending on system instructions  
- help carry meta-context forward even when not explicitly attended  

MLPs help extend system-prompt effects deep into the model’s residual stream.

---

## Associated Mechanisms
System-Prompt Heads support:

- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Style Modulation]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Context Selection]]  
- dialogue persona stabilization mechanisms  

They are upstream of many high-level control behaviors.

---

## Associated Circuits
System-Prompt Heads appear in:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Safety Pipeline]] (baseline safety conditioning)  
- [[Circuits/Task-Mode Circuit]] (role/intent initialization)

General: [[Circuits]]

---

## Behavioral Examples

**Persistent role conditioning**
    
    System: "You are a helpful, concise AI assistant."  
    → head continuously attends back to this instruction.

**Tool or instruction activation**
    
    System: "When asked to summarize, respond in bullet points only."  
    → head propagates style constraint across turns.

**Persona shaping**
    
    System: "You speak like a calm, friendly mentor."  
    → head activates persona embeddings throughout the conversation.

**Conversation framing**
    
    System: "The assistant must avoid personal opinions."  
    → influences tone and refusal behavior later.

**Speaker-boundary resolution**
    
    System: "<system>...<user>...<assistant>"  
    → head identifies message roles and prevents misalignment.

---

## Notes
- System-Prompt Heads are highly architecture- and training-dependent, emerging strongly in instruction-following and RLHF-trained models.  
- They propagate meta-context in ways similar to long-range attention but are more selective and semantically specialized.  
- Misinterpretation or weakening of these heads can lead to persona drift or role confusion.

