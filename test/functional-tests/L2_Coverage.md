# TR69HostIf L2 Coverage Report

**Generated:** 2026-11-27  
**Component:** `tr69hostif` (`src/hostif/`)  
**Test suite:** `test/functional-tests/` (`features/` + `tests/`)  
**Runner:** `run_l2.sh` (pytest, one invocation per test file)

---

## 1. Executive Summary

| Metric | Value |
|---|:---:|
| Feature files | 36 |
| Feature scenarios | 479 |
| Pytest files (excluding helpers) | 30 |
| Test functions (`test_*`) | 500 |
| Mapped feature/test pairs | 29 / 36 |
| Orphan features (no test file) | 7 (98 scenarios) |
| Orphan tests (no feature file) | 1 (36 tests) |
| Mapped pairs with missing tests | 3 (21 tests missing) |
| Skipped tests | 1 (`tr69hostif_deviceip.py`) |
| Line / function coverage (lcov) | Not measured (no coverage run for this component) |

> Counts are derived from `Scenario:` / `Scenario Outline:` lines in feature files and
> `def test_*` definitions in test files. They are not pass/fail results; Scenario Outline
> rows and parametrized cases are not expanded.
> Matching uses the feature stem, with `tr69hostif_` or `test_` test-file prefix.

---

## 2. Feature ↔ Test Mapping

### 2.1 Mapped Pairs

| # | Feature File | Scenarios | Test File | Tests | Status |
|:---:|---|:---:|---|:---:|:---:|
| 1 | `tr69hostif_account_thunder_plugin.feature` | 2 | `tr69hostif_account_thunder_plugin.py` | 2 | PASS |
| 2 | `tr69hostif_authservice_thunder_plugin.feature` | 3 | `tr69hostif_authservice_thunder_plugin.py` | 3 | PASS |
| 3 | `tr69hostif_bluetooth.feature` | 7 | `tr69hostif_bluetooth.py` | 35 | PASS |
| 4 | `tr69hostif_bootup_sequence.feature` | 18 | `test_bootup_sequence.py` | 18 | PASS |
| 5 | `tr69hostif_custom.feature` | 16 | `tr69hostif_custom.py` | 42 | PASS |
| 6 | `tr69hostif_deviceip.feature` | 9 | `tr69hostif_deviceip.py` | 5 | **GAP** (4 missing, 1 skipped) |
| 7 | `tr69hostif_devicetime.feature` | 14 | `tr69hostif_devicetime.py` | 19 | PASS |
| 8 | `tr69hostif_device_info.feature` | 30 | `tr69hostif_device_info.py` | 34 | PASS |
| 9 | `tr69hostif_dhcpv4.feature` | 4 | `tr69hostif_dhcpv4.py` | 4 | PASS |
| 10 | `tr69hostif_ethernet_handlers.feature` | 30 | `tr69hostif_ethernet_handlers.py` | 30 | PASS |
| 11 | `tr69hostif_handlers_communications.feature` | 21 | `test_handlers_communications.py` | 10 | **GAP** (11 missing) |
| 12 | `tr69hostif_http_server.feature` | 14 | `tr69hostif_http_server.py` | 8 | **GAP** (6 missing) |
| 13 | `tr69hostif_interfacestack.feature` | 3 | `tr69hostif_interfacestack.py` | 3 | PASS |
| 14 | `tr69hostif_ip.feature` | 33 | `tr69hostif_ip.py` | 68 | PASS |
| 15 | `tr69hostif_ipremotesupport.feature` | 5 | `tr69hostif_ipremotesupport.py` | 5 | PASS |
| 16 | `tr69hostif_moca.feature` | 59 | `tr69hostif_moca.py` | 63 | PASS |
| 17 | `tr69hostif_negative_edge_cases.feature` | 4 | `tr69hostif_negative_edge_cases.py` | 4 | PASS |
| 18 | `tr69hostif_opsdevicemgmt_logging.feature` | 7 | `tr69hostif_opsdevicemgmt_logging.py` | 7 | PASS |
| 19 | `tr69hostif_opsdevicemgmt_rpc.feature` | 10 | `tr69hostif_opsdevicemgmt_rpc.py` | 10 | PASS |
| 20 | `tr69hostif_processor_processstatus.feature` | 9 | `tr69hostif_processor_processstatus.py` | 9 | PASS |
| 21 | `tr69hostif_rfc_store.feature` | 4 | `tr69hostif_rfc_store.py` | 4 | PASS |
| 22 | `tr69hostif_rfc_store_params.feature` | 20 | `tr69hostif_rfc_store_params.py` | 20 | PASS |
| 23 | `tr69hostif_std_params.feature` | 9 | `tr69hostif_std_params.py` | 9 | PASS |
| 24 | `tr69hostif_storageservice.feature` | 15 | `tr69hostif_storageservice.py` | 15 | PASS |
| 25 | `tr69hostif_system_thunder_plugin.feature` | 1 | `tr69hostif_system_thunder_plugin.py` | 2 | PASS |
| 26 | `tr69hostif_thunder_negative_edge_cases.feature` | 3 | `tr69hostif_thunder_negative_edge_cases.py` | 3 | PASS |
| 27 | `tr69hostif_webpa.feature` | 16 | `tr69hostif_webpa.py` | 17 | PASS |
| 28 | `tr69hostif_webpa_negative_edge_cases.feature` | 6 | `tr69hostif_webpa_negative_edge_cases.py` | 6 | PASS |
| 29 | `tr69hostif_webpa_rdkdlmgr.feature` | 9 | `tr69hostif_webpa_rdkdlmgr.py` | 9 | PASS |
| | **Totals** | **381** | | **464** | |

