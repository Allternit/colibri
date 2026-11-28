# Upstream

This is Allternit's fork of https://github.com/JustVugg/colibri.

- **Pinned:** tag v2.2.0 (commit a43acf08831fcb0e536034aa37f35abdda4a522a). Allternit builds use this pin only.
- **Check upstream by hand** (no scheduled sync): `gh api repos/JustVugg/colibri/releases/latest --jq .tag_name` and `gh api repos/JustVugg/colibri/compare/<pin>...HEAD --jq .ahead_by`.
- **Move the pin:** test the new commit in the matching plan step, then update this file and the build script in the same PR.
- Plan: AllternitOS PLAN-colibri-unkernel.md (11-27).
