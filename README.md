# Joseph Zulick

SEO, GEO and growth product work, with tools that show the evidence behind each finding. Pittsburgh, PA.

## Start here
- **[PageVet](https://github.com/j-zulick/pagevet)**: finds text in web pages aimed at AI models and checks which AI crawlers can actually retrieve a page. In a brake-rotor shopping study it attempted 102 pages and read 67; 27 of those refused at least one of three tested crawlers. [Browse the study](https://j-zulick.github.io/pagevet/#ds=field&f.study=front+brake+rotor+shopping+pages).
- **[SEO Evidence Lab](https://github.com/j-zulick/seo-evidence-lab)**: explains why an SEO finding changed, by replaying the original and edited passages against versioned guidance. [Walk through the released example](https://github.com/j-zulick/seo-evidence-lab/blob/v0.1.0/docs/DEMO-WALKTHROUGH.md).
- **[Crawlee Server](https://github.com/j-zulick/crawlee-server)**: a self-hosted crawling API with bounded crawls, optional Firecrawl rendering for pages built by scripts, and a [deployment guide](https://github.com/j-zulick/crawlee-server/blob/main/DEPLOYMENT.md).

For automation examples, inspect PageVet’s [n8n guard workflow](https://github.com/j-zulick/pagevet/blob/main/integrations/n8n/pagevet-guard.workflow.json) and [Windmill rescan script](https://github.com/j-zulick/pagevet/blob/main/integrations/windmill/pagevet_rescan.py).

## Also
- **[Crossvet](https://github.com/j-zulick/crossvet)**: one chat for any model, with the model choice shown and explained.
- **[Firecrawl self-hosting notes](https://github.com/j-zulick/firecrawl/blob/main/ops/README.md)**: how a self-hosted Firecrawl fork is deployed with Komodo, sized for a small server, kept running when its browser crashes, and checked with a smoke test.
- **[Workflow hosting with Komodo](https://github.com/j-zulick/workflow-hosting-with-komodo)**: Docker Compose guides for running, updating and checking n8n and Windmill.
- Editorial workflow examples for Dify: [content automation](https://github.com/j-zulick/dify.ai-content-automation) and [content reviewer](https://github.com/j-zulick/content-reviewer-updater).
