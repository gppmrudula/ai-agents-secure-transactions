# ai-agents-secure-transactions
Building trustworthy AI agents for secure transactions in an ongoing research that combines automated workflows with human behavior analysis to reduce risk in financial systems.


📌 Summary

This ongoing research project explores how AI agents can handle secure financial transactions under different levels of user trust. The agent operates in two distinct modes:

Recommendation mode – the agent searches, filters, and recommends top results, leaving the decision to the user.

Autonomous mode – when selected by the user, the agent skips approvals and directly purchases the item on their behalf.

By studying these modes, we aim to understand how much users trust AI agents with financial autonomy, and then evaluate the effectiveness of agents that balance automation with human expectations.


⚠️ Note: This is a research project. No data or proprietary systems are included. The focus is on architecture, methodology, and experimental results.


🔎 Research Focus

Delegation & trust: How risk, urgency, and price affect willingness to let an agent buy directly.

Behavior analysis: Understanding when people prefer recommendations vs. full delegation.

UX & prompts: Designing effective ways for agents to ask for requirements with minimal friction.

Evaluation metrics: Accuracy, false approvals/blocks, latency, and user satisfaction.

Generalization: Extending insights to other high-stakes tasks (e.g., travel bookings, registrations).


🎯 Objectives

Build agents that can recommend or autonomously purchase depending on user choice.

Study user trust levels across low- and high-risk scenarios.

Incorporate human approval gates only for medium- to high-risk actions.

Develop a flexible architecture to support e-commerce, course registration, and entertainment use cases.


⚙️ Tech Stack

Languages & Tools: Python, FastAPI, Docker

Agent Framework: Custom planner–executor–critic pipeline

LLMs: ChatGPT and pluggable model APIs

Infrastructure: Redis/SQLite for state tracking


🚀 Implementation Highlights

Currently designing agent workflows that can switch between recommendation-only and autonomous purchase modes.

Using structured JSON parsing of free-text prompts to capture budget, features, urgency, and risk level.

Experimenting with a mock payment integration (Visa Intelligent Commerce simulation) to test real purchase flows.

Developing prompt templates and interaction flows to make inputs simple and repeatable for participants.

Adding human approval gates only for high-risk or unusual transactions.


📊 Expected Results & Value

Trust insights: Understand how people delegate decision-making to AI in different risk settings.

Risk awareness: Explore user comfort with autonomous purchases vs. controlled recommendations.

Practicality: Provide a working proof-of-concept of AI shopping/transaction agents.

Scalability: Expandable design to add more domains like travel, education, or healthcare.


⚠️ Challenges & Limitations

Getting users to fully trust autonomous transactions.

Balancing low latency with secure validation.

Ensuring the agent generalizes across diverse product domains.


🔮 Future Scope

Expand behavioral datasets for deeper insights into trust dynamics.

Build a user-facing dashboard for toggling risk modes and tracking agent decisions.

Integrate real e-commerce APIs for higher fidelity testing.

Extend agent logic to other high-stakes domains like healthcare or identity systems.
