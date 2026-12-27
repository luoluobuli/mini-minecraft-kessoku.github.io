---
layout: default
title: Cave Systems
permalink: /cave-systems/
---

<div class="feature-grid" markdown="1">

<div class="feature-grid__text" markdown="1">

# Cave Systems
Underground caves extend continuously across chunk boundaries, opening up a second layer of exploration.

- **Generation:** Three-dimensional Perlin noise carves caves below the surface using world-space coordinates, so newly generated chunks connect to the same cave field.
- **Layers:** Bedrock protects the bottom of the world; caves below height 25 fill with lava.
- **Immersion:** Water and lava slow movement and allow upward swimming. A fullscreen shader applies a blue or red tint based on the active camera’s medium, including in third person.

| Input | Action |
| :--- | :--- |
| F | Toggle flight for cave exploration |
| Q / E | Descend / ascend in flight |
| Hold Space | Swim upward in water or lava |

</div>

<div class="feature-grid__image" markdown="1">

<img src="{{ '/images/caves.png' | relative_url }}" alt="Underground cave walls surrounding lava pools" loading="lazy">

</div>

</div>
