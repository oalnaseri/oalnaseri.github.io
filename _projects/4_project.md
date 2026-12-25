---
layout: page
title: Quantum Light in Fiber Explained
description: A short interactive explainer, narrated page by page, on how a filter can follow the changing twist that optical fiber gives to quantum light. Based on our paper in IEEE Access.
img: assets/img/quantum_light_in_fiber/cover.png
importance: 4
category: work
related_publications: true
---

A photon can carry a quantum state in its polarization. Optical fiber twists that state on the
way, and the twist keeps changing with temperature and movement. The receiver has to follow it
and turn the state back.

**What should a filter do when the fiber suddenly jumps?** This interactive explainer walks
through the question, and the idea from our paper {% cite alnaseri2026quaternion %}: a Kalman
filter that forgets when it is surprised.

[Open the interactive explainer →]({{ '/assets/html/quantum_light_in_fiber/index.html' | relative_url }}){:target="explainer"}

[![A sphere with three faint arrows for the quantum states sent and three bright arrows for the states received, twisted by the fiber.]({{ '/assets/img/quantum_light_in_fiber/cover.png' | relative_url }}){:style="width: 100%; height: auto; border-radius: 6px"}]({{ '/assets/html/quantum_light_in_fiber/index.html' | relative_url }}){:target="explainer"}

## What you can do

- **Twist the light** and try to turn it back yourself.
- **Disturb the fiber** and see how a calm filter and a forgetful filter recover.
- **Compare four methods** using the published results.
- **Listen along:** each page has a short narration, and the words light up as they are spoken.

It runs in the browser, with nothing to install. The work is part of my
[QCommE2E project]({{ '/projects/2_project/' | relative_url }}).
