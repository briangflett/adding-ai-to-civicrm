# Reaching organisations

Building the pieces is half the work. The other half is making sure organisations find them, and most will now meet CiviCRM through the AI assistant they already use: asking it which CRM to choose, how to get started, or how to do something in the system they have. This page sets out how AI capabilities for CiviCRM can reach people there.

!!! info "Organisations decide what fits"
    Getting found is not the same as steering anyone into CiviCRM. CiviCRM suits organisations with memberships, events, cases or grants to manage, a wish to own their data, or someone comfortable administering it. For a very small organisation, a simple donation platform and a spreadsheet may be the better answer, and every skill and tool here should say so plainly.

## Where an AI assistant can meet CiviCRM

| The organisation | What reaches them | Needs CiviCRM installed? |
|---|---|---|
| Is choosing a CRM | Clear, current, agent-readable documentation on civicrm.org, and a public CiviCRM skills plugin | No |
| Is getting started | The same plugin: setup guidance, hosting choices, when to call an implementer | No |
| Uses CiviCRM | The MCP gateway ([civicrm_mcp](civicrm-mcp-scope.md)), plus skills that know the site's own setup | Yes |

## Skills

A **skill** is a short set of instructions, written in plain language, that an AI assistant loads only when a question needs it. Skills use an open format ([Agent Skills](https://agentskills.io)), so one set can serve several AI assistants.

- **Before installation**, skills come in a **public plugin** that anyone can add to their AI assistant: is CiviCRM right for us, how do we get it running, how do we set it up for a small charity, when do we need an expert. They are built from CiviCRM's own documentation and point to it.
- **After installation**, skills can be **served by the site itself**, alongside its tools, through MCP's [skills extension](https://skills.extensions.modelcontextprotocol.io/). Served skills can describe that site's own fields and setup, which a plugin can't. Claude added support in November 2026, as a beta, and other assistants are expected to follow.

Skills complement DocBot, the Core Team's documentation assistant inside CiviCRM. DocBot serves staff from within the screens they're using; skills serve them through their own assistant, at no cost to the CiviCRM project.

## AI assistants' directories

| Route | How it works | What it needs |
|---|---|---|
| **Custom connector** | Each organisation adds its own site's address to its AI assistant | Nothing beyond the gateway. Works today in Claude and ChatGPT |
| **A plugin marketplace** | A public repository from which anyone can install the skills plugin | A maintained repository |
| **Claude's Connectors Directory** | One listing for many sites: each organisation enters its own address, which must match a pattern | A listing that passes Anthropic's review for the **Verified** label, and a sign-in that any AI client can use without a code change (OAuth Client ID Metadata Documents) |
| **The official MCP Registry** | A public catalogue of MCP servers, with a templated address per site | A `server.json` entry. Listing there doesn't by itself make a server appear inside an AI assistant |

A directory listing is strongest when it comes from the project itself rather than from one contributor. A listing for a hosted service such as [CiviCRM Spark](https://civicrm.com/spark/), where every site shares one domain, would be the simplest to verify. Whether to offer AI capabilities on Spark is CiviCRM LLC's decision.

## Where to run CiviCRM

Skills should give the same neutral answer that the [partner directory](https://civicrm.com/partners/) does:

- **Hosted by CiviCRM LLC:** [Spark](https://civicrm.com/spark/), for small organisations that want no server to manage.
- **Hosted by a partner:** any partner in the [directory](https://civicrm.com/partners/), for organisations that want help as well as hosting.
- **Self-hosted:** the official [Docker image](https://hub.docker.com/r/civicrm/civicrm) of CiviCRM Standalone, for organisations with someone technical.

## Questions for discussion

- Who should own a CiviCRM skills plugin, and where should it live?
- Should civicrm.org publish agent-readable versions of its documentation (for example an `llms.txt` file)?
- Would a directory listing for Spark be worth the review effort, and who would submit it?
