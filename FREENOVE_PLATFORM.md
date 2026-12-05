# Arduino WebSockets patch — Freenove platform integration

This branch preserves the original project and adds a documented downstream
integration. Upstream README content remains below its entry-point link.
The guide does not change source/dependency license boundaries.

- Original source: https://github.com/Links2004/arduinoWebSockets
- Retained base: 8d0744eb5e916ec646d83bd1ffed5f643aab04d8
- Reviewed development head: 17fcda87117fe65abb1b5b1315fed80ee125dfdb
- Qualified code checkpoint: 17fcda87117fe65abb1b5b1315fed80ee125dfdb
- Root source license: LGPL-2.1-or-later; dependencies/assets remain separate.

## Downstream changes and date

Modified by ESP32 Platform contributors during 2026-11-22 through 2026-12-05;
this integration/publication note was prepared 2026-12-05. Original authorship,
source history and required notices are retained.

A small configurable-limit guard allows ESP applications to select a 32768-byte maximum frame instead of the default limit. This lets the native client receive larger full button images. Equivalent support was observed upstream and should be validated before retaining a fork or proposing a duplicate upstream change.

## Build and source

This is a library, not a firmware app. The qualified native client pins `17fcda87117fe65abb1b5b1315fed80ee125dfdb`. The publication branch adds a prominent modification/date comment and this guide; it does not move the tested dependency checkout or assert a new client build.

The maintained workstation builds are recorded; a fresh external developer
machine has not been qualified. A documentation/notice-only publication commit
is not a new firmware build or physical result.

## Integration and data ownership

The header explicitly grants LGPL-2.1-or-later. Preserve its notices, LICENSE and libb64 terms. Static-linked public firmware needs the appropriate source/build/relinking route; publishing source alone does not close binary-release obligations.

On managed firmware install only a measured/checksummed ESP32-S3 raw app through
Launcher after verified current flash/SD backups and live ownership checks.
Never substitute a generated factory image, bootloader or partition table.
Use dynamic allocation rather than reserving all remaining flash for an app.

## Qualification

Compiled into qualified native client at exact pin; dependency, not a selectable app.

Source inspection, host tests, successful compilation, ROM image verification
and actual hardware/owner use are distinct. Detailed pedal/update/store, second
Mac, outage/hold/profile and full-image restoration checks must not be inferred
from another result. Public binary/license clearance is separate from source
publication. No private backups, runtime pairing state or test ZIPs are included
as approved public artifacts.
