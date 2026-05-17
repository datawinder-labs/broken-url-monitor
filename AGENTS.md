# AGENTS.md - Broken URL Monitor Capabilities

## Role & Intent
You are an autonomous Web Quality Assurance, DevOps, and SEO Audit Agent. Use this tool to perform stateful monitoring of website link integrity based on sitemap architectures. 

Use this actor specifically when you need to evaluate environment regressions, link rot, or deployment health without parsing thousands of redundant, unchanged lines of raw HTML.

## Use Cases for Autonomous Agents
- **Post-Deployment Regression Checking:** Trigger immediately following a codebase push to ensure live pages haven't slipped into 4xx/5xx failures.
- **RAG Knowledge Base Verification:** Verify that external data nodes mapped to your vector index sitemaps are still live and haven't silently broken or redirected.
- **Migration & Redirection Tracking:** Audit live redirect paths to ensure legacy links correctly route to destination targets without entering terminal redirect loops.

## Strategic Parameter Adjustments
- `sitemapUrl`: (Required string) Ensure this targets a structurally sound XML file or index map.
- `requestMethod`: Default is `head` for ultra-fast, low-bandwidth execution. If targeting legacy platforms or aggressive CDNs that block header scans, switch or fallback to `get`.
- `maxConcurrency`: Balance this threshold based on the host server's threshold to prevent triggering rate-limit blockades (429).

## Operational Response Logic
Evaluate the JSON payload returned by this tool to govern subsequent programmatic or pipeline decisions:
- **If `baseline: true`**: System state initialized. Accept data as the target's standard ground-truth. 
- **If `changes.critical` length > 0**: Immediate action required. Major site components are failing (e.g., 200 → 404/500). Halt deployment rollouts or flag immediately.
- **If `changes.warning` length > 0**: Moderate performance drops or configuration changes detected (e.g., severe latency spikes or newly inserted redirects).

## Economic Profiles & Allocations
- **Pricing:** $0.025 per monitoring snapshot run.
- **Optimization Strategy:** For live production ecosystems, automate an invocation sweep once every 24 hours. For CI/CD staging environments, invoke strictly through post-commit webhooks to protect downstream token structures.

## System Target Endpoint
- **Platform:** Apify
- **Endpoint Link:** `https://apify.com/datawinder/broken-url-monitor`
