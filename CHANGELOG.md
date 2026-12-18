# Changelog

All notable changes to this project will be documented in this file.
## 0.9.7 - 2026-12-18
### Features
* The SDK now uses a prebuilt native library, so a Rust toolchain is no longer needed to build an application. The library is downloaded from the GitHub release of the SDK when the SDK is compiled, and is verified against a SHA-256 checksum shipped with the package. A library is provided for the following platforms:
  - Linux x86_64 with glibc 2.17 or later (`x86_64-unknown-linux-gnu`).
  - Linux arm64 with glibc 2.17 or later (`aarch64-unknown-linux-gnu`).
  - Linux x86_64 with musl, for example Alpine (`x86_64-unknown-linux-musl`).
  - Linux arm64 with musl, for example Alpine (`aarch64-unknown-linux-musl`).
  - macOS 11 or later on Apple Silicon (`aarch64-apple-darwin`).
  - macOS 11 or later on Intel (`x86_64-apple-darwin`).
* On other platforms the SDK is compiled from source as before. To compile it from source on any platform, set the `KAMELEOON_BUILD_FROM_SOURCE=true` environment variable.
* An application built on a supported platform without access to `github.com` no longer compiles as is: set `KAMELEOON_BUILD_FROM_SOURCE=true` to compile the library from source as before, or provide the downloaded library in the directory given by `RUSTLER_PRECOMPILED_GLOBAL_CACHE_PATH`.
* The SDK now requires Elixir 1.16 or later.

