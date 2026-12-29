---
title: "Design agent tools for the next model, not this one"
date: 2026-12-29T13:10:00+08:00
slug: "design-agent-tools-for-the-next-model"
description: "Agent tool security is about the tool, not the model. Swap the model out and a more capable one drives the same tool harder, so the control has to live in the tool."
area: product-ai
weight: 1
---
Give an AI agent a tool, and you've given it real power: to read files, call APIs, run code, reach the network. That power is the whole point of an agent. It's also where the security of the system lives. The model gets all the attention, but the tool is the boundary, and most teams are defending the wrong one.

## The guardrail in the wrong place

When I look at how agent tools are built, the same pattern keeps showing up. The tool trusts whatever the model hands it. A file tool opens the path it's given. A fetch tool requests the URL it's given. A command tool runs the arguments it's given. The safety isn't in the tool at all. It's in the hope that the model won't ask for anything dangerous.

That isn't a control. It's an assumption.

## The model is the part you can't hold still

Here's the problem with building your safety around a model's behaviour: the model doesn't hold still.

You'll upgrade it. You'll swap vendors. A prompt injection will steer it from inside its own context window. Each time, the thing driving your tools changes, and a newer, more capable model drives them harder. It explores the edge cases the last model never reached. It chains calls the original design never anticipated. It finds the exact input that slips past a weak check.

You didn't change a line of the tool's code, but its attacker just got smarter. A guardrail that held against one model can quietly fail against the next, and the first you'll hear of it is when something it was never meant to touch gets touched.

## What this looks like in practice

None of this is theoretical. In the agent frameworks I've researched, the recurring weaknesses are tool-design weaknesses, not model weaknesses:

- File tools that trust the path they're handed, so a carefully shaped path escapes the directory they were supposed to stay inside.
- Network tools that fetch whatever URL they're given, so an agent can be pointed at internal services, or a cloud metadata endpoint it was never meant to reach.
- Tools that expose far more capability than the task in front of them ever needs.

A more capable model doesn't create these holes. It just finds them faster, and uses them better.

## Design the tool as if the model is hostile

So I build agent tools on one assumption: whatever reaches the tool could have been shaped by an adversary, and the next model will be better at shaping it. In practice that means:

**Put the control in the tool, in code.** Validate and constrain every input where the tool actually runs: allowlists, path canonicalisation, scoped roots. Not in the prompt. The prompt is a suggestion. Code is a boundary.

**Give each tool the narrowest capability that does the job.** Assume every tool will eventually be called with the most dangerous input it will accept, because eventually it will be.

**Make the tool enforce its own limits.** It should refuse an out-of-bounds request on its own, regardless of what the model asks for, or how convincingly it asks.

**Test the tool directly, not through the model.** Fuzz its inputs. Don't rely on "the current model wouldn't send that", because a different model will.

**Re-test on every model change.** A model upgrade changes your threat model even when your code doesn't change. Treat it like any other change that touches a security boundary, because that's what it is.

## Where to spend the effort

The model is the part of your system you don't fully control and can't hold still. The tool is the part you do. When you're deciding where to spend your security effort on an agent, spend it there: on tools that stay safe no matter which model is driving them, or how clever it gets.
