---
layout: default
title: Player Controls
permalink: /player-camera/
---

<div class="feature-grid" markdown="1">

<div class="feature-grid__text" markdown="1">

# Player Controls
Move, explore, and edit the world in first or third person.

- **Movement:** Acceleration, drag, gravity, and jumping drive ground movement; flight and swimming provide different ways to explore.
- **Collision and interaction:** A shared DDA voxel raycast supports axis-by-axis collision checks, wall sliding, and block targeting. Placement rejects blocks that overlap the player.
- **Third-person view:** A terrain-aware chase camera follows the animated player model, with walking and mining motions plus target and placement outlines.

| Input | Action |
| :--- | :--- |
| W / A / S / D | Move |
| Mouse | Look around |
| Space | Jump / swim upward |
| F | Toggle flight |
| Q / E | Descend / ascend in flight |
| C | Switch first / third person |

</div>

<div class="feature-grid__image" markdown="1">

<img class="player-screenshot" src="{{ "/images/third-person-mining.png" | relative_url }}" alt="Third-person mining with the player model and target outline" loading="lazy">

<figure class="feature-flow">
<img src="{{ "/images/player-flow.svg" | relative_url }}" alt="Movement input, forces, DDA collision, and player movement.">
</figure>

</div>

</div>
