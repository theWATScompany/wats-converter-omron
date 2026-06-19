# Changelog — Omron Converters

## [1.0.0] — 2026-06-19

### Added
- `OmronConverters` / `DLCMConverter` — converts Omron DLCM tab-delimited test result files (`.txt`) to WATS UUT reports.
  Ported from legacy internal `OmronConverters`. Upgraded namespace to `Virinco.WATS.Converter.Omron`.
  Added default `ConverterParameters`, configurable `utcOffsetHours` parameter, and fixed `api.Submit` to v7 API.