> PASS means the test-definition count meets the scenario count, not that tests passed.

### 2.2 Tests Exceeding Scenario Count

> Extra functions are typically setup/teardown or per-parameter checks split more granularly than the feature scenarios.

| Feature File | Scenarios | Test File | Tests | Extra |
|---|:---:|---|:---:|:---:|
| `tr69hostif_bluetooth.feature` | 7 | `tr69hostif_bluetooth.py` | 35 | +28 |
| `tr69hostif_custom.feature` | 16 | `tr69hostif_custom.py` | 42 | +26 |
| `tr69hostif_devicetime.feature` | 14 | `tr69hostif_devicetime.py` | 19 | +5 |
| `tr69hostif_device_info.feature` | 30 | `tr69hostif_device_info.py` | 34 | +4 |
| `tr69hostif_ip.feature` | 33 | `tr69hostif_ip.py` | 68 | +35 |
| `tr69hostif_moca.feature` | 59 | `tr69hostif_moca.py` | 63 | +4 |
| `tr69hostif_system_thunder_plugin.feature` | 1 | `tr69hostif_system_thunder_plugin.py` | 2 | +1 |
| `tr69hostif_webpa.feature` | 16 | `tr69hostif_webpa.py` | 17 | +1 |

### 2.3 Orphan Tests (test exists, no feature file)

| Test File | Tests | Note |
|---|:---:|---|
| `tr69hostif_stbservice_thunder.py` | 36 | **Missing `.feature` file** (executed by `run_l2.sh`) |

### 2.4 Orphan Features (feature exists, no test file)

| Feature File | Scenarios | Note |
|---|:---:|---|
| `tr69hostif_ethernet.feature` | 13 | **Missing test file** (`tr69hostif_ethernet_handlers.py` covers the handlers feature only) |
| `tr69hostif_negative_tests.feature` | 26 | **Missing test file** |
| `tr69hostif_networkmanager_endpoint_thunder_plugin.feature` | 7 | **Missing test file**; run commented out in `run_l2.sh` |
| `tr69hostif_networkmanager_ssid_thunder_plugin.feature` | 8 | **Missing test file**; run commented out in `run_l2.sh` |
| `tr69hostif_secure_debug_state.feature` | 6 | Only step definitions exist (`features/steps/secure_debug_state_steps.py`); no pytest file and not run by `run_l2.sh` |
| `tr69hostif_thunder_plugins.feature` | 9 | **Missing test file** |
| `tr69hostif_time_chrony.feature` | 29 | **Missing test file** |

