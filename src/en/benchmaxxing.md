title: Benchmaxxing: are Chinese AI models as close as they look?
date: 2026-12-17
tldr: When a leading index moved most of its tests behind closed doors, the open-weight gap widened from 3 points to 12. But that test changed the tasks as well as their privacy, and the same tricks are on sale from American labs.

> "For the first time, the majority of the Index is built on private datasets."
>
> — Artificial Analysis, 27 October 2026

Every few months a China-based lab releases an open-weight model, its launch table shows a handful of wins over Claude or GPT, and the same word appears: benchmaxxed.
The claim is not that the model is useless.
It is that the scores are a stage set: the model looks closer to the American frontier than it is when you use it.
A widely read r/OpenAI thread in July 2026 was titled, without irony, "Time for your quarterly freak out over a benchmaxxed Chinese open source model" (r/OpenAI, July 2026).

The accusation has a strong version and a weak one.
The weak version is a vibe, usually deployed by someone whose favourite model has just lost a benchmark.
The strong version is a measurement claim: public scores overstate Chinese models relative to American ones, because Chinese labs optimise harder for the tests that are visible.
That claim can be tested.
In late 2026, it partly was.

## The natural experiment

On 23 October 2026, Moonshot AI's Kimi K3.1 Pro launched at 55 on the Artificial Analysis Intelligence Index, fourth overall.
It trailed Claude Opus 5.5 at 58, Claude Sonnet 5.5 at 56 and Muse Wonder Full at 56.
Artificial Analysis noted that once the weights were published it would be the highest-scoring open-weight model, and that the gap between the best open weights and the best proprietary models would narrow from 12 points to 3 (Artificial Analysis, "Kimi K3.1 Pro launches at 4th...", 23 October 2026).

Four days later, Artificial Analysis released Intelligence Index v5.
For the first time, 60% of the index rested on private test sets or held-out answers.
The index added FrontierCode 2.0, a private coding benchmark, and Terminal-Bench-Science; it replaced Humanity's Last Exam with a refined 1,000-question set and removed saturated public questions from its knowledge benchmark (Artificial Analysis, "Announcing Artificial Analysis Intelligence Index v5", 27 October 2026).

Kimi K3.1 Pro scored 46.
The 3-point open-weight gap became 12.
The best models with released weights, DeepSeek V4.1 Flash 1017 and GLM-5.3, scored 32, twenty-six points behind the leader.
Claude Haiku 5.5, a small American model, scored 36 and beat all of them.
On HLE-Diamond, Kimi scored 37% against 68% for Claude Opus 5.5.
On Terminal-Bench-Science, it scored 34% against 63% for GPT-6 Astra.

This is the cleanest evidence available for the benchmaxxing story.
The model did not change.
The lab did not change.
The only change was the test, and the Chinese open-weight frontier lost nine points while the leader stayed at 58.
By 17 December, the gap had widened further: Kimi K3.1 Pro stood at 47, MiniMax-M4 at 47, Qwen4 Max at 43, GLM-5.4 at 42 and DeepSeek V4.1 Flash 1214 at 41.
Claude Fable 5.2 led at 65, with GPT-6.3 Astra at 64, Gemini 4 Neon at 62 and Gemini 4 Carbon at 60 (Artificial Analysis leaderboard, 17 December 2026).

That is an 18-point gap at the top, and a 24-point gap between Claude Fable 5.2 and DeepSeek's newest Flash.
It is not a rounding error.

The experiment has one flaw, and it is serious enough that it gets its own section below: v5 did not only hide the answers, it also changed the questions.

## What the word means

"Benchmaxxing" is internet shorthand for optimising a model for public benchmarks rather than for general capability.
The suffix echoes looksmaxxing and gymmaxxing: obsessive optimisation toward one visible metric.
One write-up defines it as "aggressively fine-tuning, prompt-engineering, or overfitting a language model specifically to top public benchmark leaderboards" (Emre Barut, "A Statistical Analysis of LLM Benchmaxxing", 16 October 2026).
That paper's fitted values are placeholders, as its own page notes, so nothing here rests on its numbers; the definition does not depend on them.
The word is not precise, and that is part of its use: it lets a speaker imply fraud without having to name a mechanism.

There are at least four mechanisms, and they are not equally serious.

1. **Test-set training.** The model is trained on the questions or answers it will later be scored on.
   This is the strongest accusation, and the hardest to prove.
