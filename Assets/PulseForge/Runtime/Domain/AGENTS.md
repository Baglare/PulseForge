# Project instructions: PulseForge: rhythm-domain

Inherit root AGENTS.md project rules. Relevant tests: `Assets/PulseForge/Tests/EditMode`. Paths are repository-relative.

## Critical rules

- `pure-rhythm-domain` (`Assets/PulseForge/Runtime/Domain/**`, error): Keep timing, judgement and session rules independent of Unity scene, input device, presentation and filesystem dependencies.
