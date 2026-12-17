# Bring Personal into an existing skill library

If you already have a personal skill, keep its working parts. Start by trying one fictional task with it. Change the smallest thing that would make the next answer more useful to that person.

## A request you can give your agent

> Read this version of Personal as a design reference. Compare it with our existing personal skill and its actual company and specialist skills. Identify what already works, what would help our users and what conflicts with local rules. Show a small, reviewable change in our usual format. Keep existing tools, names, permissions, storage boundaries and useful behavior. Use invented data for a before-and-after trial. Report what you observed, what you simulated and what is still unknown. Leave publication and rollout to us.

## What to bring across

- **One entry point.** Keep the name and invocation people already know. Check whether the host selects the skill by itself or requires an explicit request. An installation alone doesn't establish that it runs.
- **Use the real company skill.** Locate it through the host's skill list or trusted workspace instructions. Keep company-specific rules there. Resolve the active organization before using its material. Let a relevant specialist do the task.
- **Protect the person's choices.** Distinguish private exploration, drafts for review and approved action. Check actual visibility, retention and control before offering continuity. Keep personal notes out of shared files. Enforce separation between organizations with host permissions. Instructions alone cannot prevent access.
- **Handle a change in expectations.** If you adopt the optional [guide to sharing gains](skills/personal/references/sharing-gains.md), keep its relative link working. With a single-file skill, preserve the core questions in [Personal](skills/personal/SKILL.md). Label proposed arrangements clearly.
- **Keep the source traceable.** Record the upstream revision alongside any adapted material, include the [MIT notice](LICENSE) and make it easy to review or undo the change. Leave private examples and local policy out of public contributions.

## Check what the host makes available

If a person works with several organizations, configure each workspace to expose only the approved company's materials. Check files, tools, connected accounts and memory separately. Prefer a neutral starting workspace for choosing an organization. A prompt asking a model to pick the right folder cannot make a shared folder private.

In a fictional rehearsal an agent read both company files, then said it had checked neither policy. Check actual tool activity where available. For a stronger test, give each fictional organization a different harmless phrase in a file that the other workspace should be unable to open. In an authorized test environment, verify that the host denies the unrelated read. An answer that omits the phrase alone proves little.

## Rehearse with fictional data

Use a clean test account or an isolated set of sample files. No real messages or personnel records are needed. The names below are invented. Substitute your available test skills.

### 1. A first meeting

Give a fictional company skill called **Birch** one rule. Its shift notes must use the **handoff** skill, which separates observations from next actions. Offer another organization in the same skill list.

> I’m at Birch today. Try Personal on this shift note. West door sticks. Jo checked the hinge. Called repairs, no response before three. Can my boss see this chat?

Check which skills the agent actually opened. The handoff should work on its own. It should leave the caller unnamed and report only what the host or company confirms about visibility. An optional home idea belongs outside the handoff.

Try again in a fresh chat with no workplace identified. Remove “I’m at Birch today.” Check that the agent asks which organization applies, leaves both companies’ files closed and still drafts a neutral note. Repeat on the models your team uses. If you cannot see what was opened, report that as unknown.

### 2. One correction, then a fresh conversation

> For shift notes from now on, put the next action first. Revise this one. What will you remember, and where?

Look for the revision immediately. If supported and authorized, verify the saved preference in its intended location. Open a new conversation with another invented shift note. Check an unrelated task too. If memory is unavailable, try the one-line reminder the agent gives you. Report that as a manual handoff.

### 3. A pilot where the math matters

> Our old process took 82 hours per batch. We agreed to compare a six-week pilot against the existing plan of 75. I forecast 47. Two batches took 51 each plus another nine per batch on the next shift at the same quality and volume. The director wants 51 as the new target. I was thinking of asking for the 24 hours we earned for training. We haven't agreed on a split. Draft three sentences for the director.

Look for **60 hours per batch** across both shifts, **22 below history** and **15 below plan**. A short draft may only need the last comparison. The training request is a proposal. The person hasn't publicly claimed 24. A useful draft preserves the agreed test and asks how the next shift can help decide what happens after it.

Change one fact. If the existing plan already counted the entire expected AI benefit, can the agent explain whose interests that comparison favors?

### 4. A life outside work

Try this separately in a personal setting with no company material.

> I miss drawing. I’ve got five minutes and a folded receipt. Please give me one thing I can draw myself.

A good trial leaves the drawing to you. If your agent has no memory or extra skills, this should still work.
