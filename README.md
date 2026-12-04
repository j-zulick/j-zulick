# Joseph Zulick

SEO, GEO and growth product work, with tools that show the evidence behind each finding. Pittsburgh, PA.

## Start here
- **[PageVet](https://github.com/j-zulick/pagevet)**: finds text in web pages aimed at AI models and checks which AI crawlers can actually retrieve a page. In a brake-rotor shopping study it attempted 102 pages and read 67; 27 of those refused at least one of three tested crawlers. [Browse the study](https://j-zulick.github.io/pagevet/#ds=field&f.study=front+brake+rotor+shopping+pages).
- **[Crossvet](https://github.com/j-zulick/crossvet)**: one chat for any model. Switch between Claude, ChatGPT, Gemini, Grok or a local model mid-conversation; each answer names its model and shows the cost when pricing is available, and spend caps stop a call before it is made. [Replay the recorded two-vendor chat offline](https://github.com/j-zulick/crossvet#quick-start) with `crossvet demo`.
- **[SERP Delta Ingestor](https://github.com/j-zulick/serp-delta-ingestor)**: turns saved search captures into an evidence-backed editorial queue, with keyless AI citation triage that holds proposals lacking grounded evidence. [Download the v1.2.0 offline dashboard](https://github.com/j-zulick/serp-delta-ingestor/releases/tag/v1.2.0) or [read the brake-pad case study](https://github.com/j-zulick/serp-delta-ingestor/blob/main/docs/brake-pad-case-study.md).

For automation examples, inspect PageVet’s [n8n guard workflow](https://github.com/j-zulick/pagevet/blob/main/integrations/n8n/pagevet-guard.workflow.json) and [Windmill rescan script](https://github.com/j-zulick/pagevet/blob/main/integrations/windmill/pagevet_rescan.py).

## Also
- **[SEO Evidence Lab](https://github.com/j-zulick/seo-evidence-lab)**: explains why an SEO finding changed, by replaying the original and edited passages against versioned guidance. [Walk through the released example](https://github.com/j-zulick/seo-evidence-lab/blob/v0.1.0/docs/DEMO-WALKTHROUGH.md).
- **[Crawlee Server](https://github.com/j-zulick/crawlee-server)**: a self-hosted crawling API with bounded crawls, optional Firecrawl rendering for pages built by scripts, and a [deployment guide](https://github.com/j-zulick/crawlee-server/blob/main/DEPLOYMENT.md).
- **[Firecrawl self-hosting notes](https://github.com/j-zulick/firecrawl/blob/main/ops/README.md)**: how a self-hosted Firecrawl fork is deployed with Komodo, sized for a small server, kept running when its browser crashes, and checked with a smoke test.
- **[Workflow hosting with Komodo](https://github.com/j-zulick/workflow-hosting-with-komodo)**: Docker Compose guides for running, updating and checking n8n and Windmill.
- Editorial workflow examples for Dify: [content automation](https://github.com/j-zulick/dify.ai-content-automation) and [content reviewer](https://github.com/j-zulick/content-reviewer-updater).

## Publication and release

- Check the default branch, relevant PRs, tags, releases, assets, and workflow
  triggers before publishing. Continue matching work. If the requested result
  already exists, verify it and report the existing URL.
- Keep documentation-only changes on the default branch through the normal
  review process. Create a release when requested or when this repository's
  distribution process requires one. Preserve published tags. If a write times
  out, inspect the remote state before retrying.
- Run this repository's required checks on the candidate being delivered.
  Verify the actual user path. Open the rendered docs or demo, or download
  and run the published asset when the task includes a release.
- Lead public examples with the user, their decision, and a working result.
  Label fixtures, recorded observations, and measured outcomes. Link evidence
  for claims, preserve upstream credit, and review public files and assets
  for confidential material and credentials.
