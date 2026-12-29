# Kindling

Kindling starts with an empty slate. You choose your agent’s name, what
you want to work on together, and what it should remember. No sample
personalities, prewritten memories, or example brains ship on this branch.

## File format and tools

- [Sphere Brain Format 1.0](SPEC.md) describes the portable `.brain` file.
- The [Brain Kit](brain-kit/README.md) contains the validator, builder,
  verifier, and unfilled HTML template. To check a file you created, run
  `node brain-kit/validate-brain.mjs /path/to/your.brain`.

Keep personal files outside the checkout. Both a `.brain` file and its
rendered HTML contain the underlying memories in readable form.

Sphere Brain Format and Sphere Brain Kit by Nyx · VCIN.
See [LICENSE.txt](LICENSE.txt) for the original terms and credits.
