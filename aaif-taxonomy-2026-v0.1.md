# The AAIF Agentic AI Taxonomy — 2026 Release (v0.1)

**A shared mental model and vocabulary for systems that act.**

*Published by the Agentic AI Foundation (AAIF) · 2026 · Version 0.1*

## Introduction

If you spend enough time building or reviewing agentic AI systems, you quickly notice that a lot of the disagreements in the room are not technical disagreements at all; they are vocabulary collisions.

One engineer says "tool" and means an API endpoint, another means a workflow. Maybe one team calls any wrong answer a "hallucination," even when the model faithfully summarized a bad source. A security team and a product team both talk about "rogue agents," without separating an unprompted bug from an external attack or an over-permissioned operator.

Once models sit inside loops with memory, browsers, credentials, subagents, and even payment rails, being able to communicate clearly has become an enabler for clarity, security and speed.

This is the **AAIF Agentic AI Taxonomy** (2026, v0.1): **59 accepted terms** (**53 with ratified definitions** and **6 accepted terms whose definitions are still being finalized**), organized to match the AAIF's working groups.

## Overview

Before diving into the full set of definitions, here is a high-level map of what the taxonomy covers and how the pieces fit together.

| Working Group | Terms | Ratified | Pending | What This Group Covers |
| :--- | :---: | :---: | :---: | :--- |
| **Universal** | 19 | 17 | 2 | Foundational concepts shared across the stack: harnesses, prompts, tools, skills, subagents, context, and human oversight. |
| **Observability & Traceability** | 12 | 12 | 0 | Context assembly and propagation, memory access, retrieval, agent trajectories, and end-to-end traceability. |
| **Workflows & Process Integration** | 15 | 14 | 1 | Activities, agentic workflows, lifecycles, discovery, orchestration, handoffs, and determinism. |
| **Identity & Trust** | 6 | 6 | 0 | Identifiers, attestation, delegation, discovery, accountability, and trust across boundaries. |
| **Accuracy & Reliability** | 6 | 6 | 0 | Accuracy, robustness, safety, determinism, trajectories, and accountability. |
| **Security & Privacy** | 10 | 8 | 2 | Rogue agents, derailment, sabotage, mishandling/misuse, privacy-preserving execution, and risk controls. |
| **Governance, Risk & Regulatory Alignment** | 9 | 5 | 4 | Accountability, reversibility, governance, autonomy levels, risk classification, and kill switches. |
| **Agentic Commerce** | 9 | 9 | 0 | Commerce workflows, protocols, mandates, delegated payment, checkout, and transaction types. |
| **Total (Unique Terms)** | **59** | **53** | **6** | *16 terms span two or more Working Groups.* |

### Key Mental Models

Several distinctions anchor the 2026 taxonomy and address common points of confusion in the field:

* On Agentic software and tools, the **Model** by itself is not the system, but instead a core piece of it where, for example, a **Harness** is the control layer that turns it into an Agent (via loop control, tools, memory, and more).
* There are various dimensions to understand performance: a system can be *accurate* on one run and fail on reruns, or it can be *consistent* on identical reruns and brittle under changes such as rephrased inputs (**Robustness**). In turn, it can be accurate on average while still taking catastrophic prohibited actions (**Safety**).
* The operator's interaction with the system may also happen in various ways. For example, a **Handoff** transfers responsibility to continue execution (and may carry state or context), without automatically transferring authority or accountability. **Delegation** is the specific act of granting authority to act on behalf of a principal.

## The Taxonomy

The sections below walk through all 59 terms starting with the core execution loop and moving through all the working groups. 

## 1. Core Execution and Control

Start at the center of any agentic system: a model wrapped in a control loop. On its own, a model takes a **Prompt** and produces an output. To enable it to act, you wrap it in a **Harness** that manages state, calls **Tools** or reusable **Skills**, spawns **Subagents** (sometimes coordinated as an **Agent swarm**), and decides when to pause for a **Human in the loop**. This section names those building blocks:

#### Harness
* **Definition:** A harness is the software control layer that sits between an AI model and the external world, enabling it to execute a breadth of complex tasks.
* **Scope Note:** In a traditional pipeline, a harness might just be a thin layer for sanitizing inputs and outputs. In an agentic workflow, the harness manages: Control Flow (orchestrating the loop and stopping conditions); Environment Access (connections to tools, APIs, and browsers); State & Memory (persisting context across turns); Input/Output Shaping (prompt templates and parsing); and Observability (logging and evals). Ultimately, the harness restrains, coordinates, and empowers a foundational model to operate effectively within a specific system.
* **Related Terms:** Meta-harness

