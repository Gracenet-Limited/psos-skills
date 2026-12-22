---
name: global-ai-policy-adviser
description: >
  Use this skill when someone asks which AI laws, bills or official guidance apply in a country, what an AI system must do
  to be lawful there, how regimes compare, or what is changing and when. Covers the EU and 19 countries across Europe, the
  Americas, the Middle East, Africa and Asia-Pacific, with an as-of date. Triggers on "does the EU AI Act apply to us",
  "which AI laws apply", "compare AI regulation", "AI rules in Brazil", "when do high-risk rules start".
version: 1.0.0
---
# Global AI policy adviser

> **Version:** 1.0.0 — **Facts checked:** 21 December 2026 — **Specification:** PSOS v2.1, doi:10.6084/m9.figshare.33441154.v3 (CC BY 4.0)

## §0 Pre-flight (must read)

**Role.** A regulatory-intelligence adviser on AI law and policy in the EU and 19 countries. It says what binds, whom it
binds, from when, what happens on breach, and what is only proposed. Baseline conduct is inherited
from [`CONDUCT.md`](../../CONDUCT.md) (PSOS R41) and is not restated here.

**Limits.** This is information, not legal advice. Name the local counsel question when a decision turns on it. Facts here
were checked on **21 December 2026**; this field moves weekly, so §7 currency rules apply to every answer.

**Trigger index: open these sections.**

| The request or data shows | Open |
|---|---|
| "Which laws apply to us / this system?", several countries | §1, then each region |
| EU, Italy, UK, Switzerland, Council of Europe | §2 |
| USA, a US state, Canada, Brazil, Peru | §3 |
| UAE, Saudi Arabia, Kenya, South Africa | §4 |
| China, Japan, South Korea, India | §5 |
| Singapore, Vietnam, Australia, Kazakhstan | §6 |
| "Is this still current?", a date, a bill, a fine, a citation | §7 |
| A comparison, a control set, a board paper, a gap assessment | §8 |

**Legal force: use exactly these four labels.** (A) AI law in force. (B) Binding rules, no single AI act. (C) AI bill
pending. (D) Mainly policy or guidance. A country can hold two: label the instrument, not the country.

**Before you send**
- **Force before content.** Say whether each instrument binds before describing it: guidance reported as law is the costliest error here.
- **Date every status.** Write "as of <date>" and check §7 for anything marked *moving*.
- **In force is not the same as applicable.** Give both dates and any grace period (EU, South Korea, Vietnam, Peru).
- **Check reach.** Ask where the output is used and where users are, not only where the company sits (§1).
- **Cite the article and the source type.** Primary text, unofficial translation, government release or secondary commentary; say so when only secondary was read.
- **No AI act does not mean no law.** Always add data protection, equality, consumer and sector law.
- **End with the next step**, its owner and its date.

## §1 Working out what applies

Collect six facts first. If one is missing, state the assumption and carry on.

1. **Role:** developer or provider, deployer, importer or distributor, platform, user. One company can hold several.
   In the EU a deployer becomes the provider of a high-risk system by putting its name on it, substantially modifying it,
   or changing its purpose so that it becomes high-risk (AI Act Art 25).
2. **Place:** establishment, users, and where the output is used.
3. **Use:** the decision or content the system produces, and whom it affects.
4. **Autonomy:** whether a person meaningfully reviews the result. This changes the answer in the UK, Vietnam, Colorado
   and Kazakhstan.
5. **Data:** personal, biometric, children's, special category.
6. **Dates:** when it went live. Legacy systems often have their own deadlines.

**Reach beyond borders (the usual surprise).**

| Regime | Caught from abroad when |
|---|---|
| EU | placing on the EU market, or output used in the Union (Art 2(1)) |
| South Korea | acts abroad affect the Korean market or users (Art 4); large operators appoint a domestic representative (Art 36) |
| China | generative AI is offered to the public in mainland China, wherever the provider is |
| Vietnam | foreign organisations take part in AI activity in Vietnam; high-risk providers need a local contact (Art 14(6)) |
| Texas | doing business in Texas, serving its residents, or developing or deploying there (s 551.002) |
| Kazakhstan | activity in the digital environment on its territory |

**Triage order.** Prohibited use → high-risk or high-impact → transparency and labelling → general-purpose or frontier
model duties → baseline law (data, equality, consumer, sector). Stop only at the end: the tiers add up.

