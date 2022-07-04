# 04/07/2022

## General

- Presentations at [OSS-NA](https://sched.co/11NhT) on 23/06/22 and Boston University on 21/06/22 took place
- PR for open HRI position still not submitted?
- Will start preparation of _CarbyneStackCon_ (planned to take place end of late Q3 / early Q4)

## WIP

### Klyshko ([@strieflin](https://github.com/strieflin))

- Implementation of tests has been started (currently ~ 10% coverage), will focus on this now
- Most review comments from @kindlich have been addressed

### Tuple Streaming ([@sbckr](https://github.com/sbckr))

- Nothing new, currently investigating technical issues

### Stale issue handling ([@jaredweinfurtner](https://github.com/jaredweinfurtner))

- PR landed in org repo (https://github.com/carbynestack/.github/pull/1)
- Still clarifying procedural aspects (e.g., How to deal with roadmap issues? How to reactivate stale issues?)

# 20/06/2022

## General

- Carbyne Stack has been presented at [TPMPC](https://www.multipartycomputation.com/tpmpc-2022) with > 150 attendees (single track) with positive feedback from mostly academic audience
- Upcoming presentations at [OSS-NA](https://sched.co/11NhT) on 23/06/22 and Boston University on 21/06/22
- There is (still) an open position at HRI to work on MPC

## Issues

- There are lot of mostly done but pending issues that should be finalized / closed ASAP to shorten issue turnaround time
- Status of work on automated closing of stale issues?

## WIP

### Tag-based Filtering for Ephemeral

- Feedback to be included by HRI to improve PR / current implementation (see https://github.com/carbynestack/ephemeral/pull/17)

### Klyshko ([@strieflin](https://github.com/strieflin))

- Basic Klyshko implementation has been pushed using compliant base images; feedback welcome
- Next steps: tests (including E2E)

### Tuple Streaming ([@sbckr](https://github.com/sbckr) and [@kindlich](https://github.com/kindlich))

- Tuple streaming functionality implemented but to be tested
  - Supports all types of Tuples provided by Castor
  - Holds a specified number of tuples (default: 1000) and automatically refills them after consumption
  - Unconsumed tuples are discarded for the time being

- TODO
  - Provide MAC key (write to file)
  - Integration tests (manual)
  - Improve test coverage where appropriate
  - Update guides and documentation

# 16/05/2022

## General

- HRI EU participation announced (Bosch Research post with 153 reactions, 2 comments, 9 shares)
- Bosch Research made it into the 2nd round of [Deutscher IT Sicherheitspreis](https://www.deutscher-it-sicherheitspreis.de/)
- Carbyne Stack to be presented at Bosch Research to larger internal audience on 31/05/22

## Issues

### pre-commit

- PRs often seemingly without having invoked `pre-commit`
- Any problems with it?
  - Switching Java versions is annoying (migrating to Java 11/17 should have priority)
- Codacy and pre-commit use different linters with different styles (remark seems to be working properly, do a pilot)

## Changelog

### New tuple reservation handling code ([@sbckr](https://github.com/sbckr))

- First indications that new implementation works with the upcoming tuple streaming
- Please test, feedback welcome.

## WIP

### Ephemeral on tagged objects ([@grafjo](https://github.com/grafjo))

- Discussion of general approach
- Inconsistencies can occur currently as there is no consensus mechanism implemented that ensures that Ephemeral at all VCPs selects the same objects as inputs. This is an accepted defect and will be documented in the README.

### Support for new MP-SPDZ version ([@grafjo](https://github.com/grafjo))

- CLI update pending, [@sbckr](https://github.com/sbckr) will have a look into it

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
    - Add GF2N support to Amphora in the future but not now.
    - Ephemeral will implement streaming for both GFp and GF2N.
    - Use e.g. `aes.mpc` (that does not require inputs) from MP-SPDZ to test ephemeral for now.

### Klyshko ([@strieflin](https://github.com/strieflin))

- Not pushed yet, due to compliance reasons
- Fake tuple generation implemented
- Simple threshold-based job scheduler available
- Next steps: tests (including E2E), compliance, documentation

