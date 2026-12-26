# Project instructions: PulseForge

Görevle ilgili kaynaklardan başla, mevcut mimariyi ve kullanıcı değişikliklerini koru.
Yalnız hızlı, yerel ve hedefli doğrulama yap; çalıştırılmayan kontrolleri belirt.
Commit, push ve pull request işlemlerini uygun yerlerde kendi takdirinle yap; deployment ve uzak servis mutasyonu için sor.
İş bitince (PR birleşti ya da iptal edildi) açtığın worktree'yi ve dalı aynı oturumda temizle; birleşmiş dal GitHub'da da silinir.

## Avenox V3 kapsamı

Bu çalışma alanında `C:\AvenoxBrain\AGENTS.md` içindeki Avenox V3 hafıza protokolünü uygula. İlgili proje bilgisini seçici oku; önemli karar, doğrulanmış gelişme ve anlamlı iş sonucunu V3 note-read/note-edit veya note-create ve receipt yoluyla ek onay istemeden kaydet. Küçük işlemler için kayıt üretme; sırları kaydetme.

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

- Target changed pure logic with the relevant tests in `Assets/PulseForge/Tests/EditMode` or the Python analyzer tests. Unity Editor, PlayMode, build and custom-song acceptance need explicit user authorization.
- README and `docs/` describe historical milestones; current code and existing tests determine implemented capability.
- Do not hand-edit scene YAML or alter `ProjectSettings`/`Packages` as routine code work.
- Non-goals: multiplayer, accounts, online leaderboard, perfect universal music choreography.

## Critical rules

- `analysis-planner-separation` (`Assets/PulseForge/Runtime/**`, error): Preserve audio-analysis data, deterministic encounter planning and runtime/presentation ownership boundaries.
- `planner-reproducibility` (`Assets/PulseForge/Runtime/BeatMapGeneration/**`, error): Retain deterministic seed streams, beatmap validation and versioned fingerprints for cache-compatible planning.
- `pure-rhythm-domain` (`Assets/PulseForge/Runtime/Domain/**`, error): Keep timing, judgement and session rules independent of Unity scene, input device, presentation and filesystem dependencies.
- `save-cache-compatibility` (`Assets/PulseForge/Runtime/Unity/Persistence/**`, error): Preserve save normalization/backup recovery and distinguish cached beatmap artifacts from user settings and performance data.
- `unity-scene-tools` (`Assets/PulseForge/Editor/**`, error): Prefer repeatable duplicate-safe Undo-supported scene tools; do not silently save scenes or change project packages/settings.
