# Project instructions: PulseForge

Apply every matching rule below; nested guidance cannot relax root authority.
Inspect mapped files first and expand through actual dependencies.
Never commit or push source code unless the user explicitly requests it.

## Project map

- Audio analysis: `Assets/PulseForge/Runtime/AudioAnalysis`
- Encounter generation: `Assets/PulseForge/Runtime/BeatMapGeneration`
- Rhythm domain: `Assets/PulseForge/Runtime/Domain/Rhythm`
- Runtime audio import: `Assets/PulseForge/Runtime/Unity/Audio`, `tools/runtime_audio` (`docs/13-runtime-custom-song-import.md`)
- Input and DSP timing: `Assets/PulseForge/Runtime/Unity/Input`, `Assets/PulseForge/Runtime/Unity/Timing`
- Persistence and library: `Assets/PulseForge/Runtime/Unity/Persistence`
- Presentation and onboarding: `Assets/PulseForge/Runtime/Unity/UI`, `Prototype`, `Onboarding`
- Editor preview: `Assets/PulseForge/Editor` (`docs/08-forge-preview-milestone.md`)
- Legacy offline pipeline: `tools/audio_analyzer` (tests: `tools/audio_analyzer/tests`)

`RadialAudioAnalyzerV2` feeds `RadialEncounterPlanner`, validation and fingerprints. Legacy Python V1 and Radial V2 are distinct pipelines, not interchangeable outputs.

## Validation and sensitive areas

- Target pure changed logic and mapped EditMode or Python analyzer tests only when requested. Unity Editor/PlayMode/build and custom-song acceptance need explicit execution authorization.
- README and `docs/` describe historical milestones; current code and existing tests determine implemented capability.
- Preserve deterministic seeds/fingerprints, DSP timing and compatible saved settings/library/cache. Do not hand-edit scene YAML or alter ProjectSettings/Packages as routine code work.
- Non-goals: multiplayer, accounts, online leaderboard, perfect universal music choreography.

## Critical rules

- `analysis-planner-separation` (`Assets/PulseForge/Runtime/**`, error): Preserve audio-analysis data, deterministic encounter planning and runtime/presentation ownership boundaries.
- `planner-reproducibility` (`Assets/PulseForge/Runtime/BeatMapGeneration/**`, error): Retain deterministic seed streams, beatmap validation and versioned fingerprints for cache-compatible planning.
- `pure-rhythm-domain` (`Assets/PulseForge/Runtime/Domain/**`, error): Keep timing, judgement and session rules independent of Unity scene, input device, presentation and filesystem dependencies.
- `save-cache-compatibility` (`Assets/PulseForge/Runtime/Unity/Persistence/**`, error): Preserve save normalization/backup recovery and distinguish cached beatmap artifacts from user settings and performance data.
- `unity-scene-tools` (`Assets/PulseForge/Editor/**`, error): Prefer repeatable duplicate-safe Undo-supported scene tools; do not silently save scenes or change project packages/settings.
