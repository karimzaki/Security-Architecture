# Publication governance — WordPress and LinkedIn

This is a proposed private editorial workflow. Nothing here is published, and existing repository visibility must not change as part of content preparation.

## Source to publication

```mermaid
flowchart LR
    A["Private technical source"] --> B["Project or concept brief"]
    B --> C["Technical and privacy review"]
    C --> D{"Approved for release?"}
    D -- No --> B
    D -- Yes --> E["Sanitized article and media"]
    E --> F["WordPress draft and preview"]
    F --> G{"Owner approves final copy?"}
    G -- No --> E
    G -- Yes --> H["Publish approved article"]
    H --> I["LinkedIn project or concept post"]
    I --> J["Record public URL and schedule review"]
```

## Repository boundaries

| Layer | Purpose |
|---|---|
| Technical folders | Source of truth for guides, runbooks, configurations, scripts and queries |
| Portfolio project briefs | Editorial summaries, source pointers and public-copy drafts |
| Master catalog | Ownership, topic, type, status and future publication URL |
| WordPress / LinkedIn | Approved sanitized public material only; no private-repository links or customer resources |

## Release checklist

1. Scope article and type (reference project, reference design, concept series). Verify that any claimed real-world contribution is true and authorized.
2. Check source and media for secrets, customer/tenant identifiers, addresses, identifiers, logs, user/device names, metadata, URLs, proprietary content and real evidence. Check prior versions if actual repository exposure is contemplated. A private repository does not make all content publishable.
3. Check official current Microsoft documentation, version/support/licensing details, query schema and safety. Record the source revision and review date; parser check is separate from test execution.
4. Prepare a standalone public draft; replace private navigation links with appropriate public official sources or a separately reviewed public artifact. Export Mermaid/SVG or image after checking every label; add alt text. Strip placeholders and internal paths from final post.
5. Preview WordPress layout, headings, excerpt, category, accessibility, code, diagrams and links. Keep as draft until authorized.
6. Approve LinkedIn project/concept text, skills and public URL; avoid claiming customer names, quantified outcomes, employment affiliation or unverified results. Publish only with explicit approval.
7. Record public URLs, release date, reviewer and next review date in the catalog. Correct stale technical information and update public content through approved change control.

## States

Draft → Technical review → Privacy and ownership review → Approved → Scheduled → Published → Review due / Retired. Maintain traceable approval. Do not publish or schedule anything automatically without authorization.
