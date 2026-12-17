# PCA Use-Case Builder

**From a business process to a ranked list of use cases worth building.**

The Use-Case Builder is the working tool behind Parker Creek Analytics' **Business to Use-Case** engagement. It guides a discovery team through how a process really runs, turns the findings into clear use cases, and scores them so a sponsor can decide what to build first.

The use cases that come out of it are the starting point for the next engagement, the **Internal Agentic Platform**, where they are designed, built and run.

## Where it fits in the engagement cycle

Both engagements belong to Stage B, Baseline, of the Parker Creek engagement model.  This enables **Zero data retention** with Enterpise clients to maintain Frontier Safeguards.  Your information about your business processes stays in you Enterprise and you have a foundation example to build on while developing Agents that can use the API in addition to   

| | Business to Use-Case | Internal Agentic Platform |
|---|---|---|
| **Question it answers** | What should we build, and why? | How do we build it, run it and reuse it? |
| **Starts with** | A business process and a sponsor | Agreed, ranked use cases |
| **Main work** | Discover, frame, score, prioritize | Design, build, evaluate, go live |
| **Ends with** | Ranked use cases, with the evidence behind them | Working skills, workflows and agents, listed in a registry |
| **In this repository** | Yes | No, it is a separate body of work |

![Agent scaffold diagram. A Kernel holding the build loop (Prioritize, Discover and design, Build, Go live) moves from Idea to Sustain. Below it, an API and client feed processes and tasks into Discover and design. New tasks go to Build solution; existing ones go through a best-practice review. Both lead to Solutions, the Agent registry and the Agent farm.](docs/agent-scaffold.png)

### Reading the diagram

The **Kernel** at the top is the build loop. It moves along the line from Idea to Sustain, and every new use case goes around it again. The lower half shows what feeds the loop and what comes out of it.

The Use-Case Builder covers the left side, up to the point where a use case is ready to design:

| In the diagram | In this repository |
|---|---|
| **API** and **Data** | The Use-Case Capture API and its PostgreSQL database |
| **Client** | The client web app, where the team records discovery and scores use cases |
| **Process** | Each business process in scope, with its stakeholders, baseline metrics and pain points |
| **Tasks** | The steps in each process, marked as rules-based, judgment-based or mixed |
| **Discover and design** (discovery part) | The 12-section discovery checklist and the use-case statements |
| **Prioritize** | The scoring rubric and the ranked list for each engagement |

Everything else belongs to the platform work and is **not** in this repository: the agent handler, Auto Ontology, the new-or-existing decision, Build solution, Solutions, the Agent registry and the Agent farm.

## How it works

1. **Engagement.** Open a discovery effort, such as "AP Automation Discovery".
2. **Process.** Add each process in scope. Record why it matters, where it starts and where it ends.
3. **Findings.** Capture the people, steps, baseline metrics and pain points.
4. **Checklist.** Work through 83 questions in 12 sections. Every open question needs an owner.
5. **Use cases.** Write each one in the same form, linked to the steps and pain points behind it:

   > When **an invoice arrives by email**, **the AP clerk** needs **the invoice fields extracted and checked** so that **entry time falls from 6 minutes to 1**.

6. **Score and rank.** Rate each use case from 1 to 5 on five criteria. The tool works out the weighted total and the ranking.

### Scoring

| Criterion | Default weight |
|---|---|
| Business value | 30% |
| Technical feasibility | 20% |
| Data readiness | 20% |
| Risk and change impact (higher score = lower risk) | 15% |
| Time to value | 15% |

Each use case also lands in one of four groups. Feasibility here is the average of technical feasibility and data readiness, and 3 or above counts as high by default.

| | High feasibility | Low feasibility |
|---|---|---|
| **High value** | **Pilot first** | **Strategic bet:** close the data or integration gaps first |
| **Lower value** | **Quick win:** do it if the effort is small | **Park** and revisit |

Agree the weights with the sponsor before scoring. Changing them later does not update scores already saved.

## Handoff to the Internal Agentic Platform

A use case is ready to hand over when:

- [ ] The process owner and the people who do the work have confirmed it.
- [ ] It is scored, and the sponsor has agreed its place in the ranking.
- [ ] It has a target metric tied to a measured baseline.
- [ ] Its data sources, risks and controls are recorded.
- [ ] Remaining open questions have owners and dates.

Each field then answers a design question for the platform team:

| Captured here | What it decides next |
|---|---|
| Steps, and whether they need rules or judgment | What can be automated, and what needs an agent |
| Solution pattern (for example, AI extraction or workflow integration) | Which agent or workflow pattern to start from |
| Human role: automate, assist or inform | Where a person approves or takes over |
| Data sources and systems | Which connectors and permissions are needed |
| Risks and controls | Guardrails, audit trail and fallback |
| Baseline and target metrics | What the evaluation must prove before go-live |
| Dependencies and effort | Build order |

The handoff is a manual step today. Export each process as a single JSON file from the web app, or call `GET /v1/processes/{id}/export`. For the ranked list, call `GET /v1/engagements/{id}/prioritized-use-cases`.

## What's in the repository

| Package | What it is | Who uses it |
|---|---|---|
| `pca-usecase-api-node-v0.3.0.zip` | REST API (Node.js, TypeScript, Fastify) with PostgreSQL storage and an OpenAPI contract | Both apps, and BI or other tools |
| `pca-web-v0.1.0.zip` | Client web app (React) | Client teams and facilitators |
| `pca-admin-v0.1.0.zip` | Admin app (React) for onboarding clients and managing keys | Parker Creek staff only |

Each package has its own README with full details.

## Run it locally

You need Node.js 22. This setup keeps data in memory, so it is lost when the API stops.

**1. Unpack the three packages**

```bash
unzip '*.zip'
```

**2. Start the API** and copy the admin key it prints. The key is shown only once.

```bash
cd pca-usecase-api-node
npm install
npm run dev
```

**3. Start the admin app** in a second terminal, from the repository folder.

```bash
cd pca-admin
npm install
npm run dev -- --host 127.0.0.1
```

Open http://localhost:5174, sign in with the admin key and onboard a client. Copy the client key it shows you.

**4. Start the client app** in a third terminal, from the repository folder.

```bash
cd pca-web
npm install
npm run dev
```

Open http://localhost:5173 and sign in with the client key. Interactive API documentation is at http://localhost:3000/docs.

### Keeping your data

Set `DATABASE_URL` to a PostgreSQL 14 or later database before starting the API. Tables are created on first start.

The API package also has a `docker-compose.yml` that runs the API with PostgreSQL. It expects a network named `pca-net`, so create that first with `docker network create pca-net`. It does not start the two web apps.

## Security

- Each client sees only its own data.
- Access uses API keys with limited scopes. Client keys always expire, after 90 days by default.
- Keys are stored as hashes and shown only once, when created or rotated.
- The admin key can read and change every client's data. Keep the admin app off shared networks.
- The passwords and secrets in `docker-compose.yml` are for local development only. Replace them before any real use.
- Never commit client data, exports or keys to this repository.

## Status

This is an early version for local deployment. The API README lists the steps to take before production.

## Contact

Parker Creek Analytics · [www.parkercreekanalytics.com](https://www.parkercreekanalytics.com)

© 2026 Parker Creek Analytics. All rights reserved.
