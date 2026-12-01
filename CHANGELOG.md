# Changelog

All notable changes to this project will be documented in this file.

## v0.0.41 (2026-12-01)

### Fixes

- **fix: cover commands were rejected by the controller.** `set_cover_command()`
  sent the generic four-field form `COVER_OPEN,PUSH,0,0` to
  `/setFunctionManually`, but the cover functions are action-less on the wire:
  the controller only accepts the bare function name
  (`GET /setFunctionManually?COVER_OPEN`, docs/HA_ADDON_REFERENCE.md "Cover
  Control"). The real firmware answered the parameterised form with
  `ERROR ... I DON'T KNOW THIS OUTPUT WRONG SPELLING OR NOT SUPPORTED`
  (reported against firmware 1.2.5), which the Home Assistant integration
  surfaced as "Cover command 'OPEN'/'CLOSE' may have failed". The `COVER_*`
  keys now carry bare-key `api_template` entries in `DEVICE_PARAMETERS`, so
  both `set_cover_command()` and a direct `set_switch_state("COVER_OPEN", ...)`
  emit the documented form. The mock server now enforces the same grammar —
  bare `COVER_*` accepted, the parameterised form rejected with the firmware's
  error text — so the divergence cannot return silently.

## v0.0.40 (2026-10-02)

### Fixes

- **fix: `getReadings?ALL` alone no longer returns the computed fields on every
  firmware state.** After a controller restart/timeout the firmware omits the
  feature-flag-gated groups — daily dosing totals (`DOS_*_DAILY_DOSING_AMOUNT_ML`,
  `DOS_*_TOTAL_CAN_AMOUNT_ML`, `DOS_*_REMAINING_RANGE`), runtime strings,
  priority-state composites (`PUMPSTATE` & co.), backwash counters and `SYSTEM_*`
  diagnostics — from a plain `ALL` response, which left the matching Home
  Assistant sensors at `unknown` (reported by a user on poolsteuerung.de, verified
  against the `getReadings.js` query language). `get_readings()` and
  `get_hardware_profile()` now request `ALL,DOSAGE,RUNTIMES,PUMPPRIOSTATE,BACKWASH,SYSTEM`
  (`QUERY_FULL_REFRESH`). Verified against a live controller on firmware 1.2.5:
  the mixed query returns exactly the same 419-key payload as plain `ALL`, so
  nothing changes where plain `ALL` already worked. The mock server now treats
  `ALL` plus tokens as "no filtering", matching the firmware.

## v0.0.39 (2026-09-08)

Findings of a full read-only audit of 0.0.38, fixed. The first two are the
reason this release exists: both could act on the pool without anyone asking.

### Safety

- **fix: a command that timed out could be sent twice.** Retryability was
  decided by HTTP method, but the controller applies almost every state change
  through `GET`. A `setFunctionManually` request that timed out *after* the
  controller applied it was repeated up to `max_retries` times. For the `PUSH`
  actions - the digital-rule trigger and the cover commands - that undid the
  change or moved the cover a second time; `initUpdate` and `setOutputTestmode`
  are not idempotent either. Command endpoints are now listed in
  `NON_RETRYABLE_ENDPOINTS` and sent exactly once, whatever their method, and
  every command method also passes `retryable=False` explicitly. Reads keep
  their retries.
- **fix: the rate limiter was bypassed exactly when it was needed.** When the
  10-second wait for a token expired, the request was logged, delayed by one
  second and then **sent without a token**. Under sustained load every caller
  that waited out the timeout hit the controller at once. The request now fails
  with `VioletPoolAPIError`, and the timeout is the named constant
  `API_RATE_LIMIT_WAIT_TIMEOUT`.

### Fixes

- **fix: typed readings accessors raised `TypeError` on list values.** The
  firmware types `DOS_*_STATE` as "LIST, STRING", so `VioletReadings({"DMX_SCENE1": []}).dmx_scenes`
  crashed the consumer instead of returning `None`. All four state parsers now
  go through one total helper that also accepts `"1.0"` and composite
  `"4|SOMETHING"` values.
- **fix: an HTML login or captive-portal page opened the circuit breaker.** A
  200 response with HTML is a deterministic answer, not a transient failure;
  counting it hid the payload error that explains the problem behind "circuit
  breaker is open". `VioletPayloadError` is now ignored by the breaker.
- **fix: `set_config()` wrote to keys the caller never named.** Invalid
  characters were stripped, so `DOSAGE_ph.minus` silently became the real,
  different setting `DOSAGE_phminus`. `InputSanitizer.validate_api_parameter()`
  and `validate_device_key()` now validate and return the input unchanged,
  raising on anything invalid. `validate_device_key()` also stops upper-casing:
  controller keys are case-sensitive (`pH_value`), so rewriting them was a bug
  of its own.
- **fix: `set_config()` sent `"None"` and `"1 2"` to the controller.** `None`,
  lists and dicts were coerced with `str()`; non-finite floats became `0.0`.
  All of them now raise instead of writing a wrong value.
- **fix: `sanitize_numeric("1,5")` returned `15.0`.** A single comma is read as
  a decimal separator before the digit-extraction fallback runs. Values with a
  unit (`"12.5 mL"`) still yield their number.
- **fix: `set_target_value()` posted the unvalidated original value**, so
  `" 28.5 "` reached the controller as a string. The validated number is sent.
- **fix: `get_log()` returned `[]` instead of `False` for `has_more`** on an
  empty body, and left a trailing `\r` on every line of a CRLF response.
- **fix: `manual_dosing()` raised a bare `TypeError`** for a non-numeric
  duration, because the comparison ran before validation.
- **fix: `validate_duration(True)` was accepted as a one-second run.** `bool`
  is rejected explicitly.
- **fix: `parse_uptime_string()` returned zero** if the firmware ever appended
  seconds; it now shares the runtime parser. `parse_epoch_seconds()` treats
  negative values as unset rather than converting them to dates in 1969.
- **fix: `_command_result()` returned a `dict` body unchanged**, without the
  `success` key every caller reads.

### Security / Hardening

- **fix: credentials in a host string reached the exception message.**
  `host="http://admin:s3cret@192.168.1.5"` produced
  `Invalid hostname format: admin:s3cret@192.168.1.5`, which lands in Home
  Assistant config-flow errors and log files. The message no longer echoes the
  input.
- **fix: the body of a 4xx response was copied into the exception unbounded.**
  A 5 KB HTML error page produced a 5 KB log line; it is collapsed and cut at
  200 characters.
- **fix: disabling certificate verification performed a blocking disk read.**
  `ssl.create_default_context()` loaded the system CA store only to set
  `CERT_NONE`; aiohttp is handed `ssl=False` instead. This ran inside the Home
  Assistant event loop.

### Behaviour

- Hostnames may contain underscores (`violet_pool.local`); mDNS and
  router-assigned names use them and were rejected outright.
- Request priorities now match what `const_api.py` documents: state changes and
  `setOutputTestmode` are `CRITICAL`, `set_config()` is `HIGH`, and
  `getHistory`, `getLog` and `getUpdateHistory` are `LOW`. A pump-off command
  no longer queues behind sensor polling.
- A separate connect timeout (5 s, capped by the total) keeps a controller that
  accepts the connection but never answers from consuming the whole budget.
- `_trigger_dosing()` accepts a `source` argument for the firmware's `from`
  form field, which selects the chemical on channels shared by more than one
  agent. H2O2 manual dosing stays unsupported until the mapping is confirmed
  against firmware.

### API surface

- Symbols earlier changelogs promised as public are now actually exported:
  `validate_duration`, `RS485_PUMP_NAMES`, `RS485_PUMP_MODES`,
  `DEVICE_STATE_MAPPING`, `SWITCH_FUNCTIONS`, `DOSING_FUNCTIONS`,
  `DOSING_OUTPUT_INDEX`, `DOSING_CONFIG_PREFIX`, `DOSING_CANISTER_ID`,
  `OMNI_POSITIONS`, `SYSTEM_SERVICES`, `LOG_TYPES`, `SPECIFIC_READING_GROUPS`,
  `NON_RETRYABLE_ENDPOINTS`, `TARGET_PH`, `TARGET_ORP`, `TARGET_MIN_CHLORINE`,
  `API_PRIORITY_*`, `CircuitBreakerState`, `get_device_state_info` and
  `get_device_mode_from_state`.
- `SWITCH_FUNCTIONS` labels are English: "Extension 1.1", "DMX scene 1",
  "Switching rule 1". Consumers that displayed them see a changed string.
- The `aiohttp` upper bound (`<3.15`) is removed. Home Assistant follows
  aiohttp closely, and the cap would have made `pip` refuse this package inside
  Home Assistant the day core moved past it.

### Internals

- The rate limiter's `request_history`, `_last_known_tokens` and
  `history_cleanup_interval` were written and never read; they are gone.
  `get_stats()["current_tokens"]` is computed for now instead of reporting a
  stale value that looked like an exhausted limiter after an idle period.
- The circuit breaker logged the failure *threshold* where it meant the failure
  *count*, and `get_stats()` carried an unreachable "lock held" branch.
- `VioletReadings.raw` builds its proxy once instead of per access.

### Documentation

- The German docstrings and log messages in `utils_sanitizer.py` and
  `utils_rate_limiter.py` that 0.0.38 claimed to have translated are translated
  now, and the language-policy word list is extended so it would have caught
  them. `parse_error_notification()` no longer emits
  `"Unbekannter Fehlercode"`.
- `SECURITY.md` no longer lists only `>= 1.0` as supported, which excluded
  every published version. Undated changelog sections have dates.

### Tests

- Eight regression tests: switch commands, rule triggers and `initUpdate` are
  sent once while reads still retry; a limiter timeout sends nothing; an HTML
  page does not open the breaker; the hostname error hides credentials;
  underscores are accepted. 250 -> 260 tests.

## v0.0.38 (2026-09-06)

### Fixes
- **fix: two exception messages reached callers in German** — `sanitize_device_key()` raised `"Device-Key darf nicht leer sein"` and `sanitize_api_parameter()` raised `"API-Parameter darf nicht leer sein"`. A consumer passing an empty key got a German error out of a package published on PyPI. Both are now English (`"Device key must not be empty"`, `"API parameter must not be empty"`). Anything matching on the message text — nothing in this repository did — needs updating.

### Documentation
- **English is binding for everything written into this repository.** `AGENTS.md` now states the rule as a table: changelog, commit messages, branch names, pull request titles and bodies, code comments, docstrings, file headers, library log and exception text, the top-level documents, the English `docs/*.md` and test names. The German header comment of all 12 modules and the German comments, docstrings and log messages of `utils_sanitizer.py` and `utils_rate_limiter.py` are translated.
- **Two exceptions, kept deliberately and now stated with the reason:** the controller's own strings — `ERROR_CODES` in `const_api.py` and the German payloads `tests/mock_server.py` replays — are data, not prose, and translating them would break the match with what the device actually reports; and `docs/de/*.md`, the German half of the bilingual documentation.

### Tests
- **fix: the language-policy test failed the release job.** It exempted the controller's German strings by file path, but `python -m build` copies the package into `build/lib/`, and the release builds the wheel before running the checks — so the scan hit a duplicate `const_api.py` that no exemption covered. Exemptions are matched by file name now, generated directories (`build`, `dist`, `.tox`, `.venv`, `*.egg-info`, `__pycache__`) are skipped, and a test asserts that a built copy is never scanned.
- `tests/test_language_policy.py`: every Python file outside the two exempt ones is scanned for German function words, the changelog is scanned as well, and the controller's error strings are asserted to still be German — the exemption is the point, so a well-meant cleanup of the error table fails the suite too. 221 → 249 tests.

## v0.0.37

Released 2026-08-14 without a changelog section; recorded here so the file does
not skip a published version. See
[#47](https://github.com/Xerolux/violet-poolController-api/pull/47).

### Fixes
- dosing setpoint validation gaps
- rate limiter bypassed on retries
- decimal parsing

## v0.0.36 (2026-08-02)

### Security / Hardening
- **fix: user input in `get_calibration_history()` was not URL-encoded** — the `sensor` argument was concatenated raw into the request URL. A value containing spaces, `#`, `&`, or other reserved characters produced a malformed URL or injected an extra query parameter (`sensor="pH&x=1"` → `?pH&x=1`). The value is now percent-encoded with `urllib.parse.quote(safe="")`, consistent with the encoding already applied in `set_switch_state()`.
- **fix: `get_log()` no longer accepts arbitrary `log_type` values** — the `log_type` argument is now validated against the documented set (`actions`, `switching`, `onewire`) and raises `VioletPoolAPIError` for anything else, preventing untrusted values from reaching the request URL.
- **fix: `restore_calibration()` now sanitizes `sensor` and `timestamp`** — previously these caller-provided strings were placed into the POST form data without length bounds or character filtering, unlike every key in `set_config()`. Both are now run through `InputSanitizer.sanitize_string()`.

### Fixes
- **fix: integer config values were coerced to float on the wire** — `_sanitize_config_payload()` routed every `int`/`float` through `InputSanitizer.sanitize_numeric()`, which always returns a `float`. An integer flag like `1` was therefore form-encoded as `1.0`, and `{"DOS_*_use": 1}` (used by `set_dosage_enabled()`) sent `1.0`/`0.0`. Integer and boolean values are now preserved as integers (`bool` → `0`/`1`).
- **fix: `set_config()` was the only state-changing POST that retried on 5xx** — all other POSTs (`triggerManualDosing`, `setDosingParameters`, …) are non-retryable by default, and `test_manual_dosing_post_is_not_retried` codifies that contract. `set_config()` silently opted into `retryable=True`, so a transient 5xx after the controller had already applied the payload would re-send it. The override is removed; `set_config` is now non-retryable like the rest.
- **fix: mock server `set_omni_position` handler was never wired** — `handle_set_omni_position` was defined but `create_app()` never routed `/setFunctionManually` OMNI queries to it, so every `OMNI,OMNI_DC<N>` request fell through to the generic handler. This returned `OK\nOMNI\n...` (instead of the documented `OK\nOMNITRONIC\n...`) and never updated `omni_position` in `/mock/state`. The OMNI case is now dispatched from `handle_set_function_manually`, and the smoke test covers it end-to-end.

### Cleanup
- **refactor: remove duplicate `InputSanitizer.validate_duration` / `validate_speed`** — these static methods collided by name with the raising validators in `_api_model` but silently clamped values instead, and were unused. Removed to avoid the foot-gun; the canonical `validate_duration` is the one re-exported from the package root.
- **refactor: correct `duration` / `last_value` type hints** — annotated as `float | None` even though `validate_duration()` rejects non-whole numbers and `_build_manual_command()` truncates `last_value` via `int()`. Now typed as `int | None` to match actual behaviour.
- **style: fix mojibake** (`ÔåÆ` → `→`) in docstrings/comments and drop redundant `except (Exception):` parentheses.

### Installation
```bash
pip install violet-poolController-api==0.0.36
```

---

## v0.0.35 (2026-07-26)

### Fixes
- **fix: `get_output_runtimes()` returned empty dict** — the method called `_request()` without `expect_json=True`, so the controller's JSON body was returned as a raw `str`. The `isinstance(resp, dict)` check therefore always failed, logging `Unexpected non-dict response for get_output_runtimes: str` and discarding all runtime/timestamp data (PUMP, SOLAR, HEATER, CPU_UPTIME, etc.). Switched to `_request_json_dict()` (same path used by `get_readings()`), which parses the JSON and enforces a dict response. Non-JSON or non-dict responses now raise `VioletPoolAPIError` instead of being silently swallowed.

### Installation
```bash
pip install violet-poolController-api==0.0.35
```

---

## v0.0.34

### Fixes
- **fix: widen aiohttp upper bound from `<3.14` to `<3.15`** — Home Assistant 2026.5.0 ships with aiohttp 3.14.1, which was excluded by the previous constraint `>=3.11.0,<3.14`. This caused pip to fail resolving `violet-poolController-api>=0.0.33` at HA startup. The new constraint `>=3.11.0,<3.15` allows aiohttp 3.14.x while remaining compatible with existing installations.

### Installation
```bash
pip install violet-poolController-api==0.0.34
```

---

## v0.0.31

### Fixes
- **fix: DIRULE template substitution bug** — `DEVICE_PARAMETERS["DIRULE_*"]["api_template"]` used `f"DIRULE_{{rule_num}},..."` with doubled braces, producing a literal `{rule_num}` in the URL payload and crashing `format_map()` with `KeyError: rule_num`. Fixed to match the EXT-bank template pattern (`f"DIRULE_{rule_num},{{action}},0,0"`).
- **fix: error code 0005 text + severity** — the entry claimed *"Wartungsarbeiten am Cloud-Server"* (INFO); the controller actually uses code 0005 as a generic system-status notification. Re-classified as REMINDER with message *"Systemnachricht"*.

### Additions
- **feat: `ERROR_SEVERITY_REMINDER`** — the controller exposes four notification categories, not three. Added the missing `REMINDER` constant and applied it to the user-actionable codes (0003 birthday, 0005 system status, 0010/0011/0012 update-available, 0180/0181/0182 calibration reminders). `VioletPoolAPI.parse_error_notification()` now also returns an `is_reminder` flag alongside `is_alarm`/`is_warning`/`is_info`.
- **feat: missing controller error codes** — added the OmniTronic multi-port valve fault codes (0045/0046/0047/0049), electrolysis flow switch (0135), H2O2 dosing warnings (0142-0145), flocculant max daily amount (0172), and duplicate-coded relay extension (0210). Source: `notifications/codelist_*.csv` (fw 1.0.9 snapshot).
- **feat: `reset_blocking()` API method + HA service** — wraps `GET /resetBlocking`. Clears `BLOCKED_BY_ESC` and similar fault states so dosing resumes after the underlying issue is fixed (e.g. canister refilled). Equivalent to the "Reset" button on the controller's web UI.
- **feat: `set_can_amount()` API method + HA service** — wraps `POST /setCanAmount` with the correct `cid` mapping per channel. Use after refilling a chemical canister so the remaining-range calculation stays accurate. `reset=True` also clears the daily-dosing counter.
- **feat: `set_system_service()` / `get_system_services()` API methods + HA services** — toggle and query controller-side system services (FTP, Samba, SSH, AirPlay/Shairport, HomeKit bridge, Alexa, cloud tunnel, support tunnel). Wraps the 16 `/enable*` / `/disable*` endpoints plus `GET /getServiceStates`.
- **feat: `DOSSTOP` support in `http_control.trigger_manual_dosing()`** — the HA-side wrapper previously hardcoded `action=DOSSTART`. New `action` parameter accepts `DOSSTART` (default) or `DOSSTOP` so a running manual dosing run can be cancelled without bypassing the wrapper.
- **feat: OmniTronic direct valve control** — new `set_omni_position(position)` API method wraps `setFunctionManually?OMNI,OMNI_DC<N>` (positions 0-5). Position 0 = Filtration / return-to-AUTO, 1-5 = other physical ports. New HA service `set_omni_position`. Source: `includes/setFunctionManually.js` `manualOmniSwitching` (fw 1.0.9).
- **feat: RS485 variable-speed pump control** — three new API methods: `get_rs485_pump_data(pump_name)` returns the pump's live data + register config; `set_rs485_live(pump_name, slave_id, mode, level)` sends live control (mode = rpm/pwr/hz, clamped to the pump's validmin/validmax on the controller); `end_rs485_live()` releases the bus. Constants `RS485_PUMP_NAMES` (BADU_ECO_DRIVE_II, BADU_ECO_FLEX, BADU_PRIME_NEO_VS) and `RS485_PUMP_MODES` exported.
- **feat: `get_live_trace()` API method + HA service `get_live_trace_snapshot`** — wraps `GET /getLiveTrace`, parses the 3-line CSV (header/units/values, German decimal commas) into a flat dict. Useful for ad-hoc troubleshooting; the controller does not document this endpoint as stable, so prefer `get_readings()` for production polling.
- **feat: analog + temperature switching-rule sensors** — added 16 new diagnostic sensors (ANALOGRULE_1..8 + TEMPRULE_1..8) exposing the 0/1 active flags from `shm/ANALOGRULE_STATE.states` and `shm/TEMPRULE_STATE.states`.
- **feat: extra diagnostic sensors** — added 11 sensors that were previously dropped: `last_error_id`, `DOS_2_CURRENT_POLARITY`, `DOS_*_REMAINING_RANGE` (5 channels), `BACKWASH_OMNI_STATE`, `BACKWASH_OMNI_MOVING`, `BACKWASH_LAST_AUTO_RUN`, `BACKWASH_LAST_MANUAL_RUN`.
- **feat: shared `DOSING_STATE_DESCRIPTIONS` map** — centralised the previously-duplicated `_DETAIL_DESCRIPTIONS` dict (was 13 entries in two places). The new dict in `const.py` covers 40+ firmware state strings including OmniTronic faults (BLOCKED_BY_OMNI, BLOCKED_BY_Z1Z2), polarity reversal, missing module, max-amount limits, etc.
- **docs: `SPECIFIC_READING_GROUPS` semantics** — the `/getReadings` query tokens `DOSAGE`, `RUNTIMES`, `PUMPPRIOSTATE`, `BACKWASH`, `SYSTEM` are not regex filters but **feature flags**: omitting them silently drops the corresponding computed fields from the response even when `ALL` is present. Behaviour now documented at the constant definition and in `get_specific_readings()`.

---

## v0.0.30

(internal release — superseded by v0.0.31 before publishing)

## v0.0.29

(internal release — see `git log v0.0.28..v0.0.29` for details)

## v0.0.28

(internal release — see `git log v0.0.27..v0.0.28` for details)

---

## v0.0.27

### Fixes
- **fix: `manual_dosing(type, 0)` stops instead of sending a zero-second `DOSSTART`** — `/triggerManualDosing` requires an explicit runtime; `duration <= 0` now routes to `DOSSTOP` as documented
- **fix: broken lint/typing configuration** ÔÇö `tool.ruff.target-version` and `tool.mypy.python_version` contained the package version (`0.0.26`) instead of a Python version, which made `ruff` (and the `tox -e lint` CI job) fail to parse `pyproject.toml`
- **fix: PVSURPLUS made spec-conform** ÔÇö manual section 26.3 only documents `ON`/`OFF` for PVSURPLUS (no `AUTO`; getReadings reports only states 0/1/2). `set_switch_state("PVSURPLUS", "AUTO")` now sends `OFF` (with a warning) instead of the undocumented `PVSURPLUS,AUTO`, other unsupported actions raise `VioletPoolAPIError`; `set_pv_surplus()` clamps `pump_speed` to the documented 1ÔÇô3 range
- **fix: 4xx responses fail fast and bypass the circuit breaker** ÔÇö deterministic client errors (401/404, except 429) are no longer retried with backoff and no longer count as circuit breaker failures, so a misconfiguration (e.g. wrong credentials) keeps reporting the actual HTTP error instead of opening the breaker
- **fix: dosing action `AUTO` no longer starts a dosing run** ÔÇö `_trigger_dosing()` mapped every action except `OFF`/`STOP` to `DOSSTART`, so `set_switch_state("DOS_6_FLOC", "AUTO")` would have *started* a chemical dosing run. Per PoolDigital (support forum, thread 2227): `setFunctionManually` does not work for `DOS_*` outputs at all ÔÇö starting **and** stopping must go through `POST /triggerManualDosing`, and stopping returns the channel to automatic mode. `AUTO` now maps to `DOSSTOP`, unknown dosing actions raise `VioletPoolAPIError` instead of defaulting to `DOSSTART`
- **fix: `_command_result()` evaluates line 1 (`OK`/`ERROR`) per manual section 26.2** ÔÇö info texts that merely contain the word "error" no longer flip `success` to `False`
- **fix: `tests/test_mock_server.py` now starts the mock server via a pytest fixture** ÔÇö `pytest tests/` passes standalone again

### Improvements
- **feat: state display texts are language-configurable** ÔÇö `VioletState.display_mode` was hardwired to German; the default stays `"de"` for backwards compatibility, but the language can now be set per instance (`VioletState(..., language="en")`), per call (`display_mode_for("en")`), or globally (`set_state_translation_language("en")`). `STATE_TRANSLATIONS`, `get_state_translation_language` and `set_state_translation_language` are exported from the package root

---

## v0.0.25

### Improvements
- **fix: restore public API constants** ÔÇö `ACTION_*`, `COVER_FUNCTIONS`, and `COVER_STATE_MAP` symbols are now part of the stable public API contract and cannot be removed without a major version bump
- **chore: properly export all public constants** from `__init__.py` so they are accessible via `import *` patterns used by the Home Assistant integration

### Installation
```bash
pip install violet-poolController-api==0.0.25
```

---

## v0.0.18

### Improvements
- **feat: complete error code reference from manual section 27.2** ÔÇö all ~80 controller error codes (0000-0209) with exact German descriptions and severity levels (ALARM/WARNING/INFO)
- **feat: add `parse_error_notification()` and `parse_multiple_errors()` helpers** for decoding controller error notifications into structured dicts suitable for Home Assistant sensor entities
- **feat: improved `_command_result()` response parsing** ÔÇö multi-line controller responses now return structured `output` and `message` fields (line 1=OK/ERROR, line 2=output, line 3+=info)
- **fix: PVSURPLUS command verified correct** ÔÇö speed parameter goes in WERT_1 (position 3) per manual section 26.3
- **chore: export `ERROR_CODES`, `ERROR_SEVERITY_*` from `__init__.py`**
- **test: add 19 new tests** covering error code parsing, multi-line response parsing, PV surplus with speed (68 total)

### Manual verification (section 26.2)
All `/setFunctionManually` commands verified against manual v1.1.9:
- `PUMP,{action},{duration},{speed}` (26.2.1)
- `EXT{1|2}_{1-8},{action},{duration},0` (26.2.2)
- `LIGHT,{action},0,0` / `DMX_SCENE{1-12},{action},0,0` / `ALLON/ALLOFF/ALLAUTO` (26.2.3)
- `DIRULE_{1-7},PUSH/LOCK/UNLOCK,0,0` (26.2.4)
- `PVSURPLUS,ON/OFF,{speed},0` (26.3)

### Installation
```bash
pip install violet-poolController-api==0.0.18
```

---

## v0.0.17

### Improvements
- **feat: add `get_hardware_profile()`** for detecting connected hardware modules (base, dosing, ext1, ext2)
- **feat: filter orphan EXT* keys** from getReadings when module not physically connected
- **feat: add i18n language selector** with flag icons (EN/DE) to all documentation pages
- **feat: add German translations** for all documentation in `docs/de/`
- **feat: add Wiki sidebar** (`_Sidebar.md`) with language selection
- **docs: fix pyproject.toml `target-version`** (was package version instead of Python version)
- **chore: extend CI to Python 3.13** (now tests 3.12, 3.13, 3.14)
- **chore: add mypy config** for type checking
- **chore: add `__init__.py` public API exports** (`from violet_poolcontroller_api import VioletPoolAPI`)
- **chore: sync `setup.py` version and deps** with `pyproject.toml`
- **chore: make `circuit_breaker.reset()` async** for thread safety
- **chore: expand `.gitignore`** (pytest, ruff, mypy caches)
- **chore: add pyproject classifiers** for Python 3.12/3.13/3.14, AsyncIO framework, keywords
- **test: add 29 new tests** covering all previously untested public methods (49 total)

### Installation
```bash
pip install violet-poolController-api==0.0.17
```

---

## v0.0.16

### Improvements
- Update deps, fix read/write reliability

### Installation
```bash
pip install violet-poolController-api==0.0.16
```

---

## v0.0.15

### Improvements
- Version bump to 0.0.15

### Installation
```bash
pip install violet-poolController-api==0.0.15
```

---

## v0.0.14

### Bugfixes
- Fix EXT module alive detection when alive_count is zero, bump version

### Installation
```bash
pip install violet-poolController-api==0.0.14
```

---

## v0.0.13

### Bugfixes
- Update to version 0.0.13.

### Installation
```bash
pip install violet-poolController-api==0.0.13
```

---

## v0.0.12

### Bugfixes
- **fix: hardware profile detection no longer reports phantom EXT2 modules.** The controller always returns relay keys (`EXT1_*`, `EXT2_*`) with a default value of `0`, even when the physical module is absent. The old detection checked whether the key existed and was not `"N/A"`, which caused false positives. The new implementation uses the controller's alive counters (`SYSTEM_ext1module_alive_count`, `SYSTEM_ext2module_alive_count`) and falls back to checking for non-zero `_LAST_ON` timestamps on older firmware versions.

### Installation
```bash
pip install violet-poolController-api==0.0.12
```

---

## v0.0.11

### Bugfixes
- fix: clean up import order (PEP 8), deduplicate hardware detection into `_build_hardware_profile()`, export `VioletPoolAPI` and `VioletPoolAPIError` from `__init__.py`
- fix: rate limiter now records blocked requests in history so `get_stats()` correctly reports `recent_blocked_1min` (was always 0)
- fix: make `CircuitBreaker.reset()` async and acquire the internal lock before mutating state
- fix: introduce `DMX_SCENE_COUNT = 12` constant in `const_api.py` and replace hardcoded `range(1, 13)` in `set_all_dmx_scenes()`
- fix: cap duration in `set_output_test_mode()` to 86 400 s (24 h) to prevent controller firmware overflow on unconstrained input
- fix: restore `setup.py` which is required by the release workflow for version bumping

### Installation
```bash
pip install violet-poolController-api==0.0.11
```

---

## v0.0.10

### Features
- feat: add hardware profile detection via `get_hardware_profile`
  Automatically detect the base module, dosing module, and relay extensions based on `get_readings()`.

### Bugfixes
- fix(github): set git config globally for wiki sync workflow

### Installation
```bash
pip install violet-poolController-api==0.0.10
```

---

## v0.0.9

### Commits since v0.0.8

- 4049429 Update release.yml
- 446910d chore: bump version to 0.0.9
- 9a48bbf pypi-environment
- 73746c2 fix(github): Add environment claim to trusted PyPI publishing workflow
- d11b9c8 chore: bump version to 0.0.9
- 628364e fix-auto-detect-dosing-standalone
- d53a9e0 Merge branch 'main' into fix-auto-detect-dosing-standalone-6258129374762791943
- 761ae52 fix: resolve PyPI publishing OIDC permission issue
- 2a18c66 chore: bump version to 0.0.9
- ff0ea5c fix-auto-detect-dosing-standalone
- 9876c99 feat: create v0.0.9 release and publish to PyPI
- be299ad fix-auto-detect-dosing-standalone
- ac90bfb feat: auto-detect standalone dosing setup from getReadings response
- 7f8e42f optimize-api
- 5ae51ea refactor: optimize api components

### Installation
```bash
pip install violet-poolController-api==0.0.9
```

---

## v0.0.8

### Commits since v0.0.6

- ad432c1 fix-pages-and-release-
- 8c7c358 fix: add missing os import in release workflow
- 46c43ff fix-pages-and-release
- b457b5b fix: Update GitHub Pages action versions to correct stable versions
- fae65eb /jules-fix-pages-and-release
- 0a3708b chore: fix github pages node warnings and tag release v0.0.7
- 984f174 0.0.7-standalone-readings
- 5fabda6 docs: update readme, wiki and changelog for v0.0.7

- Add RELEASE_NOTES_v0.0.7.md with changelog and explanations.
- Update README.md to explain transparent Standalone payload parsing.
- Add Standalone description to docs/Fetching-Data.md.
- 6193cea feat: add standalone getReadings parser and bump version to 0.0.7

- Add support for flattening standalone `getReadings` list payload.
- Bump package version to 0.0.7 in pyproject.toml and setup.py.
- Fix Node 20 deprecation warnings in GH Actions.
- e8577ff feat: add standalone getReadings parser and bump version to 0.0.7

- Add support for flattening standalone `getReadings` list payload.
- Bump package version to 0.0.7 in pyproject.toml and setup.py.
- Fix Node 20 deprecation warnings in GH Actions.
- 38e245c Add files via upload

### Installation
```bash
pip install violet-poolController-api==0.0.8
```

---

## v0.0.7

### Features
* **Seamless Standalone Firmware Support:** The `getReadings` API responses now automatically parse and flatten the newer, list-based JSON payloads provided by the Violet Standalone controller format. This change is fully backwards-compatible, allowing downstream applications (like Home Assistant) to handle both Base Module and Standalone outputs identically without additional configuration.

### Fixes & Chores
* **GitHub Actions:** Resolved Node 20 deprecation warnings by forcing actions to run on Node 24 (`FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: true`).
* Bumped project version to `0.0.7` across `pyproject.toml` and `setup.py`.

### Installation
```bash
pip install violet-poolController-api==0.0.7
```

---

## v0.0.6 - Standalone Dosing

### Feature

* Added standalone dosing mode via the new `dosing_standalone` API initialization parameter.
* In standalone mode, `DOS_*` operations remain available while base-module-dependent functions (for example pump/light/backwash) are blocked.

### Reliability

* Blocked operations now return explicit, user-facing error messages instead of failing implicitly.

### Tests and Documentation

* Added standalone-focused tests for manual dosing behavior and blocked base-module actions.
* Updated `README.md` and related docs to describe standalone initialization and behavior.

Installation:
```bash
pip install violet-poolController-api==0.0.6
```

---

## v0.0.5 - Bugfix Release

### Bug Fixes

* **Circuit Breaker stale timestamp**: `last_failure_time` used a cached timestamp from before the function call instead of `time.monotonic()` at the actual failure moment. This caused the circuit breaker to transition to HALF_OPEN too early.
* **4xx errors counted as circuit breaker failures**: HTTP 4xx client errors (400, 404, etc.) incorrectly triggered `VioletPoolAPIError`, which incremented the circuit breaker failure counter. They now raise `ClientResponseError` instead, leaving the circuit breaker unaffected.
* **Dead code removed**: Unreachable fallback exception in `_request()` replaced with a clearer message.
* **Missing `DEVICE_PARAMETERS` for ECO and REFILL**: `ECO` and `REFILL` were defined in `SWITCH_FUNCTIONS` but had no corresponding `DEVICE_PARAMETERS` entry, causing `set_switch_state()` to fall back to a generic template.

### Improvements

* CI matrix now tests Python 3.12 and 3.14 via tox.
* Connect timeout calculation corrected.
* Removed unnecessary async methods.

Installation:
```bash
pip install violet-poolController-api==0.0.5
```

---

­ƒÜÇ Initial Release of the Violet Pool Controller API

This is the first official release of the asynchronous Python client for the VIOLET Pool Controller by PoolDigital.

Features included in this release:

* Fully asynchronous operations using aiohttp.
* Built-in Circuit Breaker and Rate Limiter to protect the controller.
* Strict payload input sanitization.
* Support for reading all pool sensors and states.
* Support for controlling pumps, relays, heating targets, and light scenes (DMX/LED).
* Support for triggering manual chemical dosing.

Installation:
```bash
pip install violet-poolController-api==0.0.2
```

Note: This API is actively used by the official Violet Home Assistant Integration.

---
