# USB Printer History & Usage: Gen AI Chat Agent

## What it is

The USB Printer History & Usage Agent is a conversational AI assistant. It lets IT staff, asset managers and leadership find and analyze printers connected directly to workstations by USB, using plain-English questions. Nobody has to write queries, build reports or search through endpoint consoles. A user asks something like *"Which facilities still have USB printers connected?"* and gets an answer back in seconds, with the supporting data.

## The problem it solves

Networked printers are easy to track because they have IP addresses, show up in print servers and are usually in the CMDB. USB printers are hard to see:

- They're attached to individual workstations, so they don't appear in network scans or print server logs.
- They're often bought locally, moved between desks, or left connected after they're no longer needed.
- The data on them is spread across endpoint tools (SEAM, TANIUM), WebJetAdmin and asset records, and none of these gives a single answer.

As a result, it's hard to answer basic questions: how many USB printers we have, where they are, whether they're still being used, and which ones should be retired, replaced or consolidated onto networked devices.

## How it works

**1. Data collection.** Endpoint management tools regularly collect data on USB-attached printer devices from each workstation: device model, manufacturer, serial number where it's available, connected hostname, last-seen dates, and user id.

**2. Data consolidation.** That data lands in a central analytics platform such as Databricks, where it's cleaned and joined with:

- Workstation and user records (hostname, assigned user, site, organization)
- Asset records, ie Warranty dates
- Location and facility data

The result is a single curated history table of USB printer connections over time.

**3. Gen AI chat layer.** A natural-language interface, such as a Databricks Genie Space or a similar AI agent, sits on top of the curated data. When a user asks a question, the agent:

- Interprets what's being asked
- Generates the query against the governed dataset
- Returns the answer as text, a table or a chart
- Shows the logic it used, so results can be checked

**4. Governance.** Access follows existing role-based permissions. Users see only the data they're authorized for, and the agent queries only approved, curated tables, never raw source systems.

## Example questions

| Need | Example question |
|---|---|
| Find printers | "Show all USB printers connected at the Dallas site." |
| Locate a device | "Which workstation is the HP LaserJet M404 serial XYZ connected to?" |
| Usage | "Which USB printers haven't been used in the last 90 days?" |
| History | "Where has this printer been connected over the past year?" |
| Inventory | "How many USB printers do we have by model and organization?" |
| Lifecycle | "List USB printers older than 5 years or on unsupported drivers." |
| Consolidation | "Which sites have more than 10 USB printers that could move to a network printer?" |
| Compliance | "Which USB printers aren't recorded in the CMDB?" |

## Benefits

- **Self-service answers.** Field techs, asset managers and leadership get answers directly, without waiting on the analytics team.
- **Visibility into a blind spot.** USB printers can be found and tracked across the enterprise.
- **Cost savings.** Idle and duplicate devices are identified for removal, which reduces spend on consumables, maintenance and replacements.
- **Better asset accuracy.** Gaps between what's actually connected and what's in the CMDB come to light.
- **Lifecycle decisions.** Data supports retiring, replacing or consolidating devices onto managed network printers.
- **Security and compliance.** Unmanaged or unapproved devices on the network are flagged.

## Who uses it

- **IT field services**, to locate devices for recovery, swaps or support
- **Asset management**, to reconcile inventory and support returns and disposal
- **Leadership**, for summary counts, trends and consolidation opportunities
- **Security and compliance**, to identify unmanaged peripherals

## In short

The agent turns scattered endpoint data into a single searchable history of USB-connected printers. Anyone authorized can find a printer, see how it's used, and act on that information by asking a question in plain English.
