# Adding AI to CiviCRM

<p class="lead"><strong>How CiviCRM can add AI capabilities safely and sustainably, building on what WordPress and Drupal have already learned.</strong></p>

!!! info "A discussion draft"
    These pages are a starting point for a community conversation, not a statement of CiviCRM's direction, which belongs to the Core Team and the community. Every page has a comment box at the bottom. Corrections, objections and better ideas are all welcome.

## Three ways to bring AI in

1. **An organisation's own AI uses CiviCRM.** The assistant staff already use (Claude, ChatGPT, Copilot or a local model) connects to CiviCRM and works with it. This comes first, because more and more people reach their systems through their own assistant.
2. **CiviCRM hosts a trusted AI that uses CiviCRM.** The CiviCRM project runs a vetted, open model for organisations that want AI but not a large AI company, and it works with CiviCRM under the covers. It builds on the first.
3. **CiviCRM uses AI.** A button or chat inside CiviCRM calls an AI model the site has chosen.

Numbered in order of priority. [More](two-directions.md)

## In brief

- **WordPress and Drupal have both built ways 1 and 3**, and they've settled on similar patterns: shared foundations first, features optional, one registry of capabilities serving both. [More](wordpress-and-drupal.md)
- **CiviCRM can apply the same patterns** as a small set of building blocks, delivered as extensions first: one tool registry, a secure connection for outside assistants, one AI provider setting, and shared safety rules. [More](path-forward.md)
- **Organisations need to be able to find it.** Most will meet CiviCRM through the AI assistant they already use, so the pieces need to reach them there: skills, AI assistants' directories, and hosted CiviCRM. [More](reaching-organisations.md)
- **AI stays optional, and organisations bring their own model.** CiviCRM never picks an AI vendor or pays for anyone's AI, and a site that wants no AI changes nothing.
- **Extensions first, core when ready.** This is CiviCRM's long-standing LExIM practice ("Leap by Extension, Iterate by Month"): new capabilities prove themselves as optional extensions before anything is considered for core. [More](path-forward.md#order-of-work)

## How the pieces fit

Click any box to read more.

```mermaid
flowchart LR
    subgraph OUT["1 · An organisation's own AI uses CiviCRM"]
        A["Their AI assistant<br/>Claude, ChatGPT, Copilot,<br/>or a local model"]
    end
    subgraph HOST["2 · CiviCRM hosts a trusted AI"]
        H["Trusted AI hosted by<br/>the CiviCRM project<br/>open model · vetted"]
    end
    subgraph IN["3 · CiviCRM uses AI"]
        B["A button or chat<br/>inside CiviCRM"]
        P["AI provider setting<br/>key · model · spending limit"]
    end
    G["MCP gateway<br/>sign-in · permissions · call log"]
    R["One shared tool registry<br/>permissions · preview · audit"]
    K["Tool packs<br/>fundraising · cases · events"]
    C["CiviCRM<br/>APIv4 · SearchKit"]
    B --> R
    B -.-> P
    A --> G
    H --> G
    G --> R
    K --> R
    R --> C
    click A "two-directions/" "Three ways to bring AI in"
    click B "two-directions/" "Three ways to bring AI in"
    click H "two-directions/#2-a-trusted-ai-hosted-by-the-civicrm-project" "A trusted AI hosted by the CiviCRM project"
    click G "path-forward/#the-mcp-gateway" "The MCP gateway"
    click P "path-forward/#an-ai-provider-setting" "The AI provider setting"
    click R "path-forward/#one-tool-registry-used-in-both-directions" "The shared tool registry"
    click K "capabilities/#extensions-that-could-provide-them" "Tool packs"
    click C "capabilities/" "What AI could do in CiviCRM"
    classDef hub fill:#e0f2f1,stroke:#00897b,stroke-width:2px,color:#004d40
    class R hub
```

## Explore

<div class="grid cards" markdown>

-   :material-swap-horizontal:{ .lg .middle } **[Three ways to bring AI in](two-directions.md)**

    ---

    An organisation's own AI using CiviCRM, a trusted AI hosted by the CiviCRM project, and CiviCRM using AI. Different people, different strengths.

-   :material-handshake-outline:{ .lg .middle } **[Lessons from WordPress and Drupal](wordpress-and-drupal.md)**

    ---

    What both projects built, the patterns they share, and the PHP libraries CiviCRM can reuse.

-   :material-layers-triple-outline:{ .lg .middle } **[Proposed building blocks](path-forward.md)**

    ---

    One tool registry for every route, CMS-neutral foundations, shared safety rules, and how to organise the work.

-   :material-bullhorn-outline:{ .lg .middle } **[Reaching organisations](reaching-organisations.md)**

    ---

    Skills, AI assistants' directories and hosting: how organisations find these capabilities through the AI they already use.

-   :material-puzzle-outline:{ .lg .middle } **[What AI could do in CiviCRM](capabilities.md)**

    ---

    Fifteen capabilities, and the extensions that could provide them.

-   :material-account-group-outline:{ .lg .middle } **[For organisations](existing-users.md)**

    ---

    What changes, and what never does, [for current users](existing-users.md) and [for organisations choosing a CRM](new-organisations.md).

-   :material-shield-check-outline:{ .lg .middle } **[Principles](why.md)**

    ---

    Optional always, bring your own model, the AI acts as you, preview before change.

</div>