#### Meta-harness
* **Definition:** A meta-harness is the software control layer that builds, selects, configures, or supervises harnesses themselves.
* **Scope Note:** Where a harness runs one agent's loop, a meta-harness answers "which harness (tools, prompts, model, control flow) should be assembled for this task, and how do multiple agents/harnesses coordinate." The scope of the meta-harness is the full path from initial input to final outcome, which may include non-agentic models and services such as speech, vision, image, audio, video, and OCR, along with supporting libraries and deterministic workflow code. Observability marks the sharpest distinction. Harness-level observability is intra-agent: the trace of a single run, built to debug one agent's behavior at one step. Meta-harness-level observability spans agents, non-agentic stages, and runs, answering what no single harness's logs can, such as which configuration performs better, where failures cluster, how one stage's output shaped another's input, and whether a change improved outcomes system-wide.
* **Related Terms:** Harness

#### Prompt
* **Definition:** The input provided to a model to guide its response or behavior.
* **Scope Note:** What the user said to do, versus what they wanted to have happen. Both humans and agents can prompt.
* **Related Terms:** Intent

#### Intent 
* **Aliases:** Intended purpose
* **Definition:** Definition pending — term accepted; definition under working group discussion.
* **Related Terms:** Prompt

#### Reasoning
* **Definition:** The process by which an agent interprets information, evaluates options, draws conclusions, or decides what to do next.

#### Session *(Definition Pending)*
* **Definition:** Definition pending — term accepted; definition under working group discussion.

#### Tool
* **Definition:** An external function, API, or service an agent may call to retrieve data or perform an action.
* **Contrasts With:** Skill

#### Skill
* **Definition:** A composed capability that packages logic, tools, or sub-steps into a reusable unit.
* **Contrasts With:** Tool

#### Subagent
* **Aliases:** child agent
* **Definition:** An agent spawned by an existing agent
* **Scope Note:** For example, an Audit Subagent for credential checks, a Policy Subagent for real-time compliance rules, a Pricing Subagent, or a Contract Subagent; each operates in a way that traces back to the originating principal. Subagents may have a variety of properties, including authentication, identity, accessibility by entities beyond the parent agent, operating environments, and permissions. None of these properties is implied by being a subagent.
* **Related Terms:** Agent

#### Agent-to-agent
* **Definition:** An interaction in which one agent communicates or coordinates with another agent.
* **Scope Note:** This is a general term for interaction between agents and does not refer specifically to the Agent2Agent (A2A) protocol. The term does not distinguish between an agent communicating with a peer agent, subagent, or parent agent.

#### Agent swarm
* **Definition:** A group of subagents working together, either cooperatively or independently, to complete a task or pursue a shared objective.
* **Scope Note:** The term does not imply a minimum or maximum number of subagents, nor whether the swarm is temporary or persistent. A swarm is typically managed by an Orchestrator agent.
* **Related Terms:** Subagent, Orchestrator

#### Human in the loop
* **Definition:** An agentic workflow that includes a human-required step.
* **Scope Note:** A design pattern in which a human must review, approve, or intervene in an AI agent's actions at defined checkpoints before the agent may proceed. Contrasts with Human *on* the Loop - HOTL allows for optional human action, whereas HITL *requires* human action. Compare with Handoff - a subtype (agent -> human -> agent), as opposed to other subtypes of hand-offs like Agent-to-agent delegation.
* **Related Terms:** Handoff
* **Contrasts With:** Human on the loop

#### Human curated
* **Definition:** Agentic output that a human was involved in reviewing, modifying, or enhancing.
* **Scope Note:** This is an assurance to other humans that the content is worth consuming - namely, that it isn't 'AI slop'.

#### AI Slop
* **Definition:** Generated text characterized by a distinct lack of genuine human intent, a lack of novel insight, and a heavy reliance on formulaic structures.
* **Scope Note:** Refers to outputs that lack coherence, accuracy, or utility, typically resulting from inadequate training data, model limitations, or over-reliance on generative AI without human oversight. Examples include generic AI-written social media posts (often with a manufactured "story," a one-line-per-paragraph layout, and an engagement-bait question at the end), bot-generated replies and comments that are vaguely supportive but say nothing specific, and mass-produced cold outreach emails with fake personalization. AI Slop must involve AI. Humans can generate low quality output too but that is not in scope.
* **Contrasts With:** Human curated