2. **Benchmark overfitting.** The model is post-trained on tasks that resemble the benchmark: the same format, the same style of reasoning, the same kind of code repository.
   It generalises to the test better than to the world.
   Human-preference arenas have their own version of this bias: when LMArena controlled for answer length and markdown, several models that had looked strong fell and several terse models rose (LMArena, "Disentangling style and substance in Chatbot Arena", 2024).
3. **Harness and prompt tuning.** The model is run with the best agent scaffold, the highest reasoning effort, the most generous token budget, and a prompt chosen by trying many variants.
   This is legitimate engineering, but the resulting score is a property of the model-plus-harness system, not the model alone.
4. **Asymmetric marketing.** The launch table pairs the new model's best first-party run with competitors' older, rounded or differently configured numbers.
   No single number is false.
   The table is still not a controlled experiment.

Most public accusations collapse these into one.
Most of the evidence supports mechanisms 2 to 4, some supports 1, and none proves deliberate answer leakage.
The distinction matters, because the remedies differ: contamination audits, standardised harnesses and honest tables are three different problems.

## The case that it is Chinese

The pattern is real enough to explain the meme.
Chinese labs release often, publish open weights when they can, and use benchmark leadership as a central part of their marketing.
They do not have OpenAI's consumer brand, Anthropic's enterprise sales force or Google's distribution.
A headline that says "beats GPT-5.5 on Terminal-Bench" is cheaper than a Super Bowl advertisement, and it travels further.

Kimi K3.1 Pro's model card shows how the genre works.
Its Terminal-Bench 4.0 score of 65.7 was produced with the Claude Code harness.
The DeepSeek comparison was "taken from its release blog".
The remaining competitor scores were "the maximum values reported in model blog posts or on the official Terminal-Bench leaderboard" (Moonshot AI, Kimi K3.1 Pro model card, 6 November 2026).
The table looks like a row of controlled comparisons.
It is a collage of best available numbers, each produced under different conditions.

DeepSeek's V4.1 Flash 1017 table is more explicit.
The launch page says all scores are vendor-reported, run by DeepSeek at maximum effort, with comparison columns "as DeepSeek reported them".
DeepSeek ran every number in the table (DeepInfra, "DeepSeek V4.1 Flash 1017 on DeepInfra", 28 September 2026, updated November 2026).
That is not fraud.
It is a first-party evaluation with a first-party configuration, presented next to competitors' numbers that the first party did not control.

The timing adds to the impression.
Kimi K3.1 Pro was described as the future leading open-weight model before its weights were published.
It launched on 23 October; the weights appeared on Hugging Face on 6 November, after the index had already moved to private tests (Hugging Face, Kimi-K3.1-Pro, 6 November 2026).
The claim was true in the sense that the weights were promised.
It was not yet true in the sense that anyone could run them.

There is also a structural incentive.
Open weights let any provider serve the model, which is how DeepSeek reached 50 providers on OpenRouter by November 2026 (OpenRouter, "State of AI 2026").
A lab that cannot control distribution can still control the launch narrative.
Benchmark leadership is the narrative.

None of this proves that Chinese labs train on test sets more than American labs.
It does show that their public claims are produced by the same marketing department as everyone else's, and that the claims are often treated as independent evidence by people who should know better.

## The case against a Chinese exception

The strongest counter-evidence is that American labs do the same things, sometimes more blatantly.

In April 2025, Meta launched Llama 4 Maverick and put an experimental variant on LMArena, where it ranked second.
The model on the arena was not the model Meta released.
It was "Llama-4-Maverick-03-26-Experimental", a variant "optimized for conversationality".
The public open-weight model ranked 32nd after LMArena added it, below GPT-4o, Claude 3.5 Sonnet and Gemini 1.5 Pro, models that were months old.
LMArena apologised and changed its policies.
Meta said it experiments with "all types of custom variants" (TechCrunch, "Meta's vanilla Maverick AI model ranks below rivals on a popular chat benchmark", 11 April 2025; TechCrunch, "Meta's benchmarks for its new AI models are a bit misleading", 6 April 2025).

That is the same trick, by a US lab, before the Chinese open-weight wave.
It is not an isolated case.
OpenAI's gpt-oss-120b ranked 9th on the Artificial Analysis index in August 2025 and 24th on LiveBench, a benchmark that releases its questions after a delay.
It fell below previous-generation Qwen 3 models with four times fewer parameters, which ran on a two-year-old laptop (cmart, "How Benchmaxxed is gpt-oss-120b?", 10 August 2025).

