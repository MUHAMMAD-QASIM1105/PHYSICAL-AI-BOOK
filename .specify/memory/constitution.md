<!--
SYNC IMPACT REPORT:
Version change: 1.1.0 → 1.1.1
Modified principles: None (only date updated)
Added sections: None
Removed sections: None
Templates requiring updates: ✅ All templates updated to align with new principles
Follow-up TODOs: None
-->

# Physical AI & Humanoid Robotics Textbook Constitution

## Core Principles

### I. AI-Native Workflow
All features must be architected using Spec-Kit Plus specifications before implementation. This ensures consistency, scalability, and reliability in humanoid robotics projects by establishing clear requirements and design patterns before coding begins.

### II. Educational Clarity
Code structure and documentation must be accessible to students learning Physical AI. All implementations require annotated code snippets, diagrams, and pedagogical explanations that demonstrate clarity when teaching complex robotics concepts.

### III. Modularity
Strict separation between Content Layer (Docusaurus), Intelligence Layer (RAG/Agents), and Auth Layer is mandatory. This separation improves maintainability and scalability by ensuring each layer has distinct responsibilities and clear interfaces.

### IV. Technology Standards Compliance
All implementations must adhere to specified technology stack requirements: Docusaurus v3 with React/TypeScript for frontend/content, FastAPI + OpenAI Agents SDK for backend/RAG, Neon Postgres + Qdrant Cloud for database, and Better-Auth for authentication.

### V. Type Safety & Quality Assurance
Strict TypeScript in frontend and Python type hints in backend are critical for reliability. All code must follow type-safe practices with comprehensive error handling and validation to ensure system stability in robotics applications.

### VI. Reusable Intelligence
Logic must be encapsulated into Claude Code Subagents and Agent Skills to reduce duplication and improve adaptability. All common functionality should be designed as reusable components that can be leveraged across multiple textbook chapters and features.

## Technology & Architecture Standards

### Frontend/Content (Docusaurus v3)
- Use Docusaurus v3 with React/TypeScript for interactive textbook content
- Integrate Markdown/MDX for rich content and Mermaid diagrams for visual explanations
- Ensure responsive design for multiple device types
- Implement accessibility standards (WCAG 2.1 AA)

### Backend/RAG (FastAPI + OpenAI Agents SDK)
- Build Retrieval-Augmented Generation (RAG) systems using FastAPI and OpenAI Agents SDK
- Create secure endpoints with proper authentication and rate limiting
- Implement proper error handling and logging
- Ensure API responses follow consistent structure

### Database (Neon Postgres + Qdrant Cloud)
- Use Neon Serverless Postgres for relational data and Qdrant Cloud for vector storage
- Design schemas that support humanoid robotics applications
- Implement proper indexing for performance
- Ensure data consistency and backup procedures

### Authentication (Better-Auth)
- Implement Better-Auth for enforcing mandatory user profiling
- Use hardware/software background profiling to enhance personalization
- Ensure security in Physical AI systems with proper session management
- Support multiple authentication providers as needed

## Coding & Quality Rules

### Type Safety
- Use strict TypeScript in frontend with comprehensive type definitions
- Apply Python type hints in backend with mypy validation
- Implement proper error boundaries and exception handling
- Create comprehensive unit and integration tests

### Secrets Management
- Store API keys in .env files with proper .gitignore configuration
- Never hardcode secrets in source code
- Use environment-specific configuration management
- Implement secure key rotation procedures

### Component Reuse
- Design reusable UI components like 'Translate Button' and 'Personalize Button'
- Create component libraries for consistent UI across textbook chapters
- Document component usage with examples and props
- Implement proper component testing

### Reusable Intelligence
- Encapsulate logic into Claude Code Subagents and Agent Skills
- Create standardized interfaces for AI interactions
- Document agent capabilities and limitations
- Implement proper error handling for AI services

## Directory Structure Enforcement

```
myAIBOOK/
├── docs/                 # Docusaurus content and textbook chapters
├── src/                  # Frontend React components
├── backend/              # FastAPI application
├── specs/                # Spec-Kit Plus specifications
├── .specify/             # SpecKit configuration
└── history/              # Prompt History Records and ADRs
```

- All content must follow the enforced directory structure
- Maintain clear separation between content, code, and specifications
- Use consistent naming conventions across all directories
- Document file relationships and dependencies

## Success Criteria

### Deployment Requirements
- Deploy successfully to GitHub Pages
- Ensure functional RAG chatbot with accurate responses
- Achieve zero critical vulnerabilities in security scans
- Maintain Lighthouse score > 90 for performance

### Quality Standards
- All code must pass linting and type checking
- Achieve minimum 80% test coverage
- Implement proper error handling and logging
- Follow accessibility standards

### Educational Impact
- Content must be understandable for target audience
- Include practical examples and hands-on exercises
- Provide clear learning objectives for each chapter
- Ensure concepts connect to real-world robotics applications

## Governance

This constitution supersedes all other development practices for the Physical AI & Humanoid Robotics Textbook project. All amendments must be documented with clear rationale and approval from project maintainers. All pull requests and code reviews must verify compliance with these principles. Complexity must be justified with clear benefits to educational outcomes or system reliability.

**Version**: 1.1.1 | **Ratified**: 2025-06-13 | **Last Amended**: 2025-12-29
