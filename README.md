# logging.mojo

[![Mojo Forge](https://img.shields.io/badge/Mojo_Forge-logging-0ea5e9)](https://prefix.dev/channels/mojo-forge/packages/logging) [![CI](https://github.com/magmalake/logging.mojo/actions/workflows/ci.yml/badge.svg)](https://github.com/magmalake/logging.mojo/actions/workflows/ci.yml)

Part of [**magmalake**](https://magmalake.org) — data lake building blocks in Mojo.

Timestamped log lines for Mojo, **stamped at the moment of the call**.

Every line is prefixed with the local wall-clock time `[HH:MM:SS.mmm]` computed
when `log()` runs, so the log *file* carries the timestamps. No `tail | ts`-style
filter at view time — and the time reflects when each line was *produced*, not
when a downstream reader happened to see it.

```mojo
from logging import log

log("server up on :10010")
# → [06:11:04.187] server up on :10010
```

`timestamp()` is also exposed if you want just the `HH:MM:SS.mmm` string.

## How it works

`gettimeofday(2)` for the millisecond, `localtime_r(3)` for the local
hour/minute/second — both via FFI. Pure Mojo otherwise; allocates nothing beyond
the formatted line.

## Use it

Pure Mojo + libc, no extra dependencies. Consumers just add the include path:

```
mojo build your.mojo -I ../logging.mojo/src
```

## Install

From [Mojo Forge](https://forge.mojolang.org), in a pixi project:

```sh
pixi workspace channel add https://conda.modular.com/max https://forge.mojolang.org
pixi add "mojo==1.3.0" "https://forge.mojolang.org::logging"
```

## Test

```
pixi run test
```

Extracted from the millfolio binaries (server, privacy_box, …) so they all
timestamp identically.
