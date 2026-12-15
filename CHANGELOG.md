# Changelog

## 0.1.2 - 2026-12-02

- Fix (blender-previs): the live `seedance-2.0` schema has no `seed` field and rejects unknown fields. 0.1.1 accepted `seedance.seed` in shot specs and sent it as `input.seed`, so those renders were rejected (3 of the 4 bundled examples carried a seed). Shot specs with `seedance.seed` now fail validation with a clear message, the request builder never emits `seed`, the request checker refuses `seed` / `nsfw_checker`, and the examples and shot-spec schema no longer include it.
