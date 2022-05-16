# 16/05/2022

## General

- HRI EU participation announced (Bosch Research post with 153 reactions, 2 comments, 9 shares)
- Bosch Research made it into the 2nd round of [Deutscher IT Sicherheitspreis](https://www.deutscher-it-sicherheitspreis.de/)
- Carbyne Stack to be presented at Bosch Research to larger internal audience on 31/05/22

## Issues

### pre-commit

- PRs often seemingly without having invoked `pre-commit`
- Any problems with it?

## Changelog

### New tuple reservation handling code ([@sbckr](https://github.com/sbckr))

- First indications that new implementation works with the upcoming tuple streaming
- Please test, feedback welcome.

## WIP

### Ephemeral on tagged objects ([@grafjo](https://github.com/grafjo))

- Discussion of general approach

### Support for new MP-SPDZ version ([@grafjo](https://github.com/grafjo))

- CLI update pending

### Tuple Streaming ([@sbckr](https://github.com/sbckr) and [@kindlich](https://github.com/kindlich))

- Tuple type support
  - Status quo
    - Castor GFp (arithmetic circuits) and GF2N (binary circuits)
    - Amphora GFp only
    - Ephemeral all tuple types (but only for baked-in tuples, no streaming)
  - Support should be consistent across services eventually
  - Optimized `edabits` to speedup non-linear operations (e.g. comparisons)

    > MP-SPDZ allows to mix computation between arithmetic and binary secret sharing in the same security model. In the compiler, this is used to switch from arithmetic to binary computation for certain non-linear functions such as comparison, bit decomposition, truncation, and modulo power of two, which are use for fixed- and floating-point operations. There are several ways of achieving this as described below.

    To use that feature `-Y` must be used when compiling programs. Execution requires `edaBits` (random n-bit arithmetic numbers with their binary bit decomposition, all secret shared). For each `n` there is a `edaBit` dedicated tuple type. 
  - **Proposal**
    - Do not support mixed circuits (i.e., `edabits`) yet.
    - Add GF2N support to Amphora in the future.
    - Use e.g. `aes.mpc` (that does not require inputs) from MP-SPDZ to test ephemeral for now.

### Klyshko ([@strieflin](https://github.com/strieflin))

- Not pushed yet, due to compliance reasons
- Fake tuple generation implemented
- Simple threshold-based job scheduler available
- Next steps: tests (including E2E), compliance, documentation