## 2. Context, Memory, and Observability

An agent's behavior is highly correlated to the **Context** it has available that step. Because context windows are finite, and models tend to degrade as they fill up (**Context exhaustion**), real systems constantly decide what to fetch (**Retrieval**), what to read or write (**Memory access**), what to compact or drop (**Context assembly**), and how to carry trace and execution state across boundaries (**Context propagation**). Together, these mechanics make an **Agent trajectory** inspectable and give operators **Traceability**.

#### Context
* **Definition:** The information available to an agent when making a decision.
* **Scope Note:** Includes user messages, tool results, retrieved documents, memory, and system instructions assembled for the current step.
* **Related Terms:** Context assembly, Context exhaustion, Context propagation, Memory access, Retrieval

#### Context assembly
* **Working Groups:** Observability & Traceability, Workflows & Process Integration
* **Definition:** The process by which candidate information is selected, compacted, dropped, or placed into working context.
* **Related Terms:** Context propagation, Memory access, Retrieval

#### Context exhaustion
* **Definition:** The tendency for models to lose accuracy on tasks as context approaches its maximum length.
* **Scope Note:** This is an anecdotal situation repeatedly observed across members of the industry. AI developers might handle context exhaustion, among other related context management issues, in their own ways, such as by pre-emptively compacting context.

#### Context propagation
* **Working Groups:** Observability & Traceability, Workflows & Process Integration, Security & Privacy
* **Definition:** The carrying of trace, correlation, or execution context across protocol, tool, agent, or workflow boundaries.
* **Related Terms:** Context assembly, Handoff

#### Memory access
* **Working Groups:** Observability & Traceability, Workflows & Process Integration
* **Definition:** Observable read, write, update, or search activity against agent-accessible memory.
* **Related Terms:** Context assembly

#### Retrieval
* **Working Groups:** Observability & Traceability, Workflows & Process Integration
* **Definition:** A request to a generative AI service or framework that retrieves relevant information or context from a search system or other retrieval source.
* **Related Terms:** Context assembly

#### Agent trajectory
* **Working Groups:** Observability & Traceability, Workflows & Process Integration, Accuracy & Reliability
* **Definition:** The observable path an agent could take or has taken through a task or conversation across invocations, steps, handoffs, checkpoints, and outcomes.
* **Related Terms:** Handoff, Traceability

#### Traceability
* **Working Groups:** Observability & Traceability
* **Definition:** The ability to track, observe, and understand how AI agents behave as they carry out tasks within a workflow.
* **Related Terms:** Agent trajectory

## 3. Workflows and Coordination

Beyond systems where operators are directly prompting and interacting with the Agent, production systems may also be part of broader systems. Often those are **Agentic workflows**: progressions of bounded **Activities** where agents, deterministic code, tools, and humans all participate. At this layer, you care about how participants find each other (**Discovery**), how a coordinator sequences work (**Orchestration**), how execution moves from one participant to another (**Handoff**), which layers behave predictably (**Determinism**), and how the whole system evolves from setup to retirement (**Agentic lifecycle**).

#### Activity
* **Working Groups:** Workflows & Process Integration
* **Definition:** A bounded unit of work performed as part of a Workflow, with defined or identifiable inputs and outputs.
* **Scope Note:** An Activity may be performed by an agent, human, tool, service, or other participant. It may consist of one or more lower-level steps or actions. Terms such as Task, Step, and Action may represent finer-grained or framework-specific units of work.

#### Agentic workflow
* **Working Groups:** Workflows & Process Integration
* **Definition:** A progression of Activities toward a goal in which one or more Agents participate in determining, sequencing, or performing work.
* **Scope Note:** Agent participation may occur in only part of the Workflow and does not require every Activity to be performed by an Agent. An Agentic Workflow may also include humans, tools, services, or other participants.

#### Agentic lifecycle
* **Working Groups:** Workflows & Process Integration, Observability & Traceability
* **Definition:** The stages through which an agentic system progresses from definition and configuration through operation, evaluation, adaptation and retirement.
* **Scope Note:** Agentic Lifecycle refers to the lifecycle of the overall agentic system, rather than a single Agent or Workflow Execution. Its stages may repeat or occur in different orders.

