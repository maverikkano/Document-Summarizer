# Taste (Continuously Learned by [CommandCode][cmd])

[cmd]: https://commandcode.ai/

# tech stack
- Do not assume the project language and tech stack without explicit confirmation from the user. Confidence: 1

# configuration
- Prefer a simple properties file over API CRUD endpoints with auth, schemas, and audit logging for system configuration. Confidence: 0.85

# tech stack
- Use Python + FastAPI with datamodel-code-generator for Pydantic models and built-in Pydantic validation for runtime contract enforcement. Confidence: 0.50

# workflow
- When discussing tech stack choices, present a detailed set of questions with specific options for the user to choose from rather than asking open-endedly. Confidence: 0.75
- Document agreed tech stack decisions in README.md, not in the API contract or separate files. Confidence: 0.65
