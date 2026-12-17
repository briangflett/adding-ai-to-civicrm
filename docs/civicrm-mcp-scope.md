# Where civicrm_mcp fits

[civicrm_mcp](https://lab.civicrm.org/extensions/civicrm_mcp) is a CiviCRM extension that lets an organisation's own AI assistant work with CiviCRM safely, through MCP. Among the [proposed building blocks](path-forward.md) it is the **MCP gateway**, and it hosts the **shared tool registry**. This page sets out what it takes on, now and later, and what belongs elsewhere.

!!! note "Today's scope is set by the extension itself"
    The extension's own [Scope and non-goals](https://lab.civicrm.org/extensions/civicrm_mcp/-/blob/main/docs/scope.md) page is authoritative for what it does now. This page describes the longer-term picture and how it connects to the rest of these notes.

```mermaid
flowchart LR
    subgraph OUT["Other extensions or services"]
        direction TB
        K["Tool packs<br/>fundraising · cases · events"]
        Q["Configuration · import ·<br/>data quality · semantic search"]
        A["Assistants inside CiviCRM<br/>+ AI provider setting"]
        KS["Knowledge service<br/>on civicrm.org"]
    end
    subgraph IN["civicrm_mcp"]
        direction TB
        E["MCP endpoint<br/>+ OAuth 2.1 sign-in"]
        R["Tool registry"]
        T["Generic read tools<br/>APIv4 · SearchKit"]
        W["Preview-and-confirm<br/>framework for writes"]
        L["Call log · privacy controls<br/>· admin screens"]
    end
    K -- "register tools" --> R
    Q -- "register tools" --> R
    A -- "use the same tools" --> R
    classDef inside fill:#e0f2f1,stroke:#00897b,color:#004d40
    classDef outside fill:#fff3e0,stroke:#ef6c00,color:#e65100
    classDef hub fill:#b2dfdb,stroke:#00695c,stroke-width:2px,color:#004d40
    class E,T,W,L inside
    class R hub
    class K,Q,A,KS outside
    click K "../capabilities/#extensions-that-could-provide-them"
    click Q "../capabilities/#extensions-that-could-provide-them"
    click A "../path-forward/#an-ai-provider-setting"
    click R "../path-forward/#one-tool-registry-used-in-both-directions"
```

## In scope

| Area | In release 1.0 (December 2026) | Later (proposed) | Capability |
|---|---|---|---|
| **MCP endpoint and sign-in** | Inside CiviCRM, OAuth 2.1, on WordPress and Standalone; Claude and ChatGPT as AI clients | Drupal and Backdrop; any AI client without a code change | [C1](capabilities.md) |
| **Acting as the signed-in person** | Every call runs with their permissions | — | C1 |
| **Generic read tools** | Two read-only tools on APIv4 and SearchKit | Better-described tools that are right first time more often | [C2](capabilities.md) |
| **Tool registry** | Other extensions add tools through an event | The same registry used by assistants inside CiviCRM, not only by MCP | [C3](capabilities.md) |
| **Changes** | None: read-only | A **preview-and-confirm framework** every write tool uses, opt-in per site | [C4](capabilities.md) |
| **Privacy controls** | Permission profiles: who may connect, which tools they get, which kinds of field reach the AI company; privacy-first defaults | "Safe for AI" fields that also limit filtering | [C14](capabilities.md) |
| **Call log** | One row per call, refused calls included | — | C1 |
| **Administration** | Admin screens in the CiviCRM menu: settings, profiles, a setup checklist and the call log | — | — |
| **Setup questions** | Setup can be read through the generic tools, but the tools are aimed at questions about data | Equally good at "how is this site set up, and how should we set it up for X?", so a new site with little data, for example [on Spark](reaching-organisations.md#spark-as-an-on-ramp), can be configured with an assistant's help ([#33](https://lab.civicrm.org/extensions/civicrm_mcp/-/work_items/33)) | [C5](capabilities.md), [C10](capabilities.md) |
| **Skills** | — | How-to and setup guidance an AI assistant loads when it needs it: first in a public plugin, later served by the extension so it can describe the site's own setup ([#17](https://lab.civicrm.org/extensions/civicrm_mcp/-/issues/17)); docs skills that help any assistant navigate CiviCRM's documentation, with or without the extension ([#32](https://lab.civicrm.org/extensions/civicrm_mcp/-/work_items/32)) | [C10](capabilities.md) |
| **Expert hand-off** | — | A standard way for any tool or skill to say "this needs an implementer" | [C11](capabilities.md) |

What ships, and when, is tracked on the extension's [roadmap](https://lab.civicrm.org/extensions/civicrm_mcp/-/blob/main/docs/roadmap.md).

## Out of scope, and where it belongs instead

| Not in civicrm_mcp | Why | Where it could live |
|---|---|---|
| **Domain tool packs** (fundraising, cases, events, volunteers) | Need domain experts and their own pace | Separate extensions that register tools |
| **Configuration, starter kits, import, data quality, semantic search** | Each is a substantial product of its own | Separate extensions using the registry and the preview framework |
| **A chat interface or assistant inside CiviCRM** | civicrm_mcp supplies tools and data; the conversation happens in the AI client | A separate in-app assistant extension, using the same registry |
| **Running, choosing or paying for an AI model** | Bring your own model | The organisation's own AI service, or an AI provider setting extension |
| **API-key access for outside servers** | Other MCP servers already offer it; civicrm_mcp is the signed-in, per-person option | Existing external MCP servers ([related work](related-work.md)) |
| **A blanket permission bypass** | The design rests on the AI acting as the person asking | — (narrow, reviewable exceptions only) |
| **Long-running background AI work** | PHP's request cycle can't host long agent loops | An external worker ([C12](capabilities.md)) |
| **Help before CiviCRM is installed** | There is no site yet | A public CiviCRM skills plugin built from CiviCRM's documentation ([C10](capabilities.md), [reaching organisations](reaching-organisations.md)). The docs skills are being written in civicrm_mcp's project but are meant to work without the extension |
| **Hosting a model** | Bring your own model | The organisation's AI service, its own local model, or a [trusted AI hosted by the CiviCRM project](two-directions.md#3-a-trusted-ai-hosted-by-the-civicrm-project) if one is offered, which would connect through the same gateway |

## Open questions

- Should the tool registry eventually move out of civicrm_mcp, into its own extension or into core ("core when ready", following CiviCRM's [LExIM](path-forward.md#order-of-work) practice), once assistants inside CiviCRM use it too?
- Which write tools come first, once the preview framework exists?
- Should "safe for AI" field markings be a CiviCRM-wide setting that every AI extension honours, rather than civicrm_mcp's alone?

Comments below, or as issues on the [civicrm_mcp project](https://lab.civicrm.org/extensions/civicrm_mcp/-/issues).
