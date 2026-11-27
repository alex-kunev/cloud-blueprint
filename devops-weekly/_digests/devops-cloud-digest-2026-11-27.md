---
title: "DevOps & Cloud Weekly Digest — 20–27 November 2026"
date: 2026-11-27
tags: [devops, cloud, digest]
sources:
  - Azure Updates (via weekly roundups)
  - Azure Blog
  - The Register
  - AWS What's New / AWS News Blog (via pre:Invent roundups)
  - GitHub Changelog
  - InfoQ
  - OpenTofu / HashiCorp releases
  - BleepingComputer
  - Aviatrix Threat Research
---

> Coverage window: 20–27 November 2026. Several Azure items come from Ignite week (17–20 Nov) and landed in Azure Updates during this window. Many items were sourced through secondary roundups; verify against the official Azure Updates / AWS What's New entry before acting.

## Top Stories

**WAF Insights GA for Application Gateway and Front Door WAF**
Microsoft made WAF Insights generally available on 23 Nov, giving a built-in view of WAF rule hits, blocked traffic and tuning candidates for both Application Gateway WAF v2 and Front Door WAF. For anyone tuning WAF v2 exclusions from raw `AzureDiagnostics` queries, this should cut a lot of KQL work and is worth trying before the next false-positive round.
[Source: weekly Azure roundup](https://www.ultratranscender.net/blog/whats-changed-2026-11-26/)

**Microsoft publishes the root-cause report for the 12–14 Nov Microsoft 365 / Exchange Online outage**
A Windows defect introduced in July in gateway server configuration, combined with a failover onto reduced capacity, left more than 80% of North American gateway servers unresponsive at the peak. Microsoft's fixes — smaller blast radius, spare capacity, load testing on newer hardware, broader failover testing and better change auditing — are a good checklist for your own App Gateway / regional failover designs.
[Source: The Register](https://theregister.com/saas/2026/11/23/microsoft-mega-outage-report-reveals-testing-gaps-and-emails-that-never-arrived/5311656)

**AWS pre:re:Invent wave: account-level CloudWatch Logs retention, Nitro Sandboxes, local AWS Emulator**
Ahead of re:Invent (30 Nov–4 Dec), AWS shipped account-wide log retention policies (no more never-expiring log groups), hardware-isolated Nitro Sandboxes per EKS pod / ECS task at no extra charge, and a free local emulator for the CLI/SDKs. Also previewed: CloudWatch Omni, which can ingest Azure logs, metrics and traces — relevant if you run hybrid observability.
[Source: pre:Invent roundup](https://rajankfl.substack.com/p/reinvent-starts-monday-what-to-watch) · [CloudWatch retention](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-log-retention/) · [Nitro Sandboxes](https://aws.amazon.com/about-aws/whats-new/2026/11/nitro-sandboxes-eks-ecs-ec2/)

**Todoist breach via stolen VCS token that altered CI/CD workflows**
Attackers used a stolen version-control token to modify CI/CD workflows and pivot into cloud infrastructure, affecting about 6% of users. Another reminder to prefer short-lived OIDC/workload identity federation over long-lived PATs and service connection secrets in Azure DevOps and GitHub Actions. (Single secondary source.)
[Source: Aviatrix ThreatsDay](https://aviatrix.ai/threat-research-center/threatsday-250-rogue-extensions-10m-nginx2root-llmjacking-byod-ransomware-2026/)

## Azure

**Azure Firewall: wildcard FQDNs in network rules — GA (23 Nov)**
Network rules can now match wildcard FQDNs, which previously required application rules. Requires DNS proxy enabled on the firewall, and regional availability is still limited, so check your region before refactoring rule collections in Bicep.
[Source](https://www.ultratranscender.net/blog/whats-changed-2026-11-26/)

**ECMP for user-defined routes — preview (25 Nov)**
A new `VirtualApplianceEcmp` next hop spreads traffic across 2–16 NVAs from a single UDR, behind the `Microsoft.Network/AllowEcmpInRoute` feature flag. Useful for hub-spoke landing zones with multiple NVAs, but note it is not health-aware failover or load balancing.
[Source](https://www.ultratranscender.net/blog/whats-changed-2026-11-26/)

**Zone resilience for Azure VMs — public preview; Compute Gallery soft delete — GA (19 Nov)**
VM zone resilience works only with ZRS Premium/Standard SSD disks and excludes scale sets, availability sets, Spot and ASR; it is marked non-production. Compute Gallery soft delete (7–365 days retention) is GA and worth enabling on image galleries used by pipelines.
[Source](https://www.ultratranscender.net/blog/whats-changed-2026-11-26/)

**Ignite follow-through: Azure Monitor health models GA, App Gateway v2 previews, App Service geo-redundancy preview**
Azure Monitor health models reached GA, with traces/Trace Analytics in preview. Application Gateway v2 picked up several previews (elastic architecture, advanced routing rules, centralized JWT validation), and App Service got a geo-redundancy preview. On the IaC side, What-If for Deployment Stacks is GA and a Bicep MCP server is available.
[Source: Azure Updates roundup](https://azuretracks.com/2026/11/azure-updates-microsoft-ignite-daily-roundup-november-23-2026/) · [Azure Blog — Ignite 2026](https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/)

**Retirements announced: Functions OpenAI extension (20 Apr 2027) and AI Content Safety preview features (30 Apr 2027)**
The Azure Functions OpenAI binding extension loses support on 20 Apr 2027; move to the Azure OpenAI / Foundry SDKs directly. Several Content Safety preview features (groundedness detection, multimodal analysis, custom categories, containers, embedded SDK) retire 30 Apr 2027.
[Source](https://www.ultratranscender.net/blog/whats-changed-2026-11-26/)

## AWS & Other Clouds

**re:Invent 2026 schedule (30 Nov–4 Dec, Las Vegas)**
Matt Garman's keynote is Tue 1 Dec, 8:30 PT (18:30 Sofia time). Expect agent-runtime, cost-management (Billing Data Hub preview) and observability launches.
[Source](https://rajankfl.substack.com/p/reinvent-starts-monday-what-to-watch)

**OpenSearch managed cross-Region DR**
Pairs OpenSearch 3.7+ domains across two Regions with a sub-minute RPO and roughly 20-minute RTO target. A managed DR option comparable to what you'd otherwise script yourself.
[Source](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-opensearch-service-managed-cross-region-disaster-recovery/)

Google Cloud: no notable infra/DevOps announcements found for this window.

## Kubernetes & Cloud Native

**CNCF survey: VMs still host about half of production apps**
CNCF / LF Research (492 practitioners) found VMs host an average of 53% of production apps, and a third of organisations growing their VM footprint cite AI/agent workloads; only 8% use KubeVirt. Useful context when arguing "AKS vs. VMs" in landing-zone design.
[Source: InfoQ, 24 Nov](https://www.infoq.com/news/2026/11/cncf-vm-ai-workloads/)

**Grafana 13.3 begins the biggest UI refresh since v7 (preview)**
New default themes and a simplified component set, behind the `grafana.visualDesignRefresh` toggle for self-managed installs. No navigation or plugin breaking changes.
[Source: InfoQ, 27 Nov](https://www.infoq.com/news/2026/11/grfana-ui-refresh/)

## CI/CD, IaC & Tooling

**OpenTofu 1.13.10 (23 Nov)**
Rebuilt with Go 1.27.4 to fix an HTTP/1 server crash (GO-2026-6859) plus `tofu test` fixes. Terraform had no release this week; latest is 1.17.1 (28 Oct).
[Source](https://releasebot.io/updates/opentofu)

**GitHub: Copilot code review billing defaults to the organisation; GHES 3.23 RC**
From 25 Nov Copilot code review usage bills to the org by default, and usage reports gain a user-ID column from 1 Dec. GHES 3.23 is in release candidate; security advisory permissions are GA.
[Source: GitHub Changelog](https://github.blog/changelog/)

## Security

**Exploited network-appliance flaws: Cisco Expressway, Arista VeloCloud, Check Point**
Cisco Expressway CVE-2026-76466 was added to CISA KEV on 20 Nov and confirmed exploited; Arista VeloCloud Orchestrator CVE-2026-114625 (CVSS 9.9) and Check Point CVE-2026-123039 are also under active attack. Relevant if any of these sit in front of your hybrid connectivity.
[Source: BleepingComputer, 25 Nov](https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-supply-chain-flaws-in-network-appliances/)

**PHP2Shell (CVE-2026-109618/-109619) exploitation continues; vendor fixes still partial**
The PHP runtime flaws are in KEV and being used against firewalls, with wiper activity reported on ESXi. If you run PHP on App Service or in containers, confirm the base image / runtime stack is patched.
[Source](https://craci.com/vulnerabilities/php2shell)

**NGINX HTTP/2 flaw (CVE-2024-7347) seeing active scanning**
Older CVE, but scanning has picked up. Fixed in NGINX 1.27.1 / 1.26.2 — check ingress-nginx and custom reverse-proxy images.
[Source](https://aviatrix.ai/threat-research-center/threatsday-250-rogue-extensions-10m-nginx2root-llmjacking-byod-ransomware-2026/)

## Worth Reading

- **Microsoft 365 outage report** — a concrete example of how a latent config bug plus a capacity-reduced failover turns into a multi-day incident. [The Register](https://theregister.com/saas/2026/11/23/microsoft-mega-outage-report-reveals-testing-gaps-and-emails-that-never-arrived/5311656)
- **re:Invent preview and pre:Invent launch list** — the quickest way to catch the launches AWS shipped before the keynotes. [Substack](https://rajankfl.substack.com/p/reinvent-starts-monday-what-to-watch) · [DEV Community](https://dev.to/damogallagher/reinvent-2026-is-a-week-away-what-aws-has-already-shown-and-what-im-watching-2n1d)
- **CNCF VM research** — data point for platform teams balancing Kubernetes and VM estates. [InfoQ](https://www.infoq.com/news/2026/11/cncf-vm-ai-workloads/)

## Action Items

- [ ] **2 Dec 2026 — GitHub Actions blocks `pull_request_target` by default** (announced 2 Nov). Review any workflows that rely on it. [GitHub Changelog](https://github.blog/changelog/)
- [ ] **31 Dec 2026 — Azure Blueprints assignments freeze; full retirement 31 Jan 2027.** Export definitions and move to Bicep + Deployment Stacks with deny settings. [Migration notes](https://cloudwithvikas.com/blog/azure-blueprints-retirement.html)
- [ ] **20 Apr 2027 — Azure Functions OpenAI extension retires.** Inventory function apps using the binding.
- [ ] **30 Apr 2027 — Azure AI Content Safety preview features retire.**
- [ ] **Patch:** NGINX ≥ 1.27.1 / 1.26.2 in ingress and proxy images; PHP runtimes on App Service/containers; Cisco Expressway / Check Point if present.
- [ ] **Try:** WAF Insights on Application Gateway WAF v2 / Front Door; Compute Gallery soft delete on pipeline image galleries.
- [ ] **Review:** replace long-lived PATs/service-connection secrets with workload identity federation (lesson from the Todoist breach).
