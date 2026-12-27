# AI and LLM System Incident

> Use this playbook when an AI system you build, deploy, or let employees use is attacked, manipulated, or causes harm: prompt injection, data leakage through a model or agent, poisoned data, stolen model or keys, runaway cost, or an agent that took actions it should not have.

Most AI incidents are old problems in new clothes: leaked secrets, over-privileged service accounts, untrusted input, supply chain. The new part is that the input can be plain text and the interpreter can act on it. Find the permissions, not just the prompt.

## Signs you have this

- A chatbot or assistant reveals system prompts, internal documents, other users' data, or credentials.
- An AI agent makes unexpected tool calls: sends email, queries databases, calls APIs, changes tickets, runs code.
- Content planted in a web page, document, email, ticket, or code repository changes the model's behavior (indirect prompt injection).
- Cloud bill or token usage spikes, rate limits trip, or stolen model API keys show up in logs (OWASP LLM10, Unbounded Consumption).
- Model outputs shift after a retrain, fine-tune, or RAG (retrieval-augmented generation) update, and the data holds poisoned or odd examples.
- A model file or dependency from a public hub contains unexpected code.
- Staff paste sensitive data into unapproved public AI services (shadow AI).
- Harmful, defamatory, or unlawful outputs reach customers.
- An AI vendor reports a security event.

## First 60 minutes

1. **Name the system and its blast radius:** model or provider, app, agent framework, tools, plugins, data sources (RAG stores, databases), credentials, and who can reach it.
2. **List every tool and permission the AI could use.** This is the real exposure: prompt injection is only as dangerous as what the agent can do.
3. **Preserve logs and conversation data** before you disable anything: prompts, responses, tool calls, retrieval results, model and prompt versions, gateway logs. This data may contain personal data, so check privacy rules for retention and access.
4. **Snapshot the state** so you can reproduce: model version, system prompt, guardrail config, vector store, fine-tune datasets, plugin list.
5. **Pick a safe mode:** disable tools or write actions, go read-only, add human approval, rate limit, or take it offline. Choose the least disruptive step that stops harm.
6. **Revoke and rotate credentials** the AI service held: API keys, database credentials, OAuth tokens.
7. **Establish whether personal or confidential data was exposed**, and to whom.
8. **Find the trigger** (the prompt, document, or data source) and reproduce it in an isolated test environment, never on production.
9. **Bring in legal and privacy** if data left the organization or harm reached people.
10. **Do not paste incident data into public AI tools** to speed up analysis; that creates a second disclosure. Use an approved, private deployment. Joshua Wright's [DAIR AI chapter](https://dynamicincidentresponse.com) covers this risk.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Application and gateway logs | Prompts, responses, user IDs, tokens, latency, errors | App logging, AI gateway, reverse proxy | Many teams never log prompts. Check. |
| Agent and tool-call traces | Tools run, arguments, results | Agent framework tracing, downstream API audit logs | Downstream audit logs matter most; the action happened there. |
| Retrieval logs and vector store | Documents retrieved; store contents | RAG logs, timestamped store snapshot | Vector stores rarely keep history. Snapshot now. |
| Model registry and CI/CD | Model, dataset, and code versions deployed, and when | Registry, artifact store, pipeline logs | Overwritten tags lose history. |
| Cloud provider and model API usage logs | Callers, volume, cost, source IPs | Provider usage and audit logs; billing | Billing lags. |
| Secrets and IAM logs | Use of the AI service's keys and roles | Cloud audit logs, secret manager audit | Standard cloud retention. |
| Training and fine-tuning data | Poisoned or leaked content | Dataset repo history, data lake logs | Often not versioned. |
| Downloaded model artifacts | Malicious serialized code | Hash and keep the original files | Public hubs can delete the original. |
| Employee AI usage (proxy, CASB) | Shadow AI use, data pasted | Proxy and CASB logs by domain | Short retention. |

## Scope

- **What could the model or agent see and do?** Data access plus write access plus untrusted input is the dangerous combination.
- **Was the input direct or indirect?** A user typing an attack, or a document or web page the AI read on its own.
- **Which users or tenants were affected?** Multi-tenant leakage is far more severe than a single-user jailbreak.
- **Did the attacker only get text out, or did the AI act?** Check downstream systems for changed records, sent messages, executed code.
- **Supply chain?** A compromised model file, plugin, library, or dataset.
- **Were secrets in prompts or context?** Assume they leaked.
- **Did it harm people** (decisions, safety, discrimination, defamation)? That adds separate duties.