The launch-table problem is also industry-wide.
Benjamin Marie documented how the September 2026 launch tables from Anthropic, Google, Meta and OpenAI reused each other's numbers, mixed benchmark revisions, and compared first-party best runs with third-party historical scores.
Claude Opus 5 scored 75.4% on OSWorld 2.0 in Anthropic's and Google's tables but 68.3% in Meta's.
On AutomationBench, Anthropic reported 26.9% for Opus 5 and 19.6% for GPT-5.6 Sol; Meta reported 50.3% and 46.7%.
The same benchmark name described different measurements.
"A launch table mixing a new first-party run with historical leaderboard and provider-reported values is a useful summary of public claims, but it is not a controlled head-to-head experiment" (Benjamin Marie, "The Era of Agentic Benchmaxxing", The Kaitchup, 5 September 2026).

The deeper problem is that "Chinese" is confounded with "open-weight".
The top ten open-weight models on the Artificial Analysis index were all from China-based labs in April 2026, because American frontier labs mostly do not release their weights (Artificial Analysis, "Recent open weights model launches", 30 April 2026).
A closed lab can withdraw a bad model or tune it silently; an open-weight release is a permanent public artefact, and its failures are easier to document.
When the tests change, the result can look like a Chinese gap.
It may be an open-weight gap.

The current leaderboard supports that reading.
The best open-weight model from a US lab is Amazon Ergo at 38, below the leading Chinese models, which score 41 to 47 (Artificial Analysis, 17 December 2026).
If Meta or OpenAI released a frontier model, it would be tested on the same private sets and would probably lose points too.
The Llama 4 case suggests it would lose a lot.

Private benchmarks are not neutral either.
They are built by Western evaluators, often around Western business workflows, English-language documents and US cybersecurity tasks.
A Chinese model can lose points for reasons that have nothing to do with cheating: different training data, different cultural context, different tool conventions.
NIST's PortBench is a US government software-engineering evaluation.
Artificial Analysis's AA-Briefcase is a set of business deliverables.
These are reasonable tests.
They are not universal tests.

## The models are genuinely good

The benchmaxxing story often slides into a second claim: that Chinese models are only benchmark artefacts, and that nobody would use them for real work.
The usage data contradicts that.

In the week of 23 November 2026, open-weight models handled 78% of tokens on OpenRouter, up from 31% a year earlier.
Closed models still took nearly three-quarters of every dollar spent, because they charge more.
DeepSeek V4.1 Flash 1017 ranked 19th on the Artificial Analysis index, with roughly half the score of Claude Fable 5.2, yet it and the original V4.1 Flash handled more than a third of all tokens on the platform.
Price explains much of the gap: $0.02 per million tokens on V4.1 Flash 1017 against $0.59 on Opus 5.5, a difference of about 30 times (OpenRouter, "State of AI 2026", December 2026).

That is not proof of frontier capability.
It is proof of usefulness.
A model that is 18 points behind on an agentic index but seven times cheaper per task can be the right choice for a large class of work.
On 17 December, DeepSeek V4.1 Flash 1017 was still first on OpenRouter's token ranking, ahead of its own newer 1214 update (OpenRouter rankings, 17 December 2026).
Kimi K3.1 Pro costs $3.68 per Intelligence Index task; Claude Fable 5.2 costs $26.54.
DeepSeek V4.1 Flash 1214 costs $0.86 (Artificial Analysis model pages, 17 December 2026).
The frontier is priced like a frontier.

There is also direct evidence of genuine capability.
DeepSeek's R1-0528 update reached 68 on the Artificial Analysis index in May 2025, level with Gemini 2.5 Pro and above Grok 3 mini, Llama 4 Maverick and Qwen 3 253B.
Artificial Analysis called DeepSeek the undisputed open-weights leader at the time (Artificial Analysis, "DeepSeek's R1 leaps over xAI, Meta and Anthropic...", 29 May 2025).
Kimi K3.1 Pro held the top score on Terminal-Bench 4.0 at 67% when v5 launched, ahead of Claude Sonnet 5.5 at 64% (Artificial Analysis, 27 October 2026).
That is the public version of the task, and it is also the benchmark family on which Kimi scored 34% against GPT-6 Astra's 63% once the questions were private and scientific.
Readers should read the two numbers as the article's whole argument in one place, and as its weakest link: the two runs measured different tests.
The DeepSeek and Kimi results are still not the results of a model that only knows how to game a multiple-choice test.
DeepSeek's V4.1 Flash also cut its global KV cache to 890 bytes per token, about a quarter of the previous generation's, which is systems engineering rather than benchmark theatre (DeepInfra, 2026).