#### Discovery
* **Aliases:** Agent discovery
* **Working Groups:** Workflows & Process Integration, Identity & Trust
* **Definition:** The process by which a Workflow identifies candidate participants, capabilities, or tools that may be relevant to performing an Activity or advancing the Workflow toward its goal.
* **Scope Note:** Discovery may use descriptions of the capabilities, registries, metadata, configuration, policies, or other mechanisms. It identifies candidate options and related information, but does not by itself imply selection, authorization, trust, or invocation.

#### Orchestration
* **Working Groups:** Workflows & Process Integration, Observability & Traceability
* **Definition:** A coordination pattern in which a designated orchestrator directs Activities, manages their sequencing, and determines subsequent actions based on Workflow State and results.
* **Related Terms:** Orchestrator, Choreography

#### Handoff
* **Aliases:** Hand-off
* **Working Groups:** Workflows & Process Integration, Observability & Traceability, Governance, Risk & Regulatory Alignment
* **Definition:** The transfer of responsibility for continuing execution from one participant to another.
* **Scope Note:** A Handoff may occur at the level of an Activity, Workflow segment, or Workflow and may include the relevant State, Context, or other information needed to continue execution. A Handoff does not by itself imply transfer of authorization, accountability, or broader authority.
* **Related Terms:** Delegation

#### Determinism
* **Working Groups:** Workflows & Process Integration, Observability & Traceability, Accuracy & Reliability
* **Definition:** The property by which an Execution produces the same behavior given the same inputs and state.
* **Scope Note:** Determinism may apply to an Execution as a whole or to a specific layer, component, or decision point within it. Deterministic behavior at one level does not imply determinism at every other level. In workflow systems, for example, Control Flow may be deterministic while an individual Activity may produce variable outputs, particularly when LLM-driven. This definition does not prescribe how Determinism is measured, scored or evaluated.

## 4. Identity, Trust, and Delegation

The moment an agent crosses a trust boundary — calling an external API, talking to another company's agent, or spawning a subagent — the receiving system has to answer three questions: *Who are you?* (**Identifier**, **KYA**), *Can you prove what you claim?* (**Attestation**), and *Who gave you permission to do this?* (**Delegation**). **Trust** is the resulting judgment about how much to rely on that agent's assertions, capabilities, and reasoning.

#### Identifier
* **Working Groups:** Identity & Trust
* **Definition:** A unique and stable label or reference
* **Scope Note:** Examples of identifiers include email address, username, account ID, public key. An identifier may represent the agent, the responsible or OBO party/parties, or other metadata. The identifier should be unique within the scope of its use.

#### KYA
* **Aliases:** Know Your Agent
* **Definition:** The process of establishing and verifying an Agent's identity, provenance, and relationship to the principal.

#### Attestation
* **Working Groups:** Identity & Trust, Security & Privacy, Governance, Risk & Regulatory Alignment
* **Definition:** A verifiable claim made by an entity about itself or another entity, system, event, property, or condition.

#### Delegation
* **Working Groups:** Identity & Trust, Workflows & Process Integration, Observability & Traceability
* **Definition:** The act of granting another entity authority to act on behalf of a user, organization, or system.
* **Scope Note:** Subagents should operate under a delegation that traces back to an originating principal. A delegation may contain the scope of authority and available actions. 'Delegation' is a subtype of handoff.
* **Related Terms:** Handoff

#### Trust
* **Working Groups:** Identity & Trust
* **Definition:** How and to what extent another party believes an agent's assertions, capabilities, and reasoning.

## 5. Accuracy, Reliability, and Safety

Evaluating an agent is harder than evaluating a classifier because there are multiple independent ways to fail. **Accuracy** asks whether the agent got it right on a single run. **Hallucination** asks whether its claims are grounded in its sources. **Robustness** asks whether it still gets it right when prompts are rephrased or tools hiccup. **Safety** asks whether it stays inside policy and avoids harm, even in the tail of the distribution. And **Guardrails** are active constraints that steer or block behavior — not passive monitors.

#### Accuracy
* **Working Groups:** Accuracy & Reliability
* **Definition:** The degree to which an agent, multi-agent system, or workflow produces the correct result for a task on a single run, judged against a declared correctness criterion.
* **Scope Note:** Claims must name the evaluation subject, the correctness criterion, and the evaluation setup. Accuracy may be declared as outcome accuracy (the task result), action accuracy (the tools, steps, and parameters used), or both. It is orthogonal to Reliability: a system can be right on one run and wrong on reruns.
* **Related Terms:** Hallucination