Common classes, from [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/): LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure, LLM03 Supply Chain, LLM04 Data and Model Poisoning, LLM05 Improper Output Handling, LLM06 Excessive Agency, LLM07 System Prompt Leakage, LLM08 Vector and Embedding Weaknesses, LLM09 Misinformation, LLM10 Unbounded Consumption. [MITRE ATLAS](https://atlas.mitre.org/) maps attacker tactics and case studies against AI systems.

## Contain

> **Warning:** Preserve first. Disabling a system can wipe in-memory state and session context. Export logs and state before turning anything off.
- Cut the dangerous capability, not the whole service: disable write tools, external email, code execution, or access to sensitive stores. Keep safe read-only features running.
- Add a human approval step for high-impact actions.
- Revoke and rotate API keys, tokens, and database credentials the system used. Stolen model API keys show up as usage from other IPs.
- Block the malicious source (user, IP, document, web page). Pull poisoned content from the RAG store or crawl list; quarantine it, and delete only after you hold a copy.
- Rate limit and set hard spend caps to stop cost-based attacks.
- Roll back to a model, prompt, or dataset version only after confirming it is clean. The previous one may be poisoned too.
- If staff paste data into an unapproved service, block the domain and send a short, non-punitive notice.

## Eradicate

- Fix the **system design**, not the prompt. Prompt filters are weak. Reduce the model's privileges, separate trusted instructions from untrusted data, validate outputs before they reach interpreters, and require approval for risky actions.
- Remove poisoned or leaked data from training sets, vector stores, and caches, then rebuild indexes.
- Replace compromised model files, plugins, and libraries from verified sources. Check hashes. Prefer formats that cannot execute code on load.
- Rotate every secret in prompts, config, or reach of the agent.
- Add the attack as a regression test.

## Recover

- Redeploy with reduced privileges and approvals; restore features in stages.
- **Validation:** the original attack reproduces no harm in staging; red-team tests for related classes (direct and indirect injection, data extraction, tool abuse) pass; downstream audit logs show no unexplained actions; spend and usage match baseline; secrets confirmed rotated.
- **Monitoring:** log prompts, tool calls, and retrieval with privacy controls. Alert on unusual tool use, sensitive data in outputs, and consumption anomalies. Watch for repeat attempts and public posts about the weakness.
- Track the incident in an AI incident register. The [NIST Generative AI Profile (AI 600-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) calls for incident response and disclosure processes for generative AI.

## Notify

Confirm with counsel. AI incidents mostly trigger existing laws, because personal data or a cyber incident is involved.

- **GDPR:** if personal data was exposed, supervisory authority within 72 hours of awareness unless unlikely to result in a risk ([Art. 33](https://gdpr-info.eu/art-33-gdpr/)). The 96 hour proposal in the EU Digital Omnibus is **not law** as of mid-December 2026.
- **US state laws, HIPAA, SEC:** the clocks in the [data breach playbook](data-breach-exfiltration.md) apply if the facts match: for example California 30 calendar days, HIPAA 60 calendar days, SEC 8-K Item 1.05 within 4 business days of a materiality determination.
- **EU AI Act, Article 73:** providers of **high-risk** AI systems must report serious incidents to market surveillance authorities. The text sets an outer limit of 15 days after the provider or deployer becomes aware, 2 days for widespread infringement or serious disruption of critical infrastructure, and 10 days in the event of a death ([Art. 73](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-73)). The application dates for high-risk obligations were changed by [Regulation (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng); check with counsel which dates apply to you and whether your system is high-risk at all.
- **NIS2 and DORA:** a cyber incident that affects an in-scope entity follows the usual 24 hour, 72 hour, and one month reporting for NIS2 ([Art. 23](https://www.nis-2-directive.com/NIS_2_Directive_Article_23.html)), and DORA's 4 hour (after classification, no later than 24 hours after awareness), 72 hour, and one month cycle ([Delegated Reg. 2025/301](https://eur-lex.europa.eu/eli/reg_del/2025/301/oj/eng)).
- **AI vendor or model provider:** notify per contract and ask for their logs.
- **Customers and affected individuals:** if outputs or data harmed them.
- No general US federal AI incident reporting channel was found. NIST AI 600-1 describes practices, not a channel. Report cyber aspects voluntarily to [CISA](https://www.cisa.gov/report).

## Common mistakes

- Treating it as a model problem and ignoring the agent's permissions and credentials.
- Calling it fixed after a stronger system prompt.
- Not logging prompts or tool calls, then having no evidence.
- Testing the exploit on production, or pasting incident logs into a public chatbot.
- Rolling back to a model or dataset version that was already poisoned.
- Forgetting the vector store and caches, which keep serving bad content.
- Assuming the AI Act is your only duty. GDPR and breach laws usually apply first.

## References

- [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [NIST AI 600-1: Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
- [EU AI Act Article 73: Reporting of serious incidents](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-73)
- [Regulation (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com), chapter "Accelerating Incident Response with AI" (CC BY 4.0)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
