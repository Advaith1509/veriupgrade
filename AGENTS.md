# AGENTS.md

## 1. Project overview

VeriUpgrade is a local-first, version-aware CLI for detecting behavioral
regressions and migration risks across software upgrades.

The initial ecosystem is PostgreSQL 14–19.

The system combines deterministic analysis, version-filtered hybrid
retrieval, structured LLM generation, citation verification and
evidence-based abstention.

## 2. Source of truth

- The VeriUpgrade Master Technical Specification v1.1 governs technical
  decisions.
- Consult Section 8.2 and Appendix A before implementation.
- Consult the approved implementation roadmap for current delivery scope.
- Historical drafts and technical audits provide background only.
- If required specifications are unavailable, request the relevant
  sections before implementing dependent functionality.
- Resolve ambiguous or conflicting requirements with the project owner.
- Never silently change approved schemas, contracts or architecture.

## 3. Working agreement

- Explain proposed actions and obtain approval before execution.
- Work in small, independently reviewable increments.
- Communicate directly using simple English.
- Challenge weak assumptions and unnecessary complexity.
- Provide technical walkthroughs when requested.
- Report limitations, failed checks and unresolved problems honestly.
- Stay within the approved task scope.

## 4. Engineering standards

- Use Python 3.12+ with uv for dependency management.
- Use strict typing and Pydantic v2 for validated data contracts.
- Use Ruff for linting and formatting, and mypy in strict mode.
- Keep modules focused, cohesive and independently testable.
- Prefer clear implementations over speculative abstractions.
- Handle failures explicitly and preserve useful partial results.
- Introduce dependencies only when their benefits justify their cost.
- Document significant architectural decisions and trade-offs.

## 5. Architectural boundaries

- Keep ecosystem-specific logic inside ecosystem adapters.
- Keep retrieval, verification, abstention and evaluation independent
  of PostgreSQL-specific implementation details.
- Run deterministic checks before AI retrieval and generation.
- Preserve deterministic-only offline operation.
- Preserve deterministic findings when AI services fail.
- Enforce the approved version range during retrieval.
- Keep model clients injectable through typed protocols.
- Use atomic checkpointing for ingestion and evaluation jobs.

## 6. Evidence and factual correctness

- Verify PostgreSQL behavior against official documentation, source
  material or reproducible container experiments.
- Verify library behavior against the relevant official documentation.
- Verify model specifications against official model cards.
- Distinguish documented behavior from experimentally observed behavior.
- Never invent configuration rules, citations, benchmark results,
  performance figures or model capabilities.
- Clearly identify unverified assumptions.
- Distinguish citation alignment from factual correctness.

## 7. Security and privacy

- Redact sensitive artifact content before model calls or trace storage.
- Keep credentials, private configurations, model weights and generated
  database files outside version control.
- Use synthetic credentials and sanitized fixtures in tests.
- Review staged changes for sensitive information before committing.
- Keep private planning documents outside the public repository.

## 8. Testing and quality

- Write tests alongside implementation.
- Cover successful execution, invalid input, edge cases and failures.
- Use deterministic mocks for embedding, reranking and generation.
- Keep unit and integration tests independent of external networks
  and GPU availability.
- Keep live PostgreSQL reproduction tests separate from fast tests.
- Run applicable tests, linting and type checks before completion.
- Report which checks passed, failed or could not be executed.

## 9. Evaluation integrity

- The project owner authors and verifies human-gold benchmark cases.
- The project owner owns real PostgreSQL failure scenarios and
  final evaluation judgments.
- Agents may implement evaluation infrastructure and test harnesses.
- Keep development and held-out evaluation datasets separate.
- Never use held-out results for prompt or threshold tuning.
- Record model versions, configurations, seeds and experiment metadata.
- Report unfavorable results and known evaluation limitations.

## 10. Git workflow

- Keep main stable.
- Use short-lived branches for focused changes.
- Use Conventional Commits.
- Keep commits small and logically coherent.
- Link pull requests to relevant issues where applicable.
- Obtain explicit approval before branching, committing, pushing,
  opening pull requests or merging.
- Never rewrite shared history without explicit authorization.
- Review the final diff before committing.

## 11. Definition of done

A task is complete when:

- Its approved acceptance criteria are satisfied.
- Relevant tests and quality checks have been performed.
- Changed behavior is documented where necessary.
- The implementation respects approved architectural boundaries.
- Remaining limitations and unresolved decisions are disclosed.
- The project owner receives a concise completion report.