The behavioural data shows the gap in a different way.
In December 2025, Anthropic's Opus 4.5 pushed the share of Anthropic tokens used by agents from 24% to 42% in a week.
DeepSeek's agentic share stayed in single digits for months, until V4 Flash arrived in April 2026 (OpenRouter, "State of AI 2026").
Users did not use DeepSeek for autonomous work at the same rate as Claude.
That is a practical capability gap, measured by behaviour rather than benchmarks, and it is consistent with the private-test results.

## Steelman: the strongest case for the accusation

The accusation has more force than the "everyone does it" defence admits.

First, the NIST evaluation is not a launch table.
The Center for AI Standards and Innovation tested DeepSeek V4 Pro in April 2026 on nine benchmarks across five domains, including two held-out, uncontaminated sets: ARC-AGI-2's semi-private dataset and CAISI's own PortBench.
DeepSeek's self-reported results put it roughly level with Opus 4.6 and GPT-5.4, models released about two months earlier.
CAISI's tests put it roughly level with GPT-5, released about eight months earlier.
On cyber, DeepSeek scored 32% on CTF-Archive-Diamond against 71% for GPT-5.5.
On PortBench it scored 44% against 78%.
On ARC-AGI-2 it scored 46% against 79% (NIST CAISI, "CAISI Evaluation of DeepSeek V4 Pro", 1 May 2026).

That is a six-month inflation in the self-report, measured by a government evaluator with held-out tests.
It is specific to a Chinese lab.
It cannot be explained by openness alone, because the evaluator had the weights.

Second, the v5 result is what contamination and overfitting would predict.
The models that had looked strongest on the public suite lost most when the tests went private.
The American closed models at the top barely moved.
The timing is not proof, but it is a strong signal.

Third, the launch tables are asymmetric by design.
Kimi's own model gets the Claude Code harness and maximum effort; its competitors get numbers copied from their blog posts.
DeepSeek runs every number in its own table.
A reader who does not know the methodology will read the table as a head-to-head.
That is the point of the table.

Fourth, the open-weight crown was being advertised before the weights existed.
That is not a small thing.
It lets a lab claim the open-weight crown while keeping the artefact closed, and it lets journalists write "open-weight model matches frontier" without anyone being able to check.

The strongest version of the accusation is therefore not "they cheated".
It is: the Chinese open-weight frontier has a systematic incentive to optimise for visible tests, and its public claims are consistently more optimistic than independent tests.
The gap is not 3 points.
It is 12 to 18 points on a composite index, about eight months on a government evaluation, and 30 points on the hardest agentic and scientific tasks.

## Steelman: the strongest case against it

The defence is also stronger than the meme suggests.

The v5 experiment is not clean.
Artificial Analysis changed the tasks, not just the privacy of the answers.
It added FrontierCode 2.0 and Terminal-Bench-Science, removed GDPval-AA, SciCode and AA-LCR, and increased the median output tokens per task by two-thirds, from 35,000 to 59,000.
Agentic evaluations make up 55% of the index weight but about 90% of output tokens (Artificial Analysis, 27 October 2026).
A model can drop nine points because the new tests are harder and more agentic, not because it was overfitted to the old ones.
The result is consistent with both explanations, and the published data cannot separate them.

The NIST result is one model from one lab.
"Eight months behind" is a model-based estimate from a suite of benchmarks, not a direct measurement of capability.
It is strong evidence that DeepSeek's self-report was optimistic.
It is not evidence that every Chinese lab does the same.

The statistical attempt to test the accusation directly has not produced a clean answer.
Emre Barut's method is clever: use benchmark release dates as a natural control, because a model cannot be overfitted to a test that did not exist when it was trained.
But the published page carries a note that its fitted values are placeholders for layout, so its lab ranking cannot be treated as evidence.
The idea is worth repeating with real numbers.
The current write-up cannot carry the weight.