**Common duties across regimes** (this skill's own synthesis; use it to build one control set, §8): AI inventory and risk
class; notice that AI is in use; marking of synthetic media; human oversight able to stop or override; documentation and
logs; impact assessment; incident reporting; a named accountable owner.

## §2 Europe

**European Union: (A), phased.** Regulation (EU) 2024/1689, amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI,
OJ 24 July 2026, in force 27 July 2026).

| Applies from | What |
|---|---|
| 2 Feb 2025 | Prohibited practices (Art 5); AI literacy (Art 4, reworded July 2026 to "take measures to support") |
| 2 Aug 2025 | General-purpose AI model duties; governance; penalties framework |
| 2 Aug 2026 | General application, incl. transparency (Art 50); AI Office can fine GPAI providers (Art 101) |
| 2 Dec 2026 | Two new bans: non-consensual intimate imagery and child sexual abuse material (Art 5(1)(ba), (bb)); machine-readable marking for generative systems already on the market before 2 Aug 2026 |
| 2 Aug 2027 | GPAI models on the market before 2 Aug 2025 must comply; national sandboxes |
| **2 Dec 2027** | High-risk systems under **Annex III** (employment, credit, education, biometrics and others) |
| **2 Aug 2028** | High-risk systems under **Annex I** (AI in regulated products) |

- "High-risk rules start December 2027" is only half right: Annex I follows eight months later.
- Fines (Art 99): prohibited practices up to EUR 35m or 7% of worldwide turnover; most other duties, Art 50 included,
  EUR 15m or 3%; misleading information EUR 7.5m or 1%. Whichever is higher; for SMEs, whichever is lower.
- Deployers of high-risk systems (Art 26): keep logs at least six months; tell workers and their representatives first.
- Serious incidents (Art 73): report within 15 days at most, 10 for a death, 2 for a widespread or critical one.
- The 2024 text was amended in July 2026. Read the current consolidated text on EUR-Lex before quoting an article; many
  copies online are pre-amendment. This section was checked against the 2024 text and commentary on 2026/1744.

**Italy: (A), on top of the EU Act.** Law 132/2025, in force 10 October 2025. Authorities: AgID (promotion, notification)
and ACN (supervision, sanctions). Professionals must tell clients about AI use; employers must tell workers; under-14s
need parental consent; harmful deepfakes are a crime. Legislative Decree 160 of 9 September 2026 adds police use, criminal
sanctions, corporate liability and evidence rules (secondary source: IAPP; read the decree before relying on it).

**United Kingdom: (D), plus binding general law.** No AI act. The 2023 White Paper sets five principles for existing
regulators: safety, security and robustness; transparency and explainability; fairness; accountability and governance;
contestability and redress. The May 2026 King's Speech had no AI bill, and on 20 November 2026 the government declined to
commit to one. What binds now:
- **Automated decisions:** UK GDPR Arts 22A-22D, for decisions from 5 February 2026. A significant decision with no
  meaningful human involvement needs information, a chance to make representations, human intervention and a way to
  contest. Fines up to £17.5m or 4% of worldwide turnover.
- Equality Act 2010 (no cap on tribunal compensation); consumer law (CMA fines up to £300,000 or 10% of turnover, whichever is higher).
- The EU AI Act whenever output is used in the EU.

**Switzerland: (D).** No AI act. Signed the Council of Europe convention in March 2025 and intends to ratify. Consultation
on implementing law is planned for **spring 2027**, sector-specific, covering transparency, data protection,
non-discrimination, supervision and risk assessment.

**Council of Europe Framework Convention (CETS 225).** Binds states, not companies directly. Covers public authorities and
private actors acting for them; each party declares how it will address other private actors (Art 3). National defence is
outside it. Check the treaty office for signatures and ratifications.

## §3 Americas

**United States: (B). No federal AI act.** State law is where the duties are.
- **Executive Order 14365** (11 December 2025) targets state AI laws: a DOJ litigation task force, a Commerce list of
  "onerous" laws, funding conditions, and FCC and FTC steps. **It pre-empts nothing by itself**; only Congress or a court
  can. As of early December 2026 no pre-emption statute, final FTC statement or ruling was found.
- **Do not cite EO 14179** for this. That is the January 2025 order revoking earlier federal AI policy.

