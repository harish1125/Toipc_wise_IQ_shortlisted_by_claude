# GenAI & LLM Interview Questions

10 unique questions (duplicates across source PDFs removed).

---

## 1. Set up context before you prompt

```text
• Write a CLAUDE.md (Claude Code) or copilot-instructions.md (Copilot) as the very first step in any
    project — it is the highest-leverage ten minutes you can spend.
• Keep memory and instruction files concise and high-signal; move detailed, domain-specific
    guidance into rules files and skills.
• Use path-targeted instructions and directory-level memory so specialised rules load only where
    relevant.
```

<sub>Source: Kubernetes/scenerio interview questions</sub>

## 2. Give the agent a check it can run

```text
• Provide verification criteria in the prompt: example inputs and outputs, not just "implement X."
• Let the agent run tests, builds, or linters so it can close its own feedback loop and iterate to
    green.
• For UI work, give it a screenshot or a design to diff against.
```

<sub>Source: Kubernetes/scenerio interview questions</sub>

## 3. Adaptability

```text
Learning from outcomes
       Strategy refinement
       Graceful degradation under uncertainty

1.3 The Historical Evolution
Phase 1: Rule-Based Systems (1970s-1990s)

       Expert systems with hardcoded rules
       Limited flexibility, required extensive programming
       Foundation for understanding agent logic

Phase 2: Reactive Agents (1990s-2000s)

       Stimulus-response mechanisms
       Introduction of software agents for automation
       Beginning of autonomous task execution

Phase 3: Deliberative Agents (2000s-2015)

       Explicit planning capabilities
       Knowledge representation and reasoning
       Bounded rationality concepts

Phase 4: Learning Agents (2015-2022)

       Machine learning integration
       Reinforcement learning for task optimization
       Statistical reasoning and decision-making

Phase 5: Agentic AI (2022-Present)

       Large language models as reasoning engines
       Tool use and API integration
       Multi-agent collaboration systems
       Enterprise-grade autonomous workflows

Chapter 2: Foundations of Autonomous Systems

2.1 The Sense-Plan-Act Paradigm

The Sense-Plan-Act (SPA) architecture forms the foundation of most autonomous systems,
whether robotic or digital[3].

┌─────────────────────────────────────────────────┐

│ Autonomous System Architecture │

├─────────────────────────────────────────────────┤
││

│ SENSORS & DATA │
│ ├─ Environmental sensors │
│ ├─ Internal state monitoring │
│ ├─ External API data sources │

│ └─ User inputs │

│↓│

│ PERCEPTION LAYER │
│ ├─ Data filtering & cleaning │
│ ├─ Feature extraction │
│ ├─ State representation │
│ └─ Anomaly detection │

│↓│
│ ┌──────────────────────────────────────┐ │

│ │ PLANNING & DECISION-MAKING │ │

│ ├──────────────────────────────────────┤ │

│ │ • Goal analysis │ │
│ │ • Action sequence generation │ │
│ │ • Risk assessment │ │
│ │ • Resource allocation │ │

│ └──────────────────────────────────────┘ │
│↓│

│ ACTION EXECUTION │
│ ├─ Tool invocations │
│ ├─ API calls │
│ ├─ System control commands │
│ └─ Feedback mechanisms │

│↓│

│ LEARNING & FEEDBACK │
│ ├─ Outcome evaluation │
│ ├─ Strategy refinement │
│ ├─ Memory update │
│ └─ Loop to Sense (cyclical) │

││
└─────────────────────────────────────────────────┘

Sense Phase:

       Collect real-time data from environment
       Process raw information into meaningful states
       Maintain internal knowledge representation
       Identify deviations from expected patterns

Plan Phase:

       Decompose high-level goals into actionable steps
       Consider multiple solution paths
       Evaluate resource constraints and risks
       Generate ordered sequence of actions

Act Phase:

       Execute planned actions sequentially
       Monitor action outcomes
       Adjust execution based on real-time feedback
       Maintain execution logs for auditing

2.2 Intelligence Requirements

Levels of Intelligence in Autonomous Systems:

Level 1: Reactive Intelligence

       Direct stimulus-response behavior
       No internal state or memory
       Fastest execution
       Example: Thermostat maintaining temperature

Level 2: Deliberative Intelligence

       Goal representation and planning
       Basic reasoning about state transitions
       Short-term memory and context
       Example: Simple scheduling agent

Level 3: Adaptive Intelligence

       Learning from outcomes
       Strategy refinement over time
       Pattern recognition from historical data
       Example: Recommendation engine that improves with use

Level 4: Autonomous Intelligence

       Complex multi-step reasoning
       Uncertainty handling and probabilistic inference
       Collaborative decision-making with other agents
       Example: Autonomous vehicle navigation

Level 5: Agentic Intelligence

       Goal decomposition and abstraction
       Knowledge integration from multiple sources
       Ethical reasoning and constraint satisfaction
       Example: Enterprise workflow automation agent

2.3 Fundamental Differences: Traditional Software vs Agentic Systems

Aspect            Traditional Software             Agentic Systems
Control Flow      Explicit, programmed
Decision          sequences                        Emergent, goal-driven
Making
Error Handling    Rule-based, deterministic        Probabilistic, adaptive

Learning          Predefined exception             Dynamic recovery
                  handling                         strategies
Scalability       Static, requires                 Continuous, runtime
                  redeployment                     learning
Testing           Linear with code                 Emergent from agent
                  complexity                       design
Interpretability  Complete test coverage           Coverage of emergent
                  possible                         behaviors
Deployment        White-box reasoning              Black-box learning
                  visible                          mechanisms
                                                   Probabilistic with
                  Deterministic outcomes           variance

Table 1: Traditional Software vs. Agentic Systems

Part 2: Architecture & Design

Chapter 3: Architectural Frameworks for Agentic AI

3.1 The Eight-Layered Architecture Model

Enterprise-grade agentic systems require a multi-layered architecture addressing technical,
operational, governance, and business requirements[4].

┌────────────────────────────────────────────────────┐

│ Layer 8: Governance & Compliance │
│ ├─ Audit trails & accountability │
│ ├─ Regulatory compliance (GDPR, SOX, etc.) │
│ ├─ Ethical constraints & bias detection │
│ └─ Performance monitoring & reporting │

├────────────────────────────────────────────────────┤

│ Layer 7: Business Logic & Orchestration │
│ ├─ Workflow definition & sequencing │
│ ├─ Process automation rules │
│ ├─ Domain-specific knowledge integration │
│ └─ Multi-agent coordination protocols │

├────────────────────────────────────────────────────┤

│ Layer 6: Reasoning & Decision-Making │
│ ├─ LLM-based reasoning engines │
│ ├─ Probabilistic inference │

│ ├─ Constraint satisfaction │
│ └─ Trade-off analysis │

├────────────────────────────────────────────────────┤

│ Layer 5: Memory & Knowledge Management │
│ ├─ Long-term persistent memory │
│ ├─ Short-term working memory │
│ ├─ Knowledge graphs & semantic search │
│ └─ Context & session management │

├────────────────────────────────────────────────────┤

│ Layer 4: Tool & API Integration │
│ ├─ Function calling interface │
│ ├─ External API connections │
│ ├─ Database access & queries │
│ └─ Real-time data ingestion │

├────────────────────────────────────────────────────┤

│ Layer 3: Perception & Observation │
│ ├─ Sensor data processing │
│ ├─ Data validation & cleaning │
│ ├─ Feature engineering │
│ └─ State representation │

├────────────────────────────────────────────────────┤

│ Layer 2: Infrastructure & Execution │
│ ├─ Compute resources (servers, GPU, TPU) │
│ ├─ Containerization & orchestration │
│ ├─ API gateways & load balancing │
│ └─ Message queuing & async processing │

├────────────────────────────────────────────────────┤

│ Layer 1: Data & Storage Foundation │
│ ├─ Primary databases (SQL, NoSQL) │
│ ├─ Data lakes & warehouses │
│ ├─ Vector stores for embeddings │
│ └─ Cache layers for performance │

└────────────────────────────────────────────────────┘

Layer-by-Layer Responsibilities:

Layer 1: Data & Storage

       Centralized data management
       Support for real-time and batch processing
       High availability and disaster recovery
       Data lineage and governance

Layer 2: Infrastructure & Execution

       Scalable compute provisioning
       Container orchestration (Kubernetes, etc.)
       Service mesh for inter-component communication
       Monitoring and logging infrastructure

Layer 3: Perception & Observation

       Stream processing of sensor data
       Real-time anomaly detection
       Feature computation at scale
       State aggregation from multiple sources

Layer 4: Tool & API Integration

       Function registry and discovery
       Safe API call execution with timeout/retry logic
       Cost tracking and rate limiting
       Security and authentication management

Layer 5: Memory & Knowledge

       Episodic memory (past interactions)
       Semantic memory (domain knowledge)
       Vector embeddings for similarity search
       Dynamic context assembly

Layer 6: Reasoning & Decision-Making

       LLM prompting and response generation
       Multi-step reasoning chains
       Constraint-based optimization
       Confidence scoring and uncertainty quantification

Layer 7: Business Logic & Orchestration

       Workflow definition (DAGs, state machines)
       Error recovery and compensation logic
       Inter-agent communication protocols
       SLA enforcement

Layer 8: Governance & Compliance

       Audit logging of all decisions and actions
       Explainability and interpretability mechanisms
       Bias detection and mitigation
       Regulatory compliance verification

3.2 Critical Architectural Patterns

Pattern 1: Tool-Using Agents

Agents equipped with access to external tools and APIs can accomplish complex tasks by
calling appropriate functions in sequence.

Architecture:

┌────────────────────────────────────────────┐

│ Agent with Tool Use Capability │

├────────────────────────────────────────────┤
││

│ User Query │

│↓│

│ LLM Reasoning Engine │
│ (Decides which tools to invoke) │

│↓│
│ ┌──────────────────────┐ │

│ │ Tool Invocation │ │
│ │ ├─ Web Search │ │
│ │ ├─ Database Query │ │
│ │ ├─ API Calls │ │
│ │ ├─ File Operations │ │
│ │ └─ Computation │ │

│ └──────────────────────┘ │
│↓│

│ Result Aggregation │

│↓│

│ Response Generation │

│↓│

│ User Output │

││
└────────────────────────────────────────────┘

Pattern 2: Multi-Agent Collaboration

Multiple specialized agents coordinate to solve complex problems, each handling distinct
aspects of a domain.

┌─────────────────────────────────────────────┐

│ Multi-Agent System Architecture │

├─────────────────────────────────────────────┤
││
│ ┌──────────────────────────────────────┐ │

│ │ Agent Orchestrator (Coordinator) │ │

│ └──────────────────────────────────────┘ │
│↗↑↖│
│ ┌──────────────────────────────────────┐ │

│ │ Inter-Agent Bus │ │
│ │ (Message queue, shared memory) │ │

│ └──────────────────────────────────────┘ │
│↗↑↖│
│ ┌────────┐ ┌────────┐ ┌────────┐ │

│ │ Agent1 │ │ Agent2 │ │ Agent3 │ │
│ │(Domain)│ │(Domain)│ │(Domain)│ │

│ └────────┘ └────────┘ └────────┘ │
││
└─────────────────────────────────────────────┘

Pattern 3: Memory-Augmented Agents

Agents maintain and leverage persistent memory stores for improved decision-making
across multiple interactions.

┌─────────────────────────────────────────────┐

│ Memory-Augmented Agent │

├─────────────────────────────────────────────┤
││
│ ┌──────────────────────────────────────┐ │

│ │ Working Memory (Current Context) │ │
│ │ ├─ Current task state │ │
│ │ ├─ Immediate history (5-10 turns) │ │
│ │ └─ Active goals │ │

│ └──────────────────────────────────────┘ │
│↑↓│
│ ┌──────────────────────────────────────┐ │

│ │ Reasoning Engine (LLM) │ │

│ └──────────────────────────────────────┘ │
│↑↓│
│ ┌──────────────────────────────────────┐ │

│ │ Persistent Memory Store │ │
│ │ ├─ Knowledge graph │ │
│ │ ├─ Interaction history │ │
│ │ ├─ Domain expertise │ │
│ │ └─ Performance metrics │ │

│ └──────────────────────────────────────┘ │
││
└─────────────────────────────────────────────┘

Chapter 4: Core Components & Technologies

4.1 Large Language Models as Reasoning Engines

Large Language Models (LLMs) form the cognitive core of modern agentic systems.

Why LLMs for Agentic AI:

     1. Natural Language Understanding: Comprehend complex, nuanced instructions
     2. Reasoning Chains: Break down problems into logical steps
     3. Knowledge Synthesis: Combine inform
...
```

