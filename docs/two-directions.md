# Three ways to bring AI in

There are three quite different ways to bring AI and CiviCRM together. The first two are the ones WordPress and Drupal have built: Drupal's AI Initiative calls them **"inside AI"** and **"outside AI"** and runs them as two workstreams, and WordPress supports both through one shared registry ([lessons from both](wordpress-and-drupal.md)). The third, [a trusted AI hosted by the CiviCRM project](#3-a-trusted-ai-hosted-by-the-civicrm-project), is for organisations that want AI without sending their data to a large AI company.

```mermaid
flowchart TB
    subgraph W1["1 · CiviCRM uses AI"]
        direction LR
        U1(["Staff member"]) --> C1("CiviCRM screen") -- "API key" --> M1["AI model"]
    end
    subgraph W2["2 · An organisation's own AI uses CiviCRM"]
        direction LR
        U2(["Staff member"]) --> A2["Their AI assistant"] -- "MCP" --> C2("CiviCRM")
    end
    subgraph W3["3 · CiviCRM hosts a trusted AI that uses CiviCRM"]
        direction LR
        U3(["Staff member"]) --> A3["Trusted AI<br/>hosted by the CiviCRM project"] --> C3("CiviCRM")
    end
    W1 ~~~ W2 ~~~ W3
```

=== "1 · CiviCRM uses AI"

    - **What happens:** someone clicks a button or opens a chat inside CiviCRM, and CiviCRM sends a prompt to an AI provider.
    - **Who chooses and pays for the model:** the site, through an API key stored in CiviCRM and billed per use.
    - **What CiviCRM provides:** an AI provider setting (keys, model choice, spending limits) plus the screens and automations that use it.
    - **Strengths:** works for staff with no AI subscription; AI can be built into particular screens and workflows, such as summaries and auto-filled fields.
    - **To manage:** the site holds keys and pays the bills, and long-running AI tasks need help from outside PHP's request cycle.

=== "2 · Their AI uses CiviCRM"

    - **What happens:** someone asks their own assistant (Claude, ChatGPT, Copilot or a local model) a question, and the assistant uses CiviCRM's tools to answer it.
    - **Who chooses and pays for the model:** the person or organisation, on the plan they already have.
    - **What CiviCRM provides:** a safe connection: sign-in, permissions, a call log and good tools. The open standard for this is **MCP** (Model Context Protocol).
    - **Strengths:** no AI vendor, key or bill inside CiviCRM; works with the assistant staff already use; the assistant can combine CiviCRM with email, documents and other systems.
    - **To manage:** data travels to the person's AI service, so the organisation decides which services are acceptable, and the tools must be safe for any model.

=== "3 · CiviCRM hosts a trusted AI"

    - **What happens:** someone asks an AI assistant that the CiviCRM project hosts and vets, running an open model (for example one served by [Ollama](https://ollama.com)). Under the covers, it uses CiviCRM's tools to answer.
    - **Who chooses and pays for the model:** the CiviCRM project chooses and maintains it; the organisation subscribes for a modest monthly fee.
    - **What CiviCRM provides:** the hosted assistant and model, using the same tools and safety rules as the other two ways.
    - **Strengths:** no large AI company sees the data; no skills, hardware or AI subscription needed; the AI is run by people the community already trusts with CiviCRM itself.
    - **To manage:** someone has to run it, secure it and cover its costs; open models are generally less capable than the largest commercial ones; and it is an idea, not yet a plan.

## Why all three

They serve different people. A front-desk volunteer with no AI account wants a "summarise this contact" button (way 1). A development director with an AI subscription wants *their* assistant to see CiviCRM alongside their email and documents (way 2). A small organisation that wants AI help but won't send supporter data to a large AI company, and can't run a model of its own, needs someone it trusts to run one (way 3). None replaces the others.

## What they should share

All three need the same **tools**: "find my open cases", "draft a search", "log this activity". Built separately, there would be three sets of permission checks, three audit trails and three ways of previewing changes. WordPress solved this with one registry that every route uses, and [the proposal](path-forward.md) applies the same idea to CiviCRM:

```mermaid
flowchart TB
    B["1 · Assistant inside CiviCRM"] --> R
    A["2 · Their AI assistant"] --> G["MCP gateway"]
    H["3 · Trusted AI hosted by<br/>the CiviCRM project"] --> G
    G --> R("One tool registry<br/>permissions · preview · audit")
    R --> C("CiviCRM")
    click R "../path-forward/#one-tool-registry-used-in-both-directions" "The shared tool registry"
    click G "../path-forward/#the-mcp-gateway" "The MCP gateway"
    classDef hub fill:#e0f2f1,stroke:#00897b,stroke-width:2px,color:#004d40
    class R hub
```

## Where the effort goes first

More and more people start their working day in their AI assistant, and reach their email, calendar and CRM through it. Used that way, CiviCRM becomes partly **"headless"**: the assistant is the screen, and CiviCRM is the trusted system of record underneath, with its data, rules and community-built features. Commercial CRMs are adding AI inside their own screens partly to hold on to their users' attention; an open-source project has no such reason.

So **an organisation's own AI using CiviCRM (way 2) comes first**, and gets most of the effort. It also lays the ground for way 3, which uses the same gateway and tools. Way 1 still matters for staff without an AI account and for AI built into particular screens, but how much organisations will want it, once their own assistant can reach CiviCRM, is an open question.

## 3 · A trusted AI hosted by the CiviCRM project

- **It stays a choice.** Organisations can still bring their own model; this would be one more option, never a requirement.
- **It could power way 1 too.** The same hosted model could sit behind buttons inside CiviCRM, as one more provider in the [AI provider setting](path-forward.md#an-ai-provider-setting).
- **It fits with hosting.** It would sit naturally alongside a hosted service such as [Spark](reaching-organisations.md#spark-as-an-on-ramp), where organisations already trust the CiviCRM project with their data.
- **It's an idea, not a plan.** Whether to offer it, who would run it and on what terms is for the Core Team and CiviCRM LLC to decide.