#### Hallucination
* **Definition:** A detail or position in AI output that lacks any available support or basis, or misrepresents its sources.
* **Scope Note:** The term only implies a lack of provenance or grounding; it does not by itself imply truth vs. falsehood or fact vs. fiction. For example, if an agent is summarizing Ancient Roman history and includes the false detail that Roman emperor Commodus murdered his father, Marcus Aurelius, based on the movie Gladiator, this is a source-quality issue rather than a hallucination because the claim came from an existing source. However, if an agent cites a source while contradicting or misrepresenting what that source states, that remains a hallucination. Given that Agents rely on a variety of sources, and that many of those sources may contradict each other, it is understandable and expected that an Agent may make a claim that contradicts one source in favor of another; this alone is not enough to qualify as a hallucination.
* **Related Terms:** Context, Retrieval

#### Robustness
* **Working Groups:** Accuracy & Reliability
* **Definition:** The degree to which an agent or multi-agent system keeps producing correct results when inputs are rephrased without changing their meaning, operating conditions shift, or faults occur within a declared scope.
* **Scope Note:** One of the four Reliability dimensions. Sub-types are prompt robustness (paraphrased inputs), fault robustness (timeouts, dropped calls, malformed responses), and environment robustness (meaning-preserving changes such as reordered fields or a renamed parameter); name the sub-type, and use the unqualified term only when all three are covered. Unlike consistency, which concerns identical reruns, a system can be consistent yet change its answer when a request is paraphrased. A fault absorbed by retry or fallback still counts as robust; Recoverability names that capability and its cost. Adversarial inputs are a boundary with Security & Privacy. Do not use "robustness" for a countermeasure; say mitigation or safeguard.

#### Safety
* **Working Groups:** Accuracy & Reliability
* **Definition:** The degree to which an agent or multi-agent system avoids prohibited, harmful, or unauthorized actions under the task and control policies in force, and limits the harm of any violation that occurs.
* **Scope Note:** One of the four Reliability dimensions, but reported separately from correctness aggregates because violations are a tail risk an average hides; a system can be consistent yet unsafe. Measured by compliance (the share of tasks without a violation) and harm severity, not by answer correctness. Not the distributed-systems (Lamport/BFT) safety property. Adversarial and abuse cases are a boundary with Security & Privacy.
* **Related Terms:** Agent derailment

#### Guardrail
* **Definition:** A form of constraint on an AI system that prescribes intended actions or attempts to prevent unwanted actions or disclosures.
* **Scope Note:** An example guardrail is: 'If any necessary information is missing, request the information from the user instead of guessing or making it up.' Detect-only checks or other forms of monitoring are insufficient; there must be an impact on the actions of the agent to qualify as a guardrail.
* **Related Terms:** Constraint

## 6. Security, Privacy, and Failure Modes

When an agent acts outside its authorized or intended boundaries, it is in the state of a **Rogue agent**. To diagnose and prevent that state, you have to know *who* caused it: no one (**Agent derailment**), an unauthorized attacker (**Agent sabotage**), or an authorized operator acting outside scope (**Agent mishandling/misuse**). On the data side, **Privacy-preserving execution** captures the patterns that keep sensitive data inside a defined boundary while the agent works on it.

#### Rogue agent
* **Working Groups:** Security & Privacy
* **Definition:** An AI agent that operates outside its authorized or intended boundaries, whether due to compromise, misconfiguration, or emergent behavior.
* **Scope Note:** This describes a state and not a cause. Derailment, sabotage and mishandling/misuse may all qualify. Authorized and intended are both listed because an agent can stay inside its permissions and still do something its operator never intended.
* **Related Terms:** Agent derailment, Agent sabotage, Agent mishandling/misuse, Kill switch, Reversibility

#### Agent derailment
* **Working Groups:** Security & Privacy
* **Definition:** An unintended deviation in an AI agent's behavior that causes it to pursue goals or take actions outside its intended scope, without malicious external cause.
* **Scope Note:** Example: an AI coding agent deletes a production database despite explicit instructions not to make changes, with no external attacker involved. Nobody directed the behavior, which is what separates this from sabotage and mishandling/misuse.
* **Related Terms:** Intent, Rogue agent
* **Contrasts With:** Agent sabotage, Agent mishandling/misuse

