# Everlast: Undying Tale — AMP deployment template

An [AMP](https://cubecoders.com/AMP) GenericModule template for the **Everlast: Undying
Tale** dedicated server (Steam app `4268160`). Native Linux, no Wine or Proton.

Maintained by [Infected Game Hosting](https://infectedgamehosting.com). Shared with the
AMP community after working the template out against the game's own server build.

## What this gives you

- Native Linux server via anonymous SteamCMD (`4268160`), so nothing is redistributed
- **Explicit query port.** This is the important one — see *Query port* below
- The full 32 settings in the AMP manifest, grouped by category, including the
  current vendor schema for ports, AFK handling, respawn scaling and server region
- Tail-based readiness and join/leave detection from the server log
- Docker-capable, but works without a container too

## Files

| File | Purpose |
|---|---|
| `manifest.json` | Lets AMP add this repo by URL under *Configuration → Instance Deployment* |
| `everlast.kvp` | Template root: metadata, executable, command line, console regexes, limits |
| `everlastconfig.json` | Settings manifest — the 32 settings exposed in the AMP UI |
| `everlastmetaconfig.json` | Tells AMP which files are importable/auto-mapped |
| `everlastports.json` | UDP game port (`9003`) and query port (`27019`) |
| `everlaststart.json` | Pre-start stage that writes `NetworkConfig.QueryPort` into `appsettings.json` |
| `everlastupdates.json` | SteamCMD update definition |

## Install

There are two routes. Pick whichever suits you.

### Option A — add this repo by URL (easiest)

In AMP: **Configuration → Instance Deployment → Instance Management tab →
Configuration Repositories → Add**.

Give it the **owner/repo** form, not the full URL:

```
Infected-Game-Hosting/everlast-amp-template
```

> **Note:** pasting the full `https://github.com/...` URL is accepted by the field but does
> **not** work in practice — the repository is not picked up. Use the `owner/repo` form
> above. If you already added the URL form, remove that entry and re-add it as
> `owner/repo`.

AMP reads `manifest.json` from the repo and pulls the templates automatically. The
`Everlast` template then appears as a deployable app.

To refresh the list, use the blue **Fetch Latest** button in the Configuration Repositories
box. There is no separate "Refresh Template List" button.

### Option B — copy the files in

Drop the six template files into your deployment templates directory so they sit side by
side:

```
<AMP-ADS>/Plugins/ADSModule/DeploymentTemplates/<your-templates-repo>/
```

Then use the blue **Fetch Latest** button in the Configuration Repositories box to pick
the template up without restarting the controller.

### Setting the server region

By default a new instance shows as **US** in the server browser. To change it, edit
**`NetworkConfig.Location`** in the instance settings:

| Value | Region |
|---|---|
| `0` | USA / Americas |
| `1` | Europe |
| `2` | Oceania |

This is the **cosmetic browser region only** — it does not move the server or change
latency. Your instance still runs wherever you deployed it (e.g. the Ryzen 9 node for OCE
players).

### Requirements

| Requirement | Detail |
|---|---|
| **`python3` at `/usr/bin/python3`** | **Required.** The pre-start stage that writes `NetworkConfig.QueryPort` is a Python one-liner. Verified on `cubecoders/ampbase:debian` (3.13) and on a bare Debian host (3.12). If your image lacks it, either install `python3` or delete the pre-start stage and set `QueryPort` by hand. |
| Linux target, x86-64 | The server is a native Linux AOT build. No Wine or Proton. |
| ~1 GB free disk | Server install is ~950 MB before worlds. |
| `libicu` | Required by the .NET runtime. Present on standard Debian/Ubuntu images. |

If `python3` is missing and you leave the pre-start stage in place, AMP will fail the
start stage rather than silently boot with a wrong query port — which is the failure mode
you want, but it does mean the dependency is not optional.

## Query port — read this

The game's own README describes the Steam query port as **derived** from the game port:

```
27016 + (gamePort % 5)
```

For the default game port `9003` that yields **`27019`**, which collides with another
game's default query port. Two Everlast servers on one machine, or Everlast beside that
other title, can end up fighting over the same query port.

`NetworkConfig.QueryPort` is the current vendor schema's explicit Steam query-port key. The
v5 template maps and writes AMP's allocated port there; the public build `26380401` serialized
the legacy lowercase `queryPort` property. Existing game servers are unchanged by this
template update, so update them to a compatible build before relying on the current schema:

- `everlastports.json` declares `QueryPort` on `27019`
- `everlaststart.json` runs a pre-start stage that writes
  `NetworkConfig.QueryPort` into `appsettings.json` from AMP's assigned port, so AMP's
  port allocation always wins
- the settings manifest exposes it for manual override

A server build that does not recognize the current `NetworkConfig.QueryPort` property may
continue to use its derived fallback; update the game binary before relying on this setting.

## Verified measurements

Taken on a Ryzen 9 7950X3D (16 cores / 32 threads), containerised, reading the game
process directly. Useful for sizing plans and for sanity-checking your own install.

| State | CPU used | Memory (RSS) |
|---|---|---|
| Empty world, no players | **0.38–0.43 of one core** | ~1.5–1.8 GB |

Read that first number carefully: **under half of a single core**, roughly 1.2% of a
32-thread machine. For planning, 2 vCPU (one core) is a sensible floor for an empty
world, not because the server needs two cores but because it needs a full core with
room to breathe.

> **Thread count is not core usage.** You will see this process holding around 27–29 OS
> threads, which can look alarming on a 32-thread machine. It is not using them. In a
> 10-second sample on an empty world, only **3 threads consumed any CPU at all** and the
> busiest single thread accounted for 0.099 of a core. The rest are parked pool threads
> the .NET runtime allocates up front. Judge capacity from the CPU figure, never the
> thread count.

The world simulation — NPCs, physics, chunk streaming — is essentially the entire idle
cost. A single connected player does not move CPU measurably past that baseline.

### Scaling with players

The developer's figures from live servers, on a JIT build which they describe as heavier
than the standalone build this template runs:

| Players | CPU | RAM |
|---|---|---|
| 0–2 | 0.70 cores | 2.3–2.8 GB |
| 11 | 1.00 cores | 2.6 GB |
| 25 | 1.25 cores | 2.8 GB |
| 45 | 1.65 cores | 2.9 GB |
| 95 (peak observed) | 2.00 cores | 3.4–3.6 GB |

**RAM is nearly flat; CPU is what scales.** Two things worth noting:

- **Marginal cost per player falls as the server fills.** It runs ~0.018–0.020 cores per
  player between 11 and 45 players, then ~0.014 between 70 and 95. Scaling is sublinear,
  so sizing from the steep early slope is conservative.
- **A full 100-player server draws about 2.0–2.1 cores.** Budget one full core per
  50 players plus roughly 0.4 for the world itself.

A 1 vCPU quota is not enough — an empty world already uses ~0.40 of a core, so the entry
point should be 2 vCPU. Memory stays near 3.5 GB even at 95 players (with a one-off
~4.4 GB spike at startup), so a modest RAM allocation goes a long way; spending on cores
is what buys capacity on this title.


## Privacy: crash reporting

**This template defaults crash reporting OFF.** The game ships with Sentry crash reporting
enabled; the settings manifest here sets it to `false`, so a server built from this
template does not send anything to the developers unless you turn it on.

Worth knowing if you do enable it — the server's own config in this build is:

```json
"SentryConfig": {
  "Enabled": true,
  "SendDefaultPii": false,
  "AttachStacktrace": true,
  "TracesSampleRate": 0.2
}
```

`SendDefaultPii: false` means stack traces go without player personal data. That is the
game's setting, not a guarantee this template makes, and it can change between server
builds. Treat crash reports as data leaving your machine and decide accordingly — some
hosts will want them on to help the developers fix crashes, others will not.

## Notes and known quirks

- **`App.ForceUpdate=True`** keeps the SteamCMD validation stage running on every start.
  It lives in the app definition, not in template `SettingMappings`, so writing it to a
  template does nothing.
- **`ContainerCPUs` is a half-step.** One unit is 2 vCPU. A quota of `1` is one core.
  Getting this wrong doubles or halves the CPU available, silently.
- **Difficulty is fixed at world creation.** The setting is read when a world is created
  and is not re-read afterwards, so changing it on an existing world has no effect. The
  setting's description says so; a new world is required to change difficulty.
- **`MaxUsers` is 100** in `everlast.kvp`, matching the game's own `MaxPlayers` default and
  the 1–1000 range the server accepts. These are two separate numbers: `App.MaxUsers` is the
  panel's cap, `MaxPlayers` in `worldsettings.json` is the game's. Change both together, and
  note that the panel field writes the game file — it does not move `App.MaxUsers`.
- **Log level can flood the disk.** `Serilog.MinimumLevel.Default` at `Debug` or `Verbose`
  grows `server.log` quickly. Leave it at `Information` outside active diagnosis.
- The server writes `Worlds/<WorldName>/server.log`, which the readiness and join/leave
  regexes tail.

## Settings added in config version 4

Verified against the published server build and the vendor's own `templates/` defaults.

| Setting | Default | Notes |
|---|---|---|
| `NetworkConfig.Location` | `Usa` | Cosmetic browser region. Does not affect latency or who can join |
| `LaunchConfig.AdvertiseServer` | `true` | Off = private server, direct connect only |
| `RespawnScalingConfig.Enabled` | `true` | Server builds from 29 Oct 2026 |
| `RespawnScalingConfig.RadiusMeters` | `50` | 1–500 |
| `RespawnScalingConfig.PerPlayerSpeedup` | `0.5` | 0–10 |
| `RespawnScalingConfig.MinMultiplier` | `0.25` | 0.05–1 |
| `TransferExceptionIds` | empty | Comma-separated SteamID64s allowed in despite transfers being off |
| `Serilog.MinimumLevel.Default` | `Information` | Verbose/Debug/Information/Warning/Error/Fatal |

**`Max Players` now defaults to `100`**, not `16`. The old default produced a fresh server
that quietly accepted a sixth of the players the game allows.

## Config version 6 — required from server build 0.13021.0

Server build `0.13021.0` (Steam build `26642781`, published 2026-11-13) changed
`NetworkConfig.Location` from a string to an integer enum. A template carrying the old string
values cannot be imported by AMP against that build:

```
Unable to express Usa from ServerLocation as Integer
Not importing ServerLocation: '0' is not one of this setting's options
```

Version 6 maps the region as `0` = USA / Americas, `1` = Europe, `2` = Oceania, and maps the ports
to the camelCase keys the server writes (`NetworkConfig.port`, `NetworkConfig.queryPort`). The
pre-start stage writes `queryPort` in that spelling and removes any stale `QueryPort` key so the
file cannot end up carrying both.

Running a pre-v6 template against `0.13021.0` leaves the instance unable to start its application.

## Settings added in config version 5

The current vendor defaults use `NetworkConfig.Port` and `NetworkConfig.QueryPort`; AMP's
allocated ports now map to those names, and the pre-start stage writes the allocated query
port to `QueryPort`.

`AfkConfig.ThresholdSeconds` is included with a default of `600` seconds. Set it to `0` to
turn AFK handling off; other values are clamped by the server to 60–86400 seconds. The current
vendor README describes this as a current setting, but the public Steam branch remains build
`26380401` (release `0.13005.0`), and a string scan of its installed `Raptor.Game` binary found
no `AfkConfig` type name. Runtime support is therefore unverified; do not rely on this field until
it is checked against a compatible server build. This template update does not modify existing
instances.

When implemented, the server marks idle players AFK, excludes them from event rewards and player-count
scaling, and removes them first when a full server needs a slot; staff and the host are never removed.

## Licence and credit

The Everlast dedicated server is distributed by the game's developers through Steam. This
template contains no game binaries and does not redistribute them — it configures
SteamCMD to download the public server build anonymously.

Please do not present servers built from this template as official Everlast servers.

Template authored by Infected Game Hosting. Issues and improvements welcome.
