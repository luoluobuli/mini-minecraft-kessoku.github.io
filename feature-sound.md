---
layout: default
title: Game Audio
permalink: /sound-feedback/
---

<div class="feature-grid" markdown="1">

<div class="feature-grid__text" markdown="1">

# Game Audio
Audio responds to the player’s actions, surrounding materials, and immersion in water.

- **Action cues:** 39 preloaded WAV clips cover material-dependent footsteps, mining, breaking, placement, landing, swimming, and inventory / crafting interactions through Qt’s QSoundEffect.
- **State transitions:** Footsteps and swimming sounds fade out when movement stops; underwater ambience follows the player’s eye immersion.
- **Ambient detail:** Two quiet bird calls play at random 8–18 second intervals without overlapping. Audio pauses when the window loses focus.

</div>

<div class="feature-grid__image" markdown="1">

<img src="{{ '/images/sound-flow.svg' | relative_url }}" alt="Player action, material and cue selection, playback, and movement loop fade-out.">

Walk across different materials, mine a block, and enter water to hear the cues change.

</div>

</div>