<sub>Source: genAI/agentic ai </sub>

## 4. Implement robust error handling and monitoring

```text
4. Scale gradually with architectural patterns
     5. Maintain human oversight for high-impact decisions

Critical Success Factors:

       Clear Objectives: Well-defined goals and success metrics
       Quality Data: Representative training and evaluation data
       Robust Infrastructure: Scalable, reliable systems
       Human Oversight: Appropriate level of human supervision
       Continuous Learning: Regular feedback and improvement cycles

10.2 Your Agentic AI Journey

Beginner Path (Weeks 1-4):

       Understand foundational concepts
       Build your first simple agent (web research)
       Experiment with different LLM models
       Learn prompt engineering fundamentals

Intermediate Path (Months 2-3):

       Implement memory and persistence
       Build multi-step reasoning agents
       Integrate multiple tools and APIs
       Design for specific domain problems

Advanced Path (Months 4-6+):

       Multi-agent system design
       Enterprise deployment patterns
       Optimization for cost and latency
       Governance and compliance frameworks

10.3 Resources & Community

Learning Resources:

       Documentation: OpenAI, Anthropic, LangChain docs
       Courses: Deeplearning.AI, Andrew Ng's ML courses
       Research Papers: arXiv, Conference proceedings
       Community: r/MachineLearning, Discord communities
       Blogs: Industry leaders' technical blogs

Tools & Frameworks:

       LangChain: Python/JS framework for LLM applications
       Claude SDK: Anthropic's official library
       OpenAI API: GPT-4 and other models
       LlamaIndex: RAG and data indexing
       Pydantic AI: Modern AI agent framework

Getting Started Checklist:

       [ ] Set up development environment
       [ ] Choose LLM provider and obtain API key
       [ ] Complete "hello world" agent tutorial
       [ ] Identify a real problem to solve
       [ ] Build and iterate on first agent
       [ ] Join community for feedback and support
       [ ] Plan scaling and deployment strategy
```

