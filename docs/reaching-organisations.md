# Reaching organisations

Building the pieces is half the work. The other half is making sure organisations find them, and most will now meet CiviCRM through the AI assistant they already use: asking it which CRM to choose, how to get started, or how to do something in the system they have. This page sets out how AI capabilities for CiviCRM can reach people there.

!!! info "Organisations decide what fits"
    Getting found is not the same as steering anyone into CiviCRM. CiviCRM suits organisations with memberships, events, cases or grants to manage, a wish to own their data, or someone comfortable administering it. For a very small organisation, a simple donation platform and a spreadsheet may be the better answer, and every skill and tool here should say so plainly.

## Where an AI assistant can meet CiviCRM

| The organisation | What reaches them | Needs CiviCRM installed? |
|---|---|---|
| Is choosing a CRM | Clear, current, agent-readable documentation on civicrm.org, and a public CiviCRM skills plugin | No |
| Is getting started | The same plugin: setup guidance, hosting choices, when to call an implementer | No |
| Is setting up a new site, for example on [Spark](#spark-as-an-on-ramp) | The plugin plus civicrm_mcp, so the assistant can see the site's setup as well as the documentation | Yes, but nothing in it yet |
| Uses CiviCRM | The MCP gateway ([civicrm_mcp](civicrm-mcp-scope.md)), plus skills that know the site's own setup | Yes |

## Skills

A **skill** is a short set of instructions, written in plain language, that an AI assistant loads only when a question needs it. Skills use an open format ([Agent Skills](https://agentskills.io)), so one set can serve several AI assistants.

- **Before installation**, skills come in a **public plugin** that anyone can add to their AI assistant: is CiviCRM right for us, how do we get it running, how do we set it up for a small charity, when do we need an expert. They are built from CiviCRM's own documentation and point to it.
- **After installation**, skills can be **served by the site itself**, alongside its tools, through MCP's [skills extension](https://skills.extensions.modelcontextprotocol.io/). Served skills can describe that site's own fields and setup, which a plugin can't. Claude added support in November 2026, as a beta, and other assistants are expected to follow.

A first set is under way in civicrm_mcp: [docs skills](https://lab.civicrm.org/extensions/civicrm_mcp/-/work_items/32) that help any assistant find its way around CiviCRM's documentation and apply it to common needs (fundraising, events, tracking donors and clients), usable on their own or with civicrm_mcp, and [setup and how-to skills](https://lab.civicrm.org/extensions/civicrm_mcp/-/issues/17), first in a plugin and later served by the extension.

Skills overlap with DocBot, the Core Team's documentation assistant inside CiviCRM. DocBot serves staff from within the screens they're using, which is its real advantage; skills serve them through the assistant they already pay for and already use for everything else, so the project carries no cost per question. As more people ask their own assistant first, skills could take on more of DocBot's job, and in time perhaps replace it. That is the Core Team's call.

## Documentation an AI can use

People increasingly read CiviCRM's documentation *through* their AI assistant rather than on the website. That makes clear, current, accurate documentation more important, not less: it is the source every assistant answers from, with or without skills. It helps when each of CiviCRM's sites answers one kind of question well:

| Site | Answers |
|---|---|
| [civicrm.com](https://civicrm.com) | What CiviCRM is, what it can do for an organisation, and how it fits alongside its other tools |
| [docs.civicrm.org](https://docs.civicrm.org) | How to do things in CiviCRM |
| [civicrm.org](https://civicrm.org) | Who CiviCRM is: the community, its partners and how it's run |

Skills sit on top of this: they tell an assistant where to look and how to apply what it finds, so they stay short and the documentation stays the single source.

## Why an organisation might choose CiviCRM

When an assistant compares CiviCRM with Salesforce, Microsoft Dynamics and the rest, the honest case to make is **control: data sovereignty**. An organisation that runs CiviCRM, or has a partner run it, controls its system and its data. That underpins its security, its costs, and its freedom to change host or implementer. It matters most to organisations wary of keeping supporter data with large cloud companies under another country's laws, which is part of why CiviCRM is growing fastest in Western Europe. Skills and documentation should lead with this, and be just as plain about when CiviCRM isn't the right fit.

## AI assistants' directories

| Route | How it works | What it needs |
|---|---|---|
| **Custom connector** | Each organisation adds its own site's address to its AI assistant | Nothing beyond the gateway. Works today in Claude and ChatGPT |
| **A plugin marketplace** | A public repository from which anyone can install the skills plugin | A maintained repository |
| **Claude's Connectors Directory** | One listing for many sites: each organisation enters its own address, which must match a pattern | A listing that passes Anthropic's review for the **Verified** label, and a sign-in that any AI client can use without a code change (OAuth Client ID Metadata Documents) |
| **The official MCP Registry** | A public catalogue of MCP servers, with a templated address per site | A `server.json` entry. Listing there doesn't by itself make a server appear inside an AI assistant |

A directory listing is strongest when it comes from the project itself rather than from one contributor. A listing for a hosted service such as [CiviCRM Spark](https://civicrm.com/spark/), where every site shares one domain, would be the simplest to verify. Today each civicrm_mcp site has only its own private address, so a public starting point like Spark's is what would make a listing possible at all.

## Spark as an on-ramp

[Spark](https://civicrm.com/spark/) is CiviCRM LLC's hosted CiviCRM for small organisations. It is designed as a way in: deliberately limited, so that organisations learn what they need and then move to a partner, to self-hosting or elsewhere, rather than a hosted service competing with partners. Its hardest moment is the first set-up, especially for organisations with no technical background, which is exactly where an AI assistant can help.

```mermaid
flowchart LR
    A["Sign up<br/>for Spark"] --> B["Set it up with<br/>their own AI assistant"] --> C["Use it day to day"] --> D["Outgrow Spark"] --> E["Move to a partner<br/>or self-host"]
    click B "../civicrm-mcp-scope/" "Where civicrm_mcp fits"
```

- **Setting up:** with civicrm_mcp on Spark and the docs skills loaded, an organisation's assistant can see its current setup and the documentation together, ask what it wants to achieve, and recommend how to configure CiviCRM to do it.
- **Moving on:** when it outgrows Spark, the same assistant can help it find a partner with the right skills in the [partner directory](https://civicrm.com/partners/), and carry its setup across. civicrm_mcp then simply points at the new site.
- **Organisations without an AI subscription, or that won't use a large AI company:** a [trusted AI hosted by the CiviCRM project](two-directions.md#2-a-trusted-ai-hosted-by-the-civicrm-project) could fill that gap later.

civicrm_mcp is tracking what it would need for this in [Adding civicrm_mcp to Spark](https://lab.civicrm.org/extensions/civicrm_mcp/-/work_items/33): chiefly, being as good at questions about setup and documentation as it is at questions about data. Whether to offer AI capabilities on Spark, and how, is CiviCRM LLC's decision.

## Where to run CiviCRM

Skills should give the same neutral answer that the [partner directory](https://civicrm.com/partners/) does:

- **Hosted by CiviCRM LLC:** [Spark](https://civicrm.com/spark/), for small organisations that want no server to manage.
- **Hosted by a partner:** any partner in the [directory](https://civicrm.com/partners/), for organisations that want help as well as hosting.
- **Self-hosted:** the official [Docker image](https://hub.docker.com/r/civicrm/civicrm) of CiviCRM Standalone, for organisations with someone technical.

## Questions for discussion

- Who should own a CiviCRM skills plugin, and where should it live? Should skills be maintained alongside the documentation, so the two change together?
- Should civicrm.org publish agent-readable versions of its documentation (for example an `llms.txt` file)?
- Does an assistant inside CiviCRM's screens, like DocBot, still add enough for people who already have their own assistant?
- What would civicrm_mcp need before it could be offered on Spark, and would a directory listing for Spark be worth the review effort?
