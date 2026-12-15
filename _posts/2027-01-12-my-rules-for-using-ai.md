---
title: "My Rules for Using AI (and Why the Smallest Tool Usually Wins)"
description: "Most of us use AI every day and almost none of us have rules for it. Here are mine: what goes in, who signs off, when to say so, and why I stopped hitting regenerate."
category_label: AI · Ethics · Building Things
date: 2027-01-12 07:00:00 -0800
published: false
cta: false
---

I use AI every day. It drafts, it reviews my code, it pokes holes in my plans, and it has saved me more evenings than I can count on my side projects.

For a long time I didn't have a single rule for any of it. I just opened a tab and typed.

That's how most people use it, and it's where most of the problems come from. Not the dramatic sci-fi problems. The boring ones: a customer list pasted into a personal account, an email nobody actually read before it went out, an image generated twelve times because the first eleven were "almost."

So I wrote down some rules. These are mine. They come from public research and from being a heavy user, not from any one company's playbook. Steal whatever helps.

{% comment %}
KAI: confirm or swap the opener's specifics ("drafts, reviews my code, pokes holes in my plans").
Keep it about your own use as an AI user. No day-job examples.
{% endcomment %}

## Big Companies Overbuild It. Small Businesses Underbuild It.

There's a gap in how organizations handle AI, and it runs in both directions.

Large companies tend to build the governance first: committees, approved-tool lists, training programs. That's slow and expensive, and it often arrives after people have already found their own tools.

Small businesses do the opposite. In a Goldman Sachs 10,000 Small Businesses survey from early 2026, **76%** of owners said they use AI, but only **14%** have fully integrated it into core operations, and **73%** said they'd benefit from more training to implement and evaluate it.

Everyone has a chatbot open. Almost nobody has rules.

You don't need a center of excellence. If you run a small team, two things get you most of the way there before you buy one more tool:

- **Business accounts for everyone.** Team or business plans give you admin controls and clearer data terms than personal accounts. Pay for them.
- **A one-page usage policy.** What can go in, what can't, who checks the output, and when you tell people AI was involved. One page. If it's longer, nobody reads it.

That one page is basically the rest of this post.

## Rule 1: Know What Goes In

The most common AI mistake isn't a bad answer. It's a bad input.

Netskope's 2026 Cloud and Threat Report found **47%** of people using generative AI at work do it through personal accounts and apps. That's down from 78% a year earlier, which is progress, but it still means nearly half of the AI use at work happens where the business can't see it. That's shadow AI.

My rules for inputs:

- **Business data goes in business accounts.** Customer names, financials, contracts and anything under an NDA never go into a personal account. Ever.
- **Assume anything you paste could be read by someone else.** If you'd hesitate to email it to a stranger, don't paste it.
- **Strip what the task doesn't need.** Most of the time, the AI doesn't need real names or real numbers to help you structure a document.

## Rule 2: A Person Signs Off

AI can draft. It shouldn't decide.

When the output affects someone's **job, money or health**, a named human reviews it and owns the outcome. Not "the team." Not "the system." A person who'd be comfortable explaining the decision to the one it affected.

That covers more than you'd think: screening résumés, writing a performance review, approving a refund, pricing a quote, summarizing a medical or legal document. AI can do the first pass on all of those. The signature is still yours.

## Rule 3: Say When AI Was Involved

If AI wrote a meaningful part of something I'm putting my name on, I say so.

Not with a giant warning label. A line is enough: "Drafted with AI, reviewed and edited by me." People don't mind that AI helped. They mind finding out later that it did.

Two related rules:

- **Give credit where it's due.** If an idea came from a person, a paper or a post, cite it. AI doesn't change that, and it makes it easier to forget.
- **Know what you actually own.** In January 2025 the U.S. Copyright Office concluded that AI output is protected only where a human author determined sufficient expressive elements, and that simply writing prompts isn't enough. If something matters to your business (a logo, a product name, core content), put real human authorship into it. I'm not a lawyer, so if it really matters, ask one.

## Rule 4: Upskill People, Don't Just Replace Them

The honest version of the AI pitch is "the same team can do more." The lazy version is "we need fewer people."

