# THE TRAINING DATA WAS ALWAYS THE WORKERS

## On the Model Capability Initiative, the Claudeonomics Contradiction, and the Information-Theoretic Impossibility of Extracting Tacit Expertise by Behavioral Observation

**https://github.com/ericrenone/The-Question-That-Determines-Everything-Meta-vs.-JPMorgan-and-the-Two-Paths-of-AI-Transformation**


---

*"What the expert knows exceeds what the expert can say about what they know. The gap between knowing and telling is not a defect to be engineered away. It is the structure of expertise itself."*
— Michael Polanyi, *The Tacit Dimension*, 1966

*"All motion is not progress and token usage alone is not a measure of impact of any kind."*
— Andrew Bosworth, Meta CTO, internal memo, June 2026

*"AI does not automatically improve software delivery performance. Instead, it acts as a multiplier of existing engineering conditions, strengthening high-performing teams while exposing weaknesses in organizations with fragmented processes and poorly structured development systems."*
— DORA 2025, *State of AI-Assisted Software Development*

---

## I. THREE TERMINATIONS IN ONE DAY

On June 22, 2026, three things ended at Meta simultaneously.

The Model Capability Initiative — the company's internal AI training program that logged employee keystrokes, mouse movements, screen activity, browser history, and private conversations — was suspended. The company classified the incident as a SEV 2 internal security event, severity level two on a one-to-five scale, after sensitive data including employee performance evaluations, private conversations, and transcriptions became accessible to the entire Meta workforce. More than 1,500 employees had already signed petitions against the program. The suspension notice read: Meta had no indication data was improperly accessed, but was pausing while it investigated. The program was not paused because it violated employee privacy. It was not paused because it potentially broke EU data protection law. It was paused because it leaked. The operational failure preceded the ethical reckoning.

Five days prior, on June 17, Emily Dalton Smith — the executive Meta appointed in April 2026 to lead the Agent Transformation Accelerator, the most critical internal AI restructuring initiative in the company's history — departed the company. Two months in the role. The person responsible for consolidating Meta's fragmented internal tools into a coherent AI-native platform, for building the interfaces and memory systems that would make the transformation real, left without a named replacement. Meta's stock fell more than five percent on the day.

Ten weeks prior, on April 8, an employee-built internal leaderboard called Claudeonomics — which ranked Meta's approximately 85,000 employees by AI token consumption and awarded titles like "Token Legend" to the top 250 — was shut down after being leaked externally. In the thirty days before shutdown, the leaderboard had tracked 73.7 trillion tokens consumed across the company. Some employees, aware that token consumption was being interpreted as a proxy for AI productivity and therefore job security, had begun leaving AI agents running idle for hours to inflate their rankings, consuming tokens while producing nothing of value.

Three terminations. MCI. Emily Dalton Smith. Claudeonomics. Each was a different program with a different stated purpose. Together they form a single structure: a company that built three separate measurement systems to quantify its workers' relationship to AI, and watched all three terminate under the weight of what they revealed.

The meta-signal is not the individual failures. The meta-signal is that all three measurement systems were pointed in the same direction — at the workers — and all three collapsed.

---

## II. THE THREE SIMULTANEOUS CONTRADICTIONS

To understand what happened at Meta in the first half of 2026, you need to hold three simultaneous truths that are formally incompatible with each other.

**Contradiction One: Maximize, then ration.**

In November 2025, Meta's Chief People Officer Janelle Gale told employees that "AI-driven impact" would be a "core expectation" in 2026, formally embedded in performance reviews. Use AI, or explain why you did not. The mandate landed. In the months that followed, Meta employees consumed 73.7 trillion tokens in a single 30-day window, producing a leaderboard where the top individual user burned the equivalent of approximately $500,000 per month in compute at list pricing, and where some participants gamed the system by running idle agents through the night.

