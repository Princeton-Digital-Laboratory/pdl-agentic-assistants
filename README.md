# PDL Agentic Assistants

**Licence:** MIT, distributed by Princeton Digital Laboratory

One plugin marketplace for the agentic assistants of the Princeton Digital Laboratory Agentic Assistant Program, the toolset that implements Specification Driven Development (SDD), and the agentic assistants that apply the same architecture beyond software development.

This repository holds the catalogue only. Each agent lives in its own repository, which is also a marketplace of its own, so an agent can be taken on its own as well as from here.

| Agent | Capability | For | Produces | Repository |
|---|---|---|---|---|
| Pierre (Pi) | Requirements engineering | BAs, product owners, product managers | BRD, FSD and their diagrams | [`pierre-software-requirements-agent`](https://github.com/Princeton-Digital-Laboratory/pierre-software-requirements-agent) |
| Klaus | Technical design | Developers, technical architects | Detailed Technical Design (DTD), UML diagrams, reverse engineering | [`klaus-technical-design-agent`](https://github.com/Princeton-Digital-Laboratory/klaus-technical-design-agent) |
| Shirley | Project management | Project managers | PID, project plan, kickoff deck | [`shirley-project-management-agent`](https://github.com/Princeton-Digital-Laboratory/shirley-project-management-agent) |
| Vulcan | AI engineering | Engineers who build and maintain the agents | Agent design records, reviews, evolution, package scaffolds | [`vulcan-ai-engineering-agent`](https://github.com/Princeton-Digital-Laboratory/vulcan-ai-engineering-agent) |
| Eddie (Ed) | Public outreach | Researchers writing for the public | Draft articles, illustration prompts, fact checks, primary references, domain pipelines | [`eddie-public-outreach-agent`](https://github.com/Princeton-Digital-Laboratory/eddie-public-outreach-agent) |

Adding this marketplace installs nothing. Each agent is installed on its own, and no agent depends on another. Vulcan designs and maintains the other agents, so he is for the people who build agents rather than for practitioners; install him only where that work happens.

## Install

### Claude Code

```
/plugin marketplace add Princeton-Digital-Laboratory/pdl-agentic-assistants
/plugin install pierre-software-requirements-agent@pdl-agentic-assistants
```

Repeat the second line for each agent you want.

### Claude (chat and Cowork), for a whole Team or Enterprise organisation

1. An Owner opens **Organization settings > Plugins & skills**. Cowork and Skills must both be enabled for the organisation.
2. Select **Add > Sync from GitHub** and enter `Princeton-Digital-Laboratory/pdl-agentic-assistants`.
3. Set each agent's availability: hidden, available, installed for everyone, or required. A practitioner can choose not to install an agent set to available.

### Claude (Cowork), for yourself

1. Open **Customize > Plugins**.
2. Add a marketplace (the **+** next to Personal plugins, then **Add marketplace > Add from a repository**) and enter `Princeton-Digital-Laboratory/pdl-agentic-assistants`.
3. Install the agents you want from the list.

## Updates

The catalogue follows each agent repository's default branch. A new release of an agent reaches this marketplace without a change here; the catalogue changes only when an agent is added or removed.

## After installing

Each agent asks on first use where its Organisation Context Library (OCL) will live: a shared drive folder, a Confluence space or a git repository. Without one, the agent runs in degraded mode, with no deviation ledger and no continuous improvement, and says so at the start of every session. See each agent's README for its setup.