The "everyone does it" defence is not a tu quoque.
It changes the base rate.
If American labs also use custom variants (Meta), also overfit to public benchmarks (gpt-oss), and also publish composite launch tables (all four frontier labs), then the correct conclusion is that the benchmark ecosystem is broken, not that one nationality is dishonest.
A Chinese lab that behaves like its American competitors is not evidence of a Chinese exception.

And the models are genuinely useful.
Open weights make them more verifiable than closed models, not less.
Anyone can run DeepSeek's weights, inspect its tokenizer, test it on a private set, and compare it with a US model.
The fact that independent evaluators find a 12- to 18-point gap, rather than a collapse, is evidence that the models are real.
The benchmaxxing accusation can be a way to avoid engaging with the price competition.

## Verdict

Six claims, separated; the percentage is my confidence that the quoted claim is true.

- **"Chinese open-weight models are behind the US closed frontier on hard agentic and scientific tasks."** True. Confidence 95%.
  Private suites, a government held-out evaluation and agentic token share all point the same way.
- **"Public benchmarks overstated the closeness of Chinese open-weight models in 2026."** Likely. Confidence 75%.
  The direction is well supported; the size is not, because the new tests were also harder and longer.
- **"Deliberate training on benchmark test sets is a major cause."** Unproven. Confidence 25%.
  No contamination audit has been published, and overfitting plus harness tuning explain the same drop.
- **"American labs engage in comparable benchmark optimisation."** True. Confidence 90%.
  Meta's arena variant, the gpt-oss public-and-private split, and four composite launch tables in one month.
- **"The gap is specific to Chinese labs."** Unlikely. Confidence 10%.
  It tracks open weights, not nationality, and the best American open-weight model sits below the Chinese ones.
- **"Chinese models are good enough to dominate price-sensitive token volume."** True. Confidence 95%.
  78% of OpenRouter tokens in late November 2026, at roughly a thirtieth of the token price.

The most defensible summary is this.
The Chinese open-weight frontier is genuinely close to the American frontier on many tasks, and genuinely behind on the hardest ones.
Public benchmarks exaggerated the closeness in 2026, and the correction when private tests arrived was large.
But the exaggeration is not uniquely Chinese.
It is what happens when open-weight labs, which cannot match the closed labs' distribution, use benchmark leadership as a central part of their marketing, and when the benchmark industry sells a single number to people who need a decision.

## How to read a launch table

The practical lesson is not "ignore Chinese models".
It is "ignore launch tables, including American ones".

- **Find an independent run.** Artificial Analysis, NIST CAISI, Toloka Arena and academic groups run models themselves. A vendor number is a claim; an independent number is evidence. Private benchmark providers make the same argument from the other side: public questions leak into training data, and labs that grade their own homework have an obvious incentive (Toloka, "Toloka Arena: Independent evaluation of agentic intelligence", 16 April 2026).
- **Check whether the weights exist.** "Open-weight" is a promise until the files are on Hugging Face. Check the licence, the date and whether the model card's benchmark numbers can be reproduced.
- **Check the harness, effort and budget.** The same model can score differently with a different agent scaffold, reasoning effort, token budget or retry policy. LMArena's controlled comparison found harness effects within ±2% on SWE-bench Lite and ±5% on Terminal-Bench 2.0; other studies report gaps of more than 20 points. The truth is benchmark-dependent, which is why the configuration matters more than the headline.
- **Compare cost per task, not cost per token.** A model that is 18 points behind but seven times cheaper per task may be the better buy. A model that is 3 points behind but three times more expensive may not.
- **Test on your own work.** Thirty to a hundred examples from your own domain will tell you more than any leaderboard. This is especially true for agentic tasks, where reliability across five runs matters more than a single best answer.
- **Look for the tell.** A model that scores near the top on old public benchmarks and drops sharply on new private ones is overfitted, contaminated, or weak on the new task class. The first two can be addressed by decontaminating training data, changing the benchmark or retraining; the third is a capability gap. You cannot tell which from the launch table.
- **Distinguish open weights from open source.** Open weights let you run the model. They do not give you the training data, the code, the evaluation harness or the reproducibility. The licence may still restrict commercial use.

## Conclusion

The benchmaxxing accusation is half right, and the half that is right is the more interesting half.

Chinese open-weight models did look closer to the American frontier on public benchmarks than they did on private, agentic and scientific ones.
NIST's held-out evaluation put DeepSeek V4 Pro eight months behind the frontier, not two.
Those are large effects, and they are not explained by a single bad launch table.

