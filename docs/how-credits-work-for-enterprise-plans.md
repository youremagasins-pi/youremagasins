---
title: How credits work for enterprise plans
description: Learn about credit-based pricing for enterprise plans.
---

> For the complete documentation index for AI agents, see [llms.txt](https://docs.netlify.com/llms.txt). Markdown versions of any documentation page are available by appending `.md` to its docs.netlify.com URL.

Learn how credits work for Enterprise plans that use Credit-based metered billing. Credit-based metered billing is optimized for large-scale production workloads and AI development workflows. By using credits to measure and bill for usage, teams have flexible, predictable pricing that scales with their actual consumption.

## Credit usage for Enterprise plans

Here is how credit usage is calculated by Netlify's metered billing for Enterprise plans. For more detailed and technical explanations of these usage meters, check out the in-depth documentation on each meter.

| Meter | Credit usage for Enterprise plans | Quick high-level description |
|-------|-------------|-------------------------------|
| [Production deploys](/manage/accounts-and-billing/billing/billing-for-credit-based-plans/how-credits-work/#credit-usage-for-production-deploys) | 15 credits each | Deploying your project to production, build minutes no longer calculated |
| Deploy Previews or branch deploys | 0 credits | Free deployments for previewing, experimenting, and creating versions of your site/app |
| [Compute](/manage/accounts-and-billing/billing/billing-for-credit-based-plans/how-credits-work/#credit-usage-for-compute) | 10 credits per GB-hour | The "processing power" your site/app needs to run things like serverless functions, scheduled functions, background functions, Preview servers, and Agent runners. Compute is made up of Functions & Agents compute and Database compute. |
| [AI inference](/manage/accounts-and-billing/billing/billing-for-credit-based-plans/how-credits-work/#credit-usage-for-ai-inference) | 180 credits per USD of AI model usage | The costs of running AI models and agents on Netlify, particularly for Agent Runners and AI Gateway |
| [Bandwidth](/manage/accounts-and-billing/billing/billing-for-credit-based-plans/how-credits-work/#credit-usage-for-bandwidth) | 20 credits per GB | Data sent out to the internet, such as assets hosted on Netlify or files downloaded from your site/app. Bandwidth is made up of Web bandwidth and Database bandwidth. |
| [Web requests](/manage/accounts-and-billing/billing/billing-for-credit-based-plans/how-credits-work/#credit-usage-for-web-requests) | 2 credits per 10,000 requests | Web traffic requests to your site or app, includes page views, API calls, redirects, requests to serverless functions, asset requests |

Note that Agent Runners usage appears in two meters: the AI model usage during an agent run counts toward AI inference, while the environment the agent works in counts toward Compute. Learn more in [Pricing for AI features](/manage/accounts-and-billing/billing/billing-for-credit-based-plans/pricing-for-ai-features/#pricing-for-agent-runners).

## Looking for flexible pricing, enhanced security and enterprise support?

[Contact Sales](https://www.netlify.com/contact/sales/?attr=contact&ref=contact-our-sales-team&id=cta-contact-sales) to learn more.