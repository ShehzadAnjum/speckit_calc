<!--
Sync Impact Report:
Version change: 1.0.1 -> 1.0.2 (PATCH: Clarification of OOPs abbreviation)
List of modified principles:
  - Object-Oriented Design Principles (Clarified abbreviation)
Added sections: None
Removed sections: None
Templates requiring updates:
  - .specify/templates/plan-template.md: ⚠ pending
  - .specify/templates/spec-template.md: ⚠ pending
  - .specify/templates/tasks-template.md: ⚠ pending
  - .gemini/commands/sp.adr.toml: ✅ updated (no changes needed, general)
  - .gemini/commands/sp.analyze.toml: ✅ updated (no changes needed, general)
  - .gemini/commands/sp.checklist.toml: ✅ updated (no changes needed, general)
  - .gemini/commands/sp.clarify.toml: ✅ updated (no changes needed, general)
  - .gemini/commands/sp.constitution.toml: ✅ updated (this file)
  - .gemini/commands/sp.git.commit_pr.toml: ✅ updated (no changes needed, general)
  - .gemini/commands/sp.implement.toml: ✅ updated (no changes needed, general)
  - .gemini/commands/sp.phr.toml: ✅ updated (no changes needed, general)
  - .gemini/commands/sp.plan.toml: ✅ updated (no changes needed, general)
  - .gemini/commands/sp.specify.toml: ✅ updated (no changes needed, general)
  - .gemini/commands/sp.tasks.toml: ✅ updated (no changes needed, general)
  - README.md: ⚠ pending
Follow-up TODOs:
  - TODO(RATIFICATION_DATE): Specify the official adoption date.
-->
# Calc Project Constitution

## Core Principles

### I. Test-Driven Development
All new features and bug fixes must be implemented following a Test-Driven Development (TDD) approach. Tests must be written and approved before implementation begins, ensuring a strict Red-Green-Refactor cycle.

### II. Strong Typing and Modern Python
All Python code must adhere to Python 3.12+ standards and utilize type hints extensively to improve code clarity, maintainability, and error detection.

### III. Code Readability
Code must be clean, self-documenting where possible, and easy to understand for any developer. Prioritize clarity over cleverness.

### IV. Architectural Decision Records (ADRs)
Significant architectural and design decisions must be documented using Architectural Decision Records (ADRs) to capture context, alternatives considered, and rationale.

### V. Object-Oriented Design Principles
Adhere to essential Object-Oriented Programming (Object Oriented Programming) principles including SOLID, DRY (Don't Repeat Yourself), and KISS (Keep It Simple, Stupid) to ensure robust and maintainable design.

## Technical Stack

- Python 3.12+ with UV package manager
- pytest for testing
- All project files must be version-controlled using Git.

## Quality Requirements

- All automated tests must pass successfully.
- Achieve and maintain at least 80% code coverage for all new and modified code.
- Utilize dataclasses for defining data structures to enhance type safety and reduce boilerplate.
- All functions must include type hints on parameters and return types.
  - Example: `def add(a: float, b: float) -> float:`
- All functions must include docstrings explaining their purpose and functionality.
  - Example: `"""Add two numbers and return the sum."""`
- Adhere to PEP 8 naming conventions, specifically `lowercase_with_underscores` for function names.
- All code lines must be kept under 100 characters in length.
- Avoid the use of 'magic numbers'; instead, define and use named constants for clarity and maintainability.
  - Bad practice: `if x > 10:`
  - Good practice: `MAX_RETRIES = 10; if x > MAX_RETRIES:`

## Governance

Amendments to this constitution require a documented proposal, review by core maintainers, and a clear migration plan for any affected systems or processes. All changes must follow semantic versioning.

**Version**: 1.0.2 | **Ratified**: TODO(RATIFICATION_DATE): Specify the official adoption date. | **Last Amended**: 2025-11-27
