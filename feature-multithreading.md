---
layout: default
title: Multithreading
permalink: /multithreading/
---

<div class="feature-grid" markdown="1">

<div class="feature-grid__text" markdown="1">

# Multithreading
Terrain generation and chunk meshing can take enough CPU time to slow gameplay if they run in the game loop. To keep the game responsive, the main thread checks the 5×5 zones around the player's current zone every tick and hands CPU work to generation threads.

> **Note:** A *chunk* is 16×256×16 blocks. A *zone* contains 4×4 chunks, so it spans 64×256×64 blocks.

There are two kinds of generation-thread task:

- **BlockTypeWorker:** For a missing zone, generates block data (block type) for its 16 chunks. When finished, it puts those chunks in a mutex-protected completion queue.
- **VBOWorker:** For a generated chunk without mesh data, builds its vertex and index data. It puts the result in a separate mutex-protected completion queue.

The main thread takes completed results from the queues. It registers chunks and connects their neighbors, then uploads completed mesh data to the GPU. Generation threads only do CPU work. The main thread draws a chunk once its VBO data is ready. If a newly loaded neighboring zone changes an edge, the affected edge chunks are rebuilt. Mutexes protect the shared queues and generated-zone state while threads access them.

</div>

<div class="feature-grid__image" markdown="1">

![Multithreaded terrain generation flow chart](/images/threads.svg)

</div>

</div>
