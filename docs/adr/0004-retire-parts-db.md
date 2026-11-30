# ADR 0004: Retire parts-db in favour of Part-DB

Status: accepted, carried out on 2026-11-30 (phase P2 of the Part-DB migration).

## Context
Part-DB (an existing open-source parts inventory) replaces this app. parts-db was not in use and its data had no
value. Keeping it running next to Part-DB would cost memory and invite confusion between `/parts-db` and `/part-db`
in the gateway.

## Decision
1. **Remove before Part-DB arrives.** The gateway route, its upstream variable, its portal entry and its offsite
   backup path went first (gateway repository, part A), so the proxy never pointed at a missing container.
2. **No insurance copy.** The owner chose not to keep a last dump or data tarball; the data has no value.
3. **Remove everything of the app on the server**, checking every path against the app's own names:
   the user units (`parts-db-web` Quadlet, `parts-db-backup` service and timer), all `localhost/parts-db` images,
   the config folder with the secret env file, the management script, `/u01/apps/parts-db` and `/u01/data/parts-db`.
4. **Database last.** The `partsdb` database and role were dropped by the owner from the platform side, together
   with the platform's old `partsdb` dumps; only then was the Podman secret `partsdb-db-password` removed.
5. **Legacy rootful install** (disabled Quadlet file, root-only env folder, root image, old source folder in the
   admin home) was removed by the owner with sudo.
6. **Repository:** no code change. A retirement note in the README, then the repository is archived on GitHub.

## Verification (2026-11-30)
No unit, container, image, secret, listening port, folder or database of the app remains. The gateway, PostgreSQL
and the tax tool stayed healthy; `/parts-db/` returns 404 and the portal no longer lists it.

## Consequences
- The deployment playbooks, templates and ADRs 0001 to 0003 describe a system that no longer exists; they are kept
  as history only. Do not run `make deploy` or the other playbooks against the server.
- Removal is permanent; there is no rollback.