---

## 3. Source Module Coverage (lcov)

> No lcov tracefile exists for `tr69hostif` yet (no `--coverage` build or `lcov` step in
> `cov_build.sh` / `run_l2.sh`), so line and function values are **Not measured**.
> Fill them in from an L2 run's tracefile; do not estimate them.

| Module | Source dir (`src/hostif/`) | Source files | Lines | Functions |
|---|---|:---:|:---:|:---:|
| Main / utils | `src/` (`hostIf_main.cpp`, `hostIf_utils.cpp`, `IniFile.cpp`) | 3 | Not measured | Not measured |
| Request handlers | `handlers/src/` | 19 | Not measured | Not measured |
| HTTP server | `httpserver/src/` | 3 | Not measured | Not measured |
| Parodus client / WebPA | `parodusClient/` (`pal`, `startParodus`, `waldb`) | 8 | Not measured | Not measured |
| Profiles: Device | `profiles/Device/` | 1 | Not measured | Not measured |
| Profiles: DeviceInfo | `profiles/DeviceInfo/` | 10 | Not measured | Not measured |
| Profiles: DHCPv4 | `profiles/DHCPv4/` | 1 | Not measured | Not measured |
| Profiles: Ethernet | `profiles/Ethernet/` | 2 | Not measured | Not measured |
| Profiles: InterfaceStack | `profiles/InterfaceStack/` | 1 | Not measured | Not measured |
| Profiles: IP | `profiles/IP/` | 8 | Not measured | Not measured |
| Profiles: MoCA | `profiles/moca/` | 6 | Not measured | Not measured |
| Profiles: STBService | `profiles/STBService/` | 18 | Not measured | Not measured |
| Profiles: StorageService | `profiles/StorageService/` | 2 | Not measured | Not measured |
| Profiles: Time | `profiles/Time/` | 1 | Not measured | Not measured |

> Source file counts exclude gtest sources and the mock parodus. To generate the data, build with
> `--coverage`, run `run_l2.sh`, then `lcov --capture` and `lcov --list` to populate this table.

---

## 4. Functional Area Coverage

> Assessment based on feature/test mapping; not inferred from lcov.
> **YES**: test file mapped and executed in `run_l2.sh` | **PARTIAL**: scenario gaps | **NO**: no executable test

| Area | Feature | Covered |
|---|---|:---:|
| Boot-up sequence | `bootup_sequence` | YES |
| Handler communications | `handlers_communications` | PARTIAL (11 missing) |
| HTTP server | `http_server` | PARTIAL (6 missing) |
| WebPA (get/set, negative, RDK download manager) | `webpa`, `webpa_negative_edge_cases`, `webpa_rdkdlmgr` | YES |
| RFC store and parameters | `rfc_store`, `rfc_store_params` | YES |
| Standard params / custom params | `std_params`, `custom` | YES |
| Device info / device time | `device_info`, `devicetime` | YES |
| Device IP | `deviceip` | PARTIAL (4 missing, 1 skipped) |
| IP / DHCPv4 / interface stack | `ip`, `dhcpv4`, `interfacestack` | YES |
| Ethernet handlers | `ethernet_handlers` | YES |
| Ethernet (base feature) | `ethernet` | NO |
| MoCA | `moca` | YES |
| Bluetooth | `bluetooth` | YES |
| IP remote support | `ipremotesupport` | YES |
| Ops device mgmt (logging, RPC) | `opsdevicemgmt_logging`, `opsdevicemgmt_rpc` | YES |
| Processor / process status | `processor_processstatus` | YES |
| Storage service | `storageservice` | YES |
| Thunder plugins: account, authservice, system | `*_thunder_plugin` | YES |
| Thunder plugins: STB service | `stbservice_thunder` (no feature file) | PARTIAL |
| Thunder plugins: NetworkManager SSID / endpoint | `networkmanager_*_thunder_plugin` | NO |
| Thunder plugins (general) | `thunder_plugins` | NO |
| Thunder negative / edge cases | `thunder_negative_edge_cases` | YES |
| Negative / edge cases | `negative_edge_cases` | YES |
| Negative tests (general) | `negative_tests` | NO |
| Time / chrony | `time_chrony` | NO |
| Secure debug state | `secure_debug_state` | NO |

