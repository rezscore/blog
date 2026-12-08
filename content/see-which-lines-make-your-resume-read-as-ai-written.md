---
title: "See which lines make your resume read as AI-written"
slug: see-which-lines-make-your-resume-read-as-ai-written
date: 2026-12-07
author: "RezScore"
tags: [ai, resume, writing]
description: "A free section of your resume report shows whether your resume reads like a person or AI wrote it, which of your lines pushed it each way, and how often the check is wrong."
image: /static/blog/images/see-which-lines-make-your-resume-read-as-ai-written/social-card-v1.png
image_alt: "Resume lines drawn as grey bars with three phrases highlighted in orange, above a scale running from human to AI"
image_width: 1200
image_height: 630
draft: false
---

*This section is free on every resume report. It shows how your resume reads, and it is a reading, not a verdict on you.*

If you used an AI tool on your resume, you may wonder whether a recruiter can tell. If you wrote every word yourself, you may worry about the opposite: being wrongly labeled as AI.

So every resume report now has a section called "How it reads". It shows how your resume reads on this question before a recruiter forms an opinion.

## What the section shows

**A short question first.** Before the result, we ask: "Did AI write any of this resume?" You can answer "No, I wrote it", "It helped me edit", "It wrote most of it", or skip. Your answer does not change your result or your grade. We use the answers to check the tool against real resumes.

**One of three results.** Your resume lands in one band, with one of these headlines:

- "This reads like a person wrote it."
- "Parts of this read like AI wrote them."
- "This reads like AI wrote it."

We use bands instead of a precise percentage on purpose. A number like "73% AI" sounds more exact than any tool can honestly be.

**Your own lines.** Under "Reads like AI" we show the lines from your resume that pushed the reading toward AI, with the phrase that did it highlighted. Under "Reads like you" we show lines that pushed it the other way. These come from your resume and nobody else's.

**A plain warning.** Every result ends with the same note: "This is a likeliness, not proof of who wrote it." It also says how often resumes written before AI tools existed still land in the AI band. In our tests that was about 1 in 100.

## Why we did not check for a watermark

Anthropic and OpenAI both have ways to mark the text their tools produce. Neither one lets an outside service like ours check for the mark. So we built our own check.

## How ours works

We built it the way spam filters are built. A spam filter never knows for certain who sent an email. It studies a pile of spam and a pile of normal mail, then judges new mail by which pile it resembles.

One pile is resumes people uploaded to RezScore before late 2022, before AI writing tools were common. People wrote those. For the other pile, we took about 1,500 of those same resumes and had AI write two new versions of each one. One version rewrites the original. The other is written from scratch using only the facts pulled from it. We used two families of AI models to do this, Claude and DeepSeek.

Because each AI version is built from a real person's resume, the same career appears in both piles. Only the wording differs. We also hid names, dates, numbers, employers and section headings on both sides, so the check cannot learn from them. What is left for it to learn from is how things are phrased. No person's resume was used both to teach the check and to test it.

The check learns which words and short phrases show up more in one pile than the other. Here are some it learned:

- Leaning AI: "professional", "across", "including", "skilled in", "with experience in", "professional with".
- Leaning human: "I", "my", "by", "of the", "as well as", "various".

A line like "Skilled in project management across multiple teams" (an invented example) leans AI. A line like "I rebuilt the returns process for our two warehouses" (also invented) leans human.

The check runs on our own servers in a few thousandths of a second. Your resume is not sent to any other company to get the reading.

## Our first version failed

The first version of the check passed its tests and was still wrong. It flagged most recent resumes as AI.

The cause was a text glitch. Our older system for pulling text out of resume files sometimes garbled apostrophes into strings like "â€™". That debris shows up in about nine in ten older resumes we stored and almost none after we changed that system in late 2025. The check learned the debris as a sign of human writing. Clean modern text looked like AI to it.

We caught it by scoring past uploads quarter by quarter. The share flagged as AI jumped in exactly the quarter we changed systems. Real AI use would not jump in a single quarter like that.

We repaired the garbled text before anything else. We removed the features that could pick up on single characters and punctuation. We kept only words and short phrases that showed up in at least three of the AI resumes. Then we set the bands using real resumes uploaded before 2022, so they match what real uploads look like.

## How well it works

We tested the released version in three ways.

**Wrongly flagging people.** We scored 2,800 resumes uploaded in 2022 that were used neither to teach the check nor to set its bands. 0.82% of them landed in the AI band. That is the "about 1 in 100" in the note on your report.

**Catching AI.** On AI resumes it had not seen, used without any editing, it caught 77%. It did best on Claude resumes written from scratch (96%) and worst on DeepSeek rewrites (53%). When we taught it with only one model family, it still caught 66% to 82% of resumes from the other.

**Checking real history.** Among resumes uploaded before 2023, 0.93% landed in the AI band. The share starts rising in the second quarter of 2023 and keeps rising. We also checked that the old glitch no longer matters: among pre-2023 resumes, clean text was flagged no more often than garbled text.

## What it cannot tell you

The band tells you whether your resume reads like the AI resumes we trained on. It cannot tell anyone who wrote your resume or whether you used AI.

About 1 in 100 resumes written before AI tools existed still lands in the AI band. A person who naturally writes in a smooth, general style can land there without ever opening a chatbot.

It misses AI writing too. A rewrite by an AI model it has not seen is caught only about half the time. Light editing of AI text lowers the chance it is caught. It has learned from two model families only.

We cannot say how many people use AI on their resumes now. Recent resumes do not come with a label saying who wrote them, so we have nothing to check that number against. We only know the share that reads as AI has been rising since 2023.

Many people use AI tools to fix grammar or tighten wording, and that is fine. The band is about how the finished page reads.

## What to do with an AI result

If parts of your resume read as AI, the highlighted lines are usually general. They could appear on anyone's resume. The fix is the same thing that makes a resume stronger: replace the general claim with a detail only you could know.

For each highlighted line, think about what actually happened. Name the project, the system, the customer or the tool. Say what changed because of your work and how you know. Then rewrite the line around that.

Never invent facts to sound more human. A made-up number or project will hurt you far more in an interview than a general line ever would. If you do not know the figure, describe the scope or the outcome in words. We wrote more about this in [why AI resume builders make things up](/why-ai-resume-builders-make-things-up/).

[Upload your resume to get your free report](https://ai.rezscore.com).
