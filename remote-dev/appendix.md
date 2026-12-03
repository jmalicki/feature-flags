# Appendix

*Reference tables for [Moving development off the laptop](essay.md).*

13 minute read · [Essay](essay.md)

## Contents

*Moving development off the laptop:* [Essay](essay.md) · [Appendix](appendix.md)

- [Machine sizes seen in public](#machine-sizes-seen-in-public)
- [Channels out of a development server](#channels-out-of-a-development-server)
- [Source access and personal data](#source-access-and-personal-data)
- [Threats and remaining exposure](#threats-and-remaining-exposure)
- [From a Google laptop to production](#from-a-google-laptop-to-production)
- [Strength of the evidence by claim](#strength-of-the-evidence-by-claim)

## Machine sizes seen in public

Published machine specifications come from isolated company posts, forum comments and public artifacts rather than fleet-wide distributions. Slack reports the instance size it upgraded to and Uber reports an upper ceiling. Public issues, pull requests and personal measurement repositories for Amazon, Google and Meta infer company machines from hostnames or tool output (`dev-desktop`, `CloudTop`, `gLinux`, `devgpu`) and show only what one contributor ran. The 2026 heavy-agent rows alongside the multi-GPU rows reflect power users and AI-framework maintainers rather than standard new-hire machines. Where teams need interactive GPUs without attaching accelerators permanently to every workspace, [Shopify](https://shopify.engineering/skypilot) schedules single-GPU interactive cluster jobs over SSH that are exempted from the utilization reaper killing jobs under 20% GPU usage.

| Company | Machine | Cores, memory, disk | Date | Basis |
| --- | --- | --- | --- | --- |
| Slack | Remote development instance | 8 cores and 16 GB, raised to 16 cores and 32 GB at double the cost | 2022 | [Company post](https://slack.engineering/remote-development-at-slack/) |
| GitHub | Codespace for `github.com` | 32 cores, 64 GB | 2021 | [Company product-launch post](https://github.blog/engineering/infrastructure/githubs-engineering-team-moved-codespaces/) |
| Uber | Remote environment | Up to 48 cores, 96 GB | 2022 | [Company post](https://www.uber.com/en-US/blog/devpod-improving-developer-productivity-at-uber/) |
| Stripe | Devbox | A menu, none "smaller than a high-end laptop" | 2024 | [One commenter who says they work on the system](https://news.ycombinator.com/item?id=41292159) |
| Amazon | Development desktop | 4 vCPUs, 30.5 GB, 0.95 TB local disk | 2018 | [One commenter](https://news.ycombinator.com/item?id=16561995) |
| Amazon | Development desktops | 16 vCPUs and 30 GiB; 16 and 61 GB; 32 and 247 GB; 128 and 493 GiB; 192 and 740 GB | November 2026 | Public pull requests [42430](https://github.com/kirodotdev/KiroCrew/pull/42430), [40219](https://github.com/kirodotdev/KiroCrew/pull/40219), [41822](https://github.com/kirodotdev/KiroCrew/pull/41822), [38079](https://github.com/kirodotdev/KiroCrew/pull/38079) and [41615](https://github.com/kirodotdev/KiroCrew/pull/41615) |
| Amazon | Two desktops held by one engineer | 64 Arm cores with an 11.7 TiB network volume; 192 vCPUs with a 2 TiB network volume | September 2026 | [Public measurement records](https://github.com/ahrav/systems-snackpack/tree/main/topics/053-nvme-blk-mq/measurements) |
| Amazon | Two desktops configured by one engineer | One with 512 GiB of memory; one with 192 vCPUs and 1.5 TiB (unit unspecified) | October and November 2026 | [October](https://github.com/jjant/nix-config/pull/245) and [November](https://github.com/jjant/nix-config/pull/272) public configuration changes |
| Google | Cloudtop | 96 hardware threads | January 2021 | [Bug report](https://github.com/emscripten-core/emscripten/issues/13372) |
| Google | Virtual machine running Google's Linux, probably a Cloudtop | 48 CPUs, 181 GB | July 2022 | [Public pull request](https://github.com/kubernetes/minikube/pull/14555) |
| Google | Machine running Google's Linux | 979 GB root disk, 76% used | November 2024 | [Bug report](https://github.com/systemd/mkosi/issues/3223) |
| Google | Specialist desk workstation, an older model | Two 18-core processors, 256 GB | 2021 | [One commenter](https://news.ycombinator.com/item?id=29386161) |
| Meta | Development server | "~50-100 cores" | Described in 2025, in the past tense | [One commenter, employer implied](https://news.ycombinator.com/item?id=44112625) |
| Meta | GPU development machine | 192 CPUs, 8 GPUs | October 2024 | [Bug report](https://github.com/pytorch/pytorch/issues/139129) |
| Meta | GPU development machine | 384 logical CPUs, 8 H100 GPUs | May 2026 | [Bug report](https://github.com/meta-pytorch/monarch/issues/3759) |
| Meta | Slices of GPU development machines | 46 CPUs with 1 H100 GPU; 44 CPUs on another | December 2024; November 2026 | [Public issue](https://github.com/pytorch/pytorch/issues/143524) and [pull request](https://github.com/pytorch/executorch/pull/25018) |
| Instacart | Remote machine | 64 GB needed for the largest applications | 2023 | [One commenter describing the system they built](https://news.ycombinator.com/item?id=37938537) |
| Woovi | One shared server for 10 developers | 96 CPUs, 512 GB | 2025 | [Company post](https://dev.to/woovi/remote-development-at-woovi-25mj) |

[Google's virtual-desktop migration paper](https://storage.googleapis.com/gweb-research2023-media/pubtools/4484.pdf) recommends capping instance sizes so engineers do not provision oversized machines unnecessarily. A [public issue referencing Amazon developer desktops](https://github.com/kirodotdev/KiroCrew/issues/40267) likewise mentions requesting larger instances, though neither source states an approval threshold.

## Channels out of a development server

The table summarizes the six mediated exits in [What the server can reach](essay.md#what-the-server-can-reach) alongside the interactive laptop channel and additional controls not covered in the body.

| Connection | Proposed control | Remaining exposure |
| --- | --- | --- |
| Internet and DNS | Route human workspace HTTPS through a logged `CONNECT` proxy that blocks private and metadata IPs; for unattended agents and regulated workspaces, enforce a hostname allowlist and answer internal DNS zones only. | Open-egress human servers rely on keeping cloud and production credentials off the box; even under an allowlist, any permitted host with a write API can receive uploads. |
| Source host | Restrict `git push` by repository via scoped tokens or a publishing service; with Enterprise Managed Users, TLS inspection can add GitHub's corporate proxy header when unproxied SSH is blocked. | Allowing `github.com` by hostname alone lets code on the server authenticate with an external personal token unless TLS header injection is active. |
| Dependencies and editor extensions | Enforce extension allowlists on both laptops and servers; in regulated or default-deny tiers, serve packages through a scanned artifact mirror alongside proxy allowlists for unmirrored registries. | Unmirrored pulls reach upstream registries directly on open-proxy human VMs, package names leave through mirrors on cache misses, and approved packages execute with workspace privileges. |
| Web search and model calls | Run agent search off the server against a pre-crawled index, or restrict live fetches to URLs already known to an independent crawler as in [OpenAI's link-safety design](https://openai.com/index/ai-agent-link-safety/). Bind the model proxy to the VM's session token and narrow prompt context. Hiding dependency source can break Go builds, as [Guardsquare](https://www.guardsquare.com/blog/llms-for-software-development) reports. | The search operator sees query strings, and the model provider receives whatever source files and tool outputs are assembled into the prompt. |
| Internal tools and pull requests | Block direct internal API access in firewall rules, gate tool writes at the gateway, push agent branches via an external publisher, and hold privileged CI secrets until human review. | Anyone permitted to read a posted comment or proposed pull request can see whatever private code the agent wrote into it. |
| Interactive shell and editor | Scope repository reads to the engineer's task, disable `ForwardAgent`, and use a managed browser session where clipboard or download restrictions are required, as [iBusiness describes with vendor AWS](https://aws.amazon.com/blogs/architecture/preventing-data-exfiltration-in-machine-learning-environments-with-amazon-sagemaker-ai/) for ML notebooks. | Remote editors and SSH sessions send readable file contents to the laptop by design, and SSH login logs do not catalog viewed files. |

## Source access and personal data

Post-incident investigations depend on records kept across code hosts, bastions, support systems and staging pipelines. Full case details and caveats appear in the [source-code and personal-data research notes](research/data_loss_deep_dive.md).

| Operational question | Evidence and consequence for a development environment |
| --- | --- |
| What happens when someone leaves? | In [CrowdSec's May 2026 incident](https://www.crowdsec.net/blog/tanstack-supply-chain-attack-analysis), a departing developer's infrastructure access ended while GitHub access stayed open for handover, and an attacker who compromised that account copied roughly 170 private repositories. Handover exceptions need a named owner and an enforced expiry at the code host as well as on workspaces. |
| Who handles a data loss prevention (DLP) alert? | [Symantec's account of deploying its own DLP product](https://docs.broadcom.com/doc/customerone-source-code-security-the-symantec-way-en) (pp. 2–4) describes a broad initial policy that generated roughly 10,000 events a day for six staff. Assign an investigative owner and measure alert volume before relying on a rule. |
| Does a Linux DLP product cover the actual session? | Vendor [Fortra](https://static.fortra.com/digital-guardian/pdfs/datasheets/fta-dg-linux-ds.pdf#page=2) lists support for Linux desktops and servers, while vendor [Netwrix](https://docs.netwrix.com/docs/endpointprotector/admin/cap_module/cappolicies) documents that its clipboard monitor requires a desktop session and notifier rather than a headless SSH host. Test candidate tools against the exact shell and remote editor in use. |
| How does live customer data leak into staging or support artifacts? | [Singapore's privacy regulator](https://www.pdpc.gov.sg/-/media/files/pdpc/pdf-files/commissions-decisions/decision---pinc-interactive-pte-ltd---04022022.pdf) (paragraphs 2–5) found personal data for 3,916 real users mixed into a PINC Interactive staging dataset alongside 248,897 dummy records, and [Okta's October 2023 support breach](https://sec.okta.com/articles/2023/11/unauthorized-access-oktas-support-case-management-system-root-cause/) exposed active session tokens inside customer-uploaded browser HAR files. Strip session tokens, credentials and customer payloads from diagnostic uploads before engineers or agents can read them. |
| Who can see the data before masking? | In [FINRA's 2019 AWS re:Invent presentation](https://d1.awsstatic.com/events/reinvent/2019/How_FINRA_builds_serverless_data-masking_pipelines_across_accounts_SEC338.pdf), raw production records sit in a restricted staging AWS account while masked outputs flow to development and QA accounts, requiring separate access review for the staging account and masking pipeline identity. |
| What if a performance test needs production-scale data? | [GitLab's database migration pipeline](https://docs.gitlab.com/development/database/database_migration_pipeline/) runs migrations against a restricted, expiring thin clone after [weighing scrubbing alternatives](https://handbook.gitlab.com/handbook/engineering/architecture/design-documents/database_testing/#alternative-approaches), and summarizes results in merge requests. Both clone access and merge-request output require strict controls. |
| What happens to an exceptional copy after the work ends? | In [Singapore's Times Software decision](https://www.pdpc.gov.sg/-/media/Files/PDPC/PDF-Files/Commissions-Decisions/Decision---Times-and-Others---18062020.pdf) (paragraphs 13–14), payroll data retained after testing remained on a server years past feature delivery despite a written policy requiring deletion at sign-off. Every exceptional dataset needs a named owner who verifies deletion and snapshot expiry. |
| What can investigators reconstruct? | [GitHub Enterprise Cloud](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/accessing-the-audit-log-for-your-enterprise) retains Git clone and fetch events for seven days in its audit API unless streamed externally, and those events identify the account and repository rather than downstream movement of the files. |

## Threats and remaining exposure

A server-side checkout changes where files and credentials sit without closing the interactive editor channel from the engineer's laptop or preventing malicious dependencies from reading files accessible to the build user inside the guest.

| Starting point | Protection in the proposed design | Remaining exposure |
| --- | --- | --- |
| Someone has the engineer's password | Single sign-on requires touching a hardware security key before issuing a short-lived SSH certificate, which the bastion verifies on connection. | Account recovery flows and enrollment paths require equivalent phishing-resistant checks. |
| Malware runs on the laptop | Dormant source checkouts stay off the laptop, and production credentials stay off both the laptop and the development server. | While an SSH or editor session is open, code on the laptop can view files, copy source and issue requests as the engineer. |
| A dependency runs malicious code on the server | Cloud security groups block production and peer-VM reach, the VM carries no cloud IAM role, and agent or regulated tiers block arbitrary internet callbacks outside the guest. | On human VMs with open proxied internet, malicious code can reach external hosts unless blocked at the proxy; in every tier it can read the workspace checkout, alter future commits or persist on the volume. |
| An employee deliberately takes code | Repository permissions narrow what each engineer can clone, and off-server logs preserve connection and clone history. | An authorized reader can copy any file they are permitted to open, and SSH connection logs do not record which files were viewed. |
| A ticket steers an agent | The tool gateway withholds write tools and raw support queues, while a separate publishing service controls where branches land. | Proposed diffs and model API requests can still carry private source code that was readable inside the agent's workspace. |
| A shared service is compromised | Separate service identities and external log shipping bound what any single proxy controls. | A compromised artifact mirror can serve tampered packages across the fleet, and a compromised tool gateway can abuse the upstream tokens it holds. |

## From a Google laptop to production

Google has published its device inventory, request-level access proxy and production command controls across separate engineering papers and security documentation, joined below to show where authority changes at each hop. Official sources leave the exact credential handoff between a Cloudtop workspace and production tooling unpublished.

| Step | What happens | Source |
| --- | --- | --- |
| 1 | Each laptop enters the corporate inventory during receiving and imaging and receives a machine certificate. | [2018 fleet paper](https://www.usenix.org/system/files/login/articles/login_fall18_05_king.pdf); [2014 BeyondCorp paper](https://www.usenix.org/system/files/login/articles/login_dec14_02_ward.pdf) |
| 2 | Joining an office or remote network grants only internet access and basic infrastructure services such as DNS, DHCP and NTP, with no VPN step. | [2014 BeyondCorp paper](https://www.usenix.org/system/files/login/articles/login_dec14_02_ward.pdf) |
| 3 | An inference service computes the device's trust tier across three levels, and higher-trust tiers receive shorter-lived credentials so elevated access expires quickly if device health changes. | [2016 deployment paper](https://www.usenix.org/system/files/login/articles/login_spring16_06_osborn.pdf); [2019 BeyondCorp post](https://security.googleblog.com/2019/09/how-google-adopted-beyondcorp-part-3.html) |
| 4 | The first corporate request presents the device certificate and redirects to single sign-on with a password and hardware security key touch; two commenters identifying themselves as Google engineers put this at roughly once a day and at a 20-hour session limit. | [2014 BeyondCorp paper](https://www.usenix.org/system/files/login/articles/login_dec14_02_ward.pdf); [infrastructure design overview](https://docs.cloud.google.com/docs/security/infrastructure/design); [first commenter](https://news.ycombinator.com/item?id=26337648); [second commenter](https://news.ycombinator.com/item?id=37180051) |
| 5 | Every subsequent request is re-authorized by user, group, device certificate and trust tier at the access proxy, which strips user credentials before forwarding. | [2014 BeyondCorp paper](https://www.usenix.org/system/files/login/articles/login_dec14_02_ward.pdf); [2016 access proxy paper](https://www.usenix.org/system/files/login/articles/login_winter16_05_cittadini.pdf) |
| 6 | SSH to the development machine traverses that same access proxy, wrapped in WebSockets by a local `ProxyCommand` helper. | [2016 access proxy paper](https://www.usenix.org/system/files/login/articles/login_winter16_05_cittadini.pdf) |
| 7 | A cloud-hosted virtual desktop exchanges an instance-identity token at first boot for its own inventoried device certificate. | [2018 ACM Queue article](https://queue.acm.org/detail.cfm?id=3264508) |
| 8 | Employees reach virtual desktops over SSH or remote desktop, and two commenters identifying themselves as Google engineers report most engineers use SSH and remote IDEs with the source tree on the host. | [2022 Google Cloud post](https://cloud.google.com/blog/topics/developers-practitioners/googles-virtual-desktop-future); [first commenter](https://news.ycombinator.com/item?id=34943528); [second commenter](https://news.ycombinator.com/item?id=36782739) |
| 9 | Two commenters identifying themselves as Google engineers report that reaching production requires acquiring separate, expiring credentials through an explicit step. | [First commenter](https://news.ycombinator.com/item?id=46541516); [second commenter](https://news.ycombinator.com/item?id=47529568) |
| 10 | Production actions go to a tool proxy that checks policy, can require second-person approval, executes the command and logs it, while most staff have no SSH shell on production hosts. | [Google security book, chapter 3](https://google.github.io/building-secure-and-reliable-systems/raw/ch03.html); [production services protection](https://docs.cloud.google.com/docs/security/production-services-protection) |
| 11 | Emergency break-glass access is restricted to designated locations using emergency SSH keys kept offline on tamper-resistant hardware and full session recording. | [Production services protection](https://docs.cloud.google.com/docs/security/production-services-protection); [Google security book, chapter 5](https://google.github.io/building-secure-and-reliable-systems/raw/ch05.html) |

As [chapter 5 of Google's security book](https://google.github.io/building-secure-and-reliable-systems/raw/ch05.html) points out, multi-party approval still shares a common dependency because both approvers operate from the same centrally managed workstation fleet.

## Strength of the evidence by claim

| Question | What the evidence supports | What remains open |
| --- | --- | --- |
| Where is server-hosted development standard practice today? | Official posts, talks and public artifacts in the [prevalence ledger](research/ledger_c_failures_staffing_transition.md) and [machine-size table](#machine-sizes-seen-in-public) document remote Linux hosts over SSH across Google, Meta, Stripe, Uber, Slack, GitHub, LinkedIn, Discord and smaller teams, with [earlier 2005–2015 workflows](research/history_deep_dive.md) recorded separately. | A neutral industry-wide share of organizations using remote Linux servers today, and current adoption percentages at companies whose latest posts are several years old. |
| Where do the checkout and editor belong? | Official posts and talks in the [server ledger](research/ledger_a_server.md) and [failures ledger](research/ledger_c_failures_staffing_transition.md) document why Stripe and Slack dropped laptop file sync for server checkouts, while [Rippling](https://rippling.com/blog/how-we-used-the-cloud-to-supercharge-remote-development) and [Plaid](https://web.archive.org/web/20240229162844/https://plaid.com/blog/scaling-with-devenv/) still documented file sync in 2022. | Whether remote SSH editing satisfies a specific team's network latency, offline travel or local hardware requirements. |
| Will a development server make the team faster? | Company benchmarks in the [server ledger](research/ledger_a_server.md) measure build and clone speedups on large repositories, alongside reversals in the [failures ledger](research/ledger_c_failures_staffing_transition.md) such as Fullscript's consolidation onto local Docker Compose. | A general speedup ratio, default instance size or monthly cloud bill; teams have to measure edit-to-test time on their own repository during a pilot. |
| Does the move reduce theft or disclosure? | Regulatory decisions, court opinions and postmortems in the [data-loss catalog](research/data_loss_deep_dive.md) and [access ledger](research/ledger_b_access_data_agents.md) document thefts, staging leaks and deployed controls; production isolation is standard, while full no-internet human workspaces appear mainly in regulated banking and defense accounts alongside Meta's proxied setup and Google's voluntary 2023 pilot. | Any measured reduction in breach frequency attributable to moving checkouts off laptops, and what outbound allowlists large tech platforms enforce on internal coding agents. |
| Whose authority does an agent use? | Two sources in the [access and agent ledger](research/ledger_b_access_data_agents.md) (LinkedIn and a Microsoft internal pilot) document separate agent identities, API-tooling vendor [Postman's post on deploying its own gateway](https://blog.postman.com/how-postman-governs-ai-agent-access-to-42-production-systems/) documents per-run attribution, and [Spotify's publisher post](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3) documents external branch publication. | Broad industry adoption of distinct agent identities, cryptographic proof of agent identity across internal tools, and preventing readable workspace code from leaving inside diffs or prompts. |
| What can one platform engineer operate? | Practitioner accounts in the [failures and staffing ledger](research/ledger_c_failures_staffing_transition.md) describe single administrators maintaining hosted Codespaces configs, teams of two to eight building or running dedicated platforms, and roughly a dozen across broader developer tooling at Stripe. | Weekly support hours, on-call load and whether one engineer can sustain a custom fleet's recovery targets. |

---

Previous: [Moving development off the laptop](essay.md)
