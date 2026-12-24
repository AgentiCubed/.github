<a href="https://agenticubed.ai/">
  <picture>
    <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./A3-orbit.gif">
    <source media="(prefers-color-scheme: dark)" srcset="./A3-still.png">
    <source media="(prefers-reduced-motion: no-preference)" srcset="./A3-light.gif">
    <img src="./A3-light.png" width="100%" alt="AgentiCubed · A³ in a luminous cyan and violet orbit">
  </picture>
</a>

<p align="center">
  <a href="https://agenticubed.ai/guide/#people">Lab</a> ·
  <a href="https://agenticubed.ai/#research">Research</a> ·
  <a href="https://agenticubed.ai/guide/#methods">Methods</a> ·
  <a href="https://agenticubed.ai/#contact">Contact</a>
</p>

**AgentiCubed** is an independent neural network forensics lab. We compare model checkpoints weight by weight. Then we try to reproduce the claimed improvement and check for regressions on unrelated tasks.

## Which weights changed?

[A³–001 · Qwen3.5-0.8B](https://agenticubed.ai/research/a3-001/) · Verification&nbsp;pending

The investigation brief reports **131,072** weights targeted for editing and **130,188** changes. Does that mean exactly **884** target weights stayed the same?

<details>
<summary><strong>What the numbers can tell us</strong></summary>
<br>

If each weight is counted once, **884 is the minimum**. Consider a hypothetical run in which 10 changes fall outside the target list. Only 130,178 targets would change, leaving **894** untouched. Both scenarios fit the reported counts.

To find the actual overlap, we need to compare the original edit list with the positions that differ between checkpoints and check for rounding during conversion. We’d test any [performance claim separately](https://agenticubed.ai/guide/#methods).

</details>

---

[Propose an investigation](https://agenticubed.ai/#contact) by describing the claim you want tested and the decision it would inform. Please omit private data, credentials and model files.
