<p align="right"><a href="dossier.ru.md"><img src="https://img.shields.io/badge/Read_in-Russian-1f6feb?style=for-the-badge" alt="Russian"></a></p>

# Artificial Intelligence: From Tool to Infrastructure of Power

**Author: Alexey Krol**

**2025 → 2026 → 2027 \| Analytical dossier**\
Data as of December 2, 2026. Version 4.2 — post-audit.

![Three stages of AI development: 2025, 2026, and a scenario for 2027](images/01_trajectory_en.png)

## 1. The main thesis and how it holds up

The author's hypothesis: **2025 — democratization of intelligence, 2026 — industrialization, 2027 — the fight for control.** Checking it against the facts gives this result.

| Part of the hypothesis | What supports it | What limits it | Conclusion |
|----|----|----|----|
| 2025 — democratization | The share of Americans aged 18–64 who use generative AI rose from 44.6% (Q3 2024) to 54.5% (Q3 2025) \[14\]. In February 2025, China's open model DeepSeek-R1 briefly matched the best American model \[19\] | Access to the tool became widespread, but the means of producing it did not: already in 2025, five companies invested more than \$400 billion in infrastructure \[1\] | True for users, not true for owners of capacity |
| 2026 — industrialization | Capex plans of four companies — about \$730 billion \[6–8\]; NVIDIA's data center revenue doubled \[4–5\]; Anthropic held the largest IPO in history \[64\]; AI is measurably speeding up AI development \[40\] | Supply has been industrialized, but the effect has not: about 20% of U.S. businesses use AI \[17\], the share of companies where AI contributes noticeably to profit has not grown \[18\], and there are few signs so far of a restructuring of the whole economy \[25\] | True for infrastructure and labs, premature for the economy as a whole |
| 2027 — the fight for control | Export controls, protection against distillation, closed models, the dispute over the pace of development (sections 4–5, 11, 14–15) | The fight did not start in 2027: almost all of its episodes are events of 2026 | This is already a fact of 2026; the forecast for 2027 is that it will intensify and produce its first outcomes |

**Refining the hypothesis.** The three stages do not replace one another; they are a shift in emphasis. Mass use keeps growing in 2026 too, and control over capacity was already concentrating in 2025. By the end of 2026, the word "control" refers to three different disputes:

