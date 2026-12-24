---
layout: page
title: Quantum Repeaters Explained
description: A short interactive explainer, narrated page by page, on how long a quantum repeater should hold a fading link before starting again. Based on our paper in IEEE Transactions on Quantum Engineering.
img: assets/img/quantum_repeaters/cover.png
importance: 3
category: work
related_publications: true
---

Quantum repeaters split a long fiber into shorter links, because a single photon rarely
survives the whole distance. The links do not all succeed at the same moment, though. The
first one has to wait in a quantum memory, and its quantum state fades while it waits.

**How long should it wait before giving up and starting again?** This interactive explainer
walks through the question, and the answer from our paper {% cite alnaseri2026repeater %},
in six short pages.

[Open the interactive explainer →]({{ '/assets/html/quantum_repeaters/index.html' | relative_url }}){:target="explainer"}

[![A fiber from A to B with three repeaters between them. About 1 photon in 4 gets through each link.]({{ '/assets/img/quantum_repeaters/cover.png' | relative_url }}){:style="width: 100%; height: auto; border-radius: 6px"}]({{ '/assets/html/quantum_repeaters/index.html' | relative_url }}){:target="explainer"}

## What you can do

- **Send photons** through fiber and see how adding repeaters helps.
- **Change the settings** and watch how the best waiting time moves.
- **Listen along:** each page has a short narration, and the words light up as they are spoken.

It runs in the browser, with nothing to install.
