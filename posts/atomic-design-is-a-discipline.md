---
title: "Atomic Design is a Discipline, Not a Pattern"
date: 2026-07-07
type: article
tags: [atomic-design, architecture, frontend]
summary: "Most teams adopt Atomic Design as a naming convention. That's not what it is."
crosspost: true
---

Here's how Atomic Design usually gets implemented: someone names their folders `atoms/`, `molecules/`, and `organisms/`, drops whatever they want in each, and calls it done.

That's not Atomic Design. That's Atomic Naming.

The discipline is about *responsibility boundaries*. Atoms are the only layer that touches raw HTML. Molecules group atoms. Organisms group molecules and atoms. Templates arrange organisms. Views inject state into templates. Each layer knows exactly one tier down. Nothing else.

When you enforce those boundaries, something interesting happens: files stay small. Logic stays localized. Components become genuinely reusable instead of just technically reusable. You can read a Molecule and understand it without tracing six levels of abstraction.

I keep 300-500 lines as a hard file limit. If a file is growing past that, the component is doing too much and needs to be split.

This sounds rigid. It is. That's the point. Constraints are how complex systems stay navigable over years, not months.