---

## 5. Scenario-to-Test Gap Analysis

| Feature File | Scenarios | Tests | Missing |
|---|:---:|:---:|:---:|
| `tr69hostif_handlers_communications.feature` | 21 | 10 | **11** |
| `tr69hostif_http_server.feature` | 14 | 8 | **6** |
| `tr69hostif_deviceip.feature` | 9 | 5 | **4** |

Features without any test file: see section 2.4. Tests without a feature file: see section 2.3.

> Counts alone do not prove behavior coverage.

---

## 6. Gap Recommendations

### Priority 1 — Must Fix

| # | Gap |
|:---:|---|
| 1 | Add tests for `tr69hostif_time_chrony.feature` (29 scenarios) |
| 2 | Add tests for `tr69hostif_negative_tests.feature` (26 scenarios) |
| 3 | Complete missing tests in `test_handlers_communications.py` (11 of 21) |
| 4 | Complete missing tests in `tr69hostif_http_server.py` (6 of 14) |

### Priority 2 — Should Fix

| # | Gap |
|:---:|---|
| 5 | Add tests for `tr69hostif_ethernet.feature` (13 scenarios) |
| 6 | Add tests for `tr69hostif_thunder_plugins.feature` (9 scenarios) |
| 7 | Add a pytest file and `run_l2.sh` entry for `tr69hostif_secure_debug_state.feature` (6 scenarios) |
| 8 | Complete missing tests in `tr69hostif_deviceip.py` (4 missing) and un-skip the skipped test |
| 9 | Add `tr69hostif_stbservice_thunder.feature` for the existing 36 tests |

### Priority 3 — Nice to Have

| # | Gap |
|:---:|---|
| 10 | Implement and enable NetworkManager SSID / endpoint tests (15 scenarios) and re-enable them in `run_l2.sh` |
| 11 | Generate lcov line/function coverage for `tr69hostif` and add a per-module section |

---

## 7. Test Infrastructure Notes

- **Runner:** `pytest` with `--json-report`; one invocation per file from `run_l2.sh`, results in `/tmp/l2_test_report`
- **Setup:** `run_l2.sh` copies data-model XMLs, RFC configs and `mgrlist.conf`, then starts `tr69hostif -c /etc/mgrlist.conf -p 10999 -s 11999`
- **Thunder mock:** `thunder-mock-server.js` is stopped before `tr69hostif_thunder_negative_edge_cases.py`
- **Shared helpers:** `tests/helper_functions.py`, `tests/profile_helper_functions.py`, `tests/basic_constants.py`
- **Gap tooling:** `automatics/generate_test_gap_report.py` and `automatics/automatics_test_gap.sh`

---

## 8. Appendix: File Inventory

### Feature Files (36)

