---
title: "Give It a Person, Not a Checklist"
date: 2026-12-07T00:00:00Z
tags: ["AI", "Claude Code", "Testing", "Usability", "Playwright"]
description: "My tests were green, and a brand-new customer still couldn't do the main thing the product exists for. Asking an AI agent to be a specific person, instead of verifying a feature list, found it."
image: "/images/give-it-a-person-not-a-checklist.png"
---

As engineers, we get so bogged down building features that we lose the forest for the trees. There's always another ticket, another bug, another pull request, and the work in front of us crowds out the bigger question of whether the product actually works for the people using it.

AI coding agents can make this worse without anyone noticing. Look at how most of us use them for testing. We give the agent a task, it writes the code, and then we ask it to verify the task we just gave it. Did the button save the record? Does the form validate? Is the endpoint returning the right status? Those are good questions, and I want them answered on every change. But they only check the work we already asked for.

Over the weekend I tried something different on a side project, and it turned out to be one of the most valuable things I've done with an agent all year.

## The tests were green

If you read [my last post](/blogs/you-cant-buy-a-pipeline-you-trust/), you know the pipeline on this project is something I trust. Every pull request gets its own environment and runs the full automated regression suite. Coverage grows with every feature, because the agents' instructions say it has to.

All of that was green. Then I asked an agent to forget the feature list, pretend to be a brand-new customer and try to get started.

It found that a new customer couldn't complete the main thing the product exists to do. Not a cosmetic issue: they would have signed up, set everything up and hit a wall on the step that matters most.

Every unit test and every automated regression test had missed it. That wasn't because the tests were bad. Each test set up its own data the way a developer would: everything configured correctly, every switch already on. No real customer arrives that way. The tests were doing exactly what they were built to do. They proved the features worked. They didn't prove a new customer could get from the front door to the thing they came for.

## Give it a person

What made the difference was the prompt. Instead of "verify that feature X works", I gave the agent a person and a goal.

Not a generic "user", but someone specific. A 78-year-old volunteer with poor eyesight, using only a phone with the text size turned up, who just wants to know when she's needed and how to say she'll be away. A parent in a parking lot with one free hand and thirty seconds. The person who runs the front office, comfortable with email and spreadsheets but not with jargon, trying to get everything set up before the weekend.

Then I asked one question: can this person do what they came to do, and where does it get painful?

Once the agent has a person, its behavior changes. It reads the page before it clicks. It types "5pm" instead of "17:00", because that's what a real person types. It tries the wrong thing first when a real person plausibly would: a weak password, an empty form, a duplicate entry. It follows the instructions in the emails, in the order the emails give them. It opens every screen at phone width and notices when a button is too small for an older thumb to hit. And it gets stuck where that person would get stuck, rather than reaching for the API to work around the problem.

## What it found

I'm embarrassed to say the list was long, and most of it was the kind of thing no checklist would catch:

- An error message telling the person to contact their administrator, shown to the administrator.
- A button whose label promised one thing and did another.
- An email whose link sent the person back to the start of the same loop.
- A vague "couldn't load" message that, underneath, was really a missing permission the person had no way to fix.
- Screens that worked well on a laptop and became cramped and hard to use on a phone.

None of these were failures in the usual sense. Every feature worked as built. But each one was a place where a real person would get frustrated, call someone for help or simply give up.

And to be honest, I would have caught most of them myself if I'd read my own requirements more closely earlier in development. That's the point. When I'm heads down on features, I read requirements as a list of things to build. The persona read them as a person trying to get something done.

## Make the report something you can trust

An agent playing a character could easily produce a confident list of opinions. That would be worse than nothing. So I asked for evidence.

Every finding has a screenshot. Every email is shown as it was actually delivered, not retyped into the report. Anything the agent only knows from reading the code is marked unconfirmed. Findings are ranked by how badly they stop that person from reaching their goal, not by how interesting they are to an engineer. When the agent hits something it can't get past, it writes that down as "not tested" and moves on, rather than finding a clever way around it.

The result reads less like a bug list and more like sitting behind a real customer and watching them use your product. Every engineer knows how humbling that is. Most of us rarely get to do it.

After the first run, I wrote what I'd learned into a reusable skill, so the next run starts with those lessons already built in.

Afterward, I asked Claude to update my product-manager agent with these findings, to catch these things earlier next time.

## Try it yourself

Here's a prompt you can adapt. Point it at a test environment, never production, and swap in your own person and goal.

```text
You are doing an exploratory usability test of [product] on [test environment URL].
Do not change any application code. This is observation only.

Persona: [name], [age and background]. Uses [device and setup, e.g. "a phone
with large text"]. Comfortable with [what they know], not with [what they don't].
Today they want to: [one concrete goal, e.g. "get set up and invite three
volunteers before Sunday"].

Stay in character for every decision. Read each screen before acting. Type the
way they would. Try the wrong thing first if they plausibly would. Follow the
instructions in any emails the product sends, in the order given. If they would
get stuck, record where and why, then try what a real person would try (help
text, settings, the email). Never work around a block through the API or the
database: record it as "not tested" and move on.

Use Playwright to drive a real browser. Write one small script per stage of the
journey rather than one long script, and keep every script so the run can be
repeated after fixes. Check each key screen at desktop width and at 390px, and
flag any tap target under 44px.

Proof for every claim: capture a screenshot at each step and look at it
yourself, keep the exact on-screen wording, and save every email as delivered.
Mark anything you only know from reading code as unconfirmed.

Output: a report that opens with a verdict on whether [name] reached the goal,
then the top five problems ranked by how badly they stop [name], each with its
screenshot and the exact words on screen. Finish with what you couldn't test
and why, and the scripts you wrote.
```

The details matter less than the shape: one person, one goal, stay in character, prove everything.

## Asking the older question

Automated tests answer the question "did we build it right?" They need to, and at the speed agents produce code they need to answer it on every change.

But there's an older question that gets lost when we're heads down on features: did we build the right thing, in a way a real person can actually use? AI hasn't changed that question. It's made it much cheaper to ask. Spending an hour watching a 78-year-old volunteer struggle with a sign-up form used to take a usability lab and a budget. Now I can ask an agent to walk through the product as that person, as often as I want.

If you're using agents to build software, pick one real person and one thing they need to get done. Give the agent that person instead of a checklist, and see what it finds.

I'd bet it finds something your tests never will.

*The views expressed here are my own and do not represent those of my employer.*
