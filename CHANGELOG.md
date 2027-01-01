# Changelog

All notable changes to the CoolMS sounds are listed here. Versions follow [semantic versioning](https://semver.org/).
Each sound's own `sound` and `build` numbers are in `sounds.json`.

## 0.1.0-alpha.1

The first version: six original sounds, one per kind, each at sound 1, build 1.

- `ring`, `message`, `visitor`, `task`, `mail` and `bell`, made by `tools/synth.py`.
- Encoded for browsers (Opus, AAC), Android (Vorbis) and iOS (IMA4 in CAF, each under 30 seconds).
- `SOURCES.md` names where each sound comes from, its licence, and every file made of it.
- `tools/check.py` checks the manifest, the sources, the built files, `SOURCES.md` and the `sound` and `build` rules.