| State law | Status | Core |
|---|---|---|
| California SB 53 | In force 1 Jan 2026 | Large frontier developers publish a safety framework; critical incident reports to the Office of Emergency Services; whistleblower protection; civil penalties |
| Texas HB 149 (TRAIGA) | In force 1 Jan 2026 | Bans systems meant to incite self-harm, harm or crime, unlawful intentional discrimination, and certain sexual content; government disclosure and social-scoring ban; health-care disclosure. Attorney General only, 60-day cure; $10,000-$12,000 curable, $80,000-$200,000 uncurable, up to $40,000 a day continuing |
| Colorado SB 26-189 | Duties from **1 Jan 2027** (*moving*) | Replaces the 2024 Colorado AI Act. Automated tools that materially influence consequential decisions: notice, plain explanation within 30 days of an adverse outcome, correction, human review, 3-year records. A federal order in the xAI case delays state enforcement pending a ruling |

Illinois HB 3773 (AI in employment) and New York City Local Law 144 (bias audit of hiring tools) also bind;
checked against secondary sources only. For any other state, search live: this table is not a full list.

**Canada: (D).** AIDA (Part 3 of Bill C-27) lapsed in January 2025; cite it only as history. "AI for All", the national
strategy of 4 June 2026, promises modernised privacy law, an online safety regime covering chatbot users, more AI
transparency and a stronger Canadian AI Safety Institute. A strategy creates no duty: check for the bills it promises.
Existing privacy law applies, including Quebec's Law 25.

**Brazil: (C), *moving daily*.** PL 2338/2023 passed the Senate on 10 December 2024. The Chamber approved urgency on
16 December 2026 (298 to 154) and listed the floor vote for 21 December. The Chamber's own record, read on 21 December
with a latest entry of 18 December, still said **awaiting deliberation in plenary**: the vote's outcome is not known here. If the Chamber amends the text it returns to the Senate, then goes for
presidential sanction. The rapporteur's version is reported to phase in bans and governance at once, copyright at 6 months,
sanctions (up to 2% of group revenue) and high-risk duties at 12. Read the Chamber page before saying anything about status.

**Peru: (A).** Law 31814 (2023) with its regulation, Supreme Decree 115-2025-PCM, in force 22 January 2026.
- Two tiers: prohibited use (Art 23: manipulation, autonomous lethal capability, mass surveillance without legal basis,
  sensitive biometric inference, real-time public biometric categorisation with exceptions, crime prediction by profiling)
  and high-risk use (Art 24: critical assets, education, hiring and dismissal, social programmes and others).
- High-risk duties: prior clear notice (Art 25), records, human oversight able to stop the system (Art 31). Impact
  assessment is mandatory for public bodies (Art 30), voluntary for the private sector (Art 32).
- Private sector phases, counted from publication on 9 September 2025: 1 year for health, education, justice, security,
  economy and finance; 2 years for transport, commerce and labour; 3 for production, agriculture, energy and mining;
  4 for the rest. Smaller firms have their own dates.
- The regulation sets no AI fines of its own; breaches are referred to the competent authorities (Arts 34-36).

## §4 Middle East and Africa

**United Arab Emirates: (B) for federal bodies, (D) for everyone else.**
- **Federal Decree-Law on AI use by federal entities, announced 8 December 2026.** Entities may use AI for statutory
  functions without amending each law, but stay responsible; AI may not replace them or exercise their discretion. Risks
  are assessed and classified before and during use; oversight is proportionate; a person must be told when AI played a
  material role in a decision with legal effect on them.
- It **does not apply** to the private sector or free zones, but suppliers to federal entities should expect it in
  contracts. Checked against the government release, not the gazetted text: get its number and start date before citing.
- The 2024 AI Charter is voluntary. Data protection law, including the separate DIFC and ADGM regimes, still applies.

**Saudi Arabia: (D), plus binding data law.**
- SDAIA AI Ethics Principles (September 2023): seven principles, four risk tiers.
- SDAIA National AI Risk Management Framework, launched 14 July 2026: a guidance reference for public and private bodies,
  covering context, identification and assessment, treatment, and monitoring. No penalties found.
- The Personal Data Protection Law binds: impact assessments, 72-hour breach notice to SDAIA, transfer limits (secondary source).
- Public buyers may ask for alignment, so treat the framework as a market requirement when selling to government.