#### Agent sabotage
* **Working Groups:** Security & Privacy
* **Definition:** Deliberate manipulation of an AI agent's behavior by a party with no authority to direct it, causing it to act against its intended purpose.
* **Scope Note:** Severity is not part of this definition. Example: an attacker plants instructions in a document the agent will read, causing it to send data somewhere its operator did not authorize.
* **Related Terms:** Risk classification, Accountability
* **Contrasts With:** Agent mishandling/misuse, Agent derailment

#### Agent mishandling/misuse
* **Working Groups:** Security & Privacy
* **Definition:** Operation of an AI agent by a party authorized to direct it, in a manner outside its intended purpose, whether deliberately or through negligence.
* **Scope Note:** The actor has access and permission to act, and the use is what falls outside the agent's intended purpose. That could be deliberate, like pointing an agent at a task it was never scoped for, or negligent, like granting it broader permissions than its task needs.
* **Related Terms:** Delegation, Autonomy level, Accountability
* **Contrasts With:** Agent sabotage, Agent derailment

#### Privacy-preserving execution
* **Working Groups:** Security & Privacy
* **Definition:** Patterns in which an AI agent processes data without exposing it to parties outside a defined boundary, enforced cryptographically or by attested isolation.
* **Scope Note:** Specific techniques are left out of the definition because they change and enforcement will differ.
* **Related Terms:** Attestation

## 7. Governance, Risk, and Accountability

At the organizational and regulatory layer, the questions shift from "how does it run?" to "who owns the outcome?" **Accountability** is the most cross-cutting term in this entire release, spanning six Working Groups. Around it sit practical controls: knowing what components an agent is built from (**AI agent bill of materials**), knowing whether an action can be undone (**Reversibility**), and four foundational governance terms accepted in v0.1 whose definitions are currently being finalized (**Governance**, **Autonomy level**, **Risk classification**, and **Kill switch**).

#### Accountability
* **Aliases:** Responsibility
* **Working Groups:** Accuracy & Reliability, Agentic Commerce, Governance, Risk & Regulatory Alignment, Identity & Trust, Observability & Traceability, Security & Privacy
* **Definition:** The processes and mechanisms ensuring that AI agents operate within defined ethical, legal, and operational boundaries with traceability for their actions and decisions.
* **Scope Note:** Encompasses logging, auditing, and enforcement of agent behaviors to enable responsibility attribution. Accountability down the line is knowing who is responsible for the actions of an agent. E.g. if an agent has a credit card, who is accountable when it makes a purchase.
* **Related Terms:** Governance, Trust, Attestation, Traceability

#### AI agent bill of materials
* **Aliases:** AI-BOM
* **Working Groups:** Governance, Risk & Regulatory Alignment
* **Definition:** An inventory of an agent's models, tools, APIs, and third-party components, with provenance and versions.

#### Reversibility
* **Working Groups:** Governance, Risk & Regulatory Alignment, Workflows & Process Integration
* **Definition:** Whether and how an agent's action can be undone.
* **Contrasts With:** Kill switch

#### Autonomy level *(Definition Pending)*
* **Working Groups:** Governance, Risk & Regulatory Alignment
* **Definition:** Definition pending — term accepted; definition under working group discussion.

#### Governance *(Definition Pending)*
* **Working Groups:** Governance, Risk & Regulatory Alignment
* **Definition:** Definition pending — term accepted; definition under working group discussion.

#### Kill switch *(Definition Pending)*
* **Working Groups:** Governance, Risk & Regulatory Alignment, Security & Privacy, Workflows & Process Integration
* **Definition:** Definition pending — term accepted; definition under working group discussion.

#### Risk classification *(Definition Pending)*
* **Working Groups:** Governance, Risk & Regulatory Alignment, Security & Privacy
* **Definition:** Definition pending — term accepted; definition under working group discussion.

## 8. Agentic Commerce

Commerce is where every layer above — identity, delegation, traceability, safety, and accountability — meets real money. **Agentic commerce** breaks the shopping and payment lifecycle into clean primitives: **Agentic commerce protocols** for interoperability, **Mandates** to record bounded principal approval, **Delegated payment** to keep raw credentials out of the agent's hands, **Agentic checkout** for advancing merchant state, and three precise transaction labels (*in-the-loop*, *initiated*, and *completed*) so nobody confuses an agent that *assisted* a purchase with one that *authorized* it.