<sub>Source: genAI/agentic ai </sub>

## 5. 1 What is Agentic AI?

```text
Agentic AI represents a fundamental shift in artificial intelligence from purely generative
systems to autonomous, goal-oriented agents that can perceive their environment, make
decisions, and take actions with minimal human supervision[1].

Key Definitions:

Agentic AI: Software systems that can autonomously:

       Perceive environmental changes through sensors or data inputs
       Reason about complex problems using available knowledge and models
       Plan sequences of actions to achieve specified objectives
       Execute actions and iterate based on feedback
       Learn and adapt from experience

Autonomous Systems: Systems designed to operate independently in dynamic
environments, making real-time decisions without constant human intervention.

The Transition from Generative to Agentic AI:

Traditional Generative AI (ChatGPT, Claude, etc.) operates reactively:

       Users provide prompts → System generates responses
       Limited to text output and suggestions
       Requires human interpretation and action
       No persistent goal pursuit

Agentic AI operates proactively:

       Systems pursue goals autonomously
       Can call tools, access APIs, and interact with systems
       Maintains context across multiple interactions
       Learns from feedback and refines approaches
       Operates with varying levels of human oversight

Market Context (2025-2026):

According to industry research[2]:

       52% of enterprises using GenAI now deploy AI agents in production
       88% of early adopters report tangible ROI within first 12 months
       25% of companies launching agentic AI pilots in 2025
       Expected to reach 50% company adoption by 2027

1.2 Core Characteristics of Agentic Systems
Agentic systems share several fundamental characteristics that distinguish them from
traditional software:

1. Autonomy & Agency

       Independent decision-making within defined constraints
       Authority to execute actions without explicit human approval
```

<sub>Source: genAI/agentic ai </sub>

## 6. Perception & Environmental Awareness

```text
Real-time data collection from sensors, APIs, or databases
```

<sub>Source: genAI/agentic ai </sub>

## 7. Reasoning & Planning

```text
Multi-step problem decomposition
```

<sub>Source: genAI/agentic ai </sub>

## 8. Goal-Orientation

```text
Clear, measurable objectives
```

<sub>Source: genAI/agentic ai </sub>

## 9. When you login you get “$” prompt, what is the prompt for root?

```text
● The prompt for the root user is typically #.
```

<sub>Source: linux/linux commands</sub>

## 10. If a command hangs, how to stop it and get the prompt back?

```text
● Press Ctrl + C.
```

<sub>Source: linux/linux commands</sub>

