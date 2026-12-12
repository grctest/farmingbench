---
layout: post
title: "Game UX Theory: what the player needs first"
subtitle: "Learnability gates usability. Usability gates the feeling. Diagnose downward."
category: Design theory
date: 2026-12-12
reading_time: 9
permalink: /blog/game-ux-theory/
description: "A field-friendly summary of Farming Bench's game UX theory: friction as product, the UX pyramid, progressive disclosure, mode policy, solo validation and accessibility."
---

**Game UX is not UI.** UI is the surface: menus, HUD, buttons, icons, feedback effects. UX is the whole experience of using the game - the journey, the sequencing, the comprehension, the emotions and the accessibility.

> If a fix is a color, a size, a position or a piece of motion, it is UI. If it changes what appears, when it appears, or whether it appears at all, it is UX.

This is a summary of the working theory in `theories/game-ux-theory.md`. It sits beside the juice theory: this one decides what the player needs to understand and do; juice decides how it feels while they do it.

**In this note**

* toc
{:toc}

## Games are a strange UX domain

In a productivity app, every obstacle is a defect. In a game, obstacles are the reason people showed up. Difficulty is a feature; confusion is not. Telling those apart is the core skill.

Three consequences:

1. **The goal is not efficiency.** Nobody wants their game completed efficiently. The goal is competence, motivation, emotion, flow and mastery. Efficiency matters for the interface *around* the fun, not for the fun itself.
2. **The interface competes with the game.** In a product, the interface is the app. In a game, it is a tax the player pays to reach the fun. Keep the tax low without making the game illegible.
3. **The audience is not the developer.** A solo developer is maximally too close to the work. External perspective has to be manufactured.

## The pyramid and the gating funnel

The UX pyramid separates task qualities from experience qualities.

| Layer | Category | Question |
| --- | --- | --- |
| Meaningful | Experience | Does this matter to me? |
| Pleasurable | Experience | Is it memorable? |
| Convenient | Task | Does it work the way I think? |
| Usable | Task | Can I use it without difficulty? |
| Reliable | Task | Is it available and accurate? |
| Functional | Task | Does it work at all? |

Most software stops at *convenient*. A farming game of the year has to cross the chasm to *pleasurable* and *meaningful*. A benchmark cockpit deliberately should not try.

A second stack is a gating funnel:

1. **Learnability** - do players understand the rules and core mechanics?
2. **Usability** - can they act on that understanding without fighting the interface?
3. **Emotional experience** - does it feel like farming: seasonal rhythm, risk, stewardship, pride at harvest, weight at a margin call?

Do not fix a learnability problem with animation, or a usability problem with a story beat. Diagnose at the lowest broken layer.

## Progressive disclosure is the core technique

Show the minimum needed for the current action. Reveal the next layer when the player has context.

The same complexity revealed in the right order feels like the game opening up; dumped at once, it feels like homework.

Layer by layer: **summary -> detail drawer -> advanced tab -> raw tool or JSON.** Keep the player path simple and the expert path complete. Never hide a consequence.

## The first five minutes are the whole game

A new player decides in minutes, not hours. The first session should produce one clear, satisfying success:

- Select a field.
- Plant a crop you understand.
- See the field change.
- Advance a phase.
- See one consequence explained.

Not: configure a session, read a guide, open five tabs.

Then one new thing at a time. Safe practice. A visible causal chain. The journal as memory and tutor. Celebrate firsts, not every click.

## One dashboard, three standards

Farming Bench has three UX users: the player of the farming game, the operator watching an AI run, and the researcher reading evidence. They want different things.

| Surface | Pyramid target | Why |
| --- | --- | --- |
| Guided Farm | Usable -> Convenient -> Pleasurable -> Meaningful | The game must cross the chasm. |
| Manual | Functional -> Reliable -> Usable -> Convenient | The expert workspace should be effortless, not delightful. |
| AI cockpit | Functional -> Reliable -> Usable | Trust comes from accuracy and observability. |
| Evidence views | Functional -> Reliable | Precision over personality. |

Do not average the modes. A delightful cockpit is a failure. A boring Guided Farm is a failure.

## A solo developer needs process, not optimism

Without playtesters, substitute rigor:

- Heuristic review.
- Cognitive walkthroughs.
- Cold-start self-tests (wait a day, then use it as if new).
- Error injection.
- Accessibility audits.
- Instrumentation from the first playable build.
- Teach-backs: explain the screen to an imaginary student without internal terms.
- AI-assisted critique - to generate hypotheses, never as evidence about players.

The honest limit: solo evaluation is good at finding *defects* and bad at proving *delight*. Optimize for not being wrong in obvious ways, and leave the delight claim open until there is real evidence.

## Accessibility is UX

Every interface should work with the same input paths as gameplay: keyboard everywhere, no mouse-only action, alternatives to holds and rapid presses.

- Never color-only or sound-only.
- Respect motion reduction.
- Support text scaling, screen readers, captions, pause anywhere and adjustable difficulty.
- No flashing above 3 Hz.

Accessible design is not diluted design; it usually makes the game more thoughtful for everyone.

## The prompt library is the spec

Better UX prompts produce better UX reports. The proposed template additions are:

- Player mental model.
- First success.
- Learnability ladder.
- Information hierarchy and withholding.
- Usability risks.
- Emotional experience.
- Trust and honesty.
- Solo validation plan.
- Open questions.

That is how the theory becomes practice: a prompt that forces the reviewer to ask what the player knows, what they need next, and what would make them give up.

## Key takeaways

- Friction is sometimes the product; confusion never is.
- Fix the lowest broken layer first.
- Progressive disclosure is the main tool.
- The first five minutes decide whether there is a second session.
- Solo validation finds defects, not delight - say so honestly.