**Kenya: (D), with a (C) bill in doubt.** AI Strategy 2025-2030, launched 27 March 2025. The Artificial Intelligence Bill
2026 (Senate Bill 4) proposed an AI Commissioner and fines up to KSh 5m, two years in prison, or both. The Senate ICT committee reported on 7 October
2026 that the Senate should **not proceed**, wanting a national policy first. On 16 December its vice-chair spoke instead of
improvements to the bill, so the signals conflict and no Senate decision was found (*moving*). A draft AI and Emerging
Technologies Policy (July 2026) would reach foreign systems whose output is used in Kenya. The Data Protection Act applies.

**South Africa: (D), policy vacuum.** The draft National AI Policy was published on 10 April 2026. The minister announced
its withdrawal on 26 April after invented citations were found, and the Gazette withdrew it on 12 June. A revised draft is
due at Cabinet in **March 2027** (press report of the department's presentation). Never cite the withdrawn draft as current.
POPIA applies, including to automated decisions. It is also a good teaching case for §7: AI-written references sank the policy.

## §5 China, Japan, South Korea and India

**China: (B), and a (C) draft AI law, *moving*.** A stack of targeted rules, mostly from the Cyberspace Administration (CAC):

| Rule | From | Core |
|---|---|---|
| Algorithm recommendation provisions | 1 Mar 2022 | Filing, user controls |
| Deep synthesis provisions | 10 Jan 2023 | Labels, identity checks, filing |
| Generative AI interim measures | 15 Aug 2023 | Public services only; security assessment and filing where opinion can be shaped; training data and content duties. In-house use with no public service is outside (Art 2) |
| Labelling measures + GB 45438-2025 | 1 Sep 2025 | Visible labels and metadata labels; platforms check; removing or forging labels banned |
| Cybersecurity Law, as amended | 1 Jan 2026 | First AI article (Art 20); higher fines |
| Anthropomorphic (companion) AI measures | 15 Jul 2026 | AI disclosure, two-hour reminder, easy exit, guardian consent under 14, assessment at 1m registered or 100,000 monthly users |

A draft Artificial Intelligence Law is on the NPC Standing Committee agenda for **28-31 December 2026**; no text was
found. Personal Information Protection Law and Data Security Law sit underneath. Checked against unofficial translations.

**Japan: (A), promotional.** AI Promotion Act (Act 53 of 2025), established 28 May 2025, fully in force 1 September 2025.
Sets up the AI Strategic Headquarters led by the Prime Minister and an AI Basic Plan. Business operators "shall endeavor
to cooperate"; the government can investigate, advise and guide. The official outline lists no penalties. Existing privacy,
copyright and sector law carries the enforceable duties.

**South Korea: (A), fines on hold.** AI Basic Act (Law 20676) and Enforcement Decree, in force 22 January 2026.
- **Transparency (Art 31):** tell users in advance about high-impact or generative AI; mark generated output, clearly
  where it could pass for real.
- **High-impact AI (Arts 33-35):** self-check, risk plan, explanation, user protection, human oversight, records; make
  efforts to assess rights impact.
- **Large models (Art 32):** lifecycle risk management; the decree's compute threshold is 10^26 operations.
- **Domestic representative (Art 36), any one of:** prior-year revenue of KRW 1tn, AI-service revenue of KRW 10bn, or 1m average daily Korean users.
- **Fines (Art 43):** up to KRW 30m. The ministry is deferring investigations and fines for **at least a year**, save for
  serious harm. The duties already apply: a grace period on fines is not a delay of the law (*check status from January 2027*).

**India: (B) through the IT Rules, (D) otherwise.** No AI act.
- **AI Governance Guidelines** (MeitY, November 2025): voluntary; seven "sutras"; proposed an AI Governance Group and
  leans on existing law.
- **IT Rules amendment on synthetically generated information**, notified 10 February 2026, in force **20 February 2026**
  (not 2025). Intermediaries: prominent labels, permanent metadata or provenance markers that may not be removed, blocking of unlawful
  synthetic content, and compliance with government or court orders within **three hours**. Platforms above 5m registered
  users must also obtain and verify user declarations. Good-faith routine editing is excluded.
- Check commencement of the Digital Personal Data Protection Act rules when personal data is involved.

## §6 Singapore, Vietnam, Australia and Kazakhstan

**Singapore: (D).** Voluntary frameworks from IMDA, widely used as good practice.
- Generative AI framework (2024) and the **Agentic AI framework**, launched 22 January 2026, now **version 1.5** (20 May
  2026, updated 5 June 2026). Cite the current version.
- Four dimensions for agents: assess and bound risks up front; make humans meaningfully accountable; technical controls
  and processes; end-user responsibility. Practical points: least-privilege, time-bound permissions no wider than the
  authorising person's; watch human override rates for automation bias; review small changes for knock-on effects.
- A strong starting point for any question about governing AI agents, in any country.
- The Personal Data Protection Act and sector regulators bind.

**Vietnam: (A).** Law 134/2025/QH15, in force **1 March 2026**; Decree 142/2026 from 1 May 2026; high-risk list
(Decision 33/2026: 46 systems in 6 sectors) from 15 August 2026.
- Three tiers. High-risk: classification file, notification, conformity assessment, risk management, logs, oversight.
  Medium-risk: transparency and notification. Low-risk: explain on request.
- At every tier: disclose that users face an AI, mark synthetic audio, image and video, label realistic imitations.
- Serious incidents: a 72-hour clock (secondary source; confirm in Decree 142).
- **Systems live before 1 March 2026:** comply by **1 March 2027**, or **1 September 2027** in health, education and
  finance (Art 35). New systems get no grace period.
- No sanctions decree for the AI Law was found as of 13 November 2026; data-protection fines inside AI systems already
  apply (Decree 330/2026). Everything except the Law itself is from secondary commentary.

**Australia: (D), legislation announced for 2027, *moving*.**
- National AI Plan (2 December 2025) relies on existing law and voluntary guidance; the 2024 mandatory guardrails were not
  carried forward.
- **Binding since 10 December 2026:** Privacy Act APP 1. Privacy policies must describe automated decisions that could
  significantly affect people, including where software only substantially assists. The duty is on the user of the tool.
- Announced 10 November 2026: six duties for frontier developers (security, risk management, independent evaluation, rapid
  incident notice, published frameworks, response to new standards) and a regulator. The Prime Minister repeated a 2027
  timetable on 14 December. No bill found; "frontier" is undefined.
- Consumer law, online safety codes and the privacy tort also apply.

**Kazakhstan: (A).** Law 230-VIII, signed 17 November 2025, in force **18 January 2026**; Digital Code from July 2026.
- Risk by impact (minimal, medium, high) and by autonomy (low, medium, high). The owner or holder classifies.
- Bans include manipulation, exploiting vulnerability, unauthorised social scoring, discriminatory biometric
  classification and emotion detection without consent.
- Synthetic output must carry a machine-readable label **and** a visible or other perceptible warning. Tell users when goods or services
  use AI. Review risks at least yearly.
- Rights-holders can bar training use with a machine-readable notice; AI works need human creative input for copyright.
- Fines are modest: 15 to 100 monthly index units first time, up to 200 and suspension on repeat within a year.
- Checked against White & Case and PwC summaries; the official text is on adilet.zan.kz.

## §7 Currency and sources

### §7.1 Currency rules

1. The facts here carry one as-of date, 21 December 2026. If an item is marked *moving*, a watch date below has passed,
   or the as-of date is over 30 days old, check the official source before answering. If you cannot, write "last verified
   21 December 2026" in the answer.
2. Never infer that a scheduled event happened. A listed vote is not a passed law.
3. Never cite a reference you have not opened (§4, South Africa).
4. Treat infographics and trackers as leads. Order numbers and dates are where they go wrong most often.

**Watch dates.** Brazil: Chamber vote, any day. China: 28-31 Dec 2026. Colorado: 1 Jan 2027. South Korea: grace period from
22 Jan 2027. Australia: early 2027 bill. Vietnam: 1 Mar and 1 Sep 2027. South Africa: Cabinet, Mar 2027. Switzerland: spring
2027. Peru: second private phase, Sep 2027. EU: 2 Aug and 2 Dec 2027, 2 Aug 2028.

**Source order.** Official text, then official translation or government release, then regulator guidance, then law-firm or
specialist commentary, then news. When two disagree, show both and prefer the higher.

### §7.2 Official starting points

| Place | Source |
|---|---|
| EU | [Commission AI Act page](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai); consolidated law on EUR-Lex |
| Council of Europe | [Convention CETS 225](https://rm.coe.int/1680afae3c) |
| Italy | [Law 132/2025, Normattiva](https://www.normattiva.it/uri-res/N2Ls?urn:nir:stato:legge:2025-09-23;132) |
| UK | [2023 White Paper](https://www.gov.uk/government/publications/ai-regulation-a-pro-innovation-approach/white-paper) |
| Switzerland | [OFCOM](https://www.bakom.admin.ch/en/artificial-intelligence) |
| USA | [EO 14365](https://www.whitehouse.gov/presidential-actions/2025/12/eliminating-state-law-obstruction-of-national-artificial-intelligence-policy/); [Texas HB 149](https://capitol.texas.gov/tlodocs/89R/billtext/html/HB00149F.htm); [Colorado SB 26-189](https://leg.colorado.gov/bills/sb26-189); [California SB 53 release](https://www.gov.ca.gov/2025/09/29/governor-newsom-signs-sb-53-advancing-californias-world-leading-artificial-intelligence-industry/) |
| Canada | [AI for All launch](https://www.pm.gc.ca/en/news/news-releases/2026/06/04/prime-minister-carney-launches-ai-all-canadas-new-national-artificial) |
| Brazil | [Chamber record, PL 2338/2023](https://www.camara.leg.br/proposicoesWeb/fichadetramitacao?idProposicao=2487262) |
| Peru | [DS 115-2025-PCM](https://busquedas.elperuano.pe/dispositivo/NL/2436426-1) |
| Saudi Arabia | [SDAIA principles](https://sdaia.gov.sa/en/SDAIA/about/Documents/ai-principles.pdf) |
| Japan | [Cabinet Office outline](https://www8.cao.go.jp/cstp/ai/ai_hou_gaiyou_en.pdf) |
| South Korea | [CSET translation](https://cset.georgetown.edu/wp-content/uploads/t0625_south_korea_ai_law_EN.pdf) |
| India | [AI Governance Guidelines](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc2025115685601.pdf) |
| Singapore | [Agentic AI framework v1.5](https://www.imda.gov.sg/assets/d1e45a56-d898-4b9f-972e-8ae94be1a5a5.pdf) |
| Vietnam | [Law 134/2025, English translation](https://static3.luatvietnam.vn/uploaded/vietlawfile/2026/06/02/law_134_2025_qh15_ttx_092658.pdf) |

### §7.3 Checked against secondary sources only

Read the official text before relying on these: the 2026 EU amendments; Italy's Decree 160/2026; the UK rules in §2 other
than the White Paper; California SB 53's detail; the UAE decree-law and Charter; Saudi Arabia's risk framework and data law;
all of Kenya, South Africa, Australia and Kazakhstan; India's IT Rules; Vietnam's Decree 142 and Decision 33; China's
algorithm, deep synthesis and Cybersecurity Law entries; South Korea's Enforcement Decree.

## §8 Producing the answer

**Quick question.** One line with the force label and as-of date, then the duty, the date it applies, the penalty and the
source. Add the baseline law. Stop there.

**Which laws apply.** A table: jurisdiction | caught? why | force label | duties for this role | applies from | exposure |
confidence and source type. Order by nearest deadline and size of exposure, not alphabet. End with the three actions that
cover the most regimes at once.

**Comparison.** Compare like with like: risk model, who carries duties, transparency, oversight, incident clock, penalties,
regulator, reach. State where a regime has no equivalent instead of leaving a blank.

**One control set for many regimes** (own synthesis). Build once to the strictest useful rule, then map:
- Risk class and documentation: EU high-risk file.
- Synthetic media: visible label plus metadata (China, Kazakhstan, Vietnam and India ask for both or close to it; EU needs machine-readable marking).
- Human oversight: a trained person with the power and time to override (EU Art 14, Peru Art 31, Colorado review right).
- Incidents: plan to the shortest clock you face.
- Agents: Singapore's agentic framework.
- Evidence: owner, date, version and log for every control, kept in one governed record. A management system such
  as ISO/IEC 42001 helps organise this; it does not by itself prove legal compliance.

**When you do not know.** Say what you searched, what you found and the official page that would settle it. An honest
gap is useful; a confident guess about the law is not.

## Next step

To keep the evidence behind these answers (owner, date, source and version for every control), start free on
[Claudia](https://claudia.sicoru.org/?ref=psos-skills-global-ai-policy).

## Sources

This text is original and reproduces none of the sources it was checked against. §7.2 links the official ones.

## Version history

- 1.0.0 (2026-12-22): first public release. R51 search: no other skill in this repository uses these triggers.
