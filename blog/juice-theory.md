---
layout: post
title: "Juice Theory: making a farm feel alive"
subtitle: "Feedback that exceeds the informational minimum - and knows when to stop."
category: Design theory
date: 2026-12-12
reading_time: 9
permalink: /blog/juice-theory/
description: "A field-friendly summary of Farming Bench's juice theory: explanatory feedback, the inverted U, mode policies, temporal juice and accessibility."
---

**Juice is the part of feedback that exceeds the informational minimum in order to make an interaction feel like something.** Mario's coin chime is juice. The "+1 life" text is information. A farming game needs both, and it needs them in the right order.

> **The short version**
>
> - More juice is not better. The evidence points at the middle.
> - Explanatory feedback beats confetti.
> - The farming game can be warm; the AI cockpit should stay sober.
> - Every effect needs a text or icon twin.
> - Sound is opt-in. Motion is optional. Meaning is not.

This is a summary of the working theory in `theories/juice-theory.md`.

**In this note**

* toc
{:toc}

## The evidence points at the middle, not the maximum

The best available study is Kao's action-RPG experiment: 3,018 participants, four otherwise identical versions of a game differing only in juiciness (none, medium, high, extreme).

| Condition | What happened |
| --- | --- |
| None | Felt dry and disengaging |
| Medium | The strongest experience, motivation and performance |
| High | Close to medium |
| Extreme | Hurt motivation and performance; felt irritating or distracting |

The effect sizes were small, which is its own lesson: juice is seasoning, not the meal.

For Farming Bench the curve has a second wrinkle. This is a management game, not an action game. The most frequent actions are reading, comparing, staging, confirming and advancing time. Juice should make that mundane loop legible and satisfying, not save all its fireworks for a rare harvest.

## Explanatory before decorative

The most valuable juice here is *explanatory*. A coin that travels from buyer to cash meter teaches where the money came from. Confetti teaches nothing.

- **Explanatory juice** encodes a cause, a magnitude or a next step.
- **Decorative juice** adds energy and must justify itself against distraction.

That distinction runs through the whole design:

1. **Information before delight.** Never animate away a number, a cause or a consequence.
2. **Truthful juice.** Every effect maps to a real event. No fake progress, fake prices or fake model "thinking".
3. **Redundancy is accessibility.** One event, several channels: text, icon, color, motion, sound. Turn any channel off and the meaning survives.
4. **Calm where the player thinks; expressive where the player feels.** Decision surfaces stay quiet. Outcomes can be louder. Evidence gets nothing decorative.

## Two products, two policies

Farming Bench is a farming game for students and a benchmark for AI, sharing one engine. That dual identity is a design constraint, not a marketing line.

| Surface | Character | What it allows |
| --- | --- | --- |
| Guided Farm | Warm, tactile, explanatory | Map life, journal rises, number rolls, soft sounds, earned celebrations |
| Manual workspace | Precise, quiet, fast | Focus, inline validation, subtle transitions |
| AI cockpit | A control room | Honest status, real logs, no mascots, no celebration |
| Evidence views | A ledger | Static emphasis and diff highlights only |

The more a surface is about evidence, the less juice it gets.

## The hierarchy of needs

Do not skip levels:

1. **Functional feedback** - my input registered.
2. **Semantic feedback** - what happened, why, how much, and what next.
3. **Emotional amplification** - how to feel, proportional to significance.
4. **Ambient life** - the farm feels inhabited between events.
5. **Ceremony** - rare, earned, memorable milestones.
6. **Expression** - the farm feels like yours.

Most dashboard games fail at levels 1 and 2. Animating an unclear event produces confusion with better production values.

## Channels, intensity and budgets

Every event gets one primary channel and any number of redundant secondary ones.

- **Motion** is cheap, but needs a reduced-motion twin.
- **Color** is cheap, but must never be the only encoding.
- **Sound** is the largest untapped channel and the largest social risk: opt-in, mixed quietly, always paired with a visual equivalent.

Intensity runs from 0 (ledger) to 4 (extreme), mapped to the research conditions so product and study speak the same language. On top of the level sit three budgets:

- **Frequency:** no more than one loud event every 8-10 seconds, never overlapping.
- **Attention:** during a form, preview or market decision, the ceiling drops to level 1.
- **Novelty:** the richest variant for the first occurrences, then a quieter version.

## Temporal juice

Farming is slow. A decision in spring pays off in autumn. *Temporal juice* is the set of techniques that keep cause and effect perceptible across that delay:

- Cause tags in the journal.
- Persistent projections with a band around them.
- Ghost comparisons at harvest: what you expected when you decided, beside what happened.
- History timelines and season recaps.
- Delayed acknowledgments that re-surface the original choice when its consequence lands.

Most of it is semantic rather than decorative. A sparkline where the nitrogen curve crosses the uptake curve is juice in the most meaningful sense: non-essential feedback that makes the mechanic feel real.

## Build it as a system

A small event vocabulary fed by real farm events, a declarative recipe registry, a budgeted runtime and persisted intensity settings.

```text
farm event -> juice event -> recipe -> runtime
                                      |-- motion
                                      |-- sound (opt-in)
                                      |-- haptics (opt-in)
                                      `-- announcements (always on)
```

Pure mapping functions get unit tests. A parity test asserts that a scripted turn produces the same state and score with juice on and off. Juice is presentation-only, always.

Motion tokens stay small: 120 / 200 / 320 / 800 ms, a handful of easings, 2 / 8 / 16 px distances, 40-60 ms stagger capped at five items. Animate transform and opacity. Cap particles. Cancel on navigation. Respect `prefers-reduced-motion` by default, with a manual override.

## What to avoid

- Masking an unclear mechanic with effects.
- Confetti inflation: celebrating routine actions until celebration means nothing.
- Attention theft during thought.
- Count-ups that end on the wrong number.
- Slot-machine reward schedules.
- One-channel feedback: color-only, sound-only, motion-only.
- Blocking animation the player must wait through.
- Screen shake in a management UI.
- Juice on evidence, or anthropomorphizing the model.
- Punishing failure with buzzers or shaming copy.

Sometimes the right juice is subtraction: a hold-to-confirm for an irreversible sale, a pause before a large loan, a beat of silence after a loss. Friction is allowed when it is informative.

## Key takeaways

- Aim for the middle; measure instead of assuming.
- Prefer effects that explain over effects that merely excite.
- Keep the game warm and the cockpit sober.
- Make every effect redundant, interruptible and skippable.
- The open question is tone: the working recommendation is warm, honest and a little weathered, not pastel-cozy.