## 0.9.6 - 2026-12-16
### Features
* Reduced the maximum size of a tracking request from 2.5 MB to 2 MB. Visitors whose data does not fit into a request are sent with the next one.
* Reduced the default configuration refresh interval (`refresh_interval_minutes`) from 60 to 5 minutes.
* Switched to version 4 of the SDK configuration, where the targeting conditions of a segment form a tree of nested `AND` / `OR` groups.
* The Cookie targeting condition now supports the "without taking the name into account" operator.
* Added the `:fetch_policy` option to [`get_remote_visitor_data`](https://docs.kameleoon.com/developer-docs/sdks/web-sdks/elixir-sdk#get_remote_visitor_data). It allows skipping the request to the Data API when remote visitor data was already fetched for the visitor. The filter is not taken into account: a call is skipped even if the visitor's previous fetch used another filter. Available policies:
  - `:always` (default): fetches on every call, as before.
  - `:per_session`: fetches once per visitor session.
  - `{:max_age, milliseconds}`: fetches only if the previous fetch is older than the given time.
### Bug fixes
* Fixed an issue where an excluded targeting condition was met when its type was unknown to the SDK or its parameters were invalid (for example, an operator unknown to the SDK). Such a condition is now never met.
* Fixed an issue where an excluded targeting condition was met when the SDK could not evaluate it. This applies to a condition with an invalid value (for example, an invalid regular expression), and to a condition that refers to a segment or a feature flag that cannot itself be evaluated. Such a condition is now not met when the value or the reference is needed for the visitor.
* Fixed an issue where the Browser condition with a version without a minor part (for example, `100`) was never met. Such a version is now compared as `100.0`.
* Fixed an issue where adding the mapping identifier custom data again reset the state of the visitor already linked to the user ID. Such a visitor is now kept.
* Fixed an issue where [`get_datafile/1`](https://docs.kameleoon.com/developer-docs/sdks/web-sdks/elixir-sdk#get_datafile) could keep returning the previous data file until the next update when it was called while an update was being applied.

## 0.9.5 - 2026-11-23
### Features
* Added the "greater than or equal to" (`>=`) and "less than or equal to" (`<=`) operators to the following targeting conditions:
  - App version
  - SDK type
  - Browser
  - Custom data (number)
  - Number of page views
  - Total number of visits
  - Number of visits today
  - Elapsed time since first visit
  - Elapsed time since last visit

  These operators will be available in the Kameleoon app with the platform release planned for December 2026.

### Bug fixes
* Fixed the Custom data condition with an operator unknown to the SDK targeting every visitor who does not have the custom data: the operator was treated as `Undefined`. Such a condition is now never met.
* Fixed the Custom data condition with the `Among values` operator never being met when the list contained a decimal number (for example, `[1.5, 10]`).
* Fixed the Browser condition with a version and an unknown or missing operator ignoring the version. Such a condition is now never met.
* Fixed the SDK type condition without a version never being met when its operator was unknown or missing. The operator is ignored without a version.
* Fixed the SDK type condition with an invalid version being met for any version. Such a condition is now never met.
* A condition with invalid parameters (for example, an operator unknown to the SDK) is not an error when the configuration is parsed anymore: an error is logged when such a condition is evaluated, and it is evaluated as not met.

## 0.9.4 - 2026-11-19
### Features
* Real-time configuration [streaming](https://docs.kameleoon.com/developer-docs/feature-experimentation/technical-reference/technical-considerations#streaming-premium-option) can now be enabled for server-side SDKs independently of client-side SDKs.
* The real-time (SSE) connection now honors the `proxy_host` setting of `Kameleoon.ClientConfig`, like the other SDK requests.
* Added support for version strings containing pre-release and build metadata, in accordance with [Semantic Versioning](https://semver.org/#semantic-versioning-200). Pre-release and build metadata components are currently ignored, and the version is normalized to `major.minor.patch`.

### Bug fixes
* Fixed the SDK getting stuck without configuration updates when the real-time streaming connection kept being established without delivering an event (for example, behind a proxy which accepts the connection but forwards nothing). When the connection cannot be established or delivers nothing, the SDK now retries it once after 10 seconds and then falls back to polling, with the first poll after one minute; each successful poll switches back to streaming once it is available again.
* Fixed configuration updates published while the real-time streaming connection was down (reconnection, server-side close) being missed until the next update. The SDK now resynchronizes the configuration on every (re)connection.
* Fixed the SDK getting stuck without configuration updates on a stalled streaming connection (for example, one silently dropped by a NAT or load balancer). The SDK now treats 6 minutes of silence as a connection failure: it reconnects, and falls back to polling if the new connection stalls as well.
* A configuration fetch which fails while the SDK is in streaming mode is now retried after one minute, with streaming restored once a fetch succeeds. Previously the SDK kept the outdated configuration until the next streaming event.
* Fixed an older configuration being applied over a newer one when two configuration fetches (for example, a poll and a fetch triggered by a streaming event) completed out of order.
* Fixed the configuration being polled more and more often in polling mode: every configuration update started one more polling loop.

## 0.9.3 - 2026-10-09
### Features
* The native library is now always compiled in release mode, regardless of the host application's `MIX_ENV`. SDK developers can opt into debug builds via `KAMELEOON_ELIXIR_NIF_MODE=debug`.
* Long-running native calls (client creation, client removal, datafile snapshot) are now scheduled on dirty schedulers and no longer stall BEAM scheduler threads.
* Added ExDoc documentation for the public API: `Kameleoon.Client` functions (including option units and defaults), data structs (`Kameleoon.Data.*`), result types (`Kameleoon.Types.*`) and `Kameleoon.Error`. The changelog is now shipped with the package.

### Bug fixes
* [`ClientFactory.create/2`][create] now returns an `Initialization` error when the site code is empty or when the client ID or client secret is empty, consistent with every other client-creation failure. The error message names the exact cause. The `SiteCodeIsEmpty` and `ConfigCredentialsInvalid` error codes previously used for these cases are no longer returned.
* Asynchronous operations ([`initialize`][initialize], `flush_instant`, `get_remote_data`, `get_remote_visitor_data`, `get_visitor_warehouse_audience`) no longer time out prematurely after 30 seconds and no longer leave stray messages in the caller's mailbox. Timeouts are governed by the configured timeouts only.
* The SDK is now an OTP application: its events process runs under `Kameleoon.Supervisor` and is restarted automatically after a crash. Configuration-update handlers, SDK event handlers and the custom logger survive such a crash: the restarted process restores them, and the native library addresses it by name instead of by pid. No setup is required from host applications, as Mix starts dependency applications automatically.
* [`ClientFactory.forget/2`][forget] without `:environment` no longer drops the handlers of clients created with an environment.
* The deprecated `on_datafile_update/2` is now a shorthand for `set_event_handler/3` with `:datafile_update`. Its callback is thereby also protected against crashes like every other event handler.
* Configuration file read or parse errors are now reported by `ClientFactory.create/2` instead of being silently ignored.
* Removed the implicit default configuration file path `/etc/kameleoon/client-elixir.conf`. `ClientFactory.create/2` now requires either `:config` or `:config_path` and returns an `Initialization` error when neither is given, instead of failing on an unexpected file.
* Data structs built without `new!/2` and carrying an unsupported `:type` (for example `%Kameleoon.Data.Browser{type: :netscape}`), or a `Kameleoon.Data.CustomData` with neither `:index` nor `:name`, are now rejected with the new `InvalidArgument` error code instead of `Internal`.
* `get_datafile/1` now returns an `Initialization` error until the client is ready, instead of an empty data file.
* Lowered the log level of the message emitted when the streaming server closes the real-time (SSE) connection from `error` to `info`. The streaming server recycles connections periodically and the SDK reconnects automatically, so this is expected behavior. Connection failures (error responses, network errors) are still logged as `error`.

[create]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/elixir-sdk#create
[forget]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/elixir-sdk#forget
[initialize]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/elixir-sdk#initialize

## 0.9.2 - 2026-09-11
### Bug fixes
* Reduced the load on the Data API during its outages. After a failed tracking request, the SDK sends only one visitor's data per tracking request until a request succeeds, instead of retrying with a full-size (up to 2.5 MB) request on every tracking interval. Once the Data API is reachable again, the accumulated visitor data is sent in full-size requests as usual.

## 0.9.1 - 2026-08-28
### Features
* [`initialize`][initialize] now fail fast when the initial configuration fetch has failed: instead of waiting out the timeout, they immediately return the actual fetch error, such as a network or HTTP failure. A later successful fetch (for example, on the next polling cycle) still makes the client ready, and subsequent calls return successfully. The behavior of [`is_ready`][is_ready] is unchanged: it returns `true` only after a configuration has been successfully fetched, and never reverts afterwards.
* Added support for SDK event handlers through the new [`set_event_handler`][set_event_handler] API:
  - `:datafile_update` notifies when the SDK data file (configuration) is updated with [polling](https://docs.kameleoon.com/developer-docs/feature-experimentation/technical-reference/technical-considerations#polling-default) or [streaming](https://docs.kameleoon.com/developer-docs/feature-experimentation/technical-reference/technical-considerations#streaming-premium-option) modes.
  - `:http_request` notifies when SDK HTTP requests complete successfully or fail.
  - HTTP request events include the request type, HTTP status or failure details, and request duration.
  - Passing `nil` to `set_event_handler` clears the handler for the selected event type.
* The [`on_datafile_update`](https://docs.kameleoon.com/developer-docs/sdks/web-sdks/elixir-sdk#on_datafile_update) method has been deprecated in favor of `set_event_handler` with the `:datafile_update` event type.
### Bug fixes
* Targeting conditions of an unknown type now evaluate to `false` instead of `true`. Previously an unsupported condition matched every visitor; now it matches none.

[initialize]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/elixir-sdk#initialize
[is_ready]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/elixir-sdk#is_ready
[set_event_handler]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/elixir-sdk#set_event_handler

## 0.9.0 - 2026-06-19
### Features
* Implemented performance and stability improvements.

### Bug fixes
* Removed the redundant `details` field from `Kameleoon.Error`.
* Made the `cookie_accessor` parameter of [`set_legal_consent`][set_legal_consent] optional.
* Renamed the `timeout_ms` parameter of [`initialized`][initialized] to `timeout`.

[initialized]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/elixir-sdk#initialize
[set_legal_consent]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/elixir-sdk#set_legal_consent

## 0.8.6 - 2026-06-17
### Patch Changes
* Dependency versions are now pinned to exact versions (`=`) instead of using compatible version ranges (`^`). Affected libraries:
  - [kameleoon-core][kameleoon-core]

[kameleoon-core]: https://crates.io/crates/kameleoon-core



## 0.8.5 - 2026-06-16
### Features
* Initial release of the `kameleoon_client` package.
