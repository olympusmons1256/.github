# Engineering Guide

## Development Workflow
- Local Environment: Standardized via Docker.
- Testing: Prioritization of integration and unit tests for core business logic and interaction patterns.
- Documentation: Use of a /docs folder within repositories for technical specifications and asset pipelines.

## Pull Requests
- Titles: Must include a reference to the relevant task or issue.
- Body: Focus on the technical implementation, architectural impact, and performance implications.
- Merging: Squash and merge is preferred to keep the main branch history linear and readable.

## Security & Governance
- Secrets: Managed exclusively through environment variables or secure vaults.
- Access: Principle of Least Privilege for all outside collaborators.
- Compliance: Continuous monitoring via Dependabot for security vulnerabilities.
