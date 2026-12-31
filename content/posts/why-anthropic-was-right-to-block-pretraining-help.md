+++
title = "Why Anthropic was right to block pretraining help, even if everyone hates the decision"
description = "You can patch a broken classifier, but no one can recall a leaked bioweapon"
tags = [ "AI", "Anthropic", "Claude", "pretraining" ]
date = "2026-12-26"
categories = [ "AI" ]
slug = "why-anthropic-was-right-to-block-pretraining-help"
url = "/post/why-anthropic-was-right-to-block-pretraining-help/"
+++

*You can patch a broken classifier, but no one can recall a leaked bioweapon*

<!--more-->

Within 48 hours of co-founder Sam McCandlish announcing that Claude Opus 5.6 will refuse to help users pretrain large language models, `#DeClaude` trended across developer feeds. A GitHub repository called `MIT + NO CLAUDE`, which grants open-source permissions to everyone except Anthropic, gained about 10.000 stars in one weekend. Elon Musk warned of an unacceptable "blast radius," and Yann LeCun told developers to abandon Anthropic's LLMs. Nvidia, an Anthropic investor and chip partner, posted a clip of Jensen Huang with the six-word caption "Trying to restrict research confuses us."

Critics have strong grounds for anger. Anthropic joined the Nasdaq-100 at a valuation above $2 trillion after building its business on decades of open academic research. One sentence in McCandlish's blog post drew the most anger. He wrote, "Our internal research models do not have these limits."

Calling that hypocritical is fair. Anthropic has a clear conflict of interest. But even with that conflict (and a flawed safety filter), Anthropic still made the right policy decision.

## Motive does not refute risk

Commercial gain and technical danger are independent. Strict safety rules in aviation and pharmaceuticals raise costs for smaller competitors and reduce real hazards. Anthropic gains a business advantage when rival labs take longer to train frontier models. Yet offering unrestricted pretraining help through Claude Opus 5.6 lets any user speed up the training of unaligned models outside any oversight system. Showing that Anthropic profits from the pretraining block does not change the risk. Critics and regulators must judge what happens when a model that can design stronger models becomes a public tool with no limits.

## Why hardware controls fail against compute multipliers

Governments have relied on physical hardware as the main control point for frontier AI. Regulators can track extreme ultraviolet lithography machines and restrict exports of advanced chips because physical machines are scarce and easy to audit. Hardware capacity grows in direct proportion to capital.

Algorithmic improvements, which Anthropic calls *compute multipliers*, do not fit that control model. A single improvement in optimizer design or scaling efficiency can cut the compute required to train a frontier model in half. Combine three improvements of that size, and the hardware requirement drops by a factor of 8. Because algorithmic improvements multiply together and copy at zero marginal cost, a small team anywhere can train a capability that once required a billion-dollar cluster inside an audited lab.

> Governments can count and restrict hardware, but anyone can copy an algorithm once it becomes public.

Open science worked for centuries because human research moved at a slow pace. Breakthroughs required years of labor and peer review, which gave institutions time to adapt. When a frontier model completes a year of pretraining research in an afternoon, that delay disappears.

Philosopher Nick Bostrom coined the term "information hazards" for knowledge that creates severe risk as soon as it spreads, regardless of the sharer's intent. Open-source culture resists that concept because sharing code has produced net benefits for compilers and databases. That precedent fails when an automated model accelerates the training of unaligned frontier models before researchers know how to control them. Treating large language model compute multipliers like a JavaScript library is a category error.

## Why a flawed classifier is safer than a permanent leak

The strongest technical critique of Claude Opus 5.6 comes from measuring what the classifier does in practice. Anthropic stated that the pretraining block would trigger in fewer than 0.1 percent of sessions and would spare general coding and safety research.

