---
slug: periodic-labs
name: Periodic Labs
aliases: []
website: https://periodic.com
hq: 'Menlo Park, CA (press: San Francisco)'
founded: 2025
layer: materials-rd
layers: []
model: owner-operator
what: 'AI research and deployment company: builds ''AI scientists'' and the autonomous robotic labs they run in; robots synthesize powders and test them, results (including failures) train the next round. Monetizes today by deploying custom AI agents into industrial R&D (semiconductor heat dissipation); long-term target is higher-temperature superconductors.'
fit:
- owns-production
- in-house-software
- data-loop
stage: series-a
total_raised_usd: 1108130000
last_round:
  date: '2026-06-03'
  amount_usd: null
  lead: AMP (Anjney Midha), per pre-close reporting
  valuation_usd: 7500000000
  source: src-20260514-5796ab
investors:
- Felicis (seed lead)
- Andreessen Horowitz
- Accel
- DST Global
- NVentures
- Bezos Expeditions
- Elad Gil
- Eric Schmidt
- Jeff Dean
- Lightspeed
- AMP (Anjney Midha)
founders:
- name: Liam Fedus
  role: Co-founder & CEO
  prior: OpenAI VP Research (post-training; co-created ChatGPT)
- name: Ekin Dogus Cubuk
  role: Co-founder
  prior: Google DeepMind / Google Brain research scientist (GNoME materials; AI-guided robotic lab that produced 41 novel compounds)
headcount: 90
customers:
- semiconductor manufacturer (unnamed; custom R&D agents)
harmonic_urn: urn:harmonic:company:35555342
affinity_id: null
pitchbook: null
status: tracking
spc_owner: Lilly
tags:
- autonomous-lab
- data-loop
sources:
- src-20260326-79447c
- src-20260514-5796ab
- src-20251022-8eb7c0
- src-20261022-682e62
- src-20261008-613300
- src-20261022-8896d1
- src-20261016-29997e
- src-20260601-f7205a
- src-20260909-524e7c
- src-20250930-2f9981
- src-20260403-40fa0e
- src-20261001-8f85ca
- src-20260917-1bcb81
- src-20260106-62dba1
- src-20260403-ba156a
- src-20260929-ca6d19
- src-20261008-83dc1b
- src-20261001-aafb71
- src-20250930-d8be97
- src-20261001-2cffd8
- src-20260612-5506d2
- src-20261010-7b9ecf
- src-20261001-6bb427
- src-20260315-28f497
- src-20261126-3b59aa
- src-20261203-ce602a
data_quality: 'Slide 8: $300M seed. Harmonic: $1.1B raised at $7.5B (2026-06-03). Press: $300M seed at $1.3B (Sep 2025, Felicis lead) then $500M+ at $7.5B led by AMP reported as ''advanced talks'' May 2026 [src-20260514-5796ab]; round amount and lead not confirmed post-close. HQ: Harmonic says Menlo Park, press says San Francisco. Out of SPC range; benchmark only.'
updated: '2026-10-23'
---

## What they do
Periodic builds AI scientists and the autonomous labs they operate in: robotic arms do powder synthesis, ML models run fast simulations, LLMs reason over results, and every experiment (including failures) becomes training data [src-20251022-8eb7c0] [src-20261022-682e62]. The stated long-term target is superconductors that work at higher temperatures, with Moore's Law, fusion and space as the downstream pitch [src-20261022-682e62]. The commercial motion today is deploying custom AI agents into industrial R&D teams, e.g. a semiconductor manufacturer's chip heat-dissipation problem, and the company already has paying semiconductor customers [src-20261022-682e62] [src-20260326-79447c]. Founded May 2025 by Liam Fedus (ex-OpenAI VP Research) and Ekin Dogus Cubuk (ex-DeepMind, GNoME) [src-20260326-79447c].

## Why it fits the theme (or doesn't)
- owns-production: yes for experiments, no for product. It owns and is scaling its own labs ('Autonomous labs are central to our strategy'; funds go to 'scaling labs') [src-20261022-682e62], but what comes out is data, IP and agents, not a material sold by the ton or a part.
- in-house-software: yes. Models, agents and lab orchestration are the company; team co-created ChatGPT, GNoME, MatterGen, Operator [src-20261022-682e62].
- data-loop: yes, and it is the whole thesis: each lab experiment yields gigabytes of high signal-to-noise data and negative results nobody publishes [src-20261022-682e62] [src-20251022-8eb7c0].
- mission-critical-output: not yet. Superconductors are a decade-scale bet; near-term revenue is R&D tooling for semis [src-20260514-5796ab].
- Net: fits the 'own the loop' logic as a benchmark for where frontier-AI money thinks the physical-data moat is. Not an owner-operator of production and priced as a frontier lab ($1.3B to $7.5B in 8 months) [src-20260514-5796ab]. Track, don't model.

