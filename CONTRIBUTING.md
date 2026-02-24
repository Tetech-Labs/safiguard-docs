# Contributing to SafiGuard Documentation

Thank you for your interest in contributing to SafiGuard's documentation! This guide will help you get started and ensure your contributions align with our standards.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Getting Started](#getting-started)
- [Documentation Standards](#documentation-standards)
- [File Organization](#file-organization)
- [Markdown Style Guide](#markdown-style-guide)
- [Mermaid Diagrams](#mermaid-diagrams)
- [Pull Request Process](#pull-request-process)
- [Issue Reporting](#issue-reporting)

---

## Code of Conduct

By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md). Please read it before contributing.

---

## How Can I Contribute?

### Reporting Documentation Issues

- **Missing information**: If you notice gaps in the documentation, open an issue.
- **Incorrect information**: If something is wrong or outdated, let us know.
- **Unclear explanations**: If something is confusing, we want to improve it.
- **Broken links**: Report any dead links you encounter.

### Improving Existing Documentation

- Fix typos and grammatical errors
- Improve clarity of explanations
- Add missing examples or code snippets
- Update outdated information
- Add diagrams for complex concepts

### Writing New Documentation

- Tutorials for specific use cases
- Integration guides for third-party tools
- Translated documentation
- FAQ entries

---

## Getting Started

### Prerequisites

- Git installed on your machine
- A GitHub account
- Basic knowledge of Markdown
- (Optional) Node.js for linting tools

### Setup

1. **Fork the repository** on GitHub.

2. **Clone your fork**:

   ```bash
   git clone https://github.com/<your-username>/safiguard-docs.git
   cd safiguard-docs
   ```

3. **Install linting tools** (optional but recommended):

   ```bash
   npm install -g markdownlint-cli
   ```

4. **Create a feature branch**:

   ```bash
   git checkout -b docs/your-improvement
   ```

5. **Make your changes** and verify them:

   ```bash
   markdownlint 'docs/**/*.md' '*.md'
   ```

6. **Commit and push**:

   ```bash
   git add .
   git commit -m "docs: describe your change"
   git push origin docs/your-improvement
   ```

7. **Open a Pull Request** against the `main` branch.

---

## Documentation Standards

### General Principles

- **Accuracy**: All technical information must be correct and up-to-date.
- **Clarity**: Write for developers who may be new to Stellar/Soroban or parametric insurance.
- **Completeness**: Include all necessary context, prerequisites, and examples.
- **Consistency**: Follow existing patterns and conventions throughout.

### Audience

Our documentation serves multiple audiences:

| Audience | Content Focus |
|----------|--------------|
| Developers | API references, integration guides, smart contract docs |
| Operators | Oracle setup, deployment, monitoring guides |
| Users | Insurance purchase guides, wallet setup, claim tracking |
| Contributors | Architecture docs, ADRs, development setup |

### Language Guidelines

- Use **American English** spelling conventions.
- Write in the **second person** ("you") for guides and tutorials.
- Use **active voice** whenever possible.
- Avoid jargon without first defining it or linking to the glossary.
- Keep sentences concise. Aim for one idea per sentence.

---

## File Organization

```
docs/
  architecture/     # System design and technical architecture
  guides/           # How-to guides and tutorials
  api/              # API and SDK reference documentation
  diagrams/         # Mermaid diagram source files
  templates/        # ADR and RFC templates
  glossary.md       # Terminology definitions
```

### Naming Conventions

- Use **lowercase** with **hyphens** for file names: `getting-started.md`
- Use descriptive names that reflect the content
- Keep file names concise but meaningful

---

## Markdown Style Guide

### Headers

- Use ATX-style headers (`#`, `##`, `###`).
- Include a blank line before and after headers.
- Do not skip header levels (e.g., do not go from `#` to `###`).
- Each document must have exactly one `#` (H1) header at the top.

### Code Blocks

- Always specify the language for syntax highlighting:

  ````markdown
  ```rust
  fn example() -> Result<(), Error> {
      Ok(())
  }
  ```
  ````

- Use inline code for short references: `function_name`, `variable`, `file.rs`.

### Tables

- Use tables for structured data.
- Align columns for readability in source.
- Include a header row.

```markdown
| Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Data     | Data     | Data     |
```

### Links

- Use relative links for internal documentation: `[Overview](../architecture/overview.md)`
- Use descriptive link text (not "click here")
- Verify all links are valid before submitting

### Lists

- Use `-` for unordered lists.
- Use `1.` for ordered lists (let Markdown auto-number).
- Indent nested lists with 2 spaces.

### Images and Diagrams

- Prefer Mermaid diagrams over static images when possible.
- Place static images in a `docs/images/` directory if needed.
- Always include alt text for images.

---

## Mermaid Diagrams

We use [Mermaid](https://mermaid.js.org/) for diagrams. These render natively on GitHub.

### Example

````markdown
```mermaid
graph TD
    A[Frontend] --> B[Backend API]
    B --> C[Soroban Contracts]
    C --> D[Stellar Network]
```
````

### Guidelines

- Keep diagrams simple and focused.
- Use descriptive node labels.
- Add a brief text description above or below the diagram for accessibility.
- Store standalone diagrams in `docs/diagrams/`.

---

## Pull Request Process

### Before Submitting

1. **Lint your changes**: Run `markdownlint` on modified files.
2. **Check links**: Verify all internal and external links work.
3. **Preview**: Review your changes in a Markdown preview tool.
4. **Test code snippets**: Ensure all code examples are correct and runnable.

### PR Requirements

- **Title**: Use conventional commit format: `docs: brief description`
- **Description**: Explain what you changed and why.
- **Size**: Keep PRs focused. One topic per PR is preferred.
- **Reviews**: At least one maintainer review is required before merging.

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
docs: add oracle operator troubleshooting section
docs: fix broken links in architecture overview
docs: update premium calculation formula
```

---

## Issue Reporting

### Documentation Improvement Issues

Use the [documentation improvement template](.github/ISSUE_TEMPLATE/docs-improvement.md) when filing issues.

### What to Include

- **Current state**: What does the documentation currently say (or not say)?
- **Expected state**: What should it say?
- **Location**: Which file(s) need changes?
- **Context**: Why is this change important?

---

## Recognition

All contributors are recognized in our project. Thank you for helping make SafiGuard's documentation better for everyone!

---

## Questions?

If you have questions about contributing, feel free to:

- Open a [GitHub Discussion](https://github.com/Tetech-Labs/safiguard-docs/discussions)
- Ask in our [Discord](https://discord.gg/safiguard) `#docs` channel
- Email us at docs@tetech-labs.com

---

*Thank you for contributing to SafiGuard documentation!*