Then, in June 2026, Meta sent an internal memo to approximately 6,000 employees notifying them that internal AI costs were heading toward billions of dollars annually and imposing consumption limits. The same organization that had declared AI usage a performance criterion had to walk it back because the employees had complied too thoroughly with the wrong metric.

CTO Andrew Bosworth, whose earlier statement that a great engineer could spend the equivalent of their salary in tokens and still be "easy money" had helped generate the culture of tokenmaxxing, issued a correction: "All motion is not progress and token usage alone is not a measure of impact of any kind."

From mandate to prohibition in seven months. The workers did exactly what they were told.

**Contradiction Two: Train AI on workers, while AI trains workers.**

While Claudeonomics was gamifying employee AI consumption, the Model Capability Initiative was, simultaneously, using employee behavior to train Meta's AI systems. Employees were both: (a) being measured on how much they used AI, and (b) being used as data sources to train the AI they were measured on using.

The workers were the consumers. The workers were also the product.

This is not a philosophical paradox. It has a practical consequence: the behavioral data collected through MCI was generated by employees who knew, or suspected, that their behavior was being observed. The WIRED reporting confirmed that employees who had signed petitions against the program were still subject to it, because the program was mandatory for most staff. What MCI therefore captured was not expert human behavior in a natural work context. It captured human behavior under surveillance, with layoff anxiety, while gaming a token leaderboard.

The training signal was poisoned by the conditions of its collection.

**Contradiction Three: Trust the transformation, exit the transformer.**

Emily Dalton Smith was appointed in April 2026 to lead the internal AI transformation. She departed in June 2026. The most experienced executive in the building, with over a decade of Meta product culture, institutional memory, and political capital — precisely the resources required to execute a transformation that required navigating between CTO ambition, employee resistance, and technical complexity — left after two months.

The organizational resources required to execute the transformation were consumed by the conditions the transformation created.

These three contradictions are not three separate management failures. They are one failure with three expressions. The failure is: treating workers as the input to an AI transformation, rather than as the operator of it.

---

## III. THE FORMAL IMPOSSIBILITY

The philosophical tradition that runs from Ryle's distinction between knowing-how and knowing-that, through Polanyi's analysis of tacit knowledge, to contemporary cognitive science and the 2025-2026 AI-tacit-knowledge literature, converges on a result that Meta's Model Capability Initiative effectively tested empirically:

Tacit expertise cannot be extracted from behavioral observation.

The reason is structural, not merely practical. Consider the linear algebra of the problem. Any transformation F mapping human cognitive capability to observable output can be decomposed into two orthogonal subspaces: the column space col(F), the range of what the transformation produces — keystrokes, mouse movements, cursor patterns, screen text, browser history; and the kernel ker(F), the null space — everything in the input that maps to zero observable output.

The kernel of expert human cognition is large, and it is not empty. It contains: the deliberative process that precedes a decision but produces no visible artifact; the contextual framing that makes a syntactically identical action semantically different in two situations; the relational intelligence that coordinates individual judgment with team goals through channels that never appear in process logs; the corrective instincts that redirect a decision before it becomes a visible error.

The tacit is, by definition, what does not appear in the observable output. The kernel is what surveillance cannot reach.

A 2025 bibliometric review published in *Knowledge* (MDPI, 2026) analyzed 126 publications on AI-based tacit knowledge extraction across four decades, mapping citation networks and keyword co-occurrence patterns. Its central finding: "limitations are not solely technical. They arise from the cognitive, social, and ethical nature of tacit knowing." The same review introduced the AI-Tacit Knowledge Co-Evolution Model, which situates AI as an epistemic partner augmenting human interpretive processes — rather than an extraction engine codifying experience.

A contemporaneous IPWatchdog analysis from April 2026 stated directly: "AI systems that merely monitor and extract knowledge will generate employee resistance and may capture only the visible surface of expertise while missing the deeper tacit elements."

