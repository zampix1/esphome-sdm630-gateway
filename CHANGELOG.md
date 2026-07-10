# Changelog

## v0.2.0

- Fix Modbus glitch spikes on the energy counters: raise `send_wait_time`
  from 120 ms to 500 ms so slow meter responses are no longer matched to the
  next command (Modbus RTU responses carry no register address; a mismatched
  CRC-valid response was decoded into the energy sensors as absurd kWh
  values, inflating utility meters and long-term statistics).
- Add a plausibility filter to all 10 `total_increasing` energy sensors
  (total and per-phase import/export, plus reactive): rejects decreases and
  jumps above 1 kWh per poll, logs rejected readings as warnings, and
  re-syncs after 6 consecutive consistent rejections.

## v0.1.0

- Initial public ESPHome SDM630 gateway configuration.
- Add Home Assistant helper package and dashboard example.
- Add GitHub Actions ESPHome validation.