| # | File | Scenarios |
|:---:|---|:---:|
| 1 | `tr69hostif_account_thunder_plugin.feature` | 2 |
| 2 | `tr69hostif_authservice_thunder_plugin.feature` | 3 |
| 3 | `tr69hostif_bluetooth.feature` | 7 |
| 4 | `tr69hostif_bootup_sequence.feature` | 18 |
| 5 | `tr69hostif_custom.feature` | 16 |
| 6 | `tr69hostif_deviceip.feature` | 9 |
| 7 | `tr69hostif_devicetime.feature` | 14 |
| 8 | `tr69hostif_device_info.feature` | 30 |
| 9 | `tr69hostif_dhcpv4.feature` | 4 |
| 10 | `tr69hostif_ethernet.feature` | 13 |
| 11 | `tr69hostif_ethernet_handlers.feature` | 30 |
| 12 | `tr69hostif_handlers_communications.feature` | 21 |
| 13 | `tr69hostif_http_server.feature` | 14 |
| 14 | `tr69hostif_interfacestack.feature` | 3 |
| 15 | `tr69hostif_ip.feature` | 33 |
| 16 | `tr69hostif_ipremotesupport.feature` | 5 |
| 17 | `tr69hostif_moca.feature` | 59 |
| 18 | `tr69hostif_negative_edge_cases.feature` | 4 |
| 19 | `tr69hostif_negative_tests.feature` | 26 |
| 20 | `tr69hostif_networkmanager_endpoint_thunder_plugin.feature` | 7 |
| 21 | `tr69hostif_networkmanager_ssid_thunder_plugin.feature` | 8 |
| 22 | `tr69hostif_opsdevicemgmt_logging.feature` | 7 |
| 23 | `tr69hostif_opsdevicemgmt_rpc.feature` | 10 |
| 24 | `tr69hostif_processor_processstatus.feature` | 9 |
| 25 | `tr69hostif_rfc_store.feature` | 4 |
| 26 | `tr69hostif_rfc_store_params.feature` | 20 |
| 27 | `tr69hostif_secure_debug_state.feature` | 6 |
| 28 | `tr69hostif_std_params.feature` | 9 |
| 29 | `tr69hostif_storageservice.feature` | 15 |
| 30 | `tr69hostif_system_thunder_plugin.feature` | 1 |
| 31 | `tr69hostif_thunder_negative_edge_cases.feature` | 3 |
| 32 | `tr69hostif_thunder_plugins.feature` | 9 |
| 33 | `tr69hostif_time_chrony.feature` | 29 |
| 34 | `tr69hostif_webpa.feature` | 16 |
| 35 | `tr69hostif_webpa_negative_edge_cases.feature` | 6 |
| 36 | `tr69hostif_webpa_rdkdlmgr.feature` | 9 |
| | **Total** | **479** |

### Test Files (30)

| # | File | Tests |
|:---:|---|:---:|
| 1 | `test_bootup_sequence.py` | 18 |
| 2 | `test_handlers_communications.py` | 10 |
| 3 | `tr69hostif_account_thunder_plugin.py` | 2 |
| 4 | `tr69hostif_authservice_thunder_plugin.py` | 3 |
| 5 | `tr69hostif_bluetooth.py` | 35 |
| 6 | `tr69hostif_custom.py` | 42 |
| 7 | `tr69hostif_deviceip.py` | 5 |
| 8 | `tr69hostif_devicetime.py` | 19 |
| 9 | `tr69hostif_device_info.py` | 34 |
| 10 | `tr69hostif_dhcpv4.py` | 4 |
| 11 | `tr69hostif_ethernet_handlers.py` | 30 |
| 12 | `tr69hostif_http_server.py` | 8 |
| 13 | `tr69hostif_interfacestack.py` | 3 |
| 14 | `tr69hostif_ip.py` | 68 |
| 15 | `tr69hostif_ipremotesupport.py` | 5 |
| 16 | `tr69hostif_moca.py` | 63 |
| 17 | `tr69hostif_negative_edge_cases.py` | 4 |
| 18 | `tr69hostif_opsdevicemgmt_logging.py` | 7 |
| 19 | `tr69hostif_opsdevicemgmt_rpc.py` | 10 |
| 20 | `tr69hostif_processor_processstatus.py` | 9 |
| 21 | `tr69hostif_rfc_store.py` | 4 |
| 22 | `tr69hostif_rfc_store_params.py` | 20 |
| 23 | `tr69hostif_stbservice_thunder.py` | 36 |
| 24 | `tr69hostif_std_params.py` | 9 |
| 25 | `tr69hostif_storageservice.py` | 15 |
| 26 | `tr69hostif_system_thunder_plugin.py` | 2 |
| 27 | `tr69hostif_thunder_negative_edge_cases.py` | 3 |
| 28 | `tr69hostif_webpa.py` | 17 |
| 29 | `tr69hostif_webpa_negative_edge_cases.py` | 6 |
| 30 | `tr69hostif_webpa_rdkdlmgr.py` | 9 |
| | **Total** | **500** |