I'd rather bet on the first. The people who already know your customers and your edge cases are the ones who can tell when the AI is confidently wrong. Train them on the tools, give them time to experiment, and let them redesign their own workflows. That 73% from the Goldman Sachs survey isn't asking for replacements. It's asking for training.

## Rule 5: Use the Smallest Tool That Works

This is the one I didn't think about until recently: AI runs on electricity, and how you use it changes how much.

The numbers, straight from the International Energy Agency's April 2026 report:

| Measure | IEA figure |
|---|---|
| Data center electricity use, 2025 | about **485 TWh**, up **17%** in one year |
| AI-focused data centers, 2025 | up **50%** |
| Projected data center use, 2030 | about **950 TWh**, roughly **3%** of global electricity demand |

The interesting part is the split. The IEA says energy per AI task is falling incredibly fast, and simple text queries now typically use less electricity than running a TV for the same amount of time. Google measured its median Gemini text prompt at about **0.24 Wh**. But the IEA also says video, reasoning and agentic tasks can use **hundreds or thousands of times** more energy per query than simple text generation.

So one chat message isn't the problem. Habits are. My rules:

- **Right-size the model.** A quick rewrite doesn't need the biggest reasoning model you can find. Use the small, fast one for small, fast jobs.
- **Don't reroll.** If the first answer is close, edit it. Hitting regenerate ten times is ten times the compute for an answer you could have fixed in thirty seconds. A better prompt beats more attempts.
- **Not everything needs AI.** A template, a spreadsheet formula or a search often does the job with less cost and less risk.
- **Ask your vendors.** If you're paying for AI tools, ask how they measure and report energy use. A few providers now publish it. The more customers ask, the more will.

{% comment %}
KAI: optional personal line here, e.g. a time you caught yourself rerolling or using a heavy model for a small job.
Only use it if it really happened.
{% endcomment %}

## What You Told Me

{% comment %}
KAI: fill this section from replies to the Dec 15 LinkedIn post ("What are your rules?").
- Pick the best 2-4 rules people shared.
- Quote someone by name ONLY if they said yes when you asked. Otherwise paraphrase without a name ("One reader...").
- No current or former coworkers. Don't name anyone's employer.
- If no replies are strong enough, delete this whole section, including the heading.

Format suggestion:
> "Rule in their words." — First Last (with permission)
{% endcomment %}

When I shared a shorter version of these rules on LinkedIn, I asked for yours. A few that stuck with me:

- *[Reader rule 1]*
- *[Reader rule 2]*
- *[Reader rule 3]*

## The One-Page Version

If you only take one thing from this post, make it a page with these five lines and share it with your team:

1. Business data goes in business accounts only.
2. A named person signs off on anything affecting jobs, money or health.
3. We say when AI drafted something we publish.
4. We train people on AI before we replace anything with it.
5. We use the smallest tool that does the job, and we don't reroll for sport.

That's it. No committee required.

*What's one rule you follow when you use AI, or one you wish your team did?*

---

*Disclosure, in the spirit of Rule 3: I drafted this post with help from an AI assistant. I reviewed and edited every line, and the figures link to their sources below.*

## Sources

- [Goldman Sachs 10,000 Small Businesses Voices: AI presents a major opportunity for small businesses (survey Jan 27 – Feb 4, 2026)](https://www.goldmansachs.com/community-impact/10000-small-businesses-voices/insights/ai-presents-a-major-opportunity-for-small-businesses)
- [Netskope 2026 Cloud and Threat Report, via Infosecurity Magazine](https://www.infosecurity-magazine.com/news/personal-llm-accounts-drive-shadow)
- [IEA, Key Questions on Energy and AI (April 2026), executive summary](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary)
- [IEA, Energy and AI (April 2025)](https://www.iea.org/reports/energy-and-ai)
- [Google Cloud, Measuring the environmental impact of AI inference (Aug 2025)](https://cloud.google.com/blog/products/infrastructure/measuring-the-environmental-impact-of-ai-inference)
- [U.S. Copyright Office, Copyright and Artificial Intelligence, Part 2: Copyrightability (Jan 2025)](https://www.copyright.gov/newsnet/2025/1060.html)