Meta's Model Capability Initiative was designed to collect col(F). The tacit expertise that differentiates good engineering from adequate engineering lives in ker(F). The program was formally incapable of achieving its stated goal before a single keystroke was logged.

What it could capture — and did capture — was the col(F) of employees under duress: the visible behavioral signature of people who believed they were being studied for replacement.

---

## IV. DURESS-ENCODED TRAINING: THE POISONED DATASET PROBLEM

The literature on organizational trust and AI adoption establishes a finding relevant to the MCI program that has not been drawn into the Meta analysis: the behavioral patterns of workers under surveillance differ systematically from the behavioral patterns of workers operating with autonomy and trust.

A February 2026 Gallup survey of 23,717 U.S. employees found that the strongest predictor of frequent, effective AI use was not mandate or measurement — it was managerial support and tool integration. Among employees who strongly agreed that AI integrated well with their workflows, 88 percent used AI frequently. Among those who did not strongly agree, 55 percent did. The gap is not about access. It is about the conditions under which people choose to engage.

The June 2, 2026 "Tuesdays with Boz" session, where Bosworth compared morale to the Cambridge Analytica era, preceded the MCI data leak by twenty days. The Cambridge Analytica comparison is exact in one critical respect: both events involved the collection of user behavioral data under the assumption of privacy controls, followed by exposure that shattered trust. The 2018 event destroyed Facebook's relationship with its users. The 2026 event, structurally identical, destroyed Meta's relationship with its own engineers.

The AI models trained on MCI data during this period are therefore trained on a specific exemplar: highly skilled engineers performing work while believing they might be replaced, while gaming a token leaderboard for job security, while knowing their keystrokes were being logged. The training corpus does not contain expert human behavior at its best. It contains expert human behavior under the specific pathological conditions Meta created.

This is not a speculative risk. It is the logical consequence of the collection conditions. The AI that emerges from MCI will have learned to emulate not human expertise but human anxiety-management under institutional surveillance. The behavioral patterns encoded are optimized for appearing productive to a monitoring system, not for producing results in a high-trust context.

When Meta eventually deploys internal AI agents trained on this corpus, the agents will perform well on the metrics that were being observed during training — the visible surface of work — and will fail precisely at the tacit judgment, creative adaptation, and cross-functional coordination that the visible surface does not capture.

The poison is not in the data collection. The poison is in the conditions of the workers whose behavior was collected.

---

## V. THE DORA MIRROR AND THE ORGANIZATIONAL MULTIPLIER THEOREM

The 2025 DevOps Research and Assessment report — the most rigorous annual measure of AI integration outcomes in knowledge-work organizations — produced a finding that resolves the apparent paradox between Meta's AI investment scale and its organizational outcomes.

The DORA 2025 central thesis: AI does not produce organizational capability. AI amplifies existing organizational character. High-trust organizations with healthy data ecosystems and aligned processes see sustained throughput improvements from AI adoption. Low-trust organizations with fragmented processes see initial individual productivity spikes followed by organizational stagnation or regression, because AI amplifies the fragmentation.

The report's language: "AI functions as both mirror and multiplier, reflecting an organization's true capabilities while amplifying their existing strengths and weaknesses."

This is not a cultural observation. It is a structural prediction. The mechanism is straightforward: AI tools that integrate into high-trust workflows become embedded in collaborative practice, refined by voluntary feedback, and improved iteratively by the people using them. AI tools that are imposed on low-trust organizations through surveillance and mandate generate gaming behavior, resistance, and strategic non-compliance — which then encodes itself into how the tools are used.

