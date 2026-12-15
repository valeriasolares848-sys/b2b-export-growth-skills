# B2B Export Growth Skills

> 中文版：[README.zh-CN.md](README.zh-CN.md)

A set of AI-assistant skills (Skills) distilled from running a B2B export
independent site and overseas customer development at a Chinese factory.
Not a theory checklist: almost every rule maps to a real mistake — a
hreflang tag off by one character and a whole language version ignored by
search engines; confusing "their products look like ours" with "they will
actually buy", and spending weeks developing companies with no purchasing
power.

Skills are operating manuals for AI assistants: drop a skill folder into a
tool that supports Skills (Claude Code and similar), then give instructions
in plain language. The assistant follows the workflow and the red lines in
the manual.

Skill bodies are currently in Chinese; English versions are on the way.

## The 4 skills

| Skill | Problem it solves |
|-------|-------------------|
| [seo-audit](skills/seo-audit/SKILL.md) | Why your independent site gets no traffic and pages don't rank. Audits in order: crawlability/indexing → technical foundation → on-page → content quality → backlink authority, with a hreflang / canonical section for multilingual sites. |
| [ai-seo](skills/ai-seo/SKILL.md) | Why ChatGPT, Perplexity and Google AI Overviews cite competitors instead of you when buyers ask questions. Includes an AI-visibility audit workflow, answer-block writing, and llms.txt essentials. |
| [competitor-profiling](skills/competitor-profiling/SKILL.md) | Turn one competitor into a dated, comparable profile: positioning, product lines, markets, SEO, social. Core discipline: facts, inferences and implications kept in separate layers; "not found" never means "doesn't exist". |
| [prospect-verification](skills/prospect-verification/SKILL.md) | Verify overseas prospects before scoring them. Evidence first: five-source checks, evidence grading, product fit and purchase likelihood scored separately, so you don't waste time on companies that can't buy. |

## Who this is for

- Factories and trading companies running a B2B inquiry site (no online checkout)
- Multilingual sites (English + target-market languages) that win inquiries from Google and AI search
- Teams actively developing overseas wholesalers, importers, distributors and project buyers
- Tight budgets: the whole workflow uses free tools and free tiers only

Not for: pure B2C e-commerce, or sellers who live on marketplace traffic
(Amazon, Alibaba.com).

## How to use

1. Copy the skill folders you need from `skills/` into your AI tool's skills directory (check your tool's docs for the path).
2. Replace the "fill in your own facts" placeholders first: your product lines, target markets, your real MOQ and lead-time wording, and whether you hold certifications (if you don't, say so — never invent them).
3. Give plain-language instructions, e.g. "Run an seo-audit on my site", "Check whether AI answers cite us for '[product] wholesale supplier'", "Verify this company — is it worth developing?"

One red line runs through every skill: **never fabricate**. No invented
certifications, prices, customer cases or specs. If the assistant can't
find something, it writes "not found". That is what makes the method hold
up over time.

## License

MIT: free to use, modify and redistribute, including commercially, with
the copyright notice kept.

The seo-audit, ai-seo and competitor-profiling skills are adapted from
[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
(MIT), rewritten for B2B export independent sites — thanks to the original
author. prospect-verification is an original framework.

## About

These skills come from the day-to-day work of
[VANSELI LIGHTING](https://vanselilighting.com), a lighting factory in
Guzhen, Zhongshan, China, selling finished lighting and hardware-accessory
OEM/ODM to wholesalers and project buyers overseas. Sanitized and open
sourced so other exporters don't have to step on the same rakes.
