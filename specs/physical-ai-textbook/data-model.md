# Data Model: Physical AI & Humanoid Robotics Textbook (Phase 1: Foundation & Deployment)

## Entities

### Textbook Module
- **id**: string (unique identifier)
- **title**: string (e.g., "Theory of Physical AI", "Simulation Environments", "Hardware Integration", "Applications")
- **description**: string (brief overview of the module content)
- **weeks**: array of Curriculum Week entities
- **order**: number (sequence in the curriculum)

### Curriculum Week
- **id**: string (unique identifier)
- **module_id**: string (reference to parent module)
- **week_number**: number (1-13, position within the course)
- **title**: string (e.g., "Introduction to Physical AI", "ROS 2 Architecture")
- **learning_objectives**: array of string (what students should learn)
- **content_pages**: array of Content Page entities
- **prerequisites**: array of string (what knowledge is needed)

### Content Page
- **id**: string (unique identifier)
- **week_id**: string (reference to parent week)
- **title**: string (title of the chapter/section)
- **content**: string (MDX content)
- **learning_outcomes**: array of string (what students will be able to do after reading)
- **prerequisites**: array of string (what knowledge is needed)
- **core_concepts**: array of string (key concepts covered)
- **diagrams**: array of string (Mermaid diagrams included)
- **code_examples**: array of string (code snippets included)
- **order**: number (sequence within the week)

### Navigation Structure
- **id**: string (unique identifier)
- **name**: string (display name in sidebar)
- **path**: string (URL path to the content)
- **parent_id**: string (reference to parent navigation item, null for top-level)
- **order**: number (position in navigation)
- **type**: string (e.g., "module", "week", "page")
- **children**: array of Navigation Structure entities (sub-items)