1.  **over access** — who gets the most powerful models (vetted organizations, labs' internal systems, closed military networks);
2.  **over resources** — who gets chips, electricity, and computing capacity (export rules, local bans on data centers);
3.  **over AI itself** — whether the speed at which it develops and improves itself can and should be limited.

The author of the original version did not single out the third dispute; after November 30, 2026 (section 11), it cannot be avoided.

**How to read this dossier.** Every claim has a status: **fact** (a published result with a date), **source estimate** (an organization's forecast or opinion), **calculation** (the dossier authors' arithmetic on other people's data), and **scenario** (a conditional assumption about 2027). Full-year 2026 results do not exist as of the data date; where data cover only part of the year, the period is stated. Scenarios are not assigned percentage probabilities: there is no basis for such numbers.

## 2. Dashboard of measurable changes

| Indicator | 2025 | 2026 | 2027 |
|----|----|----|----|
| Capital expenditures of the largest tech companies \[1, 6–8\] | \>\$400 billion at five companies — fact, IEA estimate | In April, the IEA expected 75% growth, that is, \>\$700 billion (calculation). Four companies' fall plans for the year: Amazon ≈\$220 billion, Alphabet \$195–205 billion, Microsoft ≈\$170 billion, Meta \$135–145 billion — about \$730 billion. These are plans, not a final result | Alphabet promises significant growth; the companies have not given figures for 2027 |
| Electricity consumption of the world's data centers \[2–3\] | 485 TWh, +17% year over year — fact | There is no annual IEA estimate. Calculated trajectory: ≈560 TWh | Same trajectory: ≈650 TWh. The IEA's reference point for 2030 is 1,000 TWh |
| NVIDIA data center revenue, August–October quarter \[4–5\] | \$51.2 billion — fact | \$107.6 billion (+110%) — fact | No forecast for the comparable quarter |
| Share of Americans aged 18–64 who use generative AI, Q3 \[14\] | 54.5% — fact | 60.8% — fact (it was 61.8% in Q2) | No numerical forecast |
| Share of U.S. workers who use AI several times a week or more, August \[16\] | 23% — fact | 32% — fact | No numerical forecast |
| Announced job cuts citing AI, U.S., January–October \[20–22\] | 48,414 — fact (54,836 for the full year) | 121,401 — fact, 2.5 times as many | No forecast; month-to-month swings are huge |
| All announced job cuts, U.S., January–October \[20\] | 1,099,500 — fact | 617,189 (−44%) — fact | Depends on the economy as a whole |
| Length of tasks that AI completes half the time, in hours of human work \[11–12\] | ≈1 hour (March 2025) — fact | up to 27 hours (November 2026, part of the test set) — fact | 200 hours by July — a naive extrapolation, as METR itself describes it |
| New industrial robots worldwide \[56–57\] | 603,307 — fact | 655 thousand — IFR forecast | ≈700 thousand — calculation from the IFR forecast |
| Metro areas where Waymo robotaxis are available \[58–59\] | 5 — calculation from a company statement | 15 as of December 1 — company statement | No numerical forecast |

![Capital expenditures and NVIDIA revenue, 2025–2027](images/02_capital_en.png)

**How the calculated figures were obtained.**

- *Capex:* \$700 billion = \$400 billion × 1.75. The \$730 billion total adds up the midpoints of four companies' ranges; companies count capital expenditures differently, so the total is approximate. The four companies are part of the IEA's group of five, so \$730 billion cannot be compared directly with \$400 billion: it is a lower bound for the five.
- *Electricity:* 485 × (1000/485)^(n/5) for n = 1 and 2, that is, steady growth of 15.6% a year to the level the IEA expects in 2030 in its current policies scenario. The IEA does not publish its own annual estimates for 2026–2027. In April, the IEA gave a figure of about 950 TWh for 2030 \[2\]; in the November World Energy Outlook, 1,000 TWh \[3\]; the more recent figure is used.
- *Job cuts:* the previous version compared all of 2025 with ten months of 2026. The periods are now the same: 121,401 / 48,414 = 2.51. The previous "notional full-year estimate" (124–146 thousand) has been removed: monthly values in 2026 ranged from 1,265 to 38,579, and extending such a series by two months is meaningless. The November report comes out on December 3, and the annual report on January 7 \[24\].
- *Robots:* the IFR forecasts 655 thousand installations in 2026 and 806 thousand in 2029, which corresponds to growth of 7% a year; 655 × 1.07 ≈ 700 thousand. The publicly available summary has no IFR forecast specifically for 2027.
- *Waymo:* the company said it had tripled its number of metro areas to 15; 15 / 3 = 5.
- *Task horizon:* 1 hour and 27 hours were measured on different task sets (section 7). The July 2027 date cannot be reproduced from the numbers METR has published: going from 27 to 200 hours takes 2.9 doublings, which at 110 days per doubling is about ten months, that is, fall 2027. METR does not state the starting point of its extrapolation; the date is given as a source estimate.

## 3. Energy and computing: the physical limits of digital growth

**2025 — facts.** The five largest technology companies invested more than \$400 billion in fixed capital. The world's data centers consumed 485 TWh of electricity — 17% more than a year earlier, while global electricity demand grew by 3%. Consumption by AI-focused data centers grew by 50% \[1–2\].

![Electricity consumption of the world's data centers, 2025–2027](images/03_energy_en.png)

**2026 — facts and estimates.** In April, the IEA expected the five companies' capex to grow by another 75% \[1\]. Fall reports confirm this: Amazon kept its annual plan of about \$220 billion \[6\], Alphabet — \$195–205 billion, Microsoft gave a figure of about \$170 billion for the calendar year, Meta — \$135–145 billion \[8\]. Alphabet alone spent \$51.4 billion in the third quarter, compared with \$24.0 billion a year earlier \[7\]. NVIDIA's data center revenue for the quarter ended October 25 was \$107.6 billion — 110% more than a year ago; the company has begun shipping its new-generation Vera Rubin systems \[4–5\]. In November, Anthropic raised \$81.3 billion on the stock market — the largest initial public offering in history; the previous record, \$75 billion, was set by SpaceX in June \[64\].

**Constraints — facts.** The IEA names the bottlenecks: connection to power grids, production of advanced chips, a shortage of high-speed memory that will last at least through the end of 2027, and a shortage of gas turbines \[2\]. A political constraint has been added to these. In the November 3 elections, Democrats won a majority in both houses of Congress, and in 40 of 41 local votes on data centers, voters, according to preliminary counts, came out against construction or in favor of limiting it. According to an estimate by the Federal Reserve Bank of Dallas, by 2025 data centers had raised wholesale electricity prices in the U.S. by 6.9% \[10\].

**Why this is happening.** Training models, long "reasoning," and running many agents at once require more and more computing. When a single operation gets cheaper, the number of operations grows so much that total demand rises. Tech companies' spending is not entirely on AI, and NVIDIA's revenue is not the whole industry, but both indicators are moving in the same direction.

**2027 — scenario.** Facts: company plans, the IEA forecast (1,000 TWh by 2030 \[3\]), connection queues. Mechanism: capacity comes online more slowly than demand grows, so access to computing remains a scarce resource that is allocated by price and politics. Forecast: investment will keep growing, but the pace of bringing capacity online in the U.S. will depend more and more on local authorities and grids. Conditions: continued demand from labs and returns on the investment. What would disprove it: cuts to capex plans, a drop in data center utilization.

## 4. Chips and export controls

**2025 — fact.** The U.S. restricted shipments of advanced chips to China, but Chinese companies legally rented such chips in data centers abroad, primarily in Southeast Asia \[48, 50\].

![The U.S. and China: conditions of technological competition, 2025–2027](images/09_geopolitics_en.png)

**2026 — facts.** On November 16, the U.S. Bureau of Industry and Security (BIS) published an interim final rule on remote access to advanced semiconductors; it took effect on November 19 \[48–50\]. Its main points:

- a data center in any country needs a U.S. license if it provides computing capacity above a set threshold to companies headquartered in China, Macau, and other countries under an arms embargo;
- licensing has been introduced for shipments of advanced chips to Indonesia, Malaysia, Singapore, Thailand, and Brazil: BIS believes there is a heightened likelihood that chips pass through these countries to third parties;
- those already providing such services as of November 19 have until February 17, 2027, to obtain authorization; the grace period does not apply to new services \[49\];
- comments on the rule are accepted until January 19, 2027 \[50\].

On November 17, China's Ministry of Commerce said it would take countermeasures if the U.S. did not back down \[51\]. In its forecast for the next quarter, NVIDIA does not include revenue from shipments of data center computing chips to China \[4\].

Against this background, NVIDIA went through a management crisis. On November 12, the company's founder, Jensen Huang, stepped down as CEO amid a scandal around the Singaporean company Megaspeed, which U.S. authorities suspect of diverting chips to China; on November 23, the board of directors brought him back, citing, among other things, the opinion of senior U.S. government officials \[9\]. The episode shows how tightly the business of the main chip supplier is intertwined with export policy.

Production depends on a single link: advanced AI chips are made mainly by Taiwan's TSMC; the Stanford AI Index also points to this dependence \[19\].

**2027 — scenario.** Mechanism: the rule turns renting computing capacity into a licensed activity, which means that Chinese labs' access to capacity is no longer determined by the market but by decisions made in Washington. Forecast: training large Chinese models will become slower and more expensive; China will speed up equipment substitution. Conditions: the rule survives the comment period and trade negotiations. Key dates: January 19 and February 17, 2027.

## 5. The U.S. and China: models, distillation, open and closed systems

**2025 — fact.** In February, the open model DeepSeek-R1 briefly matched the best American model in the Arena ranking, even though Chinese developers had far fewer computing resources \[19\]. This did not mean parity in everything, but it showed that catching up with the leaders can be cheap.

**2026 — facts.**

- *Spring.* According to Stanford AI Index data for March 2026, the best American model was ahead of the best Chinese model by 2.7%. The gap between closed and open models, by contrast, grew: from 0.5% in August 2024 to 3.3% \[19\]. This data is now more than eight months old; later events have changed the conditions of the race.
- *Distillation.* This is the term for training one's own model on the answers of someone else's, more powerful model. The method itself is legal; the dispute is about using it without permission. On September 8, the NSA, FBI, and CISA reported that Chinese companies were running such campaigns on an industrial scale against American models \[46\]. On October 12, Anthropic said that new protective measures had reduced the amount of data that can be collected in such attacks by 90–99%, and named Zhipu and Moonshot among the attackers \[47\]; on November 9, the protection was extended to all accounts \[41\]. This is the company's own estimate for its own platform; Anthropic acknowledges that no one has yet seriously tried to get around the protection.
- *Timelines for Chinese models.* On November 26, Reuters, citing anonymous sources, reported that Z.AI (Zhipu) did not release its flagship GLM-5.5 in November and may postpone it to the first quarter of 2027 or later; Moonshot expects that without overseas capacity, the release cycle of its models will double in length, and Kimi K4 will come out around mid-2027 \[52\]. This is information from sources, not official statements.
- *Chinese controls.* On October 16, China's ministries of commerce and science proposed banning the export of closed frontier models while keeping access to them through APIs and the cloud. Existing open models are not covered by the ban, but mandatory advance registration gives Beijing the ability to block future open releases \[53\].

**2027 — scenario.** Facts: two channels through which Chinese labs were closing the gap — renting chips abroad and distillation — are narrowing at the same time. Mechanism: training flagships costs more and takes longer. Forecast: the gap between the best American and Chinese models will probably widen, and the ability of open models to catch up quickly with the leaders will no longer be something to take for granted. The opposite risk for the U.S. is faster localization of Chinese equipment and algorithms. The size of the gap as of December 2026 has not been measured: there are no recent comparable tests. What would disprove it: the release of GLM-5.5 or Kimi K4 on time and at the level of American flagships.

## 6. Frontier models and the price of access

**2025 — fact.** The best models from several labs were nearly neck and neck: Stanford observed that the leaders' results were converging and that new versions quickly became publicly available \[19\].

![Levels of access to models, 2025–2027](images/11_access_en.png)

**2026 — facts.** By early December, the flagships of three American labs had come out within weeks of one another: Gemini 4 from Google (October) \[65\], Claude Fable 5.2 and Mythos 5.2 from Anthropic (November 9) \[41\], GPT-6.2 from OpenAI (November 17) \[42\]. There is no clear single leader.

Access is organized in several levels:

- **Public.** Fable 5.2 is available to everyone at \$8 per million input tokens and \$40 per million output tokens. In April, Anthropic gave a price of \$25 and \$125 for the closed Mythos Preview \[41, 54\] — in seven months, the price of the flagship class fell to roughly a third.
- **Vetted.** Mythos 5.2 is the same base model but without the built-in restrictions in cybersecurity and biology; only vetted organizations receive it \[41, 55\].
- **Internal.** Labs have systems more powerful than the public ones. In September, OpenAI said that its mathematical result was obtained by an internal system that is significantly more powerful than the public GPT-6 Astra \[28\]. When releasing version 5.2, Anthropic deliberately limited the growth of the capabilities that directly speed up AI development \[41\].

**Conclusion.** The claim that "powerful AI is being closed off" is half true. Flagships' general capabilities are getting cheaper and are available to everyone. Three things are being closed off: dangerous specialized skills, labs' internal systems, and computing for countries under restrictions.

**2027 — scenario.** Tiered access will become the norm. The key unknown is how far labs' internal systems are ahead of the public ones: there are no independent measurements of this gap.

## 7. Agents: the size of tasks that can be delegated is growing

**What is measured.** The independent organization METR determines the "task horizon": the length of task that a model completes on its own with a probability of 50%. Task length is the time a human specialist would spend on it, not the time the machine works.

![Task horizon according to METR, 2025–2027](images/04_agents_en.png)

**2025 — fact.** In March, METR showed that over six years the horizon had doubled about every seven months; the best model of that time could handle tasks of about one hour of human work \[11\].

**2026 — fact.** In a report dated November 20, METR used two task sets to estimate the horizon's doubling time at 3.61 months, or 110 days (95% confidence interval — from 2.08 to 4.94 months). The best public models reach 27 hours on the verifiable part of the new set. Models exhausted the previous task set in about a year \[12\]. OpenAI provides its own data: the share of 2–4-hour research tasks that its agents complete without human intervention rose from 23% in March to 46% in October, and of 4–8-hour tasks, from 13% to 35% \[13\].

**Limitations that METR itself names.** The comparison "seven months → 110 days" does not prove that the industry became twice as fast in a year: the first figure is a trend for 2019–2025, the second an estimate based on recent models and different tasks. Only 9% of the human-time estimates were obtained by direct measurement; the rest are expert estimates. The tests run in an isolated environment and may overstate capabilities in real work \[12\].

**2027 — source estimate.** According to METR's naive extrapolation, in July 2027 models will reach the longest threshold in the current set — 200-hour tasks, that is, five working weeks \[12\]. This is a ceiling of the tests, not a promise: success half the time is not the same as reliable work, and a test task is not the same as a real project.

**Mechanism.** Tools for running code, self-checking, and planning allow a model to work longer without a human. The economic effect depends on reliability, the cost of fixing errors, and integration into processes. What to check in 2027: the share of tasks completed to the required quality on the first try, and the price of the finished result.

## 8. People and companies: from access to reworking processes

**People — facts.** Generative AI was used by 54.5% of Americans aged 18–64 in Q3 2025 and by 60.8% in Q3 2026; in Q2 the figure was 61.8%, so growth was interrupted \[14\]. In a Pew survey (conducted in February 2026, published in June), 49% of U.S. adults used chatbots, versus 33% in 2024 (when the question was worded differently); among people aged 18–29 the share was 66%, and among those 65 and older, 23% \[15\]. At work, 32% of U.S. workers use AI several times a week or more, versus 23% a year earlier; 16% use it daily, versus 10% \[16\].

![Use of generative AI by the population, 2025–2027](images/05_adoption_en.png)

**Companies — facts.** There are two measurements here that cannot be compared. In McKinsey's international survey, about 90% of respondents say their organization regularly uses AI in at least one function (88% in 2025) \[18–19\]. A representative survey by the US Census Bureau gives 19.8% of businesses as of May 3, 2026, and 37% among companies with 250 or more employees \[17\]. The difference is explained by methodology: McKinsey surveys managers around the world and counts any regular use of AI in at least one function; the Census Bureau asks all U.S. businesses, including the smallest, whether they used AI in producing goods and services in the past two weeks. The 88% and 19.8% figures cannot be compared as "before and after."

The trend within a single survey matters more. According to McKinsey, the share of organizations using AI in three or more functions rose from 51% to 56%, while the share of those that see AI contributing to company profit stayed the same, at 37%. One-fifth limit their use of AI because of its cost \[18\].

![AI adoption in business and its economic effect, 2025–2027](images/13_business_en.png)

**Conclusion.** Personal use is growing quickly because the barrier to entry is low. Organizations have to change processes, connect data, and prove a return on investment, and that goes more slowly. Stanford's November monitor finds that there are so far few signs of an economy-wide restructuring, with GDP and productivity growing at ordinary rates \[25\].

**2027 — scenario.** The advantage will go to organizations that rework an entire process rather than hand out subscriptions. What to check: the share of companies with a measured financial effect.

## 9. Labor: redistribution, not collapse

Five indicators need to be kept apart: announced job cuts, actual layoffs, unemployment, reduced hiring, and the number of job openings. The data below cover announcements, job openings, and employment in a sample of companies.

![Announced job cuts, total and attributed to AI, 2025–2027](images/06_jobs_en.png)

**Announced job cuts — facts.** In January–October 2026, U.S. employers announced 121,401 job cuts for which they named AI as the reason; in the same months of 2025, the figure was 48,414 \[20, 22\]. AI's share of the reasons given rose from 4% to 20%. But total announced cuts fell by 44% (617 thousand versus 1.10 million), and the monthly series is unstable: the record came in May, at 38,579, and by October only 1,265 remained \[20, 23\]. An announcement is not a layoff, and an employer's reference to AI is not proof of the cause.

**Young workers — fact.** According to Stanford's November monitor, based on data from the company ADP, employment of 22–25-year-olds in the most AI-exposed jobs was 4.2% lower in October 2026 than a year earlier. Across the sample as a whole, employment of 22–34-year-olds fell by 2.2%, while employment of workers aged 35 and older rose by 0.4% \[25\]. The authors stress that this picture by itself does not prove that AI is the cause, and that the sample is not the whole economy.

**Job openings — fact from a secondary summary.** The share of U.S. job postings mentioning AI rose from 4.44% in December 2025 to 7.34% in September 2026; the index of software developer postings rose from 67.3 to 81.6, with the February 2020 level set at 100 \[26\]. These are hiring advertisements, not jobs created.

**Long-term estimate.** In January 2025, the World Economic Forum projected that by 2030, 170 million jobs would be created and 92 million would disappear under the influence of all major trends at once, not AI alone \[27\]. There is no comparable 2026 estimate for AI specifically.

**Mechanism.** Tasks are automated, not entire occupations. Simple tasks used to go to newcomers, so the first thing to suffer is not the employment of experienced workers but entry into the occupation.

**2027 — scenario.** Entry-level positions in the most AI-exposed jobs will continue to shrink; demand will grow for specialists in implementation, quality assurance, and security. The scale is unknown. What to check: hiring of graduates, the length of the search for a first job, and starting salaries.

## 10. Science and mathematics: from the olympiad to a flood of unverified results

**2025 — fact.** The Gemini Deep Think system achieved a gold-medal-level score at the International Mathematical Olympiad \[19\]. These are problems with a known solution.

![Scientific achievements and verification of results, 2025–2027](images/07_science_en.png)

**2026 — facts.**

- **Navier–Stokes.** On September 8, OpenAI announced that its internal system had proved that a smooth fluid flow under a smooth external force can "blow up" in finite time. This is a negative resolution of one of the seven Millennium Prize Problems. The text is accompanied by a formalization in the Lean language, which is checked by computer \[28\]. On September 11, the Clay Institute said that the problem appeared to be solved, but that the official evaluation procedure is deliberately unhurried \[29\]. On October 6, mathematicians from King's College London and Cambridge posted a preprint saying that the formal version of the proof does not match the written one in places; they do not call the result false \[30\]. As of December 2, the formalization was accepted by 27 of 36 independent verification programs, and expert evaluation was not complete \[31\]. On November 20, Tristan Buckmaster and Levent Alpöge presented a stronger claim, that the solution blows up without an external force; it has not been verified either \[31\].
- **Mass release.** On October 6, OpenAI posted 722 mathematical manuscripts by its internal model. The next day, three of them had to be withdrawn because of a sign error, and another 14 had to be corrected; according to a company representative, about half of the results were released without full confirmation \[32, 34\]. Some mathematicians sharply criticized this practice \[34\].
- **VP ≠ VNP.** On November 23, Anthropic and OpenAI independently published proofs of Valiant's 1979 conjecture, an algebraic relative of the P ≠ NP problem. Both texts were written by AI and come with a formalization; Anthropic states directly that no mathematician has checked the proof. On November 24, OpenAI added manuscripts with even bolder claims, about the exact complexity of matrix multiplication and about a linear programming algorithm; there are no independent checks \[33, 35\].
- **Biology.** On November 24, OpenAI reported that models in the GPT-6 family had designed proteins, some of which bound to their targets in a partner's laboratory, with successes for all five selected targets (35 successes out of 322 in the first experiment). Specialized models were also used to select candidates; drugs are still a long way off \[36\]. In November, Google DeepMind released AlphaGenome 2, which predicts the effects of DNA variants in individual cell types \[37\], and showed how groups of Gemini 4 agents made quantum algorithms cheaper, formally proving each result \[38\].

**What changed over the year.** AI moved from solving problems with a known answer to claiming new results. Verification became the bottleneck: a computer confirms that a formal proof is correct, but not that it proves the exact statement being claimed.

**2027 — scenario.** The flow of claimed results will grow faster than the capacity to verify them. The fate of the September and November proofs will be decided by expert assessments. What to check: Clay Institute decisions, publications in peer-reviewed journals, and the share of withdrawn manuscripts.

## 11. AI improves AI: the feedback loop works, but there is no full autonomy

Recursive self-improvement (RSI) is the name for a cycle in which AI speeds up the creation of the next, stronger AI. Three levels need to be kept apart: AI improves individual components; AI does a noticeable part of the research work; AI creates its successor without human involvement.

![The cycle of AI improving AI and three years of development](images/08_rsi_en.png)

**2025 — fact: the first level.** On May 14, Google DeepMind presented AlphaEvolve, an agent that proposes and tests algorithms. It sped up one of the operations in Gemini by 23%, which cut the model's training time by 1%; Google states directly that the system improves the training of the models it runs on itself \[39\].

**2026 — facts: the second level.**

- METR's independent assessment of November 5: scores of Anthropic's models on tests are rising 1.9 times as fast as before October 2025 (95% interval: 1.5 to 2.8). At the other labs the speedup is smaller, about 1.4. By METR's subjective estimate, roughly 80% of the current speedup comes from AI itself. An important caveat: Anthropic has not disclosed most of the evidence, and the public has to rely on METR's judgment \[40\].
- OpenAI reports that in creating GPT-6.2 Astra, researchers developed key ideas in dialogue with Codex, although most ideas still come from people \[13\]. On OpenAI's own scale, the model reached the "High" level in self-improvement, meaning help comparable to having a strong research engineer at every scientist's disposal \[42\].

**The third level does not exist — source estimate.** Anthropic CEO Dario Amodei writes that AI is not yet capable of full self-improvement but may become capable of it in the near future \[43\].

**The November 30 turn — facts.** Amodei reported that Anthropic had delayed training its next model by at least six weeks, from November to January, to strengthen the protection of the model's weights and its alignment with human goals, and had introduced a rule: for 14 days after a new frontier model is created, it is not used to develop the next ones. He proposed writing a speed limit into law: a period of 60–90 days \[43, 45\]. On the same day, Sam Altman and Greg Brockman of OpenAI called for industry-wide, changing limits on how far superintelligence may surpass humans; they proposed neither an enforcement mechanism nor a role for government. In September, OpenAI itself paused training of its strongest models after safety incidents \[44–45\].

**2027 — scenario.** Facts: the measured speedup, and lab statements that the full cycle is close. Mechanism: a stronger model improves algorithms and experiments, which brings the next one closer. Forecast: the share of AI development work done by AI will continue to grow; the question of a legislated speed limit will reach Congress. Conditions: voluntary pauses will hold only under common rules; otherwise the cautious player loses. What would disprove it: independent measurements showing a slowdown, or labs abandoning their own pauses.

## 12. Cybersecurity: a powerful tool and rationed access

**2025 — general background.** AI helped find and fix errors in code, but there were no models to which access was closed because of their hacking abilities.

![Security and government policy, 2025–2027](images/14_security_en.png)

**2026 — facts.** On April 7, Anthropic announced Project Glasswing: the closed model Claude Mythos Preview was made available to major technology companies and organizations that maintain critical software. According to the company, the model found thousands of serious vulnerabilities, including errors that had existed for 27 and 16 years \[54\]. Mythos 5 was released on June 9; from June 12 to 30, the US Department of Commerce barred foreign nationals from accessing it and Fable 5, and Anthropic switched off both models \[55, 61\]. On October 6, the vetting program for security specialists was expanded; on November 9, Mythos 5.2 was released for vetted organizations in cybersecurity and the life sciences \[41, 55\].

**Mechanism.** The ability to read and check large amounts of code is equally useful to a defender and an attacker, so developers sell not only the model but also the right to access it. The numbers on vulnerabilities are the vendor's claims; nobody has measured them independently.

**2027 — scenario.** Vetted access will spread to other sensitive areas. What to check: independent estimates of how many of the vulnerabilities found have been fixed and how many attacks have been carried out with the help of AI.

## 13. Robots and autonomous transportation

**2025 — facts.** Worldwide, 603,307 industrial robots were installed (+11%), the operating stock exceeded 5 million, and China accounted for 59% of new installations \[56–57\]. Waymo provided 15 million rides over the year \[59\].

![Industrial robots and robotaxis, 2025–2027](images/10_robots_en.png)

**2026 — facts and estimates.** In September, IFR projected 655 thousand installations for the full year \[56\]. As of December 1, Waymo reports that its robotaxis are available in 15 metropolitan areas, three times as many as before; the total number of rides has not been announced. The company has not reported reaching last year's goal of one million rides a week by the end of 2026 \[58–59\].

**Limitation — fact.** Industrial robots on factory floors and household helpers are different problems: according to Stanford, robots succeed at real household tasks only 12% of the time \[19\].

**2027 — scenario.** About 700 thousand new industrial robots (calculation based on the IFR forecast) and new cities for robotaxis. Physical systems scale more slowly than software: they need equipment, maintenance, and government permits. A mass-market home robot in 2027 is an assumption not supported by data.

## 14. Military use and politics

**2025 — fact.** The U.S. military department already used commercial models, including Anthropic's Claude, but several vendors had not yet been admitted to classified networks at once \[61\].

**2026 — facts.**

- On May 1, the U.S. Department of War announced agreements with eight companies — SpaceX, OpenAI, Google, NVIDIA, Reflection, Microsoft, Amazon Web Services, and Oracle — to deploy their AI in classified networks. Separately: more than 1.3 million employees used the department's shared platform, GenAI.mil, over five months \[60\].
- Anthropic is not on the list. The company refused to allow two uses: fully autonomous weapons and mass surveillance of Americans. On February 27, the president ordered federal agencies to stop using its technology, and the department declared it a supply chain risk. On August 27, a court permanently barred the use of one of the two grounds for this decision; on September 25, an appeals court left the second in force \[61\].
- The November 3 elections made AI and data centers a domestic political issue (section 3) \[10\]. On November 19, Trump and Xi Jinping met at the APEC summit in Shenzhen — the day the chip rule took effect.

**Mechanism.** AI speeds up information processing and decision-making, so the government wants to get it without limits set by the developer, while the developer wants to keep the right to refuse. The dispute with Anthropic is the first open conflict of this kind. Military use does not mean that systems act without a human.

**2027 — scenario.** Starting January 3, Congress is controlled by Democrats, who promised investigations and rules for the industry; the administration remains Republican. Tighter export controls and disputes over domestic regulation are both likely at the same time. What to check: bills on the pace of development, the fate of the BIS rule, new military contracts.

## 15. Superintelligence for the few: what supports the scenario and what contradicts it

In April 2025, the AI 2027 scenario was published: several labs automate AI development, obtain systems smarter than humans, and do not release them to the outside world \[63\]. This is a scenario in literary form, not a forecast with a proven probability. By December 2026, its assumptions can be compared with the facts.

![Three scenarios for AI development in 2027](images/12_scenarios_en.png)

| For concentration | Against concentration |
|----|----|
| Computing power is concentrated in a few companies: about \$730 billion in capex at four of them \[6–8\] | There are at least three leaders, running almost level (section 6) |
| Labs have internal systems stronger than their public ones \[28, 41\] | Anthropic's public flagship is the same base model as the closed one, and it is getting cheaper \[41\] |
| Dangerous skills are granted after vetting \[41, 54–55\] | Open models keep coming out; China does not ban exports of already open ones \[53\] |
| Channels for catching up are narrowing: protection against distillation, controls on chip rental \[47–49\] | Growth is running into grids, memory, and voter resistance \[2, 10\] |
| AI speeds up AI development, and that strengthens the leader \[40\] | The leaders themselves are slowing down: Anthropic's pause, OpenAI's call for limits \[43–44\] |
| The capital market supports the leaders: an \$81 billion IPO \[64\] | A "superhuman" level has not been established: tests are not real work, high-profile proofs have not been verified, and some have been withdrawn (sections 7, 10) |

Three scenarios for 2027:

- **A. Competitive democratization.** Algorithms and competition make AI cheaper, and the gap between closed and open models narrows.
- **B. Tiered access.** Ordinary AI is available to everyone; the strongest systems and dangerous skills remain with labs, governments, and vetted partners.
- **C. Monopoly on superintelligence.** One or two organizations gain an advantage that the rest cannot reproduce.

**Conclusion.** Scenario B is not a forecast but a description of the situation as of December 2026. Scenario A is happening at the same time: mass-market models are getting cheaper and better. This is a paradox, not a contradiction. Scenario C requires four conditions at once: fully autonomous self-improvement, sufficient resources, protected results, and competitors' inability to catch up. As of the data date, the first has not been met and the fourth has not been proven. The November events made the risk more significant, but they also opened the opposite possibility — a coordinated slowdown.

## 16. Forecasts for 2027: summary

| Topic | Observed facts | Mechanism | Forecast (scenario) | Conditions and what would disprove it |
|----|----|----|----|----|
| Computing power | Plans of ≈\$730 billion; memory shortage until the end of 2027; 40 out of 41 votes against data centers | Demand grows faster than capacity is brought online | Capacity remains scarce; politics determines where construction happens | Would disprove it: cuts to capex plans |
| Chips and China | BIS rule since November 19; delays of Chinese flagship models, according to Reuters | Renting computing power requires a license | The gap between the U.S. and China grows; China speeds up substitution | Would disprove it: GLM-5.5 and Kimi K4 released on time and at the leaders' level |
| Agents | Horizon of up to 27 hours, doubling in ≈110 days | Tools and self-checking lengthen independent work | Test tasks equal to weeks of human work — by the middle or end of the year | Would disprove it: a slowdown on new task sets; low reliability in real work |
| Labor | −4.2% employment of 22–25-year-olds in the most AI-exposed jobs | Newcomers' tasks are being automated | The shrinking of entry-level positions will continue | Would disprove it: a recovery in hiring of graduates |
| Science | Solutions to open problems have been claimed; verification is not complete | AI produces results faster than people verify them | Some results will be accepted, some withdrawn; verification will become a separate industry | Depends on decisions by experts and the Clay Institute |
| Self-improvement | 1.9 times acceleration at Anthropic; pauses by labs | A strong model speeds up the creation of the next one | AI's contribution to development grows; dispute over a legal speed limit | Would disprove it: labs abandoning their pauses in the absence of common rules |
| Access | Three levels of access already exist | Dangerous skills and internal systems are not released publicly | Tiered access becomes entrenched | Would disprove it: open models at the level of closed flagships |

**Dates to watch.** December 3 — Challenger report for November. January 3 — the new Congress begins work. January 7 — Challenger annual report. January 19 — end of the comment period on the BIS rule. January — the time to which Anthropic delayed training its next model. February 17 — end of the grace period under the BIS rule. July — the date of METR's extrapolation.

## 17. Sources and limitations

Verification status: ✓ — page opened and checked against the text; ◐ — checked against a reprint or secondary account; ✗ — could not be opened.

**Infrastructure and chips**

\[1\] ✓ IEA, April 2026 — [Data centre electricity use surged in 2025](https://www.iea.org/news/data-centre-electricity-use-surged-in-2025-even-with-tightening-bottlenecks-driving-a-scramble-for-solutions).\
\[2\] ✓ IEA, April 2026 — [Key Questions on Energy and AI: Executive summary](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary).\
\[3\] ◐ IEA, Nov. 19, 2026 — [World Energy Outlook 2026: Overview and key findings](https://www.iea.org/reports/world-energy-outlook-2026/overview-and-key-findings) (the page did not open; the wording is confirmed by search results for the IEA site and by S&P Global).\
\[4\] ✓ NVIDIA, Nov. 17, 2026 — [Financial Results for Third Quarter Fiscal 2027](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/).\
\[5\] ✓ NVIDIA, Nov. 19, 2025 — [Financial Results for Third Quarter Fiscal 2026](https://investor.nvidia.com/news/press-release-details/2025/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2026/).\
\[6\] ✓ Amazon, Oct. 29, 2026 — [Third Quarter Results](https://ir.aboutamazon.com/news-release/news-release-details/2026/Amazon-com-Announces-Third-Quarter-Results/).\
\[7\] ✓ Alphabet, Oct. 28, 2026 — [Third Quarter 2026 Results, SEC 8-K](https://www.sec.gov/Archives/edgar/data/0001652044/000165204426000080/googexhibit991q32026.htm).\
\[8\] ◐ Walnut, November 2026 — [AI Capex Tracker](https://walnutinvest.com/stats/ai-capex-statistics) (a secondary summary of forecasts from Alphabet, Microsoft, and Meta, with links to reports and investor calls).\
\[9\] ✓ NVIDIA, SEC 8-K — [Nov. 12, 2026, CEO Transition](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000082/nvidiaannouncesceotransiti.htm); [Nov. 23, 2026, Board Reinstates Jensen Huang](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000090/nov23pressrelease.htm); circumstances — [CBS News](https://www.cbsnews.com/news/nvidia-jensen-huang-megaspeed-investigations/).\
\[10\] ✓ Al Jazeera, Nov. 7, 2026 — [How the US midterm elections reflected resistance to data centres](https://www.aljazeera.com/economy/2026/11/7/how-the-us-midterm-elections-reflected-resistance-to-data-centres).

**Agents**

\[11\] ✓ METR, Mar. 19, 2025 — [Measuring AI Ability to Complete Long Tasks](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/).\
\[12\] ✓ METR, Nov. 20, 2026 — [AI R&D-relevant model capabilities are improving rapidly](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) (the main part was read, without appendices).\
\[13\] ✓ OpenAI, Nov. 18, 2026 — [Research acceleration](https://openai.com/index/research-acceleration-jagged-frontier/).

**Use and adoption**

\[14\] ✓ Bick, Blandin, Deming via FRED, Oct. 20, 2026 — [Generative AI Adoption Rate: Working-Age Adults](https://fred.stlouisfed.org/data/RPSGENAIUSAGESHAREALL).\
\[15\] ✓ Pew Research Center, June 17, 2026 — [How Americans' opinions and use of AI differ by age](https://www.pewresearch.org/internet/2026/06/17/how-opinions-and-use-of-ai-differ-by-age/).\
\[16\] ✓ Gallup, Nov. 16, 2026 — [AI changing how employees spend time at work](https://www.gallup.com/workplace/716585/ai-changing-employees-spend-time-work.aspx).\
\[17\] ✓ US Census Bureau, May 26, 2026 — [AI use by businesses](https://www.census.gov/library/stories/2026/05/ai-use-businesses.html).\
\[18\] ✓ McKinsey, Aug. 25, 2026 — [The state of AI in 2026](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai).\
\[19\] ✓ Stanford HAI, Apr. 13, 2026 — [AI Index Report 2026](https://hai.stanford.edu/ai-index/2026-ai-index-report); [chapter 2](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_2_technical.pdf); [chapter 4](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_4_economy.pdf); [12 takeaways](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report).

**Labor**

\[20\] ✓ Challenger, Gray & Christmas, Nov. 5, 2026 — [October Layoffs at Three-Year Low](https://www.challengergray.com/blog/october-layoffs-at-three-year-low-seasonal-hiring-plans-up-26/).\
\[21\] ✓ Challenger, Jan. 8, 2026 — [2025 Year-End Report](https://www.challengergray.com/blog/2025-year-end-challenger-report-highest-q4-layoffs-since-2008-lowest-ytd-hiring-since-2010/).\
\[22\] ◐ Challenger, Nov. 6, 2025 — [October 2025 Report](https://www.challengergray.com/wp-content/uploads/2025/11/Challenger-Report-October-2025.pdf) (the number 48,414 is confirmed by Fortune and CFO Dive accounts).\
\[23\] ◐ Challenger, June 4, 2026 — [May 2026 Report](https://www.challengergray.com/wp-content/uploads/2026/06/Challenger-Report-May-2026.pdf) (the number 38,579 is confirmed by CFO Dive and Fox Business accounts).\
\[24\] ✓ Challenger — [2026 release calendar](https://www.challengergray.com/blog/2026-challenger-job-cut-report-release-calendar/).\
\[25\] ✓ Stanford Digital Economy Lab, November 2026 — [The AI Economic Indicators](https://digitaleconomy.stanford.edu/app/uploads/2026/11/AIEI_MU_Nov26.pdf).\
\[26\] ✓ Report AI, Nov. 16, 2026 — [State of AI Work 2026](https://report-ai.org/indexes/state-of-ai/state-of-ai-work/) (a secondary summary of Indeed data).\
\[27\] ✓ WEF, January 2025 — [Future of Jobs Report 2025: Jobs outlook](https://www.weforum.org/publications/the-future-of-jobs-report-2025/2-jobs-outlook).

**Science**

\[28\] ✓ OpenAI, Sept. 8, 2026 — [Navier–Stokes](https://openai.com/index/navier-stokes-solution/).\
\[29\] ✓ Clay Mathematics Institute, Sept. 11, 2026 — [statement](https://www.claymath.org/news/navier-stokes-announcement/).\
\[30\] ✓ King's College London, Oct. 27, 2026 — [OpenAI's Navier-Stokes proof called into question](https://www.kcl.ac.uk/news/openais-navier-stokes-proof-called-into-question) (preprint arXiv:2610.08144 of Oct. 6, 2026).\
\[31\] ✓ math.observer, page version of Dec. 3, 2026, 04:44 UTC (still Dec. 2 in the U.S.) — [status of the Navier–Stokes problem](https://math.observer/problems/navier-stokes-existence-and-smoothness/) (third-party register; owner not established).\
\[32\] ✓ OpenAI, Oct. 6, 2026 — [Sharing AI progress in mathematics](https://openai.com/index/sharing-ai-progress-in-mathematics/).\
\[33\] ◐ OpenAI — [openai/math repository log](https://github.com/openai/math/blob/main/history.md) (the Oct. 7 entry was read directly; the Nov. 23–24 entries are confirmed by secondhand accounts).\
\[34\] ✓ Retraction Watch, Oct. 8, 2026 — [OpenAI withdraws preprints](https://retractionwatch.com/2026/10/08/openai-withdraws-preprints-722-manuscripts-unsolved-math-problems/).\
\[35\] ◐ Anthropic, Nov. 23, 2026 — [VP ≠ VNP over every field](https://github.com/anthropics/formal-math/tree/main/vp-vnp) (the page is closed to automated reading; the content is confirmed by several secondhand accounts).\
\[36\] ✓ OpenAI, Nov. 24, 2026 — [protein design](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/).\
\[37\] ✓ Google DeepMind, Nov. 11, 2026 — [AlphaGenome 2](https://deepmind.google/blog/alphagenome-2-deciphering-how-cells-read-dna-to-better-understand-disease/).\
\[38\] ✓ Google DeepMind, Nov. 23, 2026 — [Finding faster quantum algorithms with agents and formal verification](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/).

**AI improves AI**

\[39\] ✓ Google DeepMind, May 14, 2025 — [AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/).\
\[40\] ✓ METR, Nov. 5, 2026 — [Independent Assessment of AI R&D Acceleration at Anthropic](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/).\
\[41\] ✓ Anthropic, Nov. 9, 2026 — [Claude Fable 5.2 and Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2).\
\[42\] ✓ OpenAI, Nov. 23, 2026 — [GPT-6.2: AI self-improvement capabilities](https://deploymentsafety.openai.com/gpt-6-2-chatgpt/ai-self-improvement-capabilities); GPT-6.2 release date — [SiliconANGLE, Nov. 17, 2026](https://siliconangle.com/?p=854681).\
\[43\] ✓ Dario Amodei, Nov. 30, 2026 — [We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2).\
\[44\] ✓ OpenAI, Nov. 30, 2026 — [People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future/).\
\[45\] ✓ TechCrunch, Nov. 30, 2026 — [on Amodei's essay](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/); [on OpenAI's statement](https://techcrunch.com/2026/11/30/openai-echoes-anthropics-call-to-pace-ai-minus-the-details/).

**The United States and China**

\[46\] ✓ NSA, FBI, CISA, Sept. 8, 2026 — [warning about distillation](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4592113/nsa-and-others-warn-china-based-ai-companies-are-distilling-us-frontier-ai-mode/).\
\[47\] ✓ Anthropic, Oct. 12, 2026 — [Strengthening our defenses against distillation attacks](https://www.anthropic.com/news/distillation-defenses).\
\[48\] ✓ BIS, Nov. 16, 2026 — [press release on the rule](https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology).\
\[49\] ✓ BIS, Dec. 1, 2026 — [clarifications](https://www.bis.gov/media/documents/faq-12.1.2026.pdf).\
\[50\] ◐ Legal reviews of the rule — [King & Spalding, Nov. 20, 2026](https://www.kslaw.com/Insights/Articles/BIS-Issues-Interim-Final-Rule-Addressing-Remote-Access-to-American-Super-Intelligence-Technology); [Pillsbury](https://www.pillsburylaw.com/en/news-and-insights/commerce-restricts-remote-access-advanced-chips.html) (the text of the rule in the Federal Register was not opened).\
\[51\] ◐ Reuters, Nov. 17, 2026 — [China says it will take countermeasures](https://www.reuters.com/world/china/china-says-it-will-take-countermeasures-if-us-imposes-new-chip-curbs-2026-11-17/) (the site is closed for verification; the statement is confirmed by other publications).\
\[52\] ◐ Reuters, Nov. 26, 2026 — [US chip curbs, distillation crackdown threaten Chinese AI model development](https://www.reuters.com/world/china/us-chip-curbs-distillation-crackdown-threaten-chinese-ai-model-development-2026-11-26/) (checked against the [Daily Maverick reprint](https://www.dailymaverick.co.za/article/2026-11-26-us-chip-curbs-distillation-crackdown-threaten-chinese-ai-model-development-sources-say/)).\
\[53\] ✓ USCC, Nov. 10, 2026 — [China Bulletin](https://www.uscc.gov/trade-bulletins/china-bulletin-november-10-2026).

**Access, robots, politics**

\[54\] ✓ Anthropic, Apr. 7, 2026 — [Project Glasswing](https://www.anthropic.com/glasswing).\
\[55\] ✓ Anthropic — [Claude Mythos](https://www.anthropic.com/claude/mythos).\
\[56\] ✓ IFR, September 2026 — [World Robotics 2026: Industrial Robots, executive summary](https://ifr.org/img/worldrobotics/Executive_Summary_WR_2026_-_Industrial_Robots.pdf).\
\[57\] ✓ IFR, Sept. 24, 2026 — [Five Million Robots now Operate in Factories Globally](https://ifr.org/ifr-press-releases/news/five-million-robots-now-operate-in-factories-globally).\
\[58\] ✓ Waymo, Dec. 1, 2026 — [2026 Ride Rewind](https://waymo.com/blog/2026/12/ride-rewind-2026/).\
\[59\] ✓ Waymo, Dec. 10, 2025 — [2025 Year in Review](https://waymo.com/blog/2025/12/2025-year-in-review/).\
\[60\] ◐ U.S. Department of War, May 1, 2026 — [Classified Networks AI Agreements](https://www.war.gov/News/Releases/Release/Article/4475177/classified-networks-ai-agreements/) (the page did not open; the text is confirmed by search results for the site and by news publications).\
\[61\] ✓ Congressional Research Service, Oct. 14, 2026 — [Federal Government and Anthropic](https://www.everycrsreport.com/files/2026-10-14_IF13217_269c895416396345b6ec66309aae2479826190bd.html).\
\[62\] ✗ Associated Press, May 1, 2026 — [US military reaches deals with tech companies](https://apnews.com/article/060cecf836c4cebcf012a3ceb5333f2c) (the site is closed for verification; not used in the dossier text).\
\[63\] Kokotajlo et al., Apr. 3, 2025 — [AI 2027](https://ai-2027.com/) (scenario; not reopened).\
\[64\] ✓ NPR via KUOW, Nov. 19, 2026 — [Anthropic IPO](https://www.kuow.org/npr-news/2026-11-19/investors-scramble-for-a-piece-of-ai-giant-anthropic-in-blockbuster-ipo).\
\[65\] ◐ AFP via Khaleej Times, Oct. 1, 2026 — [Google announces Gemini 4](https://www.khaleejtimes.com/business/google-announces-gemini-4-flagship-ai-model-after-months-of-delays-2) (checked against the headline and summary).

**Limitations.** There are no results for the full year 2026; some data series are published with a delay. Numbers obtained by calculation are marked in section 2. Assessments by Anthropic, OpenAI, Google, NVIDIA, and Waymo of their own products are vendor claims. Reuters' information on Chinese models is based on anonymous sources. The mathematical results of 2026 have not passed expert review.


---

© 2026 Alexey Krol. Free to use with credit and a link to the report: https://github.com/alexeykrol/AI_report. License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). English translation by AI.