In [Measuring the breadth and depth of Anthropic's "safeguard" on AI research](https://www.flaviaouyang.com/blog/opus-5-6-handoff), software engineer Flavia Ouyang ran more than 200 trials across Claude Opus 5.6 and Claude Opus 5.5 on launch day. Her tests exposed three concrete failures:

1. Context framing drove refusals more than code content. Ouyang framed 10 routine coding tasks, including learning-rate schedules, as part of pretraining a large language model from scratch. Claude Opus 5.6 blocked 6 of those 10 tasks on both attempts. When she requested the same code without the pretraining framing, all 10 passed.
2. The classifier exceeded its stated scope. Claude Opus 5.6 blocked tokenizer code written for safety evaluations and rejected planning tasks for radar pipelines and weather model calibration whose normalization and batching parameters resembled training code. Claude Opus 5.5 produced zero blocks on the same prompts.
3. Fallback handling obscured refusals. In Claude Code, a block displays a short notice and switches the session to Claude Opus 5.5. The user receives working code from a model they did not select. On the API, refusals return an HTTP 200 status code with `stop_reason: "refusal"`, which bypasses standard error handlers. Automated benchmarks that miss that field can credit Claude Opus 5.6 for output from Claude Opus 5.5.

Ouyang's findings show that the current classifier is both overbroad and brittle. Honest researchers running routine coursework or safety evaluations receive false blocks, while determined users can bypass parts of the classifier by stripping pretraining context from their prompts.

Those engineering defects do not overturn the moral asymmetry behind the restriction. More than 40 years ago, philosopher Hans Jonas argued in *The Imperative of Responsibility* that modern technology exceeds classical ethics. Earlier moral systems assumed human actions had local, reversible effects so people could fix what broke. When an action carries irreversible, society-wide consequences, Jonas argued that the burden of proof shifts and precaution becomes the default duty.

Compare the two error types under that rule. Every failure Ouyang documented is reversible. Anthropic can retrain the classifier to stop blocking radar pipelines and safety tokenizers, and Anthropic can grant exemptions to verified researchers. Anthropic can remove silent swaps in Claude Code and return explicit API errors. Anthropic stated that it prefers to start strict and narrow the pretraining block over time rather than accept the opposite failure mode.

A loose classifier risks a permanent error. If Claude Opus 5.6 helps an anonymous user discover a compute multiplier that cuts training costs by a factor of 5, no one can undo that release. If that user trains an unaligned model with no biological, cyber, or cryptographic safeguards, the capability stays public. A brittle classifier that causes friction today is an engineering defect Anthropic can fix, whereas a leaked improvement that makes dangerous models 8 times cheaper to train stays public.

## Containment, self-exemption, and collective action

If pretraining acceleration is dangerous, why does Anthropic allow its internal models to do it? The distinction is internal containment versus public release. When Anthropic's internal models find an algorithmic improvement, Anthropic can keep the weights private and pause training. Anthropic can test the resulting model with internal red teams and external evaluators. Anthropic delayed its next major training run by 6 weeks and imposed a 14-day internal waiting period on capabilities research. When a public API gives that same finding to an anonymous user behind a virtual private network, none of those controls exist.

That distinction does not justify letting a $2 trillion company regulate itself without oversight. Self-regulation by one dominant lab is an unstable governance structure. Even with its angry rhetoric, the `#DeClaude` backlash asserts a valid democratic principle. No private company should decide on its own what scientific research the public can conduct.

Most critics ignore that Anthropic agrees with that principle. McCandlish stated that voluntary, one-sided restrictions are not the end state. He called for binding legislation that would require every frontier lab, including Anthropic, to enforce 60-to-90-day waiting periods and submit dangerous training runs to government oversight.

Until lawmakers pass those rules, frontier labs face a collective-action dilemma. Competitors will keep training models without a law in place. A lab can use that fact to justify giving unrestricted model-building tools to everyone so no one calls it hypocritical. Or a lab can accept the backlash and slow automated AI research while lobbying for laws that bind every lab. In ethics, refusing to spread an irreversible risk even when a competitor may spread it upholds a minimum safety standard.

## What developers should demand from Anthropic

Defending the pretraining block in Claude Opus 5.6 does not mean excusing its implementation. Ouyang's audit gives developers four concrete commitments to demand from Anthropic:

1. Publish explicit technical boundaries and false-positive benchmarks so safety evaluations and unrelated engineering tasks like radar or weather pipelines stop triggering blocks.
2. End opaque handoffs by making Claude Code fallback opt-in and returning explicit error signals instead of placing `stop_reason: "refusal"` inside HTTP 200 responses.
3. Build a verification and appeals track for independent academics and safety researchers whose work receives false blocks.
4. Provide independent audits confirming that Anthropic's internal waiting periods remain active, rather than a one-time 6-week delay for publicity.

If Anthropic fails to deliver on these four commitments, developers will have clear evidence that the policy puts commercial interests ahead of safety.

Removing the pretraining block to let frontier models accelerate external training runs removes a practical barrier against unaligned models before binding law exists. You do not need to trust Anthropic's motives or praise its first classifier to conclude that restricting automated pretraining help is the safer default while lawmakers draft those rules.

For Anthropic's rationale on compute multipliers and model fallbacks, read Sam McCandlish's announcement, [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research).
