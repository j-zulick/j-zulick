# Joseph Zulick

SEO, GEO and growth product work, with tools that show the evidence behind each finding. Pittsburgh, PA.

## Start here
- **[PageVet](https://github.com/j-zulick/pagevet)**: finds text in web pages aimed at AI models and checks which AI crawlers can actually retrieve a page. In a brake-rotor shopping study it attempted 102 pages and read 67; 27 of those refused at least one of three tested crawlers. [Browse the study](https://j-zulick.github.io/pagevet/#ds=field&f.study=front+brake+rotor+shopping+pages).
- **[Crossvet](https://github.com/j-zulick/crossvet-next)**: is a second model worth it? Crossvet shows what each answer cost and stops a call that would go over your cap. Switch between Claude, ChatGPT, Gemini, Grok or a local model mid-conversation; each answer names its model. [Replay the recorded two-vendor chat offline](https://github.com/j-zulick/crossvet-next#quick-start) with `crossvet demo`, or see [how it was built](https://github.com/j-zulick/crossvet).
- **[SERP Delta Ingestor](https://github.com/j-zulick/serp-delta-ingestor)**: turns saved search captures into an evidence-backed editorial queue, with keyless AI citation triage that holds proposals lacking grounded evidence. [Download the investigation dashboard](https://github.com/j-zulick/serp-delta-ingestor/releases/latest/download/search-intelligence-dashboard.html) or [read the brake-pad case study](https://github.com/j-zulick/serp-delta-ingestor/blob/main/docs/brake-pad-case-study.md).

For automation examples, inspect PageVet’s [n8n guard workflow](https://github.com/j-zulick/pagevet/blob/main/integrations/n8n/pagevet-guard.workflow.json) and [Windmill rescan script](https://github.com/j-zulick/pagevet/blob/main/integrations/windmill/pagevet_rescan.py).

## Also
- **[SEO Evidence Lab](https://github.com/j-zulick/seo-evidence-lab)**: explains why an SEO finding changed, by replaying the original and edited passages against versioned guidance. [Walk through the released example](https://github.com/j-zulick/seo-evidence-lab/blob/v0.3.0/docs/DEMO-WALKTHROUGH.md).
- **[Crawlee Server](https://github.com/j-zulick/crawlee-server)**: a self-hosted crawling API with bounded crawls, optional Firecrawl rendering for pages built by scripts, and a [deployment guide](https://github.com/j-zulick/crawlee-server/blob/main/DEPLOYMENT.md).
- **[Firecrawl self-hosting notes](https://github.com/j-zulick/firecrawl/blob/main/ops/README.md)**: how a self-hosted Firecrawl fork is deployed with Komodo, sized for a small server, kept running when its browser crashes, and checked with a smoke test.
- **[Workflow hosting with Komodo](https://github.com/j-zulick/workflow-hosting-with-komodo)**: Docker Compose guides for running, updating and checking n8n and Windmill.
- Editorial workflow examples for Dify: [content automation](https://github.com/j-zulick/dify.ai-content-automation) and [content reviewer](https://github.com/j-zulick/content-reviewer-updater).
- [100x Engineer Skill fork](https://github.com/j-zulick/100x-engineer-skill/blob/main/docs/examples/release-readiness/README.md) — replay a release check that shows when a CLI change is ready and when stale evidence puts it on hold.
