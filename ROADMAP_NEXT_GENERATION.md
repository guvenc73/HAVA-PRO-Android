# HAVA PRO — Next-generation roadmap

## Product principles
- Never promise 100% forecast accuracy. Show forecast horizon, source/model, update time and calibrated confidence only when supported by verification data.
- Keep observed conditions separate from model forecasts.
- Use graceful fallbacks when a provider lacks radar, pollen, alerts or extended-range data.
- Launch languages: Turkish, English, German and Spanish; structure strings for future localization.

## Planned experience
1. Today: current conditions, feels-like, hourly forecast, precipitation probability, sunrise/sunset and atmospheric details.
2. 30-day outlook: daily detail only where the provider supports it; clearly label days 16–30 as long-range trend/ensemble outlook rather than deterministic daily weather.
3. Radar: precipitation and cloud layers, timestamp, animation timeline, provider attribution and coverage disclosure.
4. Alerts: severe-weather alerts with source, affected area, validity period and notification preferences.
5. Air & health environment: AQI and pollutants; pollen/allergen data only where a reliable provider has coverage.
6. Wind & marine: gusts, direction, Beaufort scale, waves and sea temperature where supported.
7. Analysis: compare forecast models, historical observations and forecast verification.
8. Places: favorites, location search, trip destinations and location-aware alerts.
9. Android widgets and configurable notifications.
10. Settings: light, dark and system themes; units; language; refresh preferences; privacy and location controls.

## Data strategy
- Audit provider coverage, freshness, licensing, rate limits, cost and Android integration before selecting providers.
- Retain Open-Meteo as a possible forecast source, not as a claim of station-observed live conditions.
- Evaluate ECMWF/GFS model access, official national meteorological alerts, radar imagery providers, air-quality and pollen sources.
- Show source and observation/issue timestamp in the UI. Do not merge incompatible model outputs without labeling them.
- Use provider-backed 30-day outlook only if available; otherwise show a transparent long-range trend and explain uncertainty.

## Delivery phases
- Phase 1: app architecture, localization, theme settings, location correctness, data freshness/source labels and responsive UI.
- Phase 2: 30-day outlook with honest confidence presentation and model comparison.
- Phase 3: radar/precipitation animation and severe-weather alerts.
- Phase 4: air quality, pollen, wind/marine, astronomy and historical analysis.
- Phase 5: widgets, travel planning, accessibility, performance and regression testing.

## Acceptance criteria
- No fabricated values or unsupported coverage claims.
- Network errors and missing provider fields are handled without showing misleading zeroes.
- All user-facing strings are localized in the four launch languages.
- Theme selection persists and follows system mode when selected.
- Location is not silently hard-coded; permission denial has a clear fallback.
- APK build and install smoke test pass before calling a release successful.