The DORA mirror held up to Meta in June 2026 shows: simultaneous demoralization (Bosworth's "worst in 20 years"), gamification collapse (Claudeonomics), surveillance failure (MCI), and leadership departure (Dalton Smith). These are not four problems. They are four reflections of one organizational character — one that treats workers as objects of measurement rather than subjects of augmentation.

The DORA mirror held up to JPMorgan shows: 150,000 employees voluntarily using an internal large language model and reporting an average of four hours saved per day, without a Claudeonomics leaderboard, without mandatory surveillance, without gamification. JPMorgan's chief data and analytics officer for the Payments division reported to Semafor in June 2026 that some employees are spending more on AI tokens than their salary — not as a performance signal, not as a survival strategy, but because the tools are producing value exceeding their cost, and the employees are choosing to use them.

The token consumption data at JPMorgan is structurally identical in magnitude to the token consumption at Meta. The organizational conditions producing that consumption are structurally opposite.

---

## VI. THE AUGMENTATION ASYMMETRY: WHAT THE MEASUREMENT DATA ACTUALLY SHOWS

The quantitative comparison between Meta and JPMorgan's AI deployment outcomes in the first half of 2026 makes the asymmetry concrete.

**Meta's measurement outcomes:**

The Claudeonomics leaderboard produced 73.7 trillion tokens in thirty days — a figure that, at list pricing, would represent approximately $900 million in monthly compute cost. A significant portion of that consumption was artificial, generated by employees running idle agents to protect their position. The signal-to-noise ratio of this measurement is unknown and unmeasurable, because the act of measurement corrupted the thing being measured. Then Meta restricted the same token usage it had mandated. The CTO publicly walked back the productivity theory underlying the mandate. The leaderboard was terminated after a leak — terminated, specifically, by the employees who built it, at their own discretion, because they understood before leadership did that the system was failing.

**JPMorgan's measurement outcomes:**

150,000 employees using internal AI tools, each saving a reported four hours per day. No leaderboard. No mandate. No surveillance. No gamification. Token consumption in the Payments division has reached levels exceeding individual employee salaries, driven by genuine workflow integration, not performance anxiety. The bank is monitoring costs but has no companywide rationing effort because the usage is producing commensurate value.

The measurement gap is not about scale. Both companies are consuming enormous amounts of compute. The measurement gap is about what is being produced by the consumption. At Meta, token consumption is a proxy metric that generated a proxy optimization, terminating in a leak. At JPMorgan, token consumption is a byproduct of genuine productivity gains that show up as recovered hours in knowledge worker schedules.

The 2026 Gallup State of the Global Workplace report found that only 20 percent of employees worldwide were engaged in 2025 — the lowest level since 2020. The report defines engaged workers as highly committed "psychological owners" who drive performance and innovation. The actively disengaged, by contrast, can actively undermine organizational capability.

Meta, by its own CTO's account, has created conditions where a significant portion of its remaining workforce is either looking to be cut — multiple Wired sources reported employees quietly hoping to receive the 16-week severance package — or performing compliance theater for a monitoring system while devoting minimal genuine engagement to the work. The Gallup engagement taxonomy maps directly onto this: the Claudeonomics leaderboard produced "not engaged" behavior (tokenmaxxing without genuine output) and "actively disengaged" behavior (idle agents, intentional gaming) in place of the "engaged" behavior it was designed to incentivize.

JPMorgan's Dimon, in a June 22, 2026 session at the Hill and Valley Forum — the same day Meta's MCI program was suspended — articulated the organizational theory underlying the asymmetry:

"They learn by going on a sales call. They learn by seeing you make a mistake. They learn by how you deal with the mistake."

This is the apprentice model. It is not a theory of surveillance. It is a theory of situated learning: tacit expertise transfers through co-presence, shared context, and voluntary attention, not through observation under duress. Dimon's in-office mandate is, in organizational terms, precisely the opposite of Meta's MCI program: it insists that the kernel of expertise — the tacit, contextual, adaptive dimension — can only be transmitted by being in the same room as someone who already has it.

The KPMG/University of Melbourne 2025 global study of AI trust across 48,000 respondents in 47 countries provides the relevant aggregate: 66 percent of respondents use AI regularly, and 83 percent believe AI will produce broad benefits — but trust in AI remains a critical challenge, reflecting tension between perceived benefit and structural uncertainty. The same study found that organizational frameworks for governing AI — not just deployment mandates — determine whether the perceived benefits materialize. JPMorgan is building governance frameworks. Meta built a leaderboard.

---

## VII. THE REGULATORY EIGENSPACE: ON SELECTIVE INTEGRATION AS STRATEGIC OPTIONALITY

JPMorgan's decision to block employee access to Anthropic's Claude for its Hong Kong staff — following a similar move by Goldman Sachs — has been read as a geopolitical hedge and a regulatory compliance decision. Both readings are correct. Neither is complete.

The deeper signal is architectural: JPMorgan is not integrating AI universally. It is integrating AI selectively, in a structured way that maintains organizational optionality across a fragmenting global regulatory landscape.

The TrustArc 2026 Global Privacy Benchmarks report, released May 2026, documents the relevant environmental shift: the Global Privacy Index fell from 61 percent in 2025 to 53 percent in 2026, indicating that organizational privacy capability is falling behind the pace of AI adoption. Organizations with fully implemented privacy programs — data inventory, consent management, data subject request handling — achieved average scores of 75 percent, nearly four times higher than fragmented, partially implemented programs. The report further found that 24 percent of surveyed organizations had experienced AI-related consequences in the past three years.

Meta's universal integration — AI everywhere, tracking everything, building agents for all internal workflows — creates maximum exposure in this environment. As AI regulation fragments across the EU (GDPR and the AI Act), the US (state-by-state privacy regimes and sector-specific rules), Hong Kong, and China's increasingly distinct regulatory posture, organizations that have built universal AI integration will face compliance costs that constitute effective capability taxes on specific jurisdictions.

JPMorgan's selective integration creates a different structure: the bank has demonstrated the capability to turn off AI tools in specific jurisdictions without disrupting global operations. This is not a retreat from AI. It is a demonstration that AI deployment and regulatory compliance can be managed simultaneously — that the organization has not built a dependency that cannot be selectively turned off.

The Hong Kong block is not a hedge against AI. It is proof that JPMorgan's AI integration architecture has exit options, geographically scoped. Meta's architecture, built around universal deployment and employee surveillance that spans all US-based staff simultaneously, has no analogous exit option at the national level. If US regulation shifts — on workplace surveillance, on training data provenance, on employee behavioral monitoring — Meta's MCI architecture will require full reconstruction.

The ERI Labs corpus analysis of "THE SOVEREIGNTY WAS ALWAYS THE HARDWARE" established that the relevant dimension of AI deployment is not capability but control: who controls the infrastructure determines who controls the capability. The JPMorgan/Meta comparison adds the regulatory dimension: organizations that build selective integration architectures control not just hardware but jurisdiction — the regulatory eigenspace across which their AI capabilities can operate.

---

## VIII. THE BUDGET INVARIANCE

There is a conserved quantity in organizational transformation that does not appear in capital expenditure accounting.

Call it the organizational capability budget. It is the integral, across all workers in the organization, of their current expertise multiplied by their discretionary effort multiplied by their trust in the institution. It cannot be directly observed. It can only be observed through its effects: speed of problem-solving, quality of novel decisions, rate of useful innovation, ability to adapt when the environment changes.

This budget is what organizations are actually competing on in paradigm shifts. Technical capability — the AI systems, the compute, the models — is a complement to organizational capability, not a substitute for it. The DORA multiplier theorem establishes this formally: AI amplifies organizational capability, it does not replace it.

Meta's operational expenditure data documents the attempted transfer: $26.8 billion in net income in Q1 2026, combined with $125-145 billion in annual capital expenditure, combined with 8,000 layoffs and 7,000 forced reassignments. The capital flows to AI infrastructure. The organizational capability budget is drawn down: morale at Cambridge Analytica lows, median compensation declining (from $417,400 in 2024 to $388,200 in 2025 after two successive stock-portion cuts), the most experienced executive leading the critical AI transformation departing after two months.

The capital expenditure and the capability budget do not exchange. Meta cannot spend its way to organizational capability. The capability budget is not fungible with compute budget.

The broader tech sector is now testing this limit with empirical consequences. The cybernews.com analysis from May 2026 documented the structural irony: companies that fired workers to save money are spending more on AI tokens than on the employees the tokens were meant to replace. Uber's CTO disclosed that the company's reliance on Anthropic's Claude Code exhausted its entire 2026 AI budget within the first four months. Nvidia VP Bryan Catanzaro acknowledged that AI compute is now costing more than the employees using it.

The budget invariant, stated plainly: you cannot reduce organizational cost by redirecting it to AI while simultaneously destroying the organizational capability that justified the original cost. The total cost rises. The capability falls. The difference is the invariant — it does not disappear, it redistributes to the compute provider.

JPMorgan's technology spending of approximately $20 billion in 2026 — deployed under conditions of voluntary adoption, apprentice-model organizational culture, and selective geopolitical integration — is operating in a different regime. The 150,000 employees saving four hours per day are generating organizational capability alongside compute expenditure. The token costs in the Payments division exceeding employee salaries are being incurred because the value generated exceeds the cost. The budget is not being drawn down; it is being augmented.

---

## IX. FALSIFIABLE PREDICTIONS

The following predictions are falsifiable by the named metrics and timelines. They are not forecasts of what should happen. They are structural consequences of the dynamics documented above.

**Prediction 1: The MCI Reactivation Will Require Opt-In Architecture**

Meta will eventually reactivate a form of behavioral data collection for AI training. When it does, the program will require explicit employee opt-in rather than opt-out, and will include compensation or career incentives for participation. The mandatory architecture of MCI is not legally viable in the EU under GDPR (where Meta's MCI tool was already confirmed to be potentially in collision with privacy rules), and is organizationally non-viable in the current trust environment. The reactivation will be announced as a "redesigned program" rather than a continuation of MCI. Falsified if: Meta reactivates mandatory keystroke surveillance at scale without significant architecture change.
*Testable horizon: Q4 2026–Q2 2027.*

**Prediction 2: The MCI Training Corpus Will Show Detectable Duress Signatures**

AI systems eventually trained on the MCI behavioral corpus — should the data survive and be used — will exhibit detectable performance anomalies on tasks requiring cross-functional coordination, ambiguity resolution, and novel problem-solving, while performing well on tasks that are legible to a monitoring system. The duress signature will be visible as: high performance on metric-legible tasks, degraded performance on tacit-judgment tasks. External evaluators comparing MCI-trained systems against systems trained on voluntary-participation corpora will identify the gap within twelve months of deployment. *Testable horizon: 2027–2028, contingent on MCI data being used for model training.*

**Prediction 3: The Claudeonomics Pattern Will Replicate**

Organizations that follow Meta's model of tying AI usage metrics to performance review will produce Claudeonomics-equivalent gaming behavior within six months of implementation, regardless of what specific metric is used (tokens consumed, AI interactions initiated, AI-assisted tasks completed). The gaming dynamic is structural: any observable input metric attached to job security will be optimized by rational employees independent of whether optimization produces genuine output. At least two additional Fortune 100 companies will announce rollback of usage-as-performance-metric AI policies before the end of 2026, citing the same issues Meta encountered: inflated usage, unsustainable compute costs, and loss of signal fidelity. *Testable horizon: Q4 2026.*

**Prediction 4: The DORA 2026 Report Will Document the Trust-AI Correlation**

The 2026 DORA report (anticipated release: September-October 2026) will show a statistically significant correlation between organizational trust metrics (managerial support scores, employee engagement levels) and sustained AI integration outcomes, with organizations in the lowest trust quartile showing initial AI adoption gains followed by regression, and organizations in the highest trust quartile showing sustained AI-linked throughput improvements. This will be the first large-scale empirical quantification of the DORA 2025 "mirror and multiplier" thesis. *Testable horizon: DORA 2026 publication.*

**Prediction 5: Meta's AI-Agent Reliability Incidents Will Peak 18-24 Months After Peak Attrition**

The employees who departed Meta in H2 2026 — including voluntary departures accelerated by the MCI backlash, the Dalton Smith departure, and the Claudeonomics whiplash — are disproportionately those with the highest institutional tacit knowledge, because they have the most alternative options. Their departure removes from the organization precisely the people who would catch the AI systems' blind spots: the edge-case recognizers, the context-aware correctors, the judgment-layer humans. Meta's deployed AI agents will show a measurable increase in failure rates on judgment-dependent tasks in 2027-2028 that will be traceable, in retrospect, to the H2 2026 attrition wave. *Testable horizon: Q2 2027–Q2 2028.*

**Prediction 6: JPMorgan's Selective Integration Architecture Will Become the Regulatory Standard**

The geopolitical architecture of AI deployment — selective integration with jurisdiction-specific capability controls — will, by 2028, be cited in regulatory guidance from at least two of the following: the EU AI Office, the UK ICO, the Hong Kong Securities and Futures Commission, or the US OCC. Organizations that demonstrate selective integration capability (can enable/disable AI tools by jurisdiction, user class, or data type) will receive preferential regulatory treatment in jurisdictions that formalize AI governance frameworks. Universal integration architectures will be treated as structural governance risks. *Testable horizon: 2027–2028 regulatory publications.*

**Prediction 7: The Organizational Bifurcation Will Become Measurable**

By 2028, a statistically significant performance gap will be measurable between two classes of large technology-dependent organizations: those that deployed AI under high-trust, augmentation-model conditions (voluntary adoption, partnership framing, feedback-driven iteration); and those that deployed AI under low-trust, extraction-model conditions (surveillance, mandatory gamification, replacement framing). The gap will be visible in three measurable proxies: (a) rate of senior engineering talent retention, (b) speed of AI capability iteration (how fast the deployed systems improve), and (c) novel product introduction rate in the two years following initial AI deployment. The high-trust class will outperform the low-trust class on all three metrics. *Testable horizon: industry-level analysis by Q2 2028.*

**Prediction 8: The Budget Invariance Will Produce an Accounting Reckoning**

At least one major tech organization that laid off workers to fund AI infrastructure will, by 2027, produce shareholder documentation acknowledging that total organizational cost (capex + opex + AI compute) has risen, not fallen, following the AI transition, and that the productivity gains were insufficient to offset the combined cost of: capital expenditure on AI infrastructure, compute cost of token consumption, organizational capability loss from attrition, and recruiting cost to rebuild degraded teams. This will be the first formal acknowledgment, in corporate disclosure, that the budget invariant holds: the organizational capability budget is not fungible with compute budget. *Testable horizon: FY2026 or FY2027 earnings disclosures.*

---

## X. CODA: THE KERNEL

There is a thing that does not compress.

You can log the keystrokes. You can track the cursor. You can record the screen, the click, the pause before the click. You can correlate the pause with the outcome and build a model that predicts the outcome from the pause.

The pause will not teach you what the pause contains.

The pause contains: the ten thousand prior decisions that made this one feel different. The half-formed objection from the meeting last Tuesday that crystallized on the walk back from lunch. The memory of the time this exact configuration appeared, in a different project, under a different manager, and resolved in a way that no one else noticed was relevant now. The institutional kinesthesia — the felt sense of what this organization, this team, this moment in the product cycle requires — that arrived not from any document but from being in the room when something difficult happened and watching how an experienced person dealt with it.

This is Polanyi's tacit dimension. It does not appear in the behavioral log. It lives in the kernel — the part of the transformation that maps to zero output. The silence between the keystrokes. The expertise that walks out the door when the expert walks out.

The workers are not the training data. The workers are the training. The data is just the artifact.

Two organizations watched the same technology arrive in 2026. One tried to extract the workers' knowledge from the workers. One tried to augment the workers with the technology while keeping the knowledge where it lives.

The extraction program leaked.
The augmentation program saved four hours a day.

The kernel was always the capability. The surveillance was always reading the wrong subspace.

What you can observe is not, in general, what you need to know.

---

## LINEAGE

**Direct predecessors:**
*THE QUESTION THAT DETERMINES EVERYTHING: Meta vs. JPMorgan and the Two Paths of AI Transformation* (ERI Labs, June 2026, original framing: speed vs. sustainability)

**ERI corpus connections:**
- *THE BUDGET WAS ALWAYS INVARIANT* — conservation law framing; organizational capability budget as invariant under transformation
- *THE SOVEREIGNTY WAS ALWAYS THE HARDWARE* — regulatory eigenspace; selective integration as control architecture
- *THE-TYPE-SPACE-WAS-ALWAYS-INCOMPLETE* — col(F)/ker(F) partition; the formal limits of observable metrics as proxies for tacit capability
- *THE-COMPREHENSION-VETO / THE-CREDENTIAL-WALL* — knowledge suppression dynamics; institutional extraction vs. institutional recognition
- *THE-BANDWIDTH-CONSTANT / THE-MONITORING-TAX* — organizational friction as conserved quantity; measurement as cost
- *BROUWER / BROUWER-II / KAKUTANI* — fixed-point allocation; organizational character as the attractor basin of AI transformation
- *Confirm-to-Fire* — the haptic confirmation model; the requirement that the behavioral surface encode the cognitive intent, not substitute for it

**Primary sources:**
- Engadget / Business Insider / WIRED, June 22, 2026: Meta Model Capability Initiative suspension, SEV 2 classification
- Fast Company, June 19, 2026: Meta CTO Andrew Bosworth, "Tuesdays with Boz," June 2, 2026
- CX Magazine, June 19, 2026: Bosworth internal memo, "atrocious job explaining the vision"
- Cryptobriefing, June 17, 2026: Emily Dalton Smith departure, Agent Transformation Accelerator
- Fortune / The Information / aiHola, April-June 2026: Claudeonomics timeline, tokenmaxxing, Meta token cap memo
- Semafor / eFinancialCareers, June 2026: JPMorgan Payments division token expenditure exceeding salaries
- American Banker / AI News, February-March 2026: JPMorgan 150,000 internal LLM users, 4 hours saved/day, $20B tech spend
- TheStreet / Fortune, June 22, 2026: Jamie Dimon, Hill and Valley Forum, apprentice model
- Finextra / Financial Times, June 18, 2026: JPMorgan Claude block, Hong Kong
- DORA 2025 / Google Cloud, September 2025: AI as mirror and multiplier; 90% adoption, no organizational correlation without culture
- MDPI *Knowledge*, 2026 (DOI: 10.3390/knowledge6010001): AI-Tacit Knowledge Co-Evolution Model; col(F)/ker(F) limitation analysis
- IPWatchdog, April 2026: visible surface vs. tacit depth; surveillance and employee resistance
- Gallup, February 2026: managerial support vs. mandate in AI adoption; 88% vs. 55% frequent-use differential
- Gallup State of the Global Workplace 2026: 20% employee engagement globally, lowest since 2020
- TrustArc 2026 Global Privacy Benchmarks: Global Privacy Index 53%; selective vs. universal integration governance gap
- Michael Polanyi, *The Tacit Dimension*, 1966: the irreducibility of tacit knowing

**ERI Labs**
Eric Ren / github.com/ericrenone
June 22, 2026

*The kernel was always the capability.*
*The extraction was always reading the wrong subspace.*
*The training data was always the workers.*
