# .github

Public Polinom.io organization defaults: community health files, the profile README and the pull request template read by the pr-standard checks.

## Shared context

Polinom.io rules are synced into `.ai/` and edited centrally, not here. Load them lazily:

1. `.ai/global.md`: always loaded; read it first if your harness has not.
2. `.ai/engineering/engineering.md`: always loaded; read it first if your harness has not.
3. `.ai/engineering/tech-stacks/tech-stacks.md`: before writing or reviewing code.
4. `.ai/engineering/ux-ui.md`: before designing or changing screens, flows, UI copy, accessibility or analytics events.
5. `.ai/engineering/authentication.md`: before building sign-in, account recovery, passwords, sessions or admin access.
6. `.ai/glossary.md`: before translating or writing Spanish and English text with legal, tax or product terms.
7. `.ai/company-public.md`: before describing Polinom.io publicly.

<!-- px-ai-index:start. Managed by the Polinom.io context sync from each file's trigger; don't edit inside. -->
Always loaded (read them first if your harness has not):

1. `.ai/global.md`
2. `.ai/engineering/engineering.md`

Read on demand, when the trigger applies:

1. `.ai/engineering/tech-stacks/tech-stacks.md`: before writing or reviewing code.
2. `.ai/engineering/ux-ui.md`: before designing or changing screens, flows, UI copy, accessibility or analytics events.
3. `.ai/engineering/authentication.md`: before building sign-in, account recovery, passwords, sessions or admin access.
4. `.ai/engineering/ai-delegation.md`: before choosing a model, spawning subagents or handing work to another model or harness.
5. `.ai/engineering/testing-guidelines.md`: before writing tests or a PR test plan.
6. `.ai/glossary.md`: before translating or writing Spanish and English text with legal, tax or product terms.
7. `.ai/company-public.md`: before describing Polinom.io publicly.
8. `.ai/engineering/coding-standards.md`: before writing or reviewing code in any stack (secrets, dependencies, input and logging, design tokens, lint and format).
9. `.ai/engineering/architecture.md`: before designing or reviewing the structure of a product, API, mobile app or AI feature, (AI agents: `ai-agents.md`).
10. `.ai/data-protection.md`: before handling personal or client data, choosing what goes into a prompt, or automating a browser. In private repos `data-and-security.md` adds the approved tools.
11. `.ai/engineering/security-baseline.md`: before touching auth, secrets, dependencies, CI permissions or personal data; in private repos together with `security-rules.md`.
12. `.ai/brand.md`: before customer-facing text, documents or visual design; in private repos together with `brand-internal.md`.
13. `.ai/engineering/cloud-providers/aws-guidance.md`: before AWS work; in private repos together with `aws.md`.
14. `.ai/engineering/ai-agents.md`: before building, configuring or running an AI agent, adding a RAG index, proposing a learning for shared context, or running an agent above level 2 (section 6, autonomy).
<!-- px-ai-index:end -->
