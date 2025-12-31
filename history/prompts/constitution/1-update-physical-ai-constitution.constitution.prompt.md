---
id: 1
title: Update Physical AI Constitution
stage: constitution
date: 2025-12-29
surface: agent
model: Qwen
feature: none
branch: main
user: user
command: /sp.constitution project:"Physical AI & Humanoid Robotics Textbook", Core Principles
labels: ["constitution", "governance", "spec-kit-plus"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
tests:
 - none
---

## Prompt

```text
/sp.constitution  project:"Physical AI & Humanoid Robotics Textbook", Core Principles
•AI-Native Workflow Prompt: "Explain the importance of architecting features using Spec-Kit Plus specifications before implementation. Provide examples of how this workflow ensures consistency, scalability, and reliability in humanoid robotics projects."
•Educational Clarity Prompt: "Write a pedagogical explanation of how code structure can be made accessible to students learning Physical AI. Include annotated code snippets and diagrams that demonstrate clarity in teaching complex robotics concepts."
•Modularity Prompt: "Describe the modular separation between Content Layer (Docusaurus), Intelligence Layer (RAG/Agents), and Auth Layer. Use analogies and diagrams to show why strict separation improves maintainability and scalability."
⚙️ Technology & Architecture Standards
•Frontend/Content (Docusaurus v3) Prompt: "Create a chapter explaining how Docusaurus v3 with React/TypeScript can be used to build interactive textbook content. Include examples of Markdown/MDX integration and Mermaid diagrams for visual explanations."
•Backend/RAG (FastAPI + OpenAI Agents SDK) Prompt: "Explain how FastAPI integrates with OpenAI Agents SDK to build a Retrieval-Augmented Generation (RAG) system. Provide a step-by-step example of setting up endpoints and connecting them to the intelligence layer."
•Database (Neon Postgres + Qdrant Cloud) Prompt: "Write a detailed explanation of how Neon Serverless Postgres and Qdrant Cloud can be combined for relational and vector storage in humanoid robotics applications. Include schema examples and query demonstrations."
•Authentication (Better-Auth) Prompt: "Explain the role of Better-Auth in enforcing mandatory user profiling. Show how hardware/software background profiling enhances personalization and security in Physical AI systems."
🧑‍💻 Coding & Quality Rules
•Type Safety Prompt: "Discuss why strict TypeScript in frontend and type hints in Python backend are critical for reliability. Provide examples of type-safe code versus unsafe code."
•Secrets Management Prompt: "Explain best practices for managing API keys using .env files. Show a case study of what can go wrong if secrets are hardcoded."
•Component Reuse Prompt: "Demonstrate how reusable UI components like 'Translate Button' and 'Personalize Button' can be implemented once and reused across multiple textbook chapters."
•Reusable Intelligence Prompt: "Write a section on encapsulating logic into Claude Code Subagents and Agent Skills. Provide a practical example of how reusable intelligence reduces duplication and improves adaptability."
📂 Directory Structure Enforcement
•Prompt: "Explain the enforced directory structure (/docs, /src, /backend, /specs) and why it is essential for collaboration and scalability. Provide a visual map of how files interact across layers."
🎯 Success Criteria
•Prompt: "Define the success criteria for the textbook project: GitHub Pages deployment, functional RAG chatbot, zero critical vulnerabilities, and Lighthouse score > 90. Provide a checklist and testing methodology for each criterion."
Core Principles
•AI-Native Workflow Prompt: "Explain the importance of architecting features using Spec-Kit Plus specifications before implementation. Provide examples of how this workflow ensures consistency, scalability, and reliability in humanoid robotics projects."
•Educational Clarity Prompt: "Write a pedagogical explanation of how code structure can be made accessible to students learning Physical AI. Include annotated code snippets and diagrams that demonstrate clarity in teaching complex robotics concepts."
•Modularity Prompt: "Describe the modular separation between Content Layer (Docusaurus), Intelligence Layer (RAG/Agents), and Auth Layer. Use analogies and diagrams to show why strict separation improves maintainability and scalability."
⚙️ Technology & Architecture Standards
•Frontend/Content (Docusaurus v3) Prompt: "Create a chapter explaining how Docusaurus v3 with React/TypeScript can be used to build interactive textbook content. Include examples of Markdown/MDX integration and Mermaid diagrams for visual explanations."
•Backend/RAG (FastAPI + OpenAI Agents SDK) Prompt: "Explain how FastAPI integrates with OpenAI Agents SDK to build a Retrieval-Augmented Generation (RAG) system. Provide a step-by-step example of setting up endpoints and connecting them to the intelligence layer."
•Database (Neon Postgres + Qdrant Cloud) Prompt: "Write a detailed explanation of how Neon Serverless Postgres and Qdrant Cloud can be combined for relational and vector storage in humanoid robotics applications. Include schema examples and query demonstrations."
•Authentication (Better-Auth) Prompt: "Explain the role of Better-Auth in enforcing mandatory user profiling. Show how hardware/software background profiling enhances personalization and security in Physical AI systems."
🧑‍💻 Coding & Quality Rules
•Type Safety Prompt: "Discuss why strict TypeScript in frontend and type hints in Python backend are critical for reliability. Provide examples of type-safe code versus unsafe code."
•Secrets Management Prompt: "Explain best practices for managing API keys using .env files. Show a case study of what can go wrong if secrets are hardcoded."
•Component Reuse Prompt: "Demonstrate how reusable UI components like 'Translate Button' and 'Personalize Button' can be implemented once and reused across multiple textbook chapters."
•Reusable Intelligence Prompt: "Write a section on encapsulating logic into Claude Code Subagents and Agent Skills. Provide a practical example of how reusable intelligence reduces duplication and improves adaptability."
📂 Directory Structure Enforcement
•Prompt: "Explain the enforced directory structure (/docs, /src, /backend, /specs) and why it is essential for collaboration and scalability. Provide a visual map of how files interact across layers."
🎯 Success Criteria
•Prompt: "Define the success criteria for the textbook project: GitHub Pages deployment, functional RAG chatbot, zero critical vulnerabilities, and Lighthouse score > 90. Provide a checklist and testing methodology for each criterion."
```

## Response snapshot

Updated the Physical AI & Humanoid Robotics Textbook constitution with today's date (2025-12-29) and incremented the version from 1.1.0 to 1.1.1. The constitution already contained all the specified principles and standards, so the update mainly involved refreshing the amendment date and updating the Sync Impact Report at the top of the file. The following areas were validated:

1. Core Principles (AI-Native Workflow, Educational Clarity, Modularity, etc.)
2. Technology & Architecture Standards (Docusaurus v3, FastAPI, Neon Postgres, etc.)
3. Coding & Quality Rules (Type Safety, Secrets Management, etc.)
4. Directory Structure Enforcement
5. Success Criteria
6. Governance section

The dependent templates (plan, spec, tasks) were checked for consistency and are properly aligned with the constitution's requirements.

## Outcome

- ✅ Impact: Updated constitution with current date and version
- 🧪 Tests: No tests required for documentation update
- 📁 Files: .specify/memory/constitution.md updated
- 🔁 Next prompts: Ready to create feature specifications based on updated constitution
- 🧠 Reflection: Constitution is well-structured and aligned with project goals

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Begin feature specification using updated constitution