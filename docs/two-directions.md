# Two ways to bring AI in

There are two quite different ways to bring AI and a CRM together. Drupal's AI Initiative calls them **"outside AI"** and **"inside AI"** and runs them as two workstreams; WordPress supports both through one shared registry. [Lessons from both](wordpress-and-drupal.md). A third route, [a model run for the CiviCRM community](#a-third-route-a-model-run-for-the-community), could serve either.

```mermaid
flowchart LR
    subgraph OUT["1 · An organisation's own AI uses CiviCRM"]
        direction LR
        U1(["Staff member"]) --> A1["Their AI assistant"] -- "MCP" --> C1("CiviCRM")
    end
    subgraph IN["2 · CiviCRM uses AI"]
        direction LR
        U2(["Staff member"]) --> C2("CiviCRM screen") -- "API key" --> M2["AI model"]
    end
```

=== "1 · Their AI uses CiviCRM"

    - **What happens:** someone asks their own assistant (Claude, ChatGPT, Copilot or a local model) a question, and the assistant uses CiviCRM's tools to answer it.
    - **Who chooses and pays for the model:** the person or organisation, on the plan they already have.
    - **What CiviCRM provides:** a safe connection: sign-in, permissions, a call log and good tools. The open standard for this is **MCP** (Model Context Protocol).
    - **Strengths:** no AI vendor, key or bill inside CiviCRM; works with the assistant staff already use; the assistant can combine CiviCRM with email, documents and other systems.
    - **To manage:** data travels to the person's AI service, so the organisation decides which services are acceptable, and the tools must be safe for any model.

=== "2 · CiviCRM uses AI"

    - **What happens:** someone clicks a button or opens a chat inside CiviCRM, and CiviCRM sends a prompt to an AI provider.
    - **Who chooses and pays for the model:** the site, through an API key stored in CiviCRM and billed per use.
    - **What CiviCRM provides:** an AI provider setting (keys, model choice, spending limits) plus the screens and automations that use it.
    - **Strengths:** works for staff with no AI subscription; AI can be built into particular screens and workflows, such as summaries and auto-filled fields.
    - **To manage:** the site holds keys and pays the bills, and long-running AI tasks need help from outside PHP's request cycle.

## Why both

They serve different people. A development director with an AI subscription wants *their* assistant to see CiviCRM alongside their email and documents. A front-desk volunteer with no AI account wants a "summarise this contact" button. Neither replaces the other.

## What they should share

Both directions need the same **tools**: "find my open cases", "draft a search", "log this activity". Built separately, there would be two sets of permission checks, two audit trails and two ways of previewing changes. WordPress solved this with one registry that both directions use, and [the proposal](path-forward.md) applies the same idea to CiviCRM:

```mermaid
flowchart TB
    A["Their AI assistant"] --> G["MCP gateway"]
    B["Assistant inside CiviCRM"] --> R
    G --> R("One tool registry<br/>permissions · preview · audit")
    R --> C("CiviCRM")
    click R "../path-forward/#one-tool-registry-used-in-both-directions" "The shared tool registry"
    click G "../path-forward/#the-mcp-gateway" "The MCP gateway"
    classDef hub fill:#e0f2f1,stroke:#00897b,stroke-width:2px,color:#004d40
    class R hub
```

## Where the effort goes first

More and more people start their working day in their AI assistant, and reach their email, calendar and CRM through it. Used that way, CiviCRM becomes partly **"headless"**: the assistant is the screen, and CiviCRM is the trusted system of record underneath, with its data, rules and community-built features. Commercial CRMs are adding AI inside their own screens partly to hold on to their users' attention; an open-source project has no such reason.

So the first direction comes first, and gets most of the effort. The second still matters for staff without an AI account and for AI built into particular screens, but how much organisations will want it, once their own assistant can reach CiviCRM, is an open question.

## A third route: a model run for the community

Some organisations want AI but don't want to send their data to a large AI company, and don't have the skills or budget to run a model of their own. For them, one more route has been suggested: **a model run on behalf of the CiviCRM community**, using an open model (for example one served by [Ollama](https://ollama.com)), vetted and maintained by people the community trusts, and offered for a modest monthly fee.

```mermaid
flowchart LR
    U(["Organisation"]) --> X["Their AI assistant,<br/>or a CiviCRM screen"]
    X --> C("CiviCRM")
    X -- "chooses" --> M1["A big AI company's model"]
    X -- "chooses" --> M2["Their own local model"]
    X -- "chooses" --> M3["A model run for the<br/>CiviCRM community"]
```

- **It isn't a third direction.** It's a third *choice of model*, and it could serve both directions: as the assistant an organisation talks to, or as the model behind buttons inside CiviCRM.
- **It stays a choice.** Organisations would still bring their own model if they prefer; this would be one more option, never a requirement.
- **It's an idea, not a plan.** Whether to offer it, who would run it and on what terms is for the Core Team and CiviCRM LLC to decide. It would sit naturally alongside a hosted service such as [Spark](reaching-organisations.md#spark-as-an-on-ramp).