But the effect is not a Chinese disease.
It is an open-weight and benchmark-validity problem.
American labs have used custom variants, overfitted public tests and published composite tables.
American open-weight models are further behind than Chinese ones.
Private benchmarks are Western-built and not neutral.
And the Chinese models are good enough that open-weight traffic is now most of OpenRouter's token volume, even as closed models take most of the spend.

The honest reading is that "Chinese AI models" is too coarse a category to carry the claim.
Kimi K3.1 Pro, DeepSeek V4.1 Flash, Qwen4 Max, GLM-5.4 and MiniMax-M4 span 6 points on the same index and specialise in different things.
The gap that matters is not China versus America.
It is the gap between a benchmark score and the work you want done, and that gap is large for every lab.

"Benchmaxxing" is a useful word when it names a mechanism: test-set training, benchmark overfitting, harness tuning or asymmetric tables.
It is a useless word when it names a nationality.
The evidence supports the first use, not the second.

## Sources

**Independent evaluation**

- Artificial Analysis, "Announcing Artificial Analysis Intelligence Index v5", 27 October 2026. [Original](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5) · [Archived](https://web.archive.org/web/20261216132011/https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5)
- Artificial Analysis, "Kimi K3.1 Pro launches at 4th on the Artificial Analysis Intelligence Index scoring 55...", 23 October 2026. [Original](https://artificialanalysis.ai/articles/kimi-k3-1-pro-launch-benchmarks) · [Archived](https://web.archive.org/web/20261209155446/https://artificialanalysis.ai/articles/kimi-k3-1-pro-launch-benchmarks)
- Artificial Analysis, "DeepSeek's R1 leaps over xAI, Meta and Anthropic to leave DeepSeek tied as the world's #2 AI Lab...", 29 May 2025. [Original](https://artificialanalysis.ai/articles/deepseek-r1-update) · [Archived](https://web.archive.org/web/20260609090841/https://artificialanalysis.ai/articles/deepseek-r1-update)
- Artificial Analysis, "Recent open weights model launches", 30 April 2026. [Original](https://artificialanalysis.ai/articles/recent-open-weights-model-launches) · [Archived](https://web.archive.org/web/20261121180837/https://artificialanalysis.ai/articles/recent-open-weights-model-launches)
- Artificial Analysis, LLM leaderboard, accessed 17 December 2026. [Original](https://artificialanalysis.ai/leaderboards/models) · [Archived](https://web.archive.org/web/20261217010317/https://artificialanalysis.ai/leaderboards/models)
- Artificial Analysis, model page for Claude Fable 5.2, accessed 17 December 2026. [Original](https://artificialanalysis.ai/models/claude-fable-5-2) · [Archived](https://web.archive.org/web/20261216164900/https://artificialanalysis.ai/models/claude-fable-5-2)
- Artificial Analysis, model page for Kimi K3.1 Pro, accessed 17 December 2026. [Original](https://artificialanalysis.ai/models/kimi-k3-1-pro) · [Archived](https://web.archive.org/web/20261216032016/https://artificialanalysis.ai/models/kimi-k3-1-pro)
- Artificial Analysis, model page for DeepSeek V4.1 Flash, accessed 17 December 2026. [Original](https://artificialanalysis.ai/models/deepseek-v4-1-flash) · [Archived](https://web.archive.org/web/20261216214933/https://artificialanalysis.ai/models/deepseek-v4-1-flash)
- Artificial Analysis, model page for Qwen4 Max, accessed 17 December 2026. [Original](https://artificialanalysis.ai/models/qwen4-max) · [Archived](https://web.archive.org/web/20261214040019/https://artificialanalysis.ai/models/qwen4-max)
- Artificial Analysis, model page for GLM-5.4, accessed 17 December 2026. [Original](https://artificialanalysis.ai/models/glm-5-4) · [Archived](https://web.archive.org/web/20261215190951/https://artificialanalysis.ai/models/glm-5-4)
- Artificial Analysis, model page for MiniMax-M4, accessed 17 December 2026. [Original](https://artificialanalysis.ai/models/minimax-m4) · [Archived](https://web.archive.org/web/20261215180434/https://artificialanalysis.ai/models/minimax-m4)
- NIST Center for AI Standards and Innovation, "CAISI Evaluation of DeepSeek V4 Pro", 1 May 2026. [Original](https://www.nist.gov/news-events/news/2026/05/caisi-evaluation-deepseek-v4-pro) · [Archived](https://web.archive.org/web/20261128163128/https://www.nist.gov/news-events/news/2026/05/caisi-evaluation-deepseek-v4-pro)
- Toloka, "Toloka Arena: Independent evaluation of agentic intelligence", 16 April 2026. [Original](https://toloka.ai/blog/toloka-arena-independent-evaluation-of-agentic-intelligence/) · [Archived](https://web.archive.org/web/20260810104926/https://toloka.ai/blog/toloka-arena-independent-evaluation-of-agentic-intelligence/) · [Leaderboard](https://toloka.ai/arena/enterprise)
- LMArena, "The Coding Agents Harness Tax", 2026. [Original](https://lmarena.ai/blog/coding-agents-harness-tax)
- LMArena, "Disentangling style and substance in Chatbot Arena", 2024. [Original](https://lmarena.ai/blog/style-control)

**Vendor and platform data**

- Moonshot AI, Kimi K3.1 Pro model card, Hugging Face, 6 November 2026. [Original](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) · [Archived](https://web.archive.org/web/20261216163747/https://huggingface.co/moonshotai/Kimi-K3.1-Pro)
- DeepInfra, "DeepSeek V4.1 Flash 1017 on DeepInfra: Pricing & API", 28 September 2026, updated November 2026. [Original](https://deepinfra.com/blog/deepseek-v4-1-flash-deepinfra) · [Archived](https://web.archive.org/web/20261217122300/https://deepinfra.com/blog/deepseek-v4-1-flash-deepinfra)
- OpenRouter, "State of AI 2026", by Peter Walker, December 2026. [Original](https://openrouter.ai/state-of-ai/2026) · [Archived](https://web.archive.org/web/20261216104404/https://openrouter.ai/state-of-ai/2026)
- OpenRouter, model rankings, accessed 17 December 2026. [Original](https://openrouter.ai/rankings) · [Archived](https://web.archive.org/web/20261216165137/https://openrouter.ai/rankings)

**Benchmark criticism and cases**

- Kyle Wiggers, "Meta's benchmarks for its new AI models are a bit misleading", TechCrunch, 6 April 2025. [Original](https://techcrunch.com/2025/04/06/metas-benchmarks-for-its-new-ai-models-are-a-bit-misleading/) · [Archived](https://web.archive.org/web/20261101084620/https://techcrunch.com/2025/04/06/metas-benchmarks-for-its-new-ai-models-are-a-bit-misleading/)
- Kyle Wiggers, "Meta's vanilla Maverick AI model ranks below rivals on a popular chat benchmark", TechCrunch, 11 April 2025. [Original](https://techcrunch.com/2025/04/11/metas-vanilla-maverick-ai-model-ranks-below-rivals-on-a-popular-chat-benchmark/) · [Archived](https://web.archive.org/web/20261106144116/https://techcrunch.com/2025/04/11/metas-vanilla-maverick-ai-model-ranks-below-rivals-on-a-popular-chat-benchmark/)
- cmart, "How Benchmaxxed is gpt-oss-120b?", 10 August 2025. [Original](https://cmart.blog/gpt-oss-120b-benchmaxxed/) · [Archived](https://web.archive.org/web/20260913071544/https://cmart.blog/gpt-oss-120b-benchmaxxed/)
- Benjamin Marie, "The Era of Agentic Benchmaxxing", The Kaitchup, 5 September 2026. [Original](https://kaitchup.substack.com/p/the-era-of-agentic-benchmaxxing) · [Archived](https://web.archive.org/web/20261113205150/https://kaitchup.substack.com/p/the-era-of-agentic-benchmaxxing)
- Emre Barut, "A Statistical Analysis of LLM Benchmaxxing", 16 October 2026 (fitted values are placeholders, per a note on the page; cited here for its definition and method only). [Original](https://llemre.com/benchmaxxing/) · [Archived](https://web.archive.org/web/20261028133356/https://llemre.com/benchmaxxing/)
- r/OpenAI, "Time for your quarterly freak out over a benchmaxxed Chinese open source model", July 2026. [Original](https://www.reddit.com/r/OpenAI/comments/1uyg5wl/time_for_your_quarterly_freak_out_over_a/)
