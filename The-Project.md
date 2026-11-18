# The project

*A navigable map of the space of simple programs, showing where order ends, chaos begins, and
computation — noise-robust or not — lives in between.*

## The story in six chapters

1. **The map.** Every pixel is a different rule. Colour is what it does.
2. **The coastline.** Zoom to the boundary between "dies out" and "chaos". It stays intricate at every
   scale.
3. **Inside a rule.** Domains, particles, collisions — computation as moving structure.
4. **Life inside Life.** HashLife zoom through a self-simulating pattern.
5. **Noise.** Switch on errors: most computation dies, some constructions survive. The map's colours
   change.
6. **The edge of what can be known.** Learn rules by gradient descent, or decide machines where
   "unknown" is the correct answer.

## Modules

| Tier | Module | One-liner |
|---|---|---|
| Core | M1 Atlas | Zoomable map of rule space with multiple colourings |
| Core | M2 Inspector | Domains, particles and local complexity for 1D CA |
| Core | M3 HashLife Zoom | Infinite zoom in space and time through Life |
| Core | M4 Stress Lab | Noise, Toom's rule, directed percolation, hierarchical error correction |
| Signature | M5a Forge | Learn discrete CA rules by gradient descent |
| Signature | M5b Verifier | Decide Turing machines with certificates and an honest unknown |
| Stretch | M6 Compiler | Compile a cyclic tag system into a Rule 110 initial condition |
| Stretch | M7 Heritage | The original sandpile lab, rebuilt with honest statistics |

**Spine:** M1 + M2 + M3 + M4 + one of M5a/M5b. Eight modules is a vision, not a build plan; M6 and M7
are cut lines, and the roadmap lists the order in which features are cut if time runs short.

## What makes it portfolio-grade

- Frontier methods used for real: ASAL-style illumination, DiffLogic CA, bbchallenge certificates,
  hierarchical fault-tolerant CA, local causal states.
- Scientific honesty as a feature: metrics shown side by side, an explicit *undecided* class, seed and
  version on every figure.
- Serious engineering: WASM engines, a WebGPU tier with fallbacks, differential testing, CI deployment.
- The chart is the interface.

## Success criteria

- Atlas interactive within 2.5 s LCP on a throttled mid-range profile; 60 fps pan and zoom at 1080p
- All validation targets pass in CI at the CPU tier
- GPU and CPU engines agree bit-for-bit on deterministic rules
- Every figure exports with a reproduce URL
- Lighthouse accessibility at least 95, keyboard-complete, reduced motion honoured
- README, Methods page, Limitations page and a 90-second demo

## What it is not

No new theorems. No large-model training in the browser. No backend, accounts, analytics or user data.
No promise that every browser gets every feature — tiers degrade capability, never correctness.
