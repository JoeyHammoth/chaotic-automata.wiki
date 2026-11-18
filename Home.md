# Computation Atlas

A navigable map of the space of simple programs — showing where order ends, chaos begins, and
computation lives in between.

This wiki is the working documentation for the project. The repository holds the code and the
authoritative Markdown; these pages are the readable tour.

## Start here

| Page | What it answers |
|---|---|
| [The project](The-Project) | What the atlas is, the six-chapter story, which modules are in scope |
| [Science and methods](Science-and-Methods) | The algorithms, the verified constants, and where each number comes from |
| [Validation and limitations](Validation-and-Limitations) | What is tested, what is quoted from the literature, and what is not claimed |
| [Architecture](Architecture) | Engines, data products, tier ladder and deployment |
| [Development workflow](Development-Workflow) | Branches, issues, milestones, definition of done |

## The one-paragraph version

Every pixel of the atlas is a different cellular automaton, coloured by what it does: frozen, periodic,
chaotic, or capable of computation. Zooming into a coastline shows the boundary stays intricate at every
scale. Clicking a point runs that rule live. Opening the Inspector decomposes the resulting spacetime
into domains and particles; the HashLife view zooms through a pattern that simulates Life inside Life;
the Stress Lab turns on noise and shows computation as a phase diagram. The signature module either
learns rules by gradient descent (Forge) or decides Turing machines with certificates and an honest
*unknown* (Verifier).

## Status

Running. The packed Rust engine steps B3/S23 in the browser from `?rule=B3/S23&seed=1`, the
engine stack is settled (ADR 0004), and the atlas itself is the next build. See the issue tracker
for the live queue. See the issue tracker for the live queue.

## Scope in one line

Spine: **M1 Atlas + M2 Inspector + M3 HashLife + M4 Stress Lab + one signature module**. M6 (Rule 110
compiler) and M7 (heritage sandpile) are cut lines.

## Honesty rules

Three rules are not negotiable, and they are recorded as decisions:

1. Undecided is a result. A budget cap never becomes "chaotic" or "non-halting".
2. Every optimised engine is checked against an independent implementation.
3. A figure without a reproduce link (rule, seed, version) is a bug.