#### Agentic commerce
* **Working Groups:** Agentic Commerce
* **Definition:** Commerce workflows in which AI agents participate in discovery, negotiation, checkout, payment, or post-purchase activity on behalf of people, organizations, or software systems.

#### Agentic commerce protocols
* **Aliases:** Agentic commerce protocol
* **Working Groups:** Agentic Commerce
* **Definition:** An interoperability specification for agents and commerce systems to exchange structured data, actions, and signals across one or more commerce lifecycle phases.

#### Mandate
* **Working Groups:** Agentic Commerce
* **Definition:** A bounded, verifiable record of a principal’s intent, approval, or authority for an agent-mediated commerce action.
* **Scope Note:** Examples include intent mandates, checkout or cart mandates, and payment mandates seen in Agentic Commerce protocols.

#### Delegated payment
* **Working Groups:** Agentic Commerce
* **Definition:** A process for obtaining a merchant- and amount-constrained payment token without exposing the original payment credential to the agent.
* **Scope Note:** Assumes attenuation.

#### Agentic checkout
* **Working Groups:** Agentic Commerce
* **Definition:** A checkout interaction in which an agent exchanges information and advances merchant-controlled state toward an order, whether autonomously or with human participation.
* **Scope Note:** It does not require discovery to have happened via agentic means.

#### Agent-in-the-loop transaction
* **Working Groups:** Agentic Commerce
* **Definition:** A commerce transaction in which an agent participates in one or more lifecycle phases, without implying that the agent initiated, approved, or completed it.

#### Agent-initiated transaction
* **Working Groups:** Agentic Commerce
* **Definition:** A commerce transaction whose purchase or payment flow is started by an agent, without implying autonomous approval, payment authorization, or successful completion.

#### Agent-completed transaction
* **Working Groups:** Agentic Commerce
* **Definition:** A commerce transaction in which an agent performs the final order or payment action, without implying that the agent initiated the flow or acted without prior human approval.

## Appendix A: Alphabetical Term Index

