# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.17] - 2026-12-14

### Updated

- Updated NuGet packages (.NET 10.0.16 security servicing wave).

## [2.0.16] - 2026-12-02

### Updated

- **`Cirreum.Runtime.Wasm`** — `5.0.4` → `5.0.5`. The application-user call registered by
  `AddApplicationUser` requests its access token for the `ServiceScopes` of the app's
  authenticated remote clients for the same `ServiceUri`, instead of the identity provider's
  default scopes. Those clients must state the same scopes, or building the application throws.

## [2.0.15] - 2026-11-30

### Updated

- **`Cirreum.Runtime.Wasm`** — `5.0.3` → `5.0.4`, which brings `Cirreum.Components.WebAssembly` 2.5.1: a
  `NavListItemDivider` that follows the navbar has the same padding on a wide page as one with
  `IsReactive="false"`.

## [2.0.14] - 2026-11-30

### Updated

- **`Cirreum.Runtime.Wasm`** — `5.0.2` → `5.0.3`, which brings `Cirreum.Components.WebAssembly` 2.5.0.
  `ThemeModeSelector` and `ThemeNameSelector` follow a theme change made elsewhere, and
  `AppRouteView` recognises an authentication route that carries a query string or a fragment,
  as the callback routes do when the identity provider returns to them. The components release
  changes how `DataGrid` treats a click on a control inside a row: see its 2.4.0 release notes.

## [2.0.12] - 2026-11-30

### Updated

- **`Cirreum.Runtime.Wasm`** — `5.0.1` → `5.0.2`. The runtime now registers client state itself, so an
  application that never calls `AddClientState` starts. An application that calls it is unaffected.

## [2.0.11] - 2026-11-30

### Updated

- **`Cirreum.Runtime.Wasm`** — `5.0.0` → `5.0.1`, which brings `Cirreum.Services.Wasm` 2.0.1. Take this
  if you took the previous release: an application that does not call `AddSessionMonitoring`
  failed to start.

## [2.0.10] - 2026-11-29

### Fixed

- The README's session monitoring sample used settings that no longer exist.

### Updated

- Updated NuGet packages (.NET 10.0.15 servicing wave). **`Cirreum.Runtime.Wasm` 5.0.0** arrives
  with this release and is a breaking change for apps that use session monitoring: the
  `SessionOptions` passed to `AddSessionMonitoring` has a new shape, and
  `SessionActivityMonitor` is removed. See the `Cirreum.Runtime.Wasm` `MIGRATION-v5.md`.

## [2.0.9] - 2026-10-27

### Updated

- Updated NuGet packages.

## [2.0.8] - 2026-10-26

### Updated

- Updated NuGet packages.

## [2.0.7] - 2026-10-26

### Updated

- Re-pinned against the host-invocation wave: **`Cirreum.Persistence.*`**, **`Cirreum.RemoteConnections.*`**, **`Cirreum.Graph.Provider`**, **`Cirreum.Runtime.Wasm`** 4.0.3 — where referenced (all carry `Cirreum.Domain` 5.1.1 / `Cirreum.Contracts` 6.2.0).

## [2.0.6] - 2026-10-25

### Updated

- Updated NuGet packages.

## [2.0.5] - 2026-08-29

### Updated

- Updated NuGet packages.

## [2.0.4] - 2026-08-26

### Updated

- Updated NuGet packages.

## [2.0.3] - 2026-08-25

### Updated

- Updated NuGet packages.

## [2.0.2] - 2026-08-20

### Updated

- Updated NuGet packages.

## [2.0.1] - 2026-08-04

### Updated

- Re-pinned `Cirreum.Runtime.Wasm` `2.0.0` → `2.0.1` — **take this immediately if you took
  2.0.0**: it makes `AppRouteView` probe the framework bootstrap client (in 2.0.0 the
  `NotProvisioned`/`Disabled` states were unreachable under `AddApplicationUser`), and renames
  its pass-through fragments `NotAuthorizedContent`/`AuthorizingContent` →
  `NotAuthorized`/`Authorizing` (compile-time markup error where the old names were used).

## [2.0.0] - 2026-08-04

### Breaking

- **The two `AddApplicationUserResolver` wrapper verbs removed** (type + factory overloads on
  `IOidcAuthenticationBuilder`), following `Cirreum.Runtime.Wasm` 2.0.0's removal of the
  client-side resolver. Replaced by **`AddApplicationUser<TUser>(Uri)`**: the app supplies its
  user type and its server's base URI, and the framework fetches the caller's own record from
  the server's bootstrap endpoint during initialization — reaching disabled callers, whom the
  old resolver-through-operations path could never serve. See `MIGRATION-v2.md` and the
  `Cirreum.Runtime.Wasm` 2.0.0 migration guide.

### Updated

- Re-pinned `Cirreum.Runtime.Wasm` `1.2.4` → `2.0.0` (Cirreum spine 4.2.0 wave).

## [1.0.52] - 2026-07-31

### Updated

- Updated NuGet packages (Cirreum spine 4.0.1 wave: records-only grant semantics via `Cirreum.Domain` 4.0.1 / `Cirreum.Contracts` 4.0.1; Infrastructure and Runtime repins).

## [1.0.51] - 2026-07-30

### Updated

- Updated NuGet packages — picks up the `Cirreum.Domain` 3.0.0 authorization-enforcement wave
  (fail-open operation-authorization fix + `IPolicyAuthorizer` rename) through the re-pinned
  lower-layer packages; see Cirreum.Domain `MIGRATION-v3.md`.

## [1.0.50] - 2026-07-29

### Updated

- Updated NuGet packages.

## [1.0.49] - 2026-07-28

### Updated

- Updated NuGet packages.

## [1.0.48] - 2026-07-27

### Updated

- Updated NuGet packages.

## [1.0.47] - 2026-07-24

### Updated

- Updated NuGet packages.

## [1.0.46] - 2026-07-24

### Updated

- `Cirreum.Runtime.Wasm` 1.0.52 → 1.1.0. `OidcClaimsPrincipalFactory` inherits the new built-in
  claim processing: provisioned `custom*` claims (`customRoles`, `customName`, …) are
  canonicalized to their native names automatically — `customRoles` aliases to the configured
  `roleClaimType` and JSON-array values split into individual claims for `IsInRole` — and the
  authentication-state publication fixes ship transitively (claim transforms always run,
  publication dedupes on user id + claims-content fingerprint). No API change in this package; an
  `IClaimsExtender` is now needed only for app-specific transformations (e.g. native-vs-minted
  precedence), not for `custom*` remapping.

### Fixed

- `OidcClaimsPrincipalFactory` doc remarks and the README no longer instruct apps to register an
  `IClaimsExtender` to remap `customRoles` — that canonicalization is built into the
  authentication pipeline; extender guidance now covers only the advanced cases.

## [1.0.45] - 2026-07-20

### Updated

- Updated NuGet packages.

## [1.0.44] - 2026-07-19

### Updated

- Updated NuGet packages.

## [1.0.43] - 2026-07-11

### Updated

- Updated NuGet packages (`Cirreum.Runtime.Wasm` 1.0.47 → 1.0.50).

## [1.0.42] - 2026-07-09

### Updated

- Updated NuGet packages.

## [1.0.41] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.40] - 2026-05-10

### Updated

- Updated NuGet packages.

## [1.0.39] - 2026-05-10

### Updated

- Updated NuGet packages.

## [1.0.38] - 2026-05-01

### Updated
- Updated NuGet packages.

