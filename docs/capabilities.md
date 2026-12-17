# What AI could do in CiviCRM

Fifteen capabilities, who they help and how they could be provided. **"Your AI"** marks capabilities used by an outside assistant, including a trusted AI hosted by the CiviCRM project; **"In CiviCRM"** marks ones where CiviCRM calls a model itself ([the three ways](two-directions.md)).

| # | Capability | Direction | Who it helps most | How it could be provided | Who is working on it |
|---|---|---|---|---|---|
| C1 | **A safe connection** between an AI assistant and CiviCRM: sign-in, permissions, audit | Your AI | Everyone | An MCP gateway extension | [civicrm_mcp](https://lab.civicrm.org/extensions/civicrm_mcp) |
| C2 | **Ask questions of your own data** | Your AI | Existing users | The gateway's built-in read tools | civicrm_mcp |
| C3 | **Task-specific tools** for fundraising, cases, events, volunteers | Both | Existing users | **Domain tool packs**: separate extensions registering tools with the gateway | Open: any extension can add tools; one site-specific pack exists |
| C4 | **Make changes, always previewed**: log an activity, update a record | Both | Existing users | A shared preview-and-confirm framework that every write tool uses | civicrm_mcp, later |
| C5 | **Set CiviCRM up by describing what you need**: fields, groups, searches, forms, previewed | Both | Small organisations without an administrator | A **configuration** extension built on C4 | Open, no owner yet |
| C6 | **Starter kits**: ready-made configurations for common kinds of organisation, applied by the AI | Both | New organisations | A starter-kit extension, or packaged configurations | Open, no owner yet |
| C7 | **Bring your data in** from spreadsheets or another CRM, with the AI mapping fields | Both | New organisations | An **import assistant**, using CiviCRM's existing import tools | Open, no owner yet |
| C8 | **Search by meaning**, not just exact words, across notes and activities | Both | Existing users | A **semantic search** extension with an external index (MySQL can't hold one) | Open, no owner yet |
| C9 | **Data quality**: duplicates, gaps, inconsistencies | Both | Existing users | A data-quality pack using CiviCRM's dedupe rules | Open, no owner yet |
| C10 | **Help before you've installed anything**: is CiviCRM right for us, which hosting, how to start | Your AI | New organisations | **Skills**: step-by-step guidance an organisation's own AI assistant loads when it needs it, built from CiviCRM's documentation and published as a public plugin. The Core Team's **DocBot** answers similar questions inside CiviCRM. [Reaching organisations](reaching-organisations.md) | civicrm_mcp ([setup skills](https://lab.civicrm.org/extensions/civicrm_mcp/-/issues/17), [docs skills](https://lab.civicrm.org/extensions/civicrm_mcp/-/work_items/32)); DocBot (Core Team) |
| C11 | **Knowing when to call an expert**, and pointing to the [partner directory](https://civicrm.com/partners/) | Both | Everyone | A shared convention every tool and skill follows | civicrm_mcp, as part of its skills |
| C12 | **Background work**: scheduled or long-running AI tasks | In CiviCRM | Existing users | An **external worker**, because CiviCRM's request cycle can't run long agent loops | Open, no owner yet |
| C13 | **AI inside CiviCRM's own screens**: a chat page, a "summarise" button | In CiviCRM | Staff without their own AI assistant | An **in-app assistant** extension, using the organisation's own model key and the same tools as C1 | Prototypes ([community work](related-work.md)) |
| C14 | **Privacy controls**: keep contacts, fields or groups away from AI entirely | Both | Everyone | Data scoping in the tool registry, plus a "safe for AI" marker on fields | civicrm_mcp (permission profiles, privacy-first defaults) |
| C15 | **One place to set an AI provider**, its key and a spending limit | In CiviCRM | Organisations that want C12 or C13 | An **AI provider layer** extension, eventually core | Open; prototypes exist ([community work](related-work.md)) |

This page changes only when what is planned, or who owns it, changes. For where civicrm_mcp's work stands and in what order it comes, see its [roadmap](https://lab.civicrm.org/extensions/civicrm_mcp/-/blob/main/docs/roadmap.md) and [development board](https://lab.civicrm.org/extensions/civicrm_mcp/-/boards).

## Extensions that could provide them

| Extension (working name) | Capabilities | Depends on | Exists today? |
|---|---|---|---|
| **MCP gateway** | C1, C2, C4 framework, C11 convention, C14 | — | Yes: [civicrm_mcp](https://lab.civicrm.org/extensions/civicrm_mcp); other MCP servers exist, see [related work](related-work.md) |
| **Fundraising tool pack** | C3: donor summaries, lapsed and upgrade lists, pledge follow-up | Gateway | — (Circle Interactive's SearchKit reporting agent is related) |
| **Case and programme tool pack** | C3: case summaries, caseload, follow-ups | Gateway | One site-specific pack |
| **Events and volunteers pack** | C3 | Gateway | — |
| **Configuration assistant** | C5 | Gateway (C4) | — |
| **Starter kits** | C6 | Configuration assistant | — |
| **Import assistant** | C7 | Gateway (C4) | — |
| **Semantic search** | C8 | Gateway, external index | — (Skvare has described a Drupal-side approach) |
| **Data-quality assistant** | C9 | Gateway | — |
| **AI background worker** | C12 | Gateway, provider layer | — |
| **In-app assistant** | C13 | Provider layer; the gateway's tools | Prototypes: JMA's ai-connection, Kurund Jalmi's AI Assistant, Compucorp's CiviAI |
| **AI provider layer** | C15 | — | Prototypes inside ai-connection and Kurund Jalmi's AI Assistant |
| **CiviCRM skills** | C10, C11 | — for a public plugin; the gateway for skills served by a site | Under way in civicrm_mcp's project ([#17](https://lab.civicrm.org/extensions/civicrm_mcp/-/issues/17), [#32](https://lab.civicrm.org/extensions/civicrm_mcp/-/work_items/32)); DocBot covers part of C10 inside CiviCRM |

## The gateway's job

The MCP gateway is the piece every other AI extension would depend on, so it should stay small and trustworthy. [Where civicrm_mcp fits](civicrm-mcp-scope.md) sets out what it takes on and what belongs in other extensions.

## Where to start

Seven capabilities have no owner yet and are open to anyone who wants to take one on: configuration (C5), starter kits (C6), importing data (C7), search by meaning (C8), data quality (C9), background work (C12) and a shared AI provider setting (C15). Tool packs (C3) can come from any extension that registers tools with the gateway. The [proposed building blocks](path-forward.md) suggest an order. [Community work so far](related-work.md) shows who is already building what.
