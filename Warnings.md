# OTP 24 warning report

Environment: Erlang/OTP 24.3.4.17 (`erts-12.3.2.17`), Rebar3 3.15.2.

## Root ChicagoBoss compile

Source: `artifacts/otp24-compile-full.log`

Total: 30 warnings.

| Count | Warning family | Ownership | Classification |
| ---: | --- | --- | --- |
| 17 | `export_all flag enabled` | ChicagoBoss | Legacy compiler design; retain for this baseline |
| 9 | `erlang:get_stacktrace/0 is removed` | ChicagoBoss | Deprecated exception-path API; next modernization target |
| 4 | unused `SSLEnable`, `SSLOptions`, `ServerConfig`, and `Req` | ChicagoBoss | Diagnostic-only until surrounding code is refactored |

## Clean boss_reference compile

Source: `artifacts/otp24-boss-reference-compile.log`

Total: 74 warnings.

| Count | Warning family / owner | Classification |
| ---: | --- | --- |
| 30 | ChicagoBoss legacy warnings | Same 30 warnings as the root compile |
| 21 | Cowboy, removed `get_stacktrace/0` | Upgrade or narrowly patch after reviewing the HTTP API boundary |
| 11 | boss_db, exports/imports/repeated variables | Review during boss_db modernization; no fork in this baseline |
| 7 | gen_smtp, removed/deprecated TLS and crypto APIs | Upgrade or apply a focused compatibility patch |
| 4 | Proper, repeated `_K` bindings | Check test API compatibility before changing the revision |
| 1 | Ranch, removed `ssl:ssl_accept/3` | Upgrade with Cowboy/Simple Bridge, not independently |

The complete compiler output is retained in the two source logs above. No
warnings were suppressed or converted into a claimed pass.

## Follow-up order after latest-toolchain migration

1. Upgrade/select the supported OTP and Rebar3 pair and verify clean lock
   resolution.
2. Address the coupled Cowboy/Ranch/Simple Bridge HTTP stack.
3. Address gen_smtp TLS/crypto calls.
4. Address boss_db/Erlando parse-transform compatibility.
5. Modernize ChicagoBoss exception handling and remove the remaining
   `get_stacktrace/0` calls.
6. Re-run reference HTTP, generated-app packaging, and auto-reload checks after
   every dependency group.
