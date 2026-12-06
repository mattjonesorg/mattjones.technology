---
title: "You Can't Buy a Pipeline You Trust"
date: 2026-12-06T00:00:00Z
tags: ["AI", "Claude Code", "CI/CD", "DevOps", "Software Factory"]
description: "Everyone is talking about software factories that turn requirements into running software. The part the demos skip is the last mile: would you trust the pipeline to release?"
image: "/images/you-cant-buy-a-pipeline-you-trust.svg"
---

Everyone is talking about software factories right now. The pitch goes like this: describe what you want in plain language, and the factory takes it from there. AI writes the spec, AI writes the code and the tests, and the CI/CD pipeline carries it all to production. Requirement in, running software out.

I've spent most of this year building something close to that on my own time, for a side project. I build it with Claude Code and a team of agents: an architect that writes the design, engineers that write the code, a QA engineer that writes the tests, and a reviewer that checks the work. Since February the repository has seen nearly 470 pull requests, and AI wrote most of the code in them.

So I've had a close look at all three parts of the factory. The first two get the attention, because writing the spec and writing the code are where the demos happen. The part I keep coming back to is the last one: getting the code deployed. That's where the factory has to answer a question the demos skip.

Would you trust it to release?

## The question is older than AI

Ask anyone who has run a delivery team what they wanted from their release process ten years ago. The answer hasn't changed: a pipeline that says yes only when a change is safe and says no loudly when it isn't. A pipeline that lets you ship on a Tuesday afternoon without holding your breath.

What has changed is volume. With agents writing code, I push more changes through my pipeline in a week than I used to in a month. A pipeline you half trust was an annoyance at human speed. At agent speed it becomes a real problem. Either you approve changes you haven't really verified, or you read every diff yourself and the whole factory slows to the pace of one person.

## What my pipeline does

None of this will surprise anyone who has worked on a mature delivery team, and that's part of the point.

**Every change goes through a pull request.** Nothing is pushed straight to the integration branch, not even documentation. The rule applies to the agents and to me equally.

**Every pull request runs lint, type checks and the unit test suite.** If any of them fail, the change stops there, providing necessary feedback to the engineering agents on what changes are needed to make their changes ready for deployment.

**Every pull request that touches application code gets its own ephemeral environment.** CI stands up a complete, isolated copy of the application in AWS (API, database, sign-in and website), named for that pull request. It seeds the environment with test data and runs the full automated regression suite against it in a real browser. When the pull request closes, the environment is torn down.

That ephemeral per-PR environment is what makes parallel work possible. Three agents building three features don't share a dev server or step on each other's data. Each change proves itself in isolation before anything merges. Without that, parallel agents just produce parallel collisions.

**Merging deploys to dev.** Dev is long-lived and holds months of accumulated data, so it catches things a fresh environment can't, the kind of behavior that only shows up once real volume builds. CI deploys dev, seeds it and runs the full regression suite again.

**A green dev run promotes itself to production.** When the regression suite passes on dev, the pipeline opens the production release and merges it automatically once its checks pass. There's a kill switch to pause promotion for a risky release, and if a release gets blocked, the pipeline opens an issue so a stalled release can't sit unnoticed.

## The tests grow because the prompts say so

A regression suite is only as good as what it covers, and with agents writing features quickly, coverage could easily fall behind. So adding to the suite is part of the job, written into the instructions every agent works from.

Every customer-facing feature includes a QA agent whose job is to write end-to-end tests for it. The project instructions define "done" in a way an agent can't talk around: a feature isn't complete until its tests run green on its own pull request environment, with no failures, no tests that only passed on a retry, and no unexplained skips. The instructions also say how to write tests that hold up, such as pulling expected text from the same content the page uses so a copy change doesn't break the suite.

When a new kind of problem turns up, the fix is more than a code change. It becomes a rule in the instructions and a check in the suite, so the next agent doesn't have to rediscover it. The pipeline gets more trustworthy with every feature instead of less.

## The part that surprised me

I used AI to build this pipeline too. Claude Code wrote most of the workflow files, the Terraform and the deployment scripts.

And yet, if you had shown me this pipeline years ago, I'd have recognized every piece of it: pull request checks, ephemeral environments, a long-lived integration environment, an automated regression suite, automated promotion and a kill switch. There is nothing AI-native about it. AI made it much faster to build. It didn't change what it needed to be.

That's what I've come to believe about the factory's last mile. It isn't an AI problem. It's the same continuous delivery problem it has always been, now running at a much higher speed.

## Do the work

Here's what my side projects have taught me: if you didn't have a pipeline you trusted before AI, buying a factory product isn't going to give you one. A factory can generate specs, code and tests all day. Whether you can trust what reaches production depends on the pipeline, and on whether someone has done the unglamorous work of making it trustworthy.

That work looks the way it always has. Know what your pipeline checks and what it doesn't. Make every change prove itself in an environment that looks like production. Make the tests grow with the code, and write that expectation into the instructions your agents follow. Then let the agents loose.

Speed only matters if you can trust what comes out the other end.

*The views expressed here are my own and do not represent those of my employer.*
