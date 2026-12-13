# Project Spira — research and source notes

Evidence snapshot: 13 December 2026 (previously 9 November 2026). This is a focused initial review, not a systematic literature review, independent audit, or certification of any organization. Sources and organizations should be rechecked before publication and periodically thereafter.

## Evidence

- [IEA, Energy and AI, executive summary (2025)](https://www.iea.org/reports/energy-and-ai/executive-summary): estimates 415 TWh and 1.5% of global electricity consumption for data centers in 2024; projects roughly 945 TWh in 2030 in its base case. The aggregate includes AI and other services. Forecasts depend on assumptions; they are not observed future consumption. IEA identifies AI as a major driver of growth, not the whole sector.
- [Lawrence Berkeley National Laboratory, 2024 United States Data Center Energy Usage Report](https://eta-publications.lbl.gov/publications/2024-lbnl-data-center-energy-usage-report): U.S.-specific historical estimates and scenarios, not worldwide AI-only measurements. Its report discusses water consumption and the electricity-water relationship. Water withdrawn is not necessarily water consumed; water consumption is water not returned immediately to the same source, for example through evaporation.
- [IEA, Powering Artificial Intelligence (2026), executive summary](https://www.iea.org/reports/powering-artificial-intelligence/executive-summary): discusses local community concerns and water stress. Site-specific impacts require site-specific data; exposure to water stress alone does not establish an individual facility's harm.

Per-request footprints depend on workload, hardware, utilization, cooling, energy mix, location and accounting boundaries. They cannot be reliably generalized from these aggregate sources. Hardware manufacturing and other lifecycle effects are outside this initial page's quantitative scope. The individual-use suggestion is a reasonable practical inference, not a quantified estimate of savings.

## Prospective giving options — limited screening

These are examples of broader work, not verified offsets, partners, or recipients of a Voelori donation. No donation has been made. Organization statements are first-party evidence and do not independently prove effectiveness.

- **Clean Air Task Force:** [about, board, annual report, Forms 990 and financial statements](https://www.catf.us/about/); [official giving page](https://www.catf.us/donate/). Reviewed mission and availability of reporting and official donation route. Its climate and clean-energy policy and technology advocacy is broader than AI; its technology choices and policy positions may not suit every donor. We did not independently audit financial statements, measure cost-effectiveness, check all funding sources or assess all programs.
- **Water.org:** [financials, annual reports, audited statements and returns](https://water.org/about-us/financials/); [official giving page](https://water.org/donate/); [2025 impact report](https://water.org/about-us/financials/2025-impact/). Reviewed stated mission, its use of local financial partners and small loans, availability of financial reporting and official donation route. Water access is not equivalent to replenishing water at an AI facility. Loan terms and local outcomes vary; we did not independently assess borrower outcomes, audit finances or verify every program claim.

Donors should check current materials, charitable status and terms in their own jurisdiction, including whether a gift is restricted, recurring, and tax deductible. The availability of financial documents does not itself establish effectiveness. No charity ranking or exhaustive comparison was performed.

## Maintenance and unknowns

Revisit source dates and new studies; seek facility-specific, independently verified electricity and direct and indirect water data where available; consider impacts on communities and ecosystems; update organization due diligence and donation links. No actual local impact, AI-specific share, project partnership, or future donation amount is established here.

## Local AI: scope and tradeoffs

Voelori advocates local AI and intends future work on this subject. Moving a given inference from a remote server to a local device shifts that computation, but does not establish a net environmental saving. Device energy, hardware manufacture and lifespan, workload, model, utilization, electricity supply, and remote training or downloads affect comparisons.

- [Guégain and Coignion, The Battery Price of Edge AI (preprint)](https://arxiv.org/abs/2609.11940) compares selected models on two smartphones and a server and reports that batched server inference was more energy-efficient on average in its tested configurations. Its modeled lifecycle conclusions depend on its assumptions and do not settle all device, model or deployment comparisons. It is a preprint, not a universal result.
- [Chung et al., Where Do the Joules Go? (preprint)](https://arxiv.org/abs/2601.22076) reports substantial inference-energy variation across tasks, hardware and configurations, including utilization. Its server-GPU measurements are not a direct local-versus-cloud comparison.

These sources were reviewed as an initial targeted check, not a comprehensive lifecycle assessment. No quantified saving or universal environmental advantage is claimed.

## Educational interactions (9 November 2026)

The workload explorer gives qualitative decision prompts, not measured recommendations or environmental rankings. The device-energy illustration uses kWh = average watts × minutes / 60 / 1,000. Defaults and slider bounds are illustrative, not device benchmarks. Its boundary excludes embodied impacts, remote services and additional room cooling; it distinguishes whole-device power from incremental AI energy. No carbon, water or cloud-saving conversion is made.

Rechecked the abstract of the mobile/server preprint above and [IEA’s energy-demand chapter](https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai) for the added discussion. The abstract supports a bounded comparison of selected smartphone/server configurations, not a general conclusion about every local workload. IEA describes server, networking, storage and cooling electricity. Workload suitability examples and the recommendation to compare equal-quality outcomes are practical inferences; no device or provider benchmark was run. Voelori’s advocacy and planned work are owner-provided statements, not research findings.

## Interaction and motion update (9 November 2026)

- **Hero spiral:** the earlier artwork was a set of near-concentric rings, which look the same when rotated, and a later duplicate `@keyframes spira-drift` rule replaced the full rotation with a 12° sway over 45 seconds. The artwork is now a true spiral that turns once every 40 seconds with a slow breathing scale, so the motion is visible. It runs only when the visitor has not requested reduced motion, stops while the hero is off screen, and has a pause/play button that is hidden when motion is off. Purely decorative.
- **Reading key:** every interactive element is labeled as a *published estimate* (cited figures), an *illustration* (arithmetic on visitor-chosen values) or a *qualitative guide* (no numbers). Spira has not measured any device, model or facility.
- **Withdrawal vs. consumption:** a concept illustration with a visitor-chosen share of 100 hypothetical units. No real or typical share is stated or implied; the default split is arbitrary.
- **Where does the computing happen?:** a qualitative comparison of cloud, hybrid and fully on-device set-ups across the device, network, data center and upstream (training, downloads, hardware manufacture). It describes which parts of the system a task relies on, not their size. It supports the owner-provided position that suitable local workloads can reduce reliance on centralized AI infrastructure, while stating that local devices still use electricity and that total impact depends on hardware, workload efficiency and electricity supply. No net saving is claimed.
- **Fourth water-pathway step:** explains that local processing moves electricity use, and any related indirect water use, to the grid serving the device. Practical inference from the electricity–water relationship in the Berkeley Lab report; not quantified.
- **Electricity illustration:** adds an idle baseline (additional kWh = max(average W − idle W, 0) × hours ÷ 1,000) and a yearly total (× sessions per week × 52). Defaults (50 W, 10 W idle, 30 minutes, 5 sessions) are arbitrary examples, not device data. A note describes how to measure with a plug-in meter instead.
- **Workload explorer:** adds "Answer questions about recent events" as an example of a remaining remote dependency (retrieval of current information).
- **Hardening:** a Content-Security-Policy meta tag limits scripts, styles and images to the site's own files; scripts write content with `textContent` only.

## Polish pass (9 November 2026)

- **Structure:** sections are numbered 01–07 in page order, and the navigation links to the water pathway and the local-AI section. `index.html` and `styles.css` were reformatted for readability without changing the rendered page.
- **Local AI summary:** "What running locally can change" and "What stays in the picture" restate points already made in the section and the comparison tool. Keeping data on the device applies only when processing truly stays local; it is a privacy point, not an environmental claim.
- **New action, "Try local tools where they fit":** a practical suggestion consistent with Voelori's owner-provided advocacy. It claims no saving and notes that new hardware adds manufacturing impacts and that some tasks suit shared infrastructure better.
- **Sources:** the page's source list now also includes the IEA energy-demand chapter and the two preprints already reviewed above (Guégain and Coignion; Chung et al.).
- **Key terms:** short general definitions (watt, kilowatt-hour, training, inference, local AI, utilization, manufacturing impacts, withdrawal and consumption). They are explanatory, not drawn from a single source, and contain no figures beyond unit definitions.

## Research update (13 December 2026)

Each figure below was checked against the source page or document on 13 December 2026. Text-extraction tools were used to read pages and PDFs, so short quotations were compared rather than whole documents. Figures are published estimates, statistics or rules; Spira measured nothing.

### Electricity

- [IEA, Key Questions on Energy and AI (2026), executive summary](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary): global data-center electricity demand "grew by 17% in 2025"; consumption from AI-focused data centres grew about 50% in 2025; IEA's central projection has demand "roughly doubling from 485 TWh in 2025 to 950 TWh in 2030", around 3% of global electricity demand in 2030. IEA says this "remains close to the trajectory" of its 2025 report (945 TWh base case). The page also says energy use per AI task has dropped "by at least an order of magnitude annually in recent years", and that video generation, reasoning and agentic tasks "can consume hundreds or thousands of times more energy per query than simple text generation". These are relative statements; no per-prompt figure is derived from them. The summary gives no publication month; the suggested citation is IEA (2026).
- [IEA, Energy and AI (2025), executive summary](https://www.iea.org/reports/energy-and-ai/executive-summary): rechecked. The 415 TWh, 1.5% and 945 TWh figures are unchanged. The same summary attributes 45% of 2024 data-center electricity use to the United States, 25% to China and 15% to Europe (noted here, not added to the page).
- [Lawrence Berkeley National Laboratory, 2024 United States Data Center Energy Usage Report](https://eta-publications.lbl.gov/publications/2024-lbnl-data-center-energy-usage-report) (Shehabi et al., published 19 December 2024; [PDF](https://eta-publications.lbl.gov/sites/default/files/2024-12/us_data_center_energy_usage_report_lbnl-2001637.pdf)): U.S. data centers used 176 TWh in 2023, 4.4% of U.S. electricity consumption; scenarios for 2028 range from about 325 to 580 TWh, 6.7% to 12% of forecast U.S. electricity use. The [U.S. Department of Energy release of 20 December 2024](https://www.energy.gov/articles/doe-releases-new-report-evaluating-increase-electricity-demand-data-centers) gives the same figures. The report also estimates the annual average PUE "across all U.S. data centers" fell from 1.6 in 2014 to 1.4 in 2023, mainly because of the shift to larger facilities, and cautions that "the actual PUEs (and WUEs) will likely not be as good as estimated" because its simulations assume systems operate as designed. It defines site WUE (water at the facility level) and source WUE (adding water used to generate the facility's electricity). Its WUE averages are not quoted on the page, to avoid them being read as a per-request footprint.
- [Central Statistics Office (Ireland), Data Centres Metered Electricity Consumption 2025](https://www.cso.ie/en/releasesandpublications/ep/p-dcmec/datacentresmeteredelectricityconsumption2025/keyfindings/): data centres used 23% of total metered electricity in 2025, up from 5% in 2015 (7,663 GWh in 2025). Published 7 July 2026; the key-findings header reads "07 July 2025", which appears to be a typo, since the statistician's comment and page metadata give 2026. Ireland is used as an example of geographic concentration, not as typical.

### Water

- [IEA, Powering Artificial Intelligence (2026), executive summary](https://www.iea.org/reports/powering-artificial-intelligence/executive-summary): "nearly 40% of identified capacity is in areas with high or extremely high baseline water stress" (for data centres dedicated to AI; the summary does not define "identified" or name the water-stress dataset); "the largest share of water use in the data centre value chain takes place upstream in power generation"; cooling equipment "that minimises water use tends to consume more energy, and vice versa". The page's suggested citation is now IEA (2026); earlier notes cited this page without a year.
- [Masanet, Estimating data center water use: Best practices and critical questions (preprint, arXiv, 3 October 2026)](https://arxiv.org/abs/2610.04735): proposes 14 best practices for water-use estimates, assesses 31 studies, and illustrates "a roughly 24-fold difference in possible outcomes" for U.S. 2030 estimates from study-design choices (combinations of published electricity-water intensity and PUE assumptions). Not peer reviewed at the time of checking.
- [World Resources Institute, Baseline Water Stress: China](https://www.wri.org/research/baseline-water-stress-china): used only for the glossary definition; it describes baseline water stress as the ratio between total water withdrawal and available renewable supply. IEA's summary does not say which definition or threshold it used.

### Reporting rules

- [Commission Delegated Regulation (EU) 2024/1364](https://eur-lex.europa.eu/eli/reg_del/2024/1364/oj/eng) (14 March 2024, in force 6 June 2024), first phase of a common Union rating scheme under the Energy Efficiency Directive (EU) 2023/1791: applies to data centres with installed IT power demand of at least 500 kW; first report by 15 September 2024, then by 15 May 2025 and every year thereafter. Reported data include total energy consumption, IT energy, renewable energy, total water input and potable water input, and waste heat reuse. Annex III defines PUE as total energy ÷ IT energy and WUE as total water input ÷ IT energy, so the EU WUE counts water entering the site rather than water consumed. The Commission publishes aggregated data at Member State and Union level; individual data centres' information is kept confidential (Article 5). Read via the Spanish-language Official Journal PDF and a third-party English mirror of the text; the English EUR-Lex page did not return the operative text to our tools, so the wording on the page is our summary.
- [Commission Delegated Regulation C(2026) 3472 (PDF)](https://energy.ec.europa.eu/document/download/b073ba9b-82a8-45cb-b8ba-78dad149e941_en?filename=C_2026_3472_1_EN_ACT_part1_v9.pdf), adopted by the Commission on 21 September 2026 and transmitted to the Council the same day: would amend 2024/1364 and generate public electronic labels based on PUE and WUE classes "by 15 August 2027 and every year thereafter". Delegated acts are subject to scrutiny by the Parliament and Council before publication; Spira did not confirm whether it has been published in the Official Journal, so the page says "if it enters into force". Recheck before publication.

### Rechecked without change

- Guégain and Coignion (arXiv 2609.11940, submitted 10 July 2026): abstract still reports on-device inference about three times less energy-efficient than batched server inference on average in its tests, and attributes most of the modeled local impact to device manufacturing. The page's wording is unchanged.
- Chung et al. (arXiv 2601.22076, v2 30 January 2026): abstract reports up to 25× energy differences by LLM task type, video generation sometimes over 100× image generation, and 3–5× from GPU utilization. Now linked from the "Requests vary widely" card.
- Giving links (Clean Air Task Force about and donation pages; Water.org financials, donation and 2025 impact pages) and the companion project pages loaded. Clean Air Task Force's about page lists Forms 990 for 2018–2025 and financial statements through 2024–2025; Water.org lists annual reports, audited financials and Forms 990 for 2021–2025. Organization due diligence was not otherwise repeated.

### Not checked

- The research-notes link points to `research.md`, which GitHub Pages serves as plain Markdown. It is readable but unstyled; a rendered page would need a separate change.
- Water totals from the Berkeley Lab report's water section could not be read reliably with our tools and were not added.
- The page was not rendered in a browser for this update; see the pull request for the checks that were run.

### Page and code changes

- **Evidence section:** cards 01–03 updated (IEA 2026 update; IEA water notes; water-stress share), and three cards added: "Some places carry more" (Berkeley Lab U.S. share, Ireland CSO share), "Requests vary widely" (IEA 2026 relative statements; Chung et al. linked) and "Water estimates disagree" (Masanet preprint).
- **Action section:** a question about PUE and WUE disclosure, and a "Reading a facility report" box explaining PUE and WUE, the water–energy cooling trade-off, Berkeley Lab's average PUE estimate and the EU reporting scheme.
- **Key terms:** PUE and WUE; baseline water stress.
- **Fixes:** the "Your example task" label no longer shows without JavaScript when its select is hidden; when the idle value is at or above average power, the per-session formula now says nothing is added instead of showing a negative subtraction next to a zero result.