## Traction and signals
- 2026-12-03: Fedus at SGLang Summit: 1,300 H200s plus held-out lab data took an open model from ~2-3% to above a frontier model on Periodic's benchmarks; built own X-ray structure analysis model; humans still set hypotheses [src-20261203-ce602a]
- 2026-11-13: Rishabh Agarwal (founding member): 1,300 previous-generation GPUs plus own lab data beat a frontier model on a target task; lab still needs technicians, not fully automated [src-20261113-a56a41]
- 2026-09-17: Own RL stack built for <$1M; at full lab throughput, 4 months of experiments in <2 weeks [src-20260917-1bcb81]
- 2026-06-03 — Round closed at $7.5B valuation per Harmonic; total raised ~$1.1B [Harmonic]
- 2026-05-14 — Forbes: advanced talks for $500M+ at $7.5B led by AMP (Anjney Midha); 'significantly oversubscribed'; fast-follow at higher valuation already discussed; 20+ researchers hired from Meta/OpenAI/DeepMind [src-20260514-5796ab]
- 2026-03-26 — Bloomberg via Dealroom: early talks at ~$7B; paying customers in semiconductors [src-20260326-79447c]
- 2025-10-22 — Launch coverage of $300M seed led by Felicis with a16z, DST, NVentures, Accel, Bezos, Elad Gil, Eric Schmidt, Jeff Dean; team of 2 dozen+; first focus superconductors; no OpenAI money [src-20251022-8eb7c0]
- 2025-09 — $300M seed at $1.3B valuation [src-20260326-79447c] [src-20260514-5796ab]

## Economics (what we know)
- Revenue exists: semiconductor customers pay for custom R&D agents trained on their experimental data [src-20261022-682e62] [src-20260326-79447c]. No revenue figure, pricing or margin disclosed.
- Capital: $300M seed (Sep 2025) then ~$800M more by Jun 2026 at $7.5B; use of funds is team, scaling labs, first generation of AI scientists [src-20261022-682e62] [Harmonic].
- Lab capex, lab count, experiments per day: not disclosed in any source.
- No lead-time or product economics; nothing is manufactured for sale.

## Open questions
- What is the revenue model at scale: agents/services, licensing discovered materials, or spinning out producers? Sources only show R&D agents for semis [src-20261022-682e62].
- How many labs, where, and what throughput (experiments/day)? Radical publishes 50/day; Periodic publishes nothing.
- Does any customer contract give Periodic rights to the resulting materials, or does the customer keep IP?
- Was the 2026 round closed at the Forbes terms (AMP lead, $500M+)? Harmonic shows $7.5B on 2026-06-03 but no amount [src-20260514-5796ab] [Harmonic].

## People
- Liam Fedus, co-founder (ex-OpenAI VP Research, ChatGPT) [src-20260514-5796ab]
- Ekin Dogus Cubuk, co-founder (ex-DeepMind/Google Brain, GNoME) [src-20260514-5796ab] [src-20251022-8eb7c0]
- Named team incl. Dzmitry Bahdanau, Rishabh Agarwal, Muratahan Aykol, Janosh Riebesell, Joe Checkelsky (MIT), Eric Toberer [src-20261022-682e62]
- Scientific advisory board: Carolyn Bertozzi, Mercouri Kanatzidis, Steve Kivelson, Zhi-Xun Shen, Chris Wolverton [src-20261022-682e62]
- Investors to ask: Felicis (Peter Deng led seed) [src-20251022-8eb7c0]; NVentures is the one industrial-adjacent strategic.

## Deep dive (grokbot, 2026-10-23)

- ~$1.1B raised incl. $300M seed; autonomous materials labs; first revenue from unnamed semiconductor maker. Not a producer yet; competes for talent with DeepMind.
- **Experts:** ex-GNoME/DeepMind researchers; semiconductor materials R&D buyers.