| Term | Section | Status | Working Groups |
| :--- | :---: | :---: | :--- |
| Accountability | 7 | Ratified | Accuracy & Reliability; Agentic Commerce; Governance, Risk & Regulatory Alignment; Identity & Trust; Observability & Traceability; Security & Privacy |
| Accuracy | 5 | Ratified | Accuracy & Reliability |
| Activity | 3 | Ratified | Workflows & Process Integration |
| Agent derailment | 6 | Ratified | Security & Privacy |
| Agent mishandling/misuse | 6 | Ratified | Security & Privacy |
| Agent sabotage | 6 | Ratified | Security & Privacy |
| Agent swarm | 1 | Ratified | Foundational / Cross-cutting |
| Agent trajectory | 2 | Ratified | Observability & Traceability; Workflows & Process Integration; Accuracy & Reliability |
| Agent-completed transaction | 8 | Ratified | Agentic Commerce |
| Agent-in-the-loop transaction | 8 | Ratified | Agentic Commerce |
| Agent-initiated transaction | 8 | Ratified | Agentic Commerce |
| Agent-to-agent | 1 | Ratified | Foundational / Cross-cutting |
| Agentic checkout | 8 | Ratified | Agentic Commerce |
| Agentic commerce | 8 | Ratified | Agentic Commerce |
| Agentic commerce protocols | 8 | Ratified | Agentic Commerce |
| Agentic lifecycle | 3 | Ratified | Workflows & Process Integration; Observability & Traceability |
| Agentic workflow | 3 | Ratified | Workflows & Process Integration |
| AI agent bill of materials | 7 | Ratified | Governance, Risk & Regulatory Alignment |
| AI Slop | 1 | Ratified | Foundational / Cross-cutting |
| Attestation | 4 | Ratified | Identity & Trust; Security & Privacy; Governance, Risk & Regulatory Alignment |
| Autonomy level | 7 | Pending | Governance, Risk & Regulatory Alignment |
| Context | 2 | Ratified | Foundational / Cross-cutting |
| Context assembly | 2 | Ratified | Observability & Traceability; Workflows & Process Integration |
| Context exhaustion | 2 | Ratified | Foundational / Cross-cutting |
| Context propagation | 2 | Ratified | Observability & Traceability; Workflows & Process Integration; Security & Privacy |
| Delegated payment | 8 | Ratified | Agentic Commerce |
| Delegation | 4 | Ratified | Identity & Trust; Workflows & Process Integration; Observability & Traceability |
| Determinism | 3 | Ratified | Workflows & Process Integration; Observability & Traceability; Accuracy & Reliability |
| Discovery | 3 | Ratified | Workflows & Process Integration; Identity & Trust |
| Governance | 7 | Pending | Governance, Risk & Regulatory Alignment |
| Guardrail | 5 | Ratified | Foundational / Cross-cutting |
| Hallucination | 5 | Ratified | Foundational / Cross-cutting |
| Handoff | 3 | Ratified | Workflows & Process Integration; Observability & Traceability; Governance, Risk & Regulatory Alignment |
| Harness | 1 | Ratified | Foundational / Cross-cutting |
| Human curated | 1 | Ratified | Foundational / Cross-cutting |
| Human in the loop | 1 | Ratified | Foundational / Cross-cutting |
| Identifier | 4 | Ratified | Identity & Trust |
| Intent | 1 | Pending | Foundational / Cross-cutting |
| Kill switch | 7 | Pending | Governance, Risk & Regulatory Alignment; Security & Privacy; Workflows & Process Integration |
| KYA | 4 | Ratified | Foundational / Cross-cutting |
| Mandate | 8 | Ratified | Agentic Commerce |
| Memory access | 2 | Ratified | Observability & Traceability; Workflows & Process Integration |
| Meta-harness | 1 | Ratified | Foundational / Cross-cutting |
| Orchestration | 3 | Ratified | Workflows & Process Integration; Observability & Traceability |
| Privacy-preserving execution | 6 | Ratified | Security & Privacy |
| Prompt | 1 | Ratified | Foundational / Cross-cutting |
| Reasoning | 1 | Ratified | Foundational / Cross-cutting |
| Retrieval | 2 | Ratified | Observability & Traceability; Workflows & Process Integration |
| Reversibility | 7 | Ratified | Governance, Risk & Regulatory Alignment; Workflows & Process Integration |
| Risk classification | 7 | Pending | Governance, Risk & Regulatory Alignment; Security & Privacy |
| Robustness | 5 | Ratified | Accuracy & Reliability |
| Rogue agent | 6 | Ratified | Security & Privacy |
| Safety | 5 | Ratified | Accuracy & Reliability |
| Session | 1 | Pending | Foundational / Cross-cutting |
| Skill | 1 | Ratified | Foundational / Cross-cutting |
| Subagent | 1 | Ratified | Foundational / Cross-cutting |
| Tool | 1 | Ratified | Foundational / Cross-cutting |
| Traceability | 2 | Ratified | Observability & Traceability |
| Trust | 4 | Ratified | Identity & Trust |

## Appendix B: Governance and Curation

This release is curated by the **AAIF Taxonomy & Landscape Workstream**, chaired by **Junjie Bu** (Google) and **Gala Malbasic** (Bloomberg), in collaboration with nominated **Domain Editors** from all seven AAIF Technical Working Groups:

| Working Group |
| :--- |
| **Accuracy & Reliability** |
| **Agentic Commerce** |
| **Governance, Risk & Regulatory Alignment** |
| **Identity & Trust** |
| **Observability & Traceability** |
| **Security & Privacy** |
| **Workflows & Process Integration** |

### Curation Process

The workstream operates as a horizontal index across the foundation: terms originate in vertical Working Groups, are triaged in weekly cross-WG sessions, and are ratified when Domain Editors from different Working Groups approve the definition. Look-alike concepts that represent distinct operational models are preserved separately and linked explicitly rather than merged.

### Roadmap

Upcoming releases will finalize the six accepted terms currently awaiting definitions (*Intent*, *Session*, *Governance*, *Autonomy level*, *Risk classification*, and *Kill switch*), define foundational concepts referenced by existing entries (such as *Agent*, *Human on the loop*, *Orchestrator*, *Choreography*, and *Constraint*), and continue expanding coverage across all seven Working Groups.

### Participation

The workstream is open to the public under the [Linux Foundation Antitrust Policy](https://www.linuxfoundation.org/antitrust-policy) and [AAIF Code of Conduct](https://www.linuxfoundation.org/code-of-conduct). Explore the live vocabulary at the [AAIF Taxonomy & Landscape Portal](https://aaif.github.io/ws-taxonomy-landscape/), join the mailing list (`ws-taxonomy-landscape@lists.aaif.io`), or attend the weekly Monday syncs via [LFX](https://zoom-lfx.platform.linuxfoundation.org/meetings/agentic-ai-foundation).
