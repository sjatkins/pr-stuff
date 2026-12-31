# Perilous Realms — Project State and Handoff

**Last updated:** 2026-12-29 (pr-be: breath for anyone and berserk on being hit, the stale Skills list closed, two old undefined names in characters.py fixed; 2026-12-28: the law and the arena (CORRUPT, crime.c found dead in the C and kept whole, arena deaths, the hourly arena monitor, PK_LOOT corpses; a running list of obfuscation-looking rules for Sam); the room specials and the remort system, which close the special procedures; the object specials; the scripted bosses; the guards; the service mobs; the generic fight specials; the bank room special and the reception; clan officer names and ranks, remove_junk; the auctioneer; boards as an item special, specials hook widened to items; porting rule reworded to one system at a time; the game loop's leftovers: item decay as per-item clock events (corpses rot and spill, phase-outs, biodegradable armour, lights burn out), idling (save, the void, arrest), the arena sweep, combo decay, fear decay, the rage/energy tic, the audio pulse, the idle-connection sweep and the status page; tests/test_loop_leftovers.py, 262 pass; shop.c and guild.c ported whole: `Shopkeeper` trades in its shop's room (buy sell value list browse, temper, "No magic here - kid!", goes home when idle), `Guildmaster` teaches (practice gain), the C's SPEC_CMD as `command.claimed_by_special` before any command is parsed; a Shop names its keeper kind by class (`Shop.keeper`, tools/migrate_shops.py, 63 shops); the sector asked as gate and price (`Sector.bars` / `cost_for`) instead of the C's refusal by a missing cost; tests/test_shops_guild.py, 252 pass; character creation: `new` at the login makes an account, the menu's C makes a character by the C's three methods (class, standard, rolling), `Player.create` and `Player.start` (do_start at the first entry), drafts on the connection so nothing is stored until the last answer, tests/test_creation.py; the store now imports every class module at connect and maps all 8,700 classes (the server had known 86 item kinds), classes register at definition; 2026-12-21: the cache is the world and `store.commit()` the only write, at the C's save points (quit, link loss, death, save, mail, passwd, zone reset, shutdown); objects enter the cache at construction, deletion is a cache state with a cascade through `propagate_delete`/`delete_if_unrelated`, per-object save gone; no recency list: the committing pulse wipes the cache whole at its end, clock events hold (id, method name), `abort` wipes discarding, players held by id in connection and engine; Passage and Door built: Passage (1-2 embedded Exit ends, `connects` two rooms) and Door (`door_of`, one state both ends) replace the Exit collection, db migrated by tools/migrate_passages.py (39,007 passages, 1,124 doors; old Exit collection kept until `--drop`); other.c and cmds3.c ported whole via tools/cfunc.py, tools/pysyms.py for names the graph skips, graphify Claude hooks installed in pr-stuff; 2026-12-19: zone resets as StockRule objects on rooms, the stock command, database migrated; 2026-12-18: the hourly update and mob turns, calendar and weather, commands fighting, speech, settings and groups, information; detritus search 2936b8e8 live on production)
**Goal:** revive Perilous Realms (`pr3`) and package it as an installable
Docker image for its maintainer, preserving the existing player base.

A new session can start from this file alone. Turn-by-turn records are in
`transcript.md` (the 2026-09-18/19 packaging session) and
`explorations/102626.md` (the 2026-09-27 data-extraction session).

---

## 1. Layout

```
~/work/pr-stuff/
├── src/         git@github.com:cabarius/pr.git        — server source (private)
├── world/       git@github.com:cabarius/pr-world      — world data sources
├── live/lib/    NOT in git — runtime data directory
├── py_json/     uv project: world + player sources -> out/*.jsonl (§12)
├── py-pr/       uv project: pydantic models and coded enums over that JSONL
├── explorations/  per-type org notes on the game data, session transcript
├── graphify-out/  graphify knowledge graph of src/ + world/
├── FUTURE.md    out-of-scope rearchitecture notes (property graph, Mongo)
├── README.md    the collaborator recipe: clone, setup_pr_home.sh, PR_SERVER_SCRIPT
├── transcript.md
└── SUMMARY.md   (this file)
```

`pr-stuff/` is itself a git repo, `sjatkins/pr-stuff` on GitHub
(`origin/main`). **Intended to move to `cabarius/pr-stuff`** once the owner
creates an empty repo there: `git remote set-url origin
https://sjatkins@github.com/cabarius/pr-stuff.git && git push -u origin
main`, then fix the clone URL in README.md. Sam lacks permission to create
it (2026-09-28). `src/`, `world/`, `live/`
and the `players_*.tar` backups are ignored; the JSONL output is committed
so it need not be re-extracted.

`live/` is untracked by design: mutable runtime state belonging to neither
repo. Both repos reference it by **relative path**, so the directory names
matter:

- `world/lib` is a symlink to `../live/lib`
- `world/compile` writes to `../../live/lib` (hardcoded, no override)
- `world/tran` is a symlink to `../src/tran/tran`

This layout dates to at least 2014 (see `src/README.macos-xcode-2014`).

---

## 2. How the server finds its data

`pr3` **chdirs into its data directory** and opens everything relative to it:

| what | where |
|---|---|
| default data dir | `"lib"` — `DFLT_DIR`, `h/const.h:1439` |
| override | `-d <dir>` — `main.c:181` |
| chdir | `main.c:250` |
| player index | `"players.new"` — `PLAYER_FILE`, `h/const.h:1455` |
| account index | `"account.list"` — `db.c:589`, and `popen("wc -l < account.list")` at `db.c:187` |

`src/lib` in the repo is a **stub** containing only `motd.c`. Always run with
`-d ../live/lib`.

### Directories the server does NOT create

It creates `WorldSave`, `account` and `stash` on demand, but `RoomSave` and
`WorldSave/Misc` are opened with plain `fopen()` (`room.save.c:151`,
`world.save.c:115`) and must exist beforehand.

### The `exit(1)` trap

`db.c:288-292`: when `WorldSave/Misc/limited.obj` exists,
`bypass_scan = LoadLimitCount()` is true and the server takes a fast-boot path
that **requires** `players.new` and calls `exit(1)` when absent. `limited.obj`
is written on every clean shutdown — so a world with no player index boots once
and dies on the second run with `No player files.`

---

## 3. Building

**Use `makefile.linux`.** The default `makefile` is the macOS/Xcode build
(`-framework Ruby`, `/System/Library/Frameworks/Ruby.framework/Headers`) and is
the cause of any `fatal error: ruby.h: No such file or directory`.
`makefile.linux` compiles with `-DNO_RUBY`; **Ruby is not needed anywhere**,
including for `tran`.

```sh
cd pr
make -f makefile.linux serverversion   # MUST come first -- see below
make -f makefile.linux pr3
make -f makefile.linux -C tran      # needed by world/compile
make -f makefile.linux -C Zone      # builds `syntax`, needed by ZONE/compile
```

**`serverversion` is not optional in a clean tree.** It is the only target that
compiles `O/version.o`, which the `pr3` link line requires. `pr3`'s own
`version` prerequisite (`makefile.linux:151`) is a no-op on every host but
`demon`, and `serverversion` (`:156`) is reachable only from `all`. A tree that
has ever run `make all` keeps `O/version.o` and hides this; a fresh clone fails
with `clang: error: no such file or directory: 'O/version.o'`.
(Verified 2026-09-19 in a clean container build.)

**Do not use `make -f makefile.linux all`.** Its `subproj` target also builds
`trident_client`, whose Makefile hardcodes `/usr/local/liboqs/lib64` and
`/usr/local/openssl/lib64` — valid only on the host named `demon`. It fails
with `/usr/bin/ld: cannot find -loqs`. `pr3` is already linked by that point,
so the failure is cosmetic, but it makes CI red for no reason.

`pr3` links the **prebuilt** `trident_libs/*.so` committed to the repo, via
`-Wl,-rpath,'$ORIGIN/trident_libs'`. No system liboqs required.

**But those prebuilts set a glibc floor of 2.38.** `trident_libs/libcrypto.so`
needs `__isoc23_strtol@GLIBC_2.38`; the other `.so` files need only 2.34.
Debian **bookworm ships glibc 2.36 and cannot link `pr3`**:

```
/usr/bin/ld: trident_libs/libcrypto.so: undefined reference to `__isoc23_strtol@GLIBC_2.38'
```

Use **trixie** (glibc 2.41) or newer; on trixie the runtime OpenSSL package is
`libssl3t64`, not `libssl3`. Anything older needs liboqs and OpenSSL built from
source instead. (Verified 2026-09-19.)

Note `makefile.linux` branches on `HOST=$(shell hostname -s)`; the `demon`
branch uses `/usr/local` paths. Any other hostname (including a container) gets
the portable bundled-libs path, which is what we want.

Build deps observed sufficient on Debian trixie:
`make clang gcc bison flex hostname libssl-dev libsqlite3-dev libzstd-dev
libcrypt-dev`. `Zone` needs bison/flex because its generated `parser.c` and
`scanner.c` are gitignored.

---

## 4. World data

```sh
mkdir -p live/lib
cd world && ./compile
```

Runs `tran` and per-directory `compile` scripts over `SECT/ ROOM/ ZONE/ MOB/
OBJ/ RACE/ SHOP/ CLAN/ ITEM_SETS/ SKILL/` and copies results plus `CLASSES/`,
`HELP/` and `MISC/*` into `../../live/lib/`.

`MISC/termcap` arrives in that last step. Skipping this gives
`termcap: No such file or directory` at `Boot db -- BEGIN` (`termcap.c:82`).

---

## 5. Players and accounts

**One account owns many characters.**

- **Account** — `acct_data`, `h/structs.h:783`; file at
  `account/<first-letter>/<name>` (`account.c:21`). Holds the **password**,
  email, balance, warehouse, ignore list, `char_list[]`, `num_chars`.
- **Character** — file at `stash/<first-letter>/<name>` (`player.save.c:49`);
  points back via `account_name` (`h/structs.h:742`).
- `char_account_valid()` (`account.c:298`) requires both directions to agree.
- Because the password is account-side, **characters and accounts must be
  restored together.**

### Current state of `live/lib`

Restored from `src/backup/PR-players-120829.tgz` (August 2012):

| | |
|---|---|
| characters in `stash/` | 577 files |
| accounts in `account/` | 136 files |
| `players.new` | 556 entries |
| loaded at boot | **554 players** |

The 2012 files load cleanly against `CURRENT_PLAYER_FILE_VERSION 6` — no
version errors, no `Invalid account` warnings.

Unresolved (minor): 556 entries vs 554 loaded. One entry, `suzie`, has no file
in `stash/s/`; the second discrepancy was never chased down.

### Restoring from backup

`backup/PR-players-*.tgz` is self-contained — characters, accounts,
`LockerSave`, and both indexes. But the indexes sit one level too deep for
where the server looks:

```sh
cd live
tar xzf ../src/backup/PR-players-120829.tgz --exclude='._*'
cp lib/stash/players.new    lib/players.new
cp lib/account/account.list lib/account.list
```

**`backup/PR-lib-*.tgz` must NOT be untarred over `live/lib`** — it is a full
2012 snapshot including 2012-vintage `world.out`, `mob.out` and `obj.out`,
which would clobber freshly compiled world data. Extract selectively (boards,
lockers) if needed.

---

## 6. Running

```sh
cd pr
./pr3 -d ../live/lib
```

Port **5024**. Flags (`main.c`): `-d <dir>` data directory, `-a <port>`
additional port, `-s` suppress special routines.

Benign boot messages, all optional files: `no-new`, `wizlocked`,
`always-sites`, `Directory UPDATE cannot be opened`, `NNNN.board does not
exist`, `Rooms N-M outside any zone`, `sh: line 1: account.list: No such file
or directory` (only on a world without accounts).

---

## 7. Git state

Both repos are on branch **`sam_build`**, pushed to `origin`.

**`pr`** — two commits ahead of `master`:

| commit | contents |
|---|---|
| `7732ab5` | `README.md` (new Linux build/run doc); `makefile.linux` — dropped `-L/usr/lib` from `LIBS` (this change was already uncommitted in the working tree, not authored here) |
| `c70b7dd` | `README` → `README.macos-xcode-2014` (git mv), plus a pointer to it from `README.md` |

**Uncommitted in `pr`:** `Dockerfile`, `docker-entrypoint.sh` — see below.

**`world`** (the pr-world repo) — branch `sam_build` created and pushed, **no commits**; working
tree clean. Nothing from this work touched that repo; all generated world data
went to `live/lib`, outside both repos.

Note: `sam_build` did not previously exist in either repo, locally or on the
remotes, despite an expectation that it did. If a `sam_build` was created
elsewhere (another machine, the GitHub web UI), expect a divergence.

### GitHub credentials

`~/.git-credentials` now has two `github.com` lines, `sjatkins` and `sjasoft`.
Two hazards learned the hard way:

- **`credential.useHttpPath=true` breaks host-only credential lines.** It was
  set during this session and caused authentication to fail with a valid token;
  it has been unset. Do not re-enable it without also adding per-path lines.
- **`git-credential-store` deletes lines silently.** On a rejected credential
  git calls the helper's `erase` and the line is removed from the file with no
  message. A hand-added line that "disappears" means the token was rejected.
  Validate first: `curl -s -H "Authorization: Bearer $TOK" https://api.github.com/user`.

---

## 8. Docker — built, run and verified (2026-09-19)

Image builds clean and the server accepts connections:

```
Welcome to Perilous Realms...
Revision: PR3.001.386 (22379a5acdad)
login:
```

First run seeded 556 index entries and loaded **554 players**; second run
logged `existing player database found, not seeding` and booted through the
`limited.obj` fast path without tripping the `exit(1)` trap. SIGTERM saves
players and world. Image size 373MB.

```sh
cd ~/work/pr-stuff
docker build -f src/Dockerfile -t pr3 .
docker run -d --name pr3 -p 5024:5024 -v pr-data:/data/lib pr3
```

Docker access on this host needed `usermod -aG docker samantha` plus
`systemctl enable --now docker` — Omarchy creates the `docker` group and
installs the unit but enables neither.

### `.dockerignore` — required, and unversioned

`pr-stuff/.dockerignore` keeps host-built artifacts out of the builder. Docker
preserves mtimes, so without it `make` sees objects newer than their sources,
skips the rebuild, and the image ships binaries linked against the host's
glibc. **It lives in `pr-stuff/`, which is not a git repo, so it exists only on
this machine.** CI does not need it (a fresh checkout has no artifacts).

Three traps found writing it, all of which produce confusing failures:

- **Do not exclude `*.a`** — `src/trident_libs/libtrident_engine.a` is a
  committed prebuilt that `pr3` links, not a build artifact.
- **Do not exclude `world/*/*.out`** — `ROOM/sector.out` is a *symlink* to
  `../SECT/sector.out` which the ROOM stage opens directly; excluding it gives
  the opaque `Can't boot sectors... dying`. All eleven `.out` files are
  regenerated by `compile`, so stale copies are harmless anyway.
- **`h/fcns.h`, `proto` and `Zone/parser.c` are deliberately NOT excluded**
  though git ignores them. Their regeneration in a clean tree is unverified;
  shipping them keeps the image build off that unknown. A CI build from a fresh
  checkout will exercise the real path.

- `src/Dockerfile` — multi-stage, Debian bookworm-slim
- `src/docker-entrypoint.sh`

### Design

**Builder stage** installs its own toolchain, `COPY`s both repos from a context
rooted at `pr-stuff/`, builds `pr3` + `tran` + `Zone/syntax`, then runs
`world/compile`. Nothing comes from the host.

**Build context must be the parent directory**, because `world/compile`
hardcodes `../../live/lib` and `world/tran` symlinks into `../src/tran/`:

```sh
cd ~/work/pr-stuff
docker build -f src/Dockerfile -t pr3 .
```

**Runtime stage** carries `pr3`, `trident_libs/`, compiled world data at
`/opt/pr/world/` (immutable), and an unpacked player snapshot at `/opt/pr/seed/`.
Runs as a non-root `pr` user. State volume at `/data/lib`.

**The core design problem:** `live/lib` mixes derived data (rebuilt from
sources — `world.out`, `help`, `termcap`) with mutable state (`stash/`,
`account/`, `RoomSave/`, `players.new`) in one flat directory. So the volume
cannot simply be mounted over it. The entrypoint merges the two at startup:

1. **Seed players only if the volume has none** — checks for a non-empty
   `players.new` or any file under `stash/`. If players exist it logs
   `not seeding` and leaves them alone, so upgrading the image never clobbers
   live player data.
2. Create `RoomSave`, `WorldSave/Misc`, `account`, `stash`.
3. Copy top-level regular files from `/opt/pr/world` into the volume — derived
   data, image is authoritative. Subdirectories are untouched.
4. `touch players.new` if still absent.
5. `exec ./pr3 -d /data/lib`

Build args: `--build-arg PLAYER_SEED=backup/PR-players-YYYYMMDD.tgz` for a
newer snapshot, or `PLAYER_SEED=` for an image with no players.

Caveat documented in the entrypoint: the world refresh overwrites `motd`, which
is compiled from `world/HELP/motd`, so in-game edits to it do not survive a
restart.

### Note on the second run

The fast-boot path does not print `There are N players`; that line appears only
on the first, scanning boot. Its absence on run two is expected, not a
regression. The failure to watch for is `No player files.`

### Immediate next step

GitHub Actions (§9). The build recipe above is now verified end to end, so the
workflow can encode it directly.

---

## 9. Then: GitHub Actions

Decided order was Dockerfile first, Actions second. The workflow should
`actions/checkout` both repos side by side and build with the workspace root as
context — no in-Dockerfile cloning, no secrets, and the same Dockerfile works
locally. A plain `make -f makefile.linux pr3` compile smoke test falls out of
it for free.

---

## 10. Known bugs, not fixed

- **`fopen_mkdir()`, `world.save.c:142`** — returns `NULL` when `mkdir` fails,
  including with `EEXIST`. It would therefore succeed for the first file
  created in a directory and fail for every one after. Currently **nothing
  calls it**, so it is latent. The in-source comment acknowledges the missing
  `EEXIST` check.
- **`trident_client/Makefile`** hardcodes `/usr/local/liboqs/lib64` and
  `/usr/local/openssl/lib64`, breaking `make all` on every host but `demon`.
- **`world/compile`** hardcodes `../../live/lib` with no variable to
  override, which is what forces the Docker build context to be the parent
  directory.
- **`makefile.linux:110`** — the `pr3` target links `$Oversion.o` but does not
  depend on anything that builds it. Its `version` prerequisite is a no-op off
  `demon`; the real rule is `serverversion`, reachable only from `all`. So
  `make -f makefile.linux pr3` cannot succeed in a clean tree. Worked around by
  calling `serverversion` first rather than fixing the makefile, since no
  source changes were in scope.

No source files were modified in this work beyond the README rename; all
breakage encountered was missing runtime state, not code.

---

## 11. Remit, and decisions made 2026-09-19 (evening)

**The remit is packaging only:** get Perilous Realms running nicely in Docker
on some host, in a form the *singleton maintainer/improver* can comfortably
work on. Rearchitecture (real database, admin CLI, Python port) is explicitly
out of scope for now. Context on it is recorded below so it is not re-derived.

### How the maintainer edits the world today

Two routes, and they interact badly:

- **Source route (authoritative):** edit the brace-syntax text under
  `world/ROOM/*.room`, `MOB/*.mob`, `OBJ/`, … then `world/compile`,
  then restart. The whole world pipeline needs only `tran`, `Zone/syntax`,
  `sh` and `cp` — **no C compiler**.
- **In-game route:** `redit` (`redit.c:902`), `rdig`, etc. edit `room_data`
  **in memory only**, and the save files do not carry definitions. `WriteRoom`
  / `ReadRoom` (`room.save.c:27`, `:55`) persist only runtime **state** — door
  states that differ from default, mobs present, objects present,
  `room_flags` — onto a room that must already exist from `world.out`. Name,
  description, exits and extra descriptions are never saved. So `redit desc`,
  `redit name` and `rdig` are **lost on every restart, in every room**; only
  `redit flags` survives. `redit` is a prototyping tool; the definition must be
  transcribed into the `.room` source (or exported with `room2tran`) to stick.
  `SaveZone()` → `WorldSave/zone.N` (zones with a `save (lo-hi)` range; 119 of
  136) and `SaveRoom()` → `RoomSave/<vnum>.room` (rooms flagged `AUTOSAVE`) are
  the two state-snapshot mechanisms; both load after `world.out` at boot.
- `room2tran` (`makefile.linux:131`, not built by default) converts live rooms
  back to `.room` source syntax — the bridge from in-game building to the repo.

### Docker consequences

- In-game **state** (contents, mobs, doors, flags) persists across container
  restarts and image upgrades: `WorldSave/` and `RoomSave/` are subdirectories
  of the volume and the entrypoint only refreshes top-level files. In-game
  **definition** edits never persisted anywhere, in any deployment — see above.
- Source edits currently require a full image rebuild, because `world.out` is
  baked in and re-copied over the volume on every start. The runtime image has
  no sources, no `tran`, no compiler, no editor — that is a choice in the
  Dockerfile's runtime stage, not a Docker limitation.

### Decided: a `pr3-dev` image alongside `pr3`

- `pr3` — unchanged, 373MB, what gets deployed.
- `pr3-dev` — the builder stage plus `git`, an editor, and both repos **with
  `.git` history** (56MB + 25MB), so the maintainer can edit, `compile`,
  restart, `make`, and `git commit && git push` from inside the container.
  ~1.2GB; fine for a dev image.
- Needs: `.dockerignore`'s `**/.git` exclusion made stage-conditional; a
  `PR_REFRESH_WORLD` gate in the entrypoint so a world compiled in-container is
  not clobbered on restart; `pr` user created with `--uid 1000` so bind-mounted
  host checkouts have matching ownership.
- Push credentials come in at **run time** only (`-v ~/.gitconfig:...:ro`,
  `-v ~/.git-credentials:...:ro`, or SSH agent). Never baked:
  `~/.git-credentials` holds plaintext tokens for two accounts.

**Not yet implemented.** Still open after it: the GitHub Actions workflow (§9).

### Things found in `world` (pr-world) that nobody had noted

- `DOCS/` (21 files) is the **builder documentation** — `configflags.txt`,
  `skills-spells-profs.txt`, `ClassAbilities.txt`, `backplot.txt`, maps. Much
  of it is `.rtf` / `.xlsx` / `.ods` / `.numbers` from the macOS era; the
  important ones should be converted to text for the maintainer.
- `DOCS/scripting-example.lua`, plus `PRLib/interpreter.c` / `Proc.c` /
  `GEN_proc_table.c` and the dead `-DNO_RUBY` paths: at least two prior
  attempts at an embedded scripting engine.

### Context for the eventual rearchitecture (out of scope)

- `PRLib/fields.c` holds **17 declarative `Schema` tables** (room, mob, obj,
  `char_data`, clan, race, shop, skill, item_set…) and `PRLib/Schema.c` is a
  generic read/write/reflection engine over them. `tran` uses them to parse the
  text sources. A database backend would be a new backend against this
  existing data model, not a rewrite — but the migration to it is half-done
  (see the hand-rolled `switch` with `InitWithSchema` grafted in at
  `sector.c:37`).
- The packed `.out` binaries are **derived** from text; a port never needs to
  read them. The only binary-only data is players/accounts in `stash/` and
  `account/` (`player.save.c`, described by `char_data_fields`) — one careful
  decoder, run once as a migration.
- `-lsqlite3` is linked only for `trident_libs`; the MUD itself uses no
  database.
- Sam has a **2023 Python port** (partial; converts some but not all of the
  data; Mongo was the storage idea at the time). It is **not on this machine**
  — to be pulled in separately.


---

## 12. Data extraction and models (2026-09-27/28)

Separate from the packaging remit. Motivation (Sam): the game is "weirdly
file and binary file based"; the goal is a Mongo database with a collection
per type. Details and caveats per type are in `explorations/*.org`.

### `py_json/` — sources to JSONL

`uv run world2jsonl` writes one JSONL file per type into `py_json/out/`.
`src/prworld/tranparse.py` reimplements the text side of `src/tran/tran.c`
(`#include`, `#define`, `#offset`, `@macro`); `schemas.py` transcribes the
`Schema` tables in `PRLib/fields.c`; `names.json` (from `tools/gen_names.py`)
carries the C name tables; zones and classes have their own parsers.

| type | records | checked against |
|---|---|---|
| rooms | 26,287 | `world.out` (vnum sets match, `tools/check_bin.py`) |
| mobs | 3,450 | `mob.out` |
| objects | 4,855 | `obj.out` |
| shops / races / sectors / clans / item_sets | 63 / 54 / 84 / 29 / 85 | their `.out` files |
| zones / classes / effects / skills | 129 / 40 / 2 / 1 | text only, no binary |
| players / accounts | 697 / 279 | `players_2026-09-23.tar` |

Players and accounts are the hand-coded binary formats of `player.save.c`,
`account.c` and `objdb.c`, transcribed in `players.py`; field sizes come from
`player_layout.json`, generated by compiling `tools/layout.c` against the
server headers (rerun if `structs.h` changes). Password hashes are dropped
unless `--include-secrets`; emails, real names and last login sites are kept
(private repo). The one unparsed account, `account/a/alcanzar`, is a player
file saved in the wrong directory.

Decisions made deliberately, do not revisit without asking:
- Every schema key is present on every record, `null` when unset. Kept on
  purpose for the pydantic work, even though Mongo does not need it.
- Parenthesised values `field ( 10 )` are accepted; `tran` drops them, so
  the JSON is more complete than the binaries there.
- Apply blocks are dicts; repeated numeric applies are summed.
- Work from the tar and the C source only; `live/lib` is off limits.

### `py-pr/` — pydantic models

`src/classes.py` has one model per extracted type plus models for structures
nothing extracts yet (lockers, warehouses, world save, boards, auctions, help,
socials, reference tables). `src/names.py` is generated by
`tools/gen_enums.py`: code tables are `StrEnum`s carrying `.code`; the 18
bit tables are `enum.Flag` classes (`CodedFlag`) whose members carry the
game's label, with list-of-names only at the JSONL boundary. `ItemType` is a
class hierarchy dispatched on kind; positional int lists became named models
(`Dice`, `Defense`, `HitPoints(current, rolled)`, `Pool(current, bonus)`).
`uv run python tools/validate_jsonl.py` validates all fourteen files.
`extra="forbid"` catches drift between extractor and models.

Two C name-table errors are corrected in `gen_names.py` (`NAME_FIXES`):
immunity bit 19 is `magic` (IMM_MAGIC), and action bits 14/15 are
`polymorphed-self` / `polymorphed-other`. No data uses them.

### Facts learned about the game (see the org files)

- A saved object is a full copy; the vnum is a join key the runtime never
  dereferences. `.out` edits take effect only on restart.
- Zones populate rooms: one-minute tick, `find_zone` returns the first zone
  in `zone.list` order containing the vnum, overlaps only warn.
- Locker = object 10100, a communal chest in a clan room, backed by
  `LockerSave/`. Warehouse = bank storage on the character (50) or account
  (500), reachable only via the banker special.
- "Damage type" is one shared attack-type numbering (spells, weapon types,
  room hazards, skills, proficiencies); modelled as `AttackType`.

### Open items

- Dockerfile and entrypoint exist only on `src` branch `sam_build`
  (f5271fbc), never merged to `master`. `pr3-dev` image and GitHub Actions
  still unbuilt (§9, §11).
- 13 players have no level or class (abandoned creations); 83 spell entries
  numbered 242–246 lie above the named spell table and are kept as `#N`.
- Affect bits 38/39/46 and immunity bit 5 have no names in `constants.c`;
  emitted as `bitN`.
- Nothing has been loaded into Mongo yet.


---

## 13. Local build with production players, and the production host (2026-09-28)

### Building master on this machine

`src` master no longer links Trident (removed on production 2026-09-24,
commit a7ae330; `src/notes/2026-09-24-rebuild-and-trident-removal.md` is
the record). The link line is now just `-lPR -lcrypt -lm`, so §3's glibc
2.38 floor and the bookworm/trixie note apply only to `sam_build`.

The §3 recipe still holds (`serverversion` first, then `pr3`, `tran`,
`Zone`). One trap found and fixed: `Zone/makefile.linux` called gcc with
no `-std`, and gcc 15+ defaults to C23, where `bool` is a keyword and
`h/compat.h:27` `typedef char bool;` is an error. It now pins
`-std=gnu11` (94876a77 on `src` master, verified with a clean rebuild
from the grammar sources). `setup_pr_home.sh` therefore builds cleanly on
a current toolchain.

### Player data

Production players were restored from `players_2026-09-23.tar` (kept at
`pr-stuff/`, gitignored): 697 characters, 280 accounts, both indexes
inside the tar at `stash/players.new` and `account/account.list`, copied up
one level exactly as in §5. All 697 load; no invalid-account warnings.

`account/a/alcanzar` is **a character save, not an account record** (3,370
bytes, February 2023, player-file signature), sitting beside the real
character in `stash/a/alcanzar`. It is the same on production, so that
account entry has been broken for over three years. Not touched.

### The crash, and the fix (merged to `master`)

With these players, boot segfaulted in the `boot_players` scan, first in
`reset_and_apply_item_set_bonuses` (handler.c) and, after fixing that, in
`reset_and_apply_remort_bonuses`. Both had the same loop: walk
`ch->affected`, and on the first match call `affect_from_char`, which
frees every node of that type, then read `caf->next` from the freed node.
`affect_from_char` already removes all matching affects in one safe pass,
so each loop became a single call. Commit e9c14de8, rebased and
fast-forwarded onto `master` and pushed; the branch is deleted.

The path runs on every login, remove and quit by a player with set gear or
remort bonuses (257 of 697 players carry those affects), and during every
boot scan. **Production has run this code for years without crashing.**
The only build-environment difference found is glibc: production is
Debian 13 / glibc 2.41, this machine glibc 2.44; compiler (clang) and
makefile flags are the same. That is inference, not proof; an
AddressSanitizer build would show every such read at once.

`src` is on `master` at e9c14de8. The game runs here from that binary:
`./pr3 -d ../live/lib`, port 5024. **Production still runs the old code**
(started 2026-09-25, before the fix); it needs a pull, rebuild and restart
to pick it up.

### Production host (`pr3-pr` in `~/.ssh/config`, user `pr`)

Surveyed read-only. Nothing there was changed.

- Debian 13, glibc 2.41, clang. Game at `~pr/live/pr3`, data `~pr/live/lib`,
  run as `pr3 -p 179 -d /home/pr/live/lib -a 5024 2150`. Up since
  2026-09-25 02:21 as of the survey.
- **No systemd unit and no cron runs or restarts the game.** The `pr` user
  has no `crontab` command; `/etc/cron.d` has only the distro entry; no
  timers. `~pr/scripts/cron/check_and_restart_pr_server.sh` exists but
  nothing invokes it. A unit Sam recalls adding is not present.
- **Backups:** `~pr/scripts/cron/backup_players.sh` tars `stash` and
  `account` from `live/lib` into `~pr/Backups/players_<date>.tar.gz`;
  `backup_full.sh` tars all of `lib` as `full_backup_<date>.tar.gz`.
  1,995 files there. Player backups run daily until 2026-03-08, then
  nothing until 2026-09-20..23, consistent with being run by hand.
  Monthly full backups exist through at least 2025-01.
- `~pr/scripts/` was not under version control. Now copied into
  `pr-stuff/scripts/` (see below).
- Production's `live/pr3` is a hand-made symlink into `src/`, and the
  restart script launches `live/PR_SERVER_SCRIPT` in a screen session.
  **`PR_SERVER_SCRIPT` is still only on the host**, not in the copy.
- The host is a lineage of snapshots: the 09-24 rebuild copied the previous
  install and rebuilt the source in place, so hand-set things (the symlink,
  the scripts, the stray `alcanzar` file) carry forward.

### What live/lib holds beyond the player tar

The tar covers `stash/`, `account/` and the two indexes only. Also player
state, not in the tar: `LockerSave/` (clan lockers), `WorldSave/zone.N`
and `RoomSave/` (room contents), board files, the auction file, and
`PURGED/` (deleted characters/accounts, moved there by a shell `mv` the
server never creates the directory for). `full_backup_*.tar.gz` covers all
of it.

### Ops scripts, now in git (`pr-stuff/scripts/`)

Copied from production, then made portable. Commits 919ec43, 2a80561 and
3913d6e are the verbatim copies (`~pr/scripts/`, `live/PR_SERVER_SCRIPT`,
and the scripts that lived *inside* `live/lib`); cf1423a, 0b2f743, 0e16692
and 4b29ced are the rewrites.

**`PR_HOME` convention.** Every script starts with
`PR_HOME="${PR_HOME:-$(pwd)}"` and resolves `src/`, `world/`, `live/`,
`scripts/` and `Backups/` from it; `PR_LIB` (default `$PR_HOME/live/lib`)
is the data directory. On production `PR_HOME=/home/pr` reproduces the old
`$HOME`-relative behaviour. **Recommended practice (README):** export it
once in the shell profile to the checkout directory, so every script
works from anywhere including cron. Running from the checkout with it
unset also works; only someone with several checkouts sets it per
command. Children inherit both the variable and the working directory,
so no script exports it or changes directory. Reviewed all scripts
2026-09-28 for stale paths after the moves into `scripts/`.

| script | what it does |
|---|---|
| `setup_pr_home.sh [github-user]` | one command from empty directory to running-ready, no-op afterwards: clone `src`/`world` if absent (`https://USER@github.com` form only when a user is given), create the live tree and `Backups/`, `ln -sfn ../src/pr3 live/pr3`, link `millie_compile.sh` and `restart_pr_server.sh` into `PR_HOME` (as on production), build if `src/pr3` absent, `world/compile` if `world.out` absent, restore the newest `Backups/players_*.tar.gz` if `stash/` is empty, rebuild indexes. Never pulls. |
| `load_players_from_last_backup.sh [file]` | reverse of `backup_players.sh`: extract `stash/` and `account/` from the newest `Backups/players_*.tar.gz` (or `.tar`, or the given file) into `live/lib` and rebuild the indexes. Only ever restores into an empty `stash/`; refuses if players exist or `pr3` is running. Tested against the 09-23 tar in a scratch `PR_HOME`: all 697 player and 280 account files and both indexes byte-identical to `live/lib`. |
| `PR_SERVER_SCRIPT` | the launch loop the restart script runs under `screen`: calls `setup_pr_home.sh`, rotates `live/logs`, rebuilds indexes, runs `pr3 -p 179 -d live/lib -a 5024 2150`, relaunches on exit; `CLEAN_EXIT` / `BOOT_CLEAN` marker files |
| `pr_functions.sh` | sourced library: `rebuild_index`, `rebuild_locker_index`, `rebuild_indexes` (players.new, account.list, lockers.save from the directory listings) and `list_all_players`. Replaces `stash/build`, `account/build`, `LockerSave/build`, `stash/list_all_players.sh`, which were hand-written into the data directory in 2016/2023 and travel in every player tar |
| `restart_pr_server.sh` | stop the game (exact `pgrep -x pr3`), optional clean reboot (`-c`), start `scripts/PR_SERVER_SCRIPT` under `screen` (was `live/PR_SERVER_SCRIPT` on production), wait for the port. **Not for the local machine:** `screen` is not installed here and is not needed; start the local game directly from `PR_HOME` with `live/pr3 -p 179 -d live/lib -a 5024 2150` in the background and wait for "Entering game loop" |
| `cron/check_and_restart_pr_server.sh` | probe ports 5024 / 2150 for the banner, three tries 30 s apart, then run the restart script |
| `cron/backup_players.sh`, `cron/backup_full.sh` | `Backups/players_<date>.tar.gz` of `stash`+`account`; `full_backup_<date>.tar.gz` of all of `lib` |
| `cron/cleanup_core.sh` | delete `core.*` older than 175 days |
| `millie_compile.sh` | `git pull` in `world`, then `./compile` |
| `unpurge`, `extr` | 2006 single-player restore from a tar (default: newest `Backups/players_*.tar.gz`); interactive |
| `gen_defines` | 2006 perl: `#define`s from the `IMMORTALS` file; unused |
| `deprecated/`, `cron/us_debt.sh`, `db/` | old versions, a 2011 Ruby launcher, and an unrelated debt tracker; untouched |

**Index files are derived.** `players.new` and `account.list` are just
`ls` of the letter directories; the server only appends to them. After any
restore, `rebuild_indexes` (or a start via `PR_SERVER_SCRIPT`) regenerates
them. Verified: the function reproduces the 2026-09-23 tar's indexes
exactly. This is also why the misfiled `alcanzar` is in `account.list`.

**`setup_pr_home.sh` tested on an already set up `PR_HOME`** (here,
2026-09-28, game running): it skipped the clones, the build and the world
compile with a message each, created only `Backups/`, `live/lib/PURGED/`,
an empty `lockers.save` and the `live/pr3` symlink, and rewrote
`players.new` and `account.list` byte-identical (diffed against copies
taken first). It exposed one bug: with no lockers, `ls *.room` returns 2
and `set -e` made the script exit 2 after writing every index. Fixed in
`pr_functions.sh` (72752c1); rerun exits 0.

**Not yet exercised:** the fresh-directory path, clone and build.
Production already has `src/pr3`, so the build step is skipped there.

**Collaborator recipe:** clone `pr-stuff`, drop a `players_*.tar.gz` into
`Backups/` (gitignored), run `scripts/setup_pr_home.sh <github-user>`,
then `scripts/PR_SERVER_SCRIPT`. On this machine the 09-23 backup is at
`Backups/players_2026-09-23.tar.gz`.

**Still nothing schedules any of it** on production: no cron, no timer, no
unit. The auto-restart is the `while true` loop in `PR_SERVER_SCRIPT`.

## 14. Web access (https on 80/443) — direction chosen, nothing built (2026-09-28)

Goal: `https://<game-domain>` with a landing page and a game page showing an
optional generated picture of the player's current room above a terminal
widget that talks to the game.

How networking works now (`src/comm.c`): `setup_ports` opens one plain TCP
listener per port via `init_socket` (binds to `gethostbyname(hostname)`, not
0.0.0.0); `game_loop` is a `select` loop; `new_id` accepts and knows the
listening port; per-connection telnet negotiation (IAC DO LINEMODE at
connect, MXP offer if the client sends IAC) in `process_input`/`hello_new_conn`;
`write_to_conn` renders `#` colour tags per terminal type; `write_to_fd`
writes raw bytes. Nothing speaks TLS, HTTP or WebSocket.

Chosen shape (Sam, 2026-09-28):
- Caddy on 80/443 (TLS, Let's Encrypt): `/` → static React build (landing +
  game page with picture widget and xterm.js terminal widget); `/api/*` and
  `/ws` → FastAPI/uvicorn.
- FastAPI: `/ws` is a dumb asyncio relay to a dedicated game port on
  localhost (`-a 2151`); `/api/room-image/{vnum}` and
  `/api/zone-image/{zone}`, page falls back to zone on 404; other non-game pages as wanted.
- Game (small C change, not done): per-port "web" flag set in accept; on such
  connections skip telnet negotiation and, in `look_room` (`src/look.c:869`,
  the single room-display entry point), emit an OSC marker like
  `ESC ] 9001 ; room=<zone>:<vnum> BEL`. xterm.js `registerOscHandler` catches it
  in the browser and swaps the picture; nothing is shown in the terminal.
- Pictures: per zone (155) and per room where wanted.
  World has 26,284 rooms (10,001 sector "Prototype"), 5,450 distinct names.

Sketches in `explorations/http-server/`: Caddyfile, `tty_proxy.py`, `api_server.py`, `web/` (Vite + React + xterm.js). None run yet.
Production (checked as `pr`) has nothing on 80/443 and no active Caddy.

Rejected: TLS or WebSocket framing inside the C code; ttyd/websockify bridge
(no side channel for room id, though fine for a first plain-terminal demo).

## 15. Report: `show obj sword` shows no swords on production (2026-09-30)

Investigated from local source and production logs only (no production
source). Path: `do_show` (`src/show.c:663`) → `is_abbrev("obj","objects")`
gated on level ≥ I5 (2005) → `show_db` → `hash_iterate2(&obj_db,
print_index_data_name, sb, "sword")` → `str_str` (case-insensitive) on
`obj->name` (the keyword list) → `page_string`, 35 lines per page.
Command lookup is an exact match on "show" (`interpreter.c:101`).

Reproduced the core routine on the local build against a scratch copy of
`live/lib` under gdb (boot to `game_loop`, call `hash_iterate2` by hand):
returns 7,659 bytes of sword lines, first vnums 4, 5, 39, 43, 44, 45...
So search + data are fine here; obj count matches production (4,854).

Production log since the 2026-09-25 boot has no `show` command lines at all
(only players with the log flag are logged) and no errors, crashes or cores.
Reporter is Nitemare: level 2011 (game-written `lib/IMMORTALS` roster,
builder range 500000-999999), so the level gate is not it. Neither the
local object table (max vnum 257,005) nor production's zone list (129 zones
loaded, none above 257xxx) has anything in that range. In-game `oedit` only
modifies existing prototypes; nothing creates or persists new ones, so any
sword made in-game does not survive a reboot (last boot 2026-09-25 02:21).
Page height is validated 0-255, so the pager cannot be wedged by it.
Syn (I6, account crow) is the only logged session; no `show` lines.
Still unresolved; need the exact text Nitemare sees.

Side finding: `hash_find` (hash.c, commit 8c8b558b 2023 "possible fix to
last crash") stops at any chain entry with key 0, so a lookup that collides
with vnum 0's bucket can return vnum 0's data. Not the cause of this report.

Same immortal also reports `where <name>` returning nothing. `do_where`
(`src/cmds3.c`, subcmd CMD_OWHERE=35, level I5) walks `object_list`,
matches `str_str(obj->name, arg)` on the whole remaining argument
(`only_argument`), skips objects whose carrier fails `CAN_SEE`, and prints
"Couldn't find any such thing." when the string block is empty. Shared with
`show obj`: `only_argument` + `str_str` + string block + `page_string`.
Input assembly (`process_input`) drops control chars and bytes >127, so a
stray CR/tab cannot poison the argument; trailing spaces are kept but would
only thin the list. Dispatch passes `cmd_info[cmd].num`, so the subcmd is
right. Per-account/char command revocation exists (`cmd_ok`) but yields
"Pardon?", not an empty list. No cause found in code; the failure is
specific to this character or client. Next: exact transcript from Nitemare
(commands as typed and full reply), their client, and whether Syn (I6) gets
results for the same `show obj sword` / `where sword`.

Reproduction with Nitemare's own data (2026-09-30): booted a scratch copy of
`live/lib` under gdb, loaded the character with `load_char` and account
`bun` with `load_acct` (no password involved), attached a fake connection,
and called `do_where(ch,"sword",35)` and `do_show(ch,"obj sword",0)`. Both
return full results (where: swords on mobs with vnums; show: the 4, 5, 39...
list). Character: level 2011, page_size 0, invis_level 0, no revoked
commands on char or account, `cmd_ok` true for both. So code + world data +
this character (as of the 09-23 backup) all work here. Whatever fails on
production is in its runtime state, its compiled world files, or its binary,
none of which can be checked from logs, and the logs record nothing.
Sam: no transcript obtainable; Syn considered too low level to compare.

Correction (2026-09-30): I earlier said Nitemare's commands are not logged.
Wrong: production has 15,174 Nitemare lines across 2,852 log files. Their
commands (`[bun]{room}Nitemare:cmd`) were logged up to 2022-10-12; since
then only events (link loss/reconnect, board/account admin). Last logged
`show`/`where` by Nitemare: 2020. So no Sept-2026 evidence of either
command either way. Sept 2026 lines: logins from 94.5.223.226 /
82.132.x / 195.89.130.8, account deletes (hutt, huttan) on 09-22, board
removal on 09-21, and "Nitemare tried to make Calista implementor" on 09-22
14:38:30 followed by a dropped link (same on 03-08 for Countess). That comes
from `do_set` level I10/I11 in `wizard.c:1027`: actor not in a hardcoded
name list gets host-wizlocked and disconnected; the list said "Bunta" until
commit b7bffd4a (2026-09-24) changed it to "Nitemare", so pre-09-25 binaries
kicked Nitemare for it. No "Reject from" lines followed (wizlock toggles, and
no `wizlocked` file existed at the 09-25 boot). Production booted 7 times
between 09-19 and 09-25 (new-host migration). "mod 40 out of range 0 and
37" is logged at Nitemare's login on production and when loading the
character locally: an apply/affect index the current tables do not know.

Resolution (2026-09-30): the reporting player's immortal character is Bun,
i.e. Bunta (level 2011 in Jan 2026, 2010 in Mar 2026), not Nitemare
(same person, account bun). Local `logs/` (2,852 files, a copy of
production's) shows on 2026-09-22 04:04:33: "Bunta deleted", "Bunnyboo
deleted", "Account huttan deleted", "Nitemare deleted account huttan".
Bunta lived on account huttan; deleting the account deleted the character.
No `bunta` player file exists in the 09-23 backup or on production now, and
Bunta is absent from the game-written IMMORTALS roster. `load_char` on the
backup returns -1; running `show obj sword` as that empty character prints
the Usage list, `where` nothing. A new level-1 cleric "Buntie" was created
on 09-22 13:21. So `show`/`where` "fail" because the character running
them is no longer an immortal (or is a fresh mortal): `show` needs I4,
`show obj` I5, `where` I5. Fix is administrative: restore Bunta from a
pre-09-22 player backup (Backups/players_2026-09-20..21) or re-advance a
character; no code bug. Note `logs/*2026*` matches 4 old files by name
substring (YYMMDD naming); 2026 logs are `logs/26*.log`.

Correction: "Bun" is the account, not a character (no character Bun
exists anywhere). Account bun (loaded via `load_acct` in the gdb sandbox,
char list only) has 17 entries: Nitemare (x2), Kazin, Quorra, Calista,
Druna, Jet, Fae, Fay, Ichika, Belle, Belletwo, Clara, Gwen, Roux, Elza,
Bumble; player files in the 09-23 backup exist for nitemare, calista,
bumble, gwen, roux, elza. Only Nitemare is an immortal (2011). Calista is a
level-496 Paladin with per-character granted commands "goto, restore,
chat, transfer" (logged at each save), active 09-21/22, and on 09-22
14:38 Nitemare tried to set Calista to I10/I11 and was kicked by the old
Bunta-only guard. So if the player runs `show`/`where` as Calista, both
answer "Pardon?" (not granted, level < I4/I5). Likely resolution: advance
Calista (now possible with the 09-25 binary) or grant `show` and `where`.
The Bunta deletion note above stands as a fact but is not this report.

Telnet-faithful reproduction (2026-09-30): a sandbox instance runs from
`src/pr3 -d <scratchpad>/gdblib 2151` under gdb (scratchpad = the session
dir under /tmp/claude-1000/-home-samantha-work-pr-stuff/<session>/).
`gdblib` is a copy of `live/lib`; in that copy only, account bun's password
was set to "x" via the game's own `load_acct`/`save_acct` (script
`setpw.gdb`). `tclient.py <host> <port> <lines...>` is a scripted telnet
client (strips IAC, prints everything). Logged in as bun → `l nitemare` →
`show obj sword`: full paged list, identical to production's expected
output. Observed: a command typed while the pager is waiting at "[Press
return to continue, q to quit]" is consumed by the pager and never runs.
The sandbox was left running on 2151 (Sam: "may come in handy").

ROOT CAUSE (2026-09-30). Nitemare's transcript: `show obj sword` prints
only the header "VNUM    count names"; `show obj 1 100` works. That is the
search branch matching nothing. Every build tried here (master, production
commit eb40d673, the pre-Trident commit b7bffd4a, and the NEW host's actual
binary /home/pr/src/pr3 copied over) lists the swords. Then: the new host's
log has no login from account bun since its 09-25 boot at all, and DNS
(perilousrealms.com → 54.219.85.41) only exposes port 5024. The OLD host,
54.193.215.24 (`Host pr-pr`, Amazon Linux 2, ip-172-31-2-62), is STILL
RUNNING the game (pid 1291, `-a 5024 2150`, booted 09-25 06:20) and that is
where Nitemare plays (reconnects 09-28, 09-30 12:22; Calista entered game
09-30 12:36). Its binary copied here (with its liboqs/openssl and a Debian
libcrypt) reproduces exactly: header only. gdb inside the callback:
`str_str("sword small training","sword")` → NULL, even `str_str("abc","b")`
→ NULL, while `strstr` works. Disassembly of that binary's `str_str`
(PRLib/utility.c): after the two lowercase loops it does `xor eax,eax; ret`
— the `strstr(b1,b2)` call is gone (frame even uses the red zone, i.e. it
was compiled as a leaf). Source at the old host's commit d1bc0db
(2026-01-04) is identical to today's (`return(strstr(b1,b2));`), and no
header redefines strstr; the old host's libPR.a/utility.o date from
2026-01-03/12, built with clang 11.1.0 against glibc 2.26, and the 09-22
pr3 was only relinked against them. Why that toolchain dropped the call is
not established (old-glibc string.h inlines or a miscompile are the
candidates); it is not reproducible with clang 19/22 or gcc. Impact on the
old host: all 28 `str_str` call sites (show obj/mob search, where, boards,
auction, stat, reception, bounty hunter, spec_mob) match nothing.

Operational finding: TWO production games are live and diverging since
09-19/25. Old host since its 09-25 boot: 3 accounts, 50 game entries, 15
player files saved. New host: 5 accounts, 21 entries, 18 files. Nitemare's
client evidently has the old IP. Fix for the report: rebuild on the old host
(or retire it and point players at perilousrealms.com:5024); merging the
forked player saves is a separate problem. The five sandboxes, their data copies, the copied production binaries
and the two worktrees were removed on 2026-09-30; only `tclient.py`,
`setpw.gdb` and the session transcripts remain in the scratchpad.

2026-09-30, later: Sam shut down the old host's game instance
(54.193.215.24). Players who still used that address (Nitemare / account
bun among them) must now connect to perilousrealms.com:5024. Player saves
made on the old host between 09-19/25 and the shutdown (15 files since its
09-25 boot) are not on production; whether to merge them is open.

Log retention (2026-09-30): production `live/logs` was 2.8 GB / 2,850
files since 2018, ~99% "Reset zone" lines; nothing ever deleted them.
Added `prune_logs [dir]` to `scripts/pr_functions.sh`, called by
PR_SERVER_SCRIPT right after rotating at each start: deletes `*.log`
older than the earlier of Jan 1 of this year and three months ago (keeps
whichever is more). Live `log` and `recent/` untouched. Tested on fake
files; takes effect on production at its next restart after a pull.

## 16. Architecture notes for a Python rewrite (discussion, 2026-09-30)

Sam is considering a clean Python server with a real database instead of
the binary/text world files. Conclusions from the discussion:

**Performance is not the risk.** Production today: 133 MB RSS, ~12% of one
core, 21 game entries since boot; world 26k rooms, 4.9k object protos,
~10k mob instances; ~0.1 s pulse. One asyncio loop (same shape as the C
select loop) is idle most of the time at 10x the players. Condition: the
database stays off the hot path. Live state in memory; DB for what must
survive restart; writes behind the loop, never per tick. The risk is the
rewrite itself: 106k lines of C in 96 files, mostly game rules. Prefer
carving (new Python network/persistence layer first, rules ported one
system at a time with the C code as reference and extracted world data as
fixtures) over a big-bang rewrite.

**Relationships as triples.** Nearly all live state is a relation
(in_room, carried_by, worn_by+slot, inside, fighting, follows, affects).
The C structs embed these as pointers + intrusive lists (obj: in_room,
carried_by, equipped_by, in_obj, contains, next_content, next; char:
in_room, fighting, equipment[], carrying, next_in_room, next, master,
followers, 3 affect lists; room: contents, people) and half the crash
history is those disagreeing. Replace with an indexed triple set; game
code inserts/removes triples directly (that is the point), with small
helpers (move_to, wear, fight) so a stale triple can only come from a
skipped helper; invariants (one location, one item per slot) become
assertable. Qualifiers (slot, direction) go beside the triple as edge
properties, not inside the object slot, so all indexes stay id-keyed.
Single-valued roles store a value, multi-valued a set.

**Measured at game scale** (26k rooms, 10k mobs, 30k objects, 92k
relations): dict-indexed triples (spo + ops) 60 MB, ~2 µs per lookup;
networkx 3.7 DiGraph 85 MB, 2-10 µs per lookup, 9 µs per move (no
predicate index, so "in room" filters edges; fix: one DiGraph per
relation). General triple store keeps 3 (SPO/POS/OSP) or 6 permutations;
the game needs 2, maybe role-first as a third. Script:
scratchpad/nxbench.py (session-local).

**Stores.** Mongo: triple collection {s,r,o,+qualifiers} with indexes
{s,r,o},{o,r,s},{r,s,o} mirrors the in-memory permutations; $graphLookup
for transitive queries; player saves as one document each (snapshot,
restorable, diffable); round trip ~0.3-1 ms so fine per action, not per
tick. Neo4j: natural for world/builder queries; node/edge properties are
schema-free but FLAT (primitives or arrays only; a map/JSON must be a
string, queryable only after promotion to properties/edges). Kùzu is the
closest embedded option. Sam's UOP (uniform ids across classes + triple
table + per-commit changesets with timestamp covering fields, metadata and
relationships) is the substrate; extend with in-memory indexes and
on-demand networkx views rather than reimplementing algorithms.

**Changesets.** Would have solved this week's problems: Bunta's deletion
(revert one commit instead of restoring a tar) and the two-server fork
(merge two change streams). Journal the durable model (characters,
accounts, world defs, boards), not tick churn (mob wandering, regen,
rounds), matching what the C server saves today. Uses: point-in-time
restore, builder undo, event feed for web/notifications, read-only backup
DB, "changes since my last update" for a node coming up.

**Distribution.** Zone ownership (one node owns a zone, others mirror)
avoids most conflicts. NATS core for fast ephemeral traffic (subjects:
zone.<n>.*, player.<name>.tell, global.chat; sub-ms; no topology to
maintain). JetStream as the changeset log of record: durable, ordered,
replayable; consumers track sequence; snapshot + tail for cold start;
publish-first-apply-on-receipt for all writes so nodes cannot diverge
(also ends the two-servers problem by construction). KV for presence.
Stream retention is a working window; an archiver consumer writes the
complete append-only history to cheap storage (partitioned by time,
checksummed/hash-chained), a snapshot consumer emits full state images
with their sequence; other consumers: structured game log (replacing
2.8 GB of "Reset zone" lines), per-player history, metrics. Cold start =
snapshot + archive tail + live stream.

**Changesets as the only contract (later in the same discussion).** The
game publishes semantic changesets, `id: {field: value, ...}` plus
relationship and metadata adds/removes per commit with timestamp and
context; it carries no database driver. Consumers keep projections
(Mongo, Neo4j, files, the game's own boot store) and any store can be
added later by replaying the archive. No old values in changesets: the
stream is ordered, appliers only set, so every changeset is idempotent;
a prior value is found by walking back along changesets for that id and
field (per-id index of sequences; bounded by the last snapshot; absent
if never set). Undo = re-emit prior values as a new commit. Consequences:
every object has a full version history like a git log keyed by id
("find the changeset that removed the player→sword relation" answers
"where did my sword go", plus when and why from commit context; the C
server cannot answer that at all). Subgraph movies: take the subgraph
reachable from X over chosen relations, scrub forward by applying
changesets that touch the frame and backward by the prior-value walk,
with the frame recomputed as relations change (the sword's new holder
enters the picture). Uses: incident investigation (Bunta, dupes, lost
items, crashes), builder review of a zone over time, a player's own
story played back, debugging live data with single-step; also a fix for
player memory: how they got into their current regrettable state, and
resurrecting things they learned and forgot. Cost is reads only:
snapshot + filtered deltas; the web front end's graph view with a time
slider is the natural renderer.

**AI agent over the stream and log.** The changeset log is already the
form an agent works best with: discrete, timestamped, semantic facts with
ids to follow. Tools: history of an id, subgraph at a sequence, diff
between two sequences, search commits by context/field. Answers cite the
changeset sequences used, so reported history is checkable. Uses:
support that knows ("where did my sword go" with commit, time, cause);
NPCs with real memory (a sage who recounts what the player did and
reminds them of the clue from three months ago); a builder's assistant
(explain what an edit did in play, flag rooms nobody reaches); watchers
on the live stream (dupes, gold from nowhere, impossible states, with
evidence). Scope from the start: player-facing agents confined to that
player's subgraph, admin agents with an audit trail of what they read;
scoping is the movie's frame computation, enforced rather than chosen.

**Language.** Sam is also weighing Common Lisp (SBCL) for the rewrite.
Case for: live image (redefine while players stay connected; every fix
this week needed a restart), CLOS multiple dispatch for the rules
(spells, item interactions, modifiers; `:around` methods as the place to
emit changesets), conditions/restarts instead of "signal trapping" and a
reboot loop, world files and mob programs as reader/macros replacing the
Zone/AMPL yacc compilers, native speed, `save-lisp-and-die` as snapshot,
Sly/SLIME into the running game (inspect the reporting player in place,
send to their telnet session, puppet an NPC). Cost: NATS — ccQ is the
Common Lisp client (core pub/sub only, not listed JetStream-enabled);
JetStream via CFFI to nats.c which has it; Postgres via postmodern is
first-rate; UOP would be ported (side project). Sam's POV: the running
image is the truth, the DB/log are what can be reconstructed; the gap is
exactly the unlogged tick churn. Sam already wrote a Python parser for
the world/mob-program formats (regular structure, factorable warts) and
the JSONL extraction (§12) exists, so the path is: JSON → CLOS classes
via initialize-instance → refactor to Lisp-native representation, pulling
relations out into the triple store at load.

**Pydantic for live game objects.** Methods are fine on models; the real
frictions are identity (generated `__eq__` is by value, unhashable unless
frozen — fix: eq/hash on the id), per-assignment overhead through
pydantic's `__setattr__` (leave validate_on_assignment off), and cyclic
object graphs (gone by design since relations live in the triple store,
objects hold only their own properties). With those, the model doubles as
the save format (model_dump / model_validate) and schema. Things a
pydantic model can't do like a plain class: positional construction,
`__slots__`, unannotated class attributes (need ClassVar), underscore
field names (become private attrs), `model_` namespace, a second
metaclass, free `__getattr__`/`__setattr__` overrides; opt-in: extra
attributes, arbitrary field types, validate-on-assignment, hashing via
frozen; properties are not fields unless computed_field.

**Ids (UOP pattern).** Every persisted object, and everything in a
relation, gets a uniform id: class id + instance id, base-62 strings. The
class id is a 32-bit random number fixed once in source as a ClassVar per
persisted class (git is the registry; never reuse a retired one; a
five-line test for duplicates/missing); the instance part is 64 random
bits. ~17 chars, URL/JSON/subject-safe, a dict key everywhere. The class
prefix makes the id self-describing: a changeset consumer knows the
table from the id; dereference = prefix dispatch + PK read; "all
relations involving any Room" is a left-anchored LIKE, a btree range
scan in Postgres with C collation or text_pattern_ops; in memory, prefix
walk or a per-class id set. Distinct from vnum (prototype name); the
instance→prototype link is a field or triple. Class fixed at birth: an
object changing class is a new id plus a changeset retiring the old one.
Collision: 32 bits is fine for hundreds of classes; 64 bits fine for any
size this game reaches; creation order comes from the changeset stream,
not the id.

**Engine loop documented** (2026-09-30): `explorations/game-engine-loop.org`
describes `game_loop()` (comm.c:91) pass by pass at 100 pulses/s: select,
accept, per-connection input with command resolution and priority queue
at enqueue, one event slot of the 6,000-slot timing wheel per pulse, one
command per connection per pulse gated by wait state, output/prompt
states, then periodic work (zone save 10 s, zone reset ageing 60 s,
sounds 60 s, sector damage 4 s, pulse affects 1 s, class resources 2 s,
the 60 s tick: long-term scheduler, weather, spell durations, idle
boots). Event types and producers (mob AI ~1/s per mob, per-attacker
strikes timed by calc_speed, per-character and per-object tick updates,
run/travel/fall/river/teleport/door/spell), the tick-granularity
scheduler, mob AI order, wait states, signals, shutdown, cost model,
quirks, and rewrite implications (frame + timing wheel + coarse
scheduler; the per-second character_list walks are the only
world-size-scaled cost).

**Mobs documented** (2026-10-02): `explorations/mobs.org`. Mobs are
`char_data` with ACT_ISNPC; no trigger on player arrival: they act only
from their own ~1/s think (`act_state` priority list: group, drop lost
fight, special proc, hatred decay, lag/charm/paralysis, healer, fight,
hunt, aggression every 4th think, aid friends, scavenge/items, default
position, hateful, afraid, wander every 5th think, guardian) and from a
player's command in the room running the mob's special before the
command (SPEC_CMD/MOVE; order room, worn, carried, mobs, floor). Memory:
hates/fears by category (race, sex, alignment, class, vnum) plus
individuals for one real hour, added on blows landed when patience
(health%) < alignment gap, spread by citizens/police once a minute.
Hunting: SetHunting on flee/fear/special/notoriety, budget level+1..50
steps, one shortest-path step per think, zone-bound unless FAR_HUNT.
117 C specials bound by vnum; no scripted mob language in src.

**Rewrite requirement (2026-10-02): instance identity.** The C server has
no identity for mob or object instances: a vnum names the prototype, and
an instance is distinguished only by its memory address (reused after
death); player files store copies of objects, not references. Hatred,
hunting, grouping and the long-term scheduler all work around this with
pointers validated against live lists, and "same vnum = friend". Every
mob and object instance must get an id at creation (UOP form, class
prefix + instance part), kept for life; prototype becomes a field; all
relations, memory, saves and changesets reference the id.

**Players documented** (2026-10-02): `explorations/players.org`. Accounts
(acct_data, A_ flags, tagged-binary file under account/<l>/, creation
prompts, menu, 64-char limit, warehouse, granted/revoked) vs characters
(char_data with ACT_ISNPC clear; identity is the case-folded name;
tagged-binary file under stash/<l>/ with version marker 245 / v6, every
field by tag, inventory and equipment serialised inline as copies,
affects; load room in tag 49). Creation: S/C/R methods → do_start
(level 1, exp 1, 10 hp, class spells/skills, bread/water/map/recalls).
Progression: mortal 1-500, per-class exp table, remort resets to level
1 with a stat bonus and remort_count++, apex levels beyond; immortals
2001-2011 with I9/I10 gating most wiz commands, owner list hardcoded
for I10/I11. Sessions: reconnect to a link-dead char, autosave ~100 s,
idle save/void/extract at 5/720/1440 ticks, link loss saves and keeps
the char in world, camp needs a RENTABLE room, quit elsewhere loses
gear, PK cooldown blocks both. Death: exp penalty, <20 spared, >100
years becomes a ghost, corpse, respawn LOAD_ROOM_MORTAL. Purge: -p
parsed, purge code fully commented out. Quirks: pw hash and email in
both files; objects are copies with no identity.

**Objects documented** (2026-10-02): `explorations/objects.org`.
Prototype (obj_db index_mem: template, counts, max_exist/max_for_player,
special) vs instance (a copy with no identity; five mutually exclusive
location pointers plus intrusive lists). 31 item types with per-type
value[] meanings named in the world files; wear flags and 22 wear slots;
extra flags (15 unused bits); CONT_ flags with a Mastermind crack game.
Rarity (5 levels, colours), tiers, mutate_object (random karma'd applies
with name modifiers, cap 15 applies), sockets (gems add socket_apply[]),
item sets (two-piece+ bonuses; the 09-28 crash site). Sources: zone
resets only (load_obj: count-to-needed, probability per copy, >100 =
~0.1%, max_exist), imm load, corpses, specials, shops. Per-object tick:
timer2 phase-out, biodegrade, corpse decay with spill, lights. 13 object
specials. Persistence: inline in player files as a diff against the
prototype (unmodified items are ~just the vnum; prototype edits change
saved copies), WorldSave/zone.N every 10 s for saveable zones, lockers,
account warehouse. extract_obj frees with no log.

**Rooms documented, docs cross-linked** (2026-10-02):
`explorations/rooms.org`: room_data (vnum-hashed, light/dark counters,
exits list with door flags/keys/reset timers/crack codes, river and
teleport fields, tracks ring, max_people, cached map, special), 26
room flags, 30 sectors with per-sector move cost/delay/tracks/damage and
minimap glyphs from world/SECT, look_room contents, the do_move flow,
zones (range, save range, reset type/freq, zone_limit, boot_only, the
load grammar), ageing/reset every 60 s, WorldSave every 10 s for
saveable zones, live room edits via redit/rsave into lib/UPDATE, 18 room
specials. All five exploration docs (engine, mobs, players, objects,
rooms) now carry "See also" lines and org links to each other's files
and headings (`[[file:x.org::*Heading]]`).

**Policy (2026-10-02): no behaviour changes in the C code.** Changes to
`src/` are only bug fixes or added functionality; gameplay rule changes
go into the Python/CL rewrite. First item on that list: `quit` outside a
RENTABLE room drops all carried and worn gear on the floor
(`do_quit`, other.c:538; under level 10 bounced once, above it needs
`quit yes`, immortals exempt); link-dead players keep everything, so
the rule only bites those who type quit. Rewrite: quit means quit,
inventory saved; keep the fighting/PK-cooldown/charm refusals and the
die-if-stunned rule. Also noted: `quit +N` is a hardcoded debugging
back door for an owner account and two names.

## 17. Rewrite: the semantic layer first (discussion, 2026-10-02)

The docs in `explorations/` (engine loop, mobs, players, objects, rooms,
all cross-linked with CUSTOM_ID anchors) describe a frozen artefact; the
C code gets bug fixes and new features only. The rewrite (Python or CL;
CL favoured) is not "port 106k lines" but: build a small semantic layer
of CLOS classes and generics for this kind of MUD, then say the game in
it. The JSON/pydantic extraction is the import path, not the model.

**Findings that shape it.** Mob and object instances have no identity
(prototype vnum + memory address; objects are inline copies in whatever
holds them; mobs are persisted only with the rooms of a zone's save
range (SaveMob/LoadMob, every 10 s, restored at boot: a correction of
the earlier "never"), and even those have no identity, so a mob cannot learn or
grow). The prototype is genotype, the incarnation a runtime phenotype,
and there is no "individual" layer between. Specials bind by a hardcoded
vnum→C-function table (386 rows, 94 functions: 38 reused behaviours on
330 rows, 56 one-off set pieces); the `special` act flag is not the
link. A special runs first in the think and either consumes it (return
true) or falls through to the canned list, which is a hand-rolled method
combination. The canned behaviours (aggression, wander, hunt, hate,
assist, scavenge, citizen, healer) are themselves rules of the same
shape; `ACT_*` flags are just which are attached. Many rules have no
natural owner (damage between attacker, weapon, victim; key vs door;
visibility), which is the case for multiple dispatch over receiver
tables.

**The layer** (each a few hundred lines, testable alone):
- Engine: clock, event wheel (FIFO slots), per-pulse step (fire due
  events, one command per session, periodic work), single mutator,
  injectable clock for tests/replay.
- World: kinds / individuals / incarnations with UOP-style ids,
  prototype link as a field, the indexed relation store with move/wear/
  fight helpers; `where`, `contents`, `occupants`, `holder` as generics.
- Event + Scene: event vocabulary (enter, leave, command, say, hurt,
  death, timer, think, tick); Scene = roles (bound to kinds or
  individuals), triggers, guards, actions (message, move, spawn, give,
  fight, flag, set phase, schedule), phase; a kind or individual carries
  an ordered scene list (head runs, may call next — the "cheap
  call-next"; push to override, pop to roll back). Specials are scenes
  with fixed participants; canned mob behaviours are scenes with none;
  flags disappear. Behaviours are named in the mob definition and
  resolved by name at load, loud error if unknown. A persistent mob
  individual (NPC-player) is the player save path pointed at a mob;
  which kinds spawn individuals is per-kind.
- Rules: generics (`damage`, `affect`, `can-see`, `can-enter`, `price`)
  specialised on participant classes (class, race, item type, sector,
  alignment as types); the 450 spell functions collapse to a dozen
  patterns plus table rows; "semantically the same" as the C, not
  transcript-identical.
- Journal: changesets emitted from the mutation generics, publish path,
  snapshot/restore.
- Session: connection with queues and a renderer (telnet or bot),
  accounts and login state machine. Bots: a connection whose far end is
  a program; scripted bots as test harness/load; rule-driven NPC
  players; model-driven characters consulted on events, not per think,
  rate-limited like anyone. An LLM+harness playing by telnet with its
  own memory/map/notebook, told almost nothing, measured against what a
  good player knows (not the engine docs), is a planned experiment.

**Estimate** (semantic equivalence, not transcript diff): core world you
can walk in, 1–2 weeks of sessions; rules 3–4 weeks; long tail (56
scenes as builder-notation data, boards, mail, clans, arena, builder
tools) a few weeks, triaged by zones people play. Order: identity and
relation model first; nothing above it until it exists.

**C code quality notes (2026-10-02).** 106,237 lines by purpose: rules
(combat/magic/spells/skills/limits) 29%, commands/UI 17%, mob AI +
specials 12%, storage/formats 11%, pointer bookkeeping (handler.c,
utils.c) 7%, imm/builder tools 7%, network/sessions 5%, shops/boards/
mail/clans 4%, tables 3%, leftovers 5%. Structural housekeeping is ~25%
by file, but inside the rules files most lines are repeated guard
checks, act() message variants, affect-struct filling and type
switches, so lines that state a game rule are on the order of 20k:
"80% drivel" is about right by content. No list type: every struct
carries its own `next` (objects two: global list and container/room
chain; characters `next` and `next_in_room`), each chain has its own
insert/walk/remove code, nothing shared, no macro. The unlink idiom
`prev->next = cur->next` is hand-written 25 times in 12 files;
membership (loop + pointer compare) ~18 times (9 in magic.c);
validate_char/validate_obj scan the whole global lists before firing
scheduled events; removal is one function per relation (char_from_room,
obj_from_char, obj_from_obj, affect_from_char, ...). Only ten functions
take a function pointer at all; the only iteration helpers are
hash_iterate(_range) over the vnum hashes and for_each_char (copies the
list first); no find_if/remove_if/member-with-predicate for any chain,
so conditions like "can see" are re-inlined per call site. The 09-28
use-after-free was this idiom. If the C had a future, the best refactor
is a small chain library (find/for-each/unlink with the head case done
once) plus typed predicates: safe, mechanical, and still a simulation
of lambdas with void* contexts — hence not worth a month given the
rewrite. In CL all of it is member/find-if/remove/dolist and the
relation store; the `next` fields and most of handler.c have no
counterpart.

**GenericDiku (idea, 2026-10-02).** The semantic layer in §17 is mostly
Diku-generic: every Diku descendant (Circle, ROM, Smaug, PR) shares
vnums, zones with reset commands, rooms/exits/flags, the mob and object
prototype field set, affects/applies, the pulse loop, intrusive lists
and vnum-table specials; what differs is rules tables, class/spell
lists and one-off scenes. So: a generic CL package (engine, world model
with identity and relations, events and scenes, journal, sessions,
importers for Diku/Circle and PR world formats; the exploration docs
are near enough its spec) and a per-game package on top (rules as
methods and tables, scenes, builder notation, content), with PR as the
reference implementation. Audience is small but the common case out
there is a 1995 C codebase one person still understands; a package that
re-expresses such a game in a few thousand lines, keeps its world
files, and adds live editing and real persistence could carry a dozen
of them through their next decade. Historical aside recorded: the
genre's object model is Zork's (MDL/Lisp, 1977–79) but the multiplayer
line was assembler→BCPL→C (MUD1, Aber, Diku 1990), rebuilding Lisp
machinery by hand ever since; this code even carries a dead Ruby
embedding (ruby_cmds.c, -DNO_RUBY). Guile scripting on the C base is
possible but spends effort on the layer the rewrite replaces.

**Combat documented** (2026-10-02): `explorations/combat.org`. No rounds:
per-attacker EVT_STRIKE chains at calc_speed (par 1/s; players
100+10*level/speed_level × weapon speed/10 × dex, capped by class;
mobs attacks_per_round×100). set_fighting caps a mob's attackers at 6
(ok_to_fight says 10/12). To-hit: hit location from aim vs dex/int or a
height-class table; THAC0 = max(200-10*level/thaco_level, thaco_min*10)
- 7*hitroll (mobs 200-10*hitroll), + half missing weapon proficiency,
- str; d200 vs thac0-AC[loc], >196 auto-hit, <5 miss; AC per location
±100. Damage: str bonus + weapon dice × proficiency (or mob dice), crits
on a d200 window from remort/precision, location multipliers (head
1.11..feet 1.0). damage(): resistances/immunities by damage type with
saving roll (d100 vs resist score ≤95), stopping[loc]+worn−penetration
subtracted (sanctuary adds flat stopping, not halving), absorb pulse
affects, item damage on heavy blows, hit_shield, then hp; positions by
hp (−3 incap, −6 mortally, −11 dead); wimpy flee; die → SPEC_DEATH,
alignment, death cry, group_gain (victim exp / sum of present group
levels, then per-class curve), corpse, players to LOAD_ROOM_MORTAL with
1 hp. Flee: random open exit, roll to stumble, exp loss outside arena,
leaves a hunter. PK is global except PEACEFUL rooms; aggressor becomes
criminal with a 15-min rent_disable. ~30 skill commands share one shape.

**Spells documented** (2026-10-03): `explorations/spells.org`. Two tables
must agree by number: engine `spell_info[]` (beats, position, flags,
TAR_ target bits, cast_ wrapper → spell_ function) and the per-class
rows in world/CLASSES (level, difficulty, guild max, mana, source P/M,
prereqs, components); 253 spell numbers, ~450 functions. do_cast: form,
NO_MAGIC, class entry, position, level/silence/confusion, cost (×(1+
difficulty) without reagents, ÷ remort efficiency), delay = ¼ s +
4 s×(beats−1) − haste, d101 vs learned% (+ iron power_penalty), failure
costs half mana and may improve the spell; EVT_SPELL after delay, say_spell
syllables. Completion deducts cost and resolves the target then. Spell
shapes: damage (dice by level → damage() with GetSpellType damage type),
affect (affected_type: duration ticks, APPLY_ location, modifier, bits;
aged per tick with wear-off messages), direct (heal/dispel/teleport/
create). Saves: CalcResistanceCheck blends stats per damage type, d100 ≤
min(95, …). Pulse affects: wall-clock procs every second (DoT/HoT/shield),
cooldowns; a partly wired data-driven Effect system (effects.tran).
Items: potions/scrolls/wands/staves/weapon spells via SPELL_TYPE_;
components by vnum. Learning: practice at guildmasters with
spells_to_learn, use raises %, remort zeroes. Mobs: mob_attack on strikes,
act_caster/eval_spells on thinks.

**JSONL + pydantic coherence (2026-10-06).** `py_json` now extracts 25
types; new: spells (spell_info/skill_info rows from spell_func.h joined
with names, wear-off messages and GetSpellType damage types), commands
(inter.h), applies and name_tables (names.json), messages
(world/MISC/messages), socials (world/MISC/actions), help
(world/HELP/help_table with .usage/.xrefs split out), lockers
(lib/LockerSave), worldsave (lib/WorldSave/zone.N incl. saved mobs,
exits, items), limited (limited.obj), boards (lib/*.board). Options
`-s src`, `-l lib`, `--raw`. The canonical JSONL shape IS the py-pr
model's `model_dump_json(by_alias=True, exclude_unset=True)`: the CLI
passes every record through the model (`prworld/canon.py`, importing
`../py-pr/src` and its .venv's pydantic) so load→dump is the identity;
`py-pr/tools/roundtrip.py` proves it for every line of every file (all
25 pass; `validate_jsonl.py` too). py-pr: `PRRecord` base gives every
top-level record a UOP-style `id` (fixed 6-char base-62 class id in
`CLASS_IDS` + 11-char instance part; deterministic from the natural key
at extraction, random in a live system), eq/hash by id; `SavedMob`,
`SavedExit`, `WorldSaveRoom`, `SparseResistances`, `Regens` added;
`SpellDefinition`, `CommandDefinition`, `Social`, `DamageMessage`,
`HelpEntry`, `Board`, `Locker` reshaped to the extractor; item-type
fields are `SerializeAsAny` and saved spell/charged/trap variants carry
`saved: true` so dumps re-validate to the same class; untyped slots
survive. Findings while doing it: mob.save.c and room.save.c each have
their own tag numbering (WEAR is 251 in a mob save, END_OF_LIST in a
player file); SaveMob writes time_t as 8 bytes while the player file
uses 32-bit times; WriteA on s32 arrays writes the real byte count, so
the "sh_int" in the macro call is a lie the reader must ignore;
SaveZone starts each file with a u16 252 header. Local lib: 115 zone
saves, 12,918 rooms, 8,455 saved mobs, 3,339 items.

**Models moved to pr-be (2026-10-06).** `py-pr/src/{classes,names}.py` and
its tools now live in the separate repo `pr-be` (github sjatkins/pr-be):
`src/pr_be/classes.py`, `src/pr_be/names.py`, `tools/{validate_jsonl,
roundtrip,gen_enums}.py`; py-pr keeps only a pointer README. Identity
reworked to Sam's spec: `from sjasoft.utils.index import make_id`
(the package is `sjasoft.utils`, plural); every PRRecord subclass has
`class_id: ClassVar[str]` set once to a literal `make_id(48)` value
(30 classes), and `id: str = Field(default_factory=...)` yielding
`f"{class_id}.{make_id(64)}"`, bound per subclass in
`__pydantic_init_subclass__`; an after-validator marks the minted id as
set so `exclude_unset` dumps carry it; a record loaded from JSONL keeps
its id, so ids are assigned once at first extraction. `py_json`'s
canon.py imports `pr_be.classes` from `../pr-be` (and its .venv for
pydantic/sjasoft-utils). All 25 JSONL files regenerated with ids;
validate and roundtrip both exit 0. pr-be/.venv came from uv; pydantic
was already in its pyproject.

**Mongo store (2026-10-06).** Local MongoDB 7 in Docker (`pr-mongo`
container, volume `pr-mongo-data`, bound to 127.0.0.1:27017, restart
unless-stopped; Docker needed `systemctl enable --now docker` and the
user in the `docker` group — done). `pr-be/src/pr_be/store.py`: Store
with one collection per record class named after the class; document =
`model_dump(mode="json", by_alias=True, exclude_unset=True)` + `_id` =
record id; `from_doc` = `cls(**doc)`; upsert by id, find/load/count/
delete/drop. `tools/load_mongo.py --drop` loaded all 25 JSONL files into
db `pr` (26,287 rooms ... 115 zone saves) and verified 50 docs per
collection come back equal. `.dict()` is pydantic v1 naming; v2's
`model_dump(mode="json")` is what gives the Mongo-safe form (flags as
name lists, enums as strings).

**Relations in the store (2026-10-06).** pr-be: `Role` (id = bare
make_id(48), no class prefix; name, reverse_name, description) and
`Related` (PRRecord; subject, role, object — all required strings; the
triple store, one triple per record) in `STORE_ONLY_MODELS`. Store
helpers: define_role, relate (idempotent), unrelate, objects_of,
subjects_of, ensure_indexes (unique subject+role+object). First role
defined in the db: `located_in` / `contains`. Direction: stop working
from JSONL; pydantic classes + Mongo are the source going forward;
refactoring (Item hierarchy with Weapon/Armor/... subclasses,
ItemInstance, rename SpellDefinition→Spell etc., fold limited counts
into the prototype, drop the one-record Skill and the reference-table
collections) is under consideration, not started.
`pr-be/docs/role-considerations.org` is the working document for which
roles to adopt, with candidate roles, what each replaces in the C
fields, the qualifier question (slot, direction, rank, percent, expiry:
proposal is a single optional qualifier field for one-value cases and
a separate record for multi-field ones), what stays a field, and a
first-steps order (character_of, located_in for inventories/warehouses,
worn_by, member_of, instance_of).
`Related.qualifier` is an optional dict ("role specialisation data",
Sam's term): e.g. `{"slot": "wield"}` on `worn_by`; uniqueness is
(subject, role, object) and `relate` on an existing triple replaces the
qualifier; `related(role=..., object=..., slot="head")` filters on
qualifier keys. Roles defined in the db: `located_in`/`contains`,
`worn_by`/`wears`. Decisions recorded in role-considerations.org.
**Decision 2026-10-08 (supersedes the qualifier dict):** `Related` is
exactly three ids, subject/role/object, RDF style, nothing else ever.
Specificity lives in the role: `Role.specializes` (parent role id);
`worn_on_<slot>` (22, generated from WearPosition) specialize `worn_by`;
`Store.related(role=...)` expands a role to its specializations
transitively (`role_ids`), `relations_of(id)` returns everything
related either way keyed by role id in one query. Values that are not
kinds (learned %, expiry, load count) are records keyed by the two ids,
not triples. Roles in the db: located_in, worn_by + 22; no Related
rows yet. Rationale recorded in role-considerations.org.

**How builder work reaches the game (2026-10-08).** Nothing automatic;
no cron job touches the world repo. Rooms: in game `redit`, then
`rsave` writes a binary room file to `lib/Area/<builder>` (+ `.bak`;
BUILD.LOG records each save; production has files 2010–2026, Nitemare
1,493 rooms last 2026-01-29). Getting that into the repo is a hand
step: `src/room2tran` converts an Area file to tran text in
`TextSave/`, or `tsave`/`save_world` write text to `lib/WORLD/`; then
copy into `world/ROOM/<zone>.room` and commit. Production has neither
`TextSave` nor `WORLD`, so that step has not been run there. Mobs,
objects, zone resets: no in-game editor at all (`load`/`set`/`oedit`
only touch live instances, never prototypes); the only route is editing
`world/MOB`, `OBJ`, `ZONE` text by hand, commit, `world/compile`,
restart. The Oct 2026 world commits (Grass_Barrows mobs and zone,
CemeteryOfHell room, MOTD) are that route. For what a builder actually
did on a given change, ask them; the files only show where things
landed.

### live/ survey from src (2026-10-08)

`explorations/live-directory.org`: every file under `live/lib` the game
reads or writes, attributed from the I/O call sites through the graphify
call graph to boot / command / login / link-loss / 10 s pulse / signal.
Headlines: the process `chdir`s to `live/lib` and all paths are relative;
`logs/` is only the redirected stderr; the compiled world and all display
text come from `world/compile` (`world/lib` is a symlink to `live/lib`);
`account.list` is never written by the game (new accounts are counted
after the next restart's `rebuild_indexes`); `skills.out` and
`lockers.save` have no reader in src; `maxplayers` has no reader;
`WorldSave/zone.N` is one saveable zone per 10 s round robin, read and
unlinked at boot then rewritten; AUTOSAVE rooms and lockers are written
synchronously on the triggering command; builder definitions reach disk
only via `rsave` (binary `Area/`) or `tsave` (`WORLD/`) and the repo only
by hand. Only-in-live: stash/account (players tar), WorldSave/RoomSave/
LockerSave, boards, auctions, Area/WORLD/UPDATE/TextSave/BUILD.LOG, the
admin lists, ideas/typos/bugs, StoryFiles, PURGED, logs.

### UPDATE/ refresh at boot (2026-10-09)

`refresh_update_dir` in `scripts/pr_functions.sh`, called from the
`PR_SERVER_SCRIPT` loop before every boot: for each file already in
`lib/UPDATE/`, copy the newer `lib/Area/<same name>` over it. Opt-in per
builder (first copy into UPDATE/ stays a human act). Fixes the stale-copy
trap where the game applied an old UPDATE/ file and the builder had to
`rload`. Also clarified in live-directory.org: creatives' hand-loaded
mobs persist only through WorldSave, not as zone reset rules.

### Backups to S3 (2026-10-09)

Buckets `pr-full-backup` and `pr-player-backup` (us-west-1). IAM role
`pr-backup-writer` (list/put/get on those two buckets only) is attached
to the production instance `i-0ece98b23fcf17313` as an instance profile;
the host has `awscli` and needs no credentials on disk (`aws s3 ls` with
no bucket is denied by design; name the bucket). `scripts/cron/backup_full.sh`
and `backup_players.sh` rewritten: tar into a temp dir, size check,
`aws s3 cp` to the bucket, delete the local tarball. Nothing new is
written to `Backups/`; its old contents are left alone for now.
`PR_BACKUP_BUCKET=""` skips the upload (dev). Verified: player backup
uploaded from the dev machine. Open: `setup_pr_home.sh` and
`load_players_from_last_backup.sh` still look in local `Backups/`; a
rebuild must `aws s3 cp` the tarball down first. Bucket lifecycle rules
not set. `scripts/sync_rooms` (room sync from Area/ via room2tran) is
written and tested on a scratch repo but its logic is not yet agreed;
not committed.

Crontab installed on production 2026-10-09 (`scripts/cron/crontab`,
`PR_HOME=/home/pr`, mail to una@erdaverse.com): liveness check every 5
min, players 03:15 UTC daily, full backup 03:45 UTC Sundays, core cleanup
04:00 UTC Sundays. Open: no MTA on the host, so cron mail is discarded
until one is installed; `~pr/scripts` must symlink to
`~pr/pr-stuff/scripts`.

`refresh_update_dir` removed again (2026-10-10): a symlink
`UPDATE/<builder> -> ../Area/<builder>` does the job with no copying, since
`boot_update` follows symlinks and `rsave` rewrites the same name.

### sync_rooms and Nitemare's rooms (2026-10-09)

`scripts/sync_rooms Area/<builder> [--write]`: one rsave file in,
changed `world/ROOM/*.room` out. Converts with `src/room2tran` (run from
inside live/lib), replaces or appends room blocks by vnum, never deletes,
adds a new area (area.list define, ALLROOMS include, `<name>.room`) when
the rooms lie outside every known area. Report mode by default. Tested
against production's `Area/Nitemare` (copied read-only): 1,493 rooms,
366 blank (name = number, skipped as the game itself does), 1,127 named,
vnums 500000..983040, none in any pr-world area or zone; only the
catch-all `last_room` zone (reset never, no save range) admits them, so
they exist on production solely via the `UPDATE/Nitemare -> Area/Nitemare`
symlink Sam made. The sync would create area `Nitemare` at 500000 with
all 1,127 rooms; result compiles with tran; rerun is a no-op. Not yet
applied to pr-world: whether one 483,000-vnum area with no zone is the
wanted organisation is a builder decision.

`src/room2tran` was a 32-bit 2011 binary, unrunnable here; fixed to build
and run under current clang (cabarius/pr 6c863152): includes, pointer
return of read_one_room, basename for invented areas, NULL check, -lm,
1000-vnum offset limit removed, summary on stderr. Nothing builds it on a
fresh host (`setup_pr_home.sh` builds pr3, tran, Zone/syntax only).

### Builder flow settled (2026-10-10)

The builder edits mobs, zones and existing rooms directly in pr-world,
commits, then `millie_compile.sh` + restart. So after every restart
memory equals the repo except for `UPDATE/` ranges. Sam removed the
`UPDATE/Nitemare` symlink (it would override repo edits at every boot)
and pulled pr-world on production. Nitemare's own rooms come back after
a restart with `rload`, as before. Rule going forward: a vnum range is
either in-game (Area/ + rsave, reaches the repo only via
`scripts/sync_rooms`, never hand-edited) or repo-edited (never rsaved);
today nothing is in `UPDATE/` but two 2010 leftovers.

pr-world `area.list` sorted by base (004b0d4d); compiled world.out was
byte-identical. Correction: this fixed nothing in `saveworld`, since
`add_area` (builder.c) builds the in-memory area list in ascending base
order whatever the file order; the claim that Underground, TurkeyDay
and SinCastle were dropped was wrong. pr-world has recent commits from the builder (Grass
Barrows mobs/zone, Halloween, new MOTD). `saveworld` still drops the
last area and anything above the last base; not fixed. Nitemare's 1,127
rooms are still only in `Area/Nitemare`, not in pr-world; `sync_rooms
Area/Nitemare --write` is ready when wanted.

### saveworld fixed; area.list duplicate (2026-10-10)

`src/builder.c` (cabarius/pr): `save_world` now writes every area
including the last (which runs to `top_of_world`), and `save_range`
starts each `WORLD/` file with `#offset <base>` so tsave/saveworld
output is self-describing. Verified with a throwaway harness that boots
world.out and calls save_world: 162 area files, all with offsets; the
dump compiles with tran; room-by-room it matches the repo except
`sector { Inside }` omitted (index 0, same meaning), key order, and the
known overruns (Chat_room 38, Abyss 4, Thaumlore 1 rooms past the next
base, which land in the next area's file). Zone-based saveworld was
tried and rejected: area.list + file contents is the definition of an
area; zone ranges are a separate list.

pr-world: `_Unknown9` was defined twice (124800 and 129000); tran takes
the lowest, so the 129000 line was dead; removed (compiled world.out
identical). Still open in area.list: 16 areas whose base sits inside
another zone's range and 25 with no zone; 3 files with rooms past the
next base. Both tran and boot_areas ignore anything after the base on a
#define line, so an end column could be added without breaking either.

### crack (Mastermind lock) fixed (2026-10-12)

`validate_mm_code` in `src/handler.c` (cabarius/pr 982be6a1): weak
clicks were counted with an uninitialised used-digit array (hence
"sometimes" negative), a pre-subtraction per strong click, and one weak
click per matching code digit (double counting on repeats). Now classic
Mastermind: strong per matching position; weak = sum over digits 1..6 of
min(count in guess, count in code) minus strong, so each code digit is
claimed once. Sam chose classic over the "every present digit clicks"
variant after discussion. Digit validation now checks every digit
(previously the last digit four times, so 7111 passed). Nine spot
checks pass. Not yet on production (needs a pr3 build + restart; same
for the saveworld fix).

### Production rebuilt and moved to the pr user (2026-10-12)

`src/pr3` rebuilt on pr3-pr as `pr` from 982be6a1 (saveworld, room2tran,
crack, handler.c fixes). The old game was `una`'s, started 25 Sep from a
stale copy at `live/PR_SERVER_SCRIPT` inside una's screen; its loop
relaunched pr3 on the new binary the moment Sam killed the game. Sam
then killed loop and game as una; restarted as `pr` via
`scripts/restart_pr_server.sh` (loop now `/home/pr/scripts/PR_SERVER_SCRIPT`
in screen `PR_SERVER_SESSION`). Booted 05:08:52 UTC, both ports answer,
revision PR3.001.1769. Everything on the host is now one user: game,
loop, cron check, backups. `una` is Sam's spare user. `pr` has no sudo.

`src/README.md` (cabarius/pr 9c963741): how to build pr3 (serverversion
then pr3), the other make targets, the production deploy as `pr`
(build, then `restart_pr_server.sh`; never kill by hand), millie_compile
for world changes, and how to verify. The old `src/README` is the macOS
Xcode guide and was left alone.

Crack lock ideas, not done: digits are 1-6 (1,296 codes); a 0-9 code
would be two bounds changes, a 6-digit code (46,656) was the original
requester's wish and would need the 11-attempt limit raised with it.

Measured 2026-10-12 with a decision-tree solver over all codes (classic
scoring): 4x6 (1,296 codes): first-consistent worst 9 / avg 5.76;
minimax over consistent guesses worst 6 / avg 4.50. 6x6 (46,656):
first-consistent worst 12 / avg 6.74; minimax worst 8 / avg 5.32. So a
6-digit lock is solvable within 11 by a good player but a naive one can
need 12; raise the attempt limit to ~14 if it is ever built.

### Crack locks: per-container code length (2026-10-12)

Implemented in cabarius/pr: `code_length { 4..6 }` in a container block
(new line in `PRLib/fields.c`, so tran and the game both know it; slot 5
of the container's values, 0 = 4), `crack_code_length()` /
`create_mm_code_len()` in handler.c with a tracked `h/crack.h`,
validation and messages by length, and `oedit <obj> code [n|reset]` for
I10 to tweak or inspect an instance. Doors untouched (always 4), 12
tries unchanged. Verified by harness (generator, length rule, tran
accepting the key, loader storing slot 5); the in-game command itself is
untested until the next deploy. Full plan and report in
`explorations/crack-codes.org`. Build caveat recorded in src/README.md:
`make pr3` never rebuilds PRLib once libPR.a exists.

Deployed to production 2026-10-12 21:03 UTC as `pr`: src at 9d4b07d7
(crack code length + oedit code), PRLib rebuilt first, pr3 and tran
relinked, restart via restart_pr_server.sh; boot clean, both ports
answer. Builder can now use `code_length { n }` in container blocks and
`oedit <box> code [n|reset]`.

### Hit point cap visible to players (2026-10-23)

Rosie (Templar, 27 remorts, con 61) reported levels not raising hp.
Not a bug: score shows hit_limit = min(earned, hp_cap); hp_cap = 3000 x
(1 + fighter bonus: con_app[min(25,con)] 14% x multiclass dilution 0.5
for "Cl Wa") + APEX hit points = 3210 + 684 = 3894, exactly her display.
Con above 25 and remorts do not raise the cap. cabarius/pr: advance_level
now tells a capped player, and score shows "capped at N; earned M"
(hit_earned() helper). Verified with a harness at her numbers. Not yet
deployed.

### Relationships in the store (2026-10-24)

pr-be (10108e8): `roles.py` defines 48 roles in Python first (fixed
ids); classes trimmed of every field a relationship replaces; `Exit`,
`SavedObject`, `Kill` are records, `Learned` and `Mail` new; the
singular fixed pointers are id fields (Exit room/to/key, container key,
teleport target, instance template, mob home and spawn), per Sam's two
tests: a relationship if it changes often or is navigated in bulk /
without the holder in hand. `Zone.number` is the 1-based position in
zone.list (0 = no zone in the C). `tools/init_db.py --yes` recreates the
db (34 collections + roles); `tools/load_db.py` loads the JSONL into
records and 116,772 triples in ~20 s. Loader findings: 2,861 rooms in no
compiled zone; 309 loaded_by / 60 owned_by name characters that no
longer exist; 103 item instances with no vnum; 88 exit keys and 62 exit
destinations point at nothing; 13 shops without a room. Clan master and
deputy strings not loaded (rank comes from the player records).

Database consistency (2026-10-24, pr-be 76da4aa): `Store.delete_record(id)`
deletes a record and the Related rows naming it, one pass, no cascade.
`tools/clean_db.py` checks every id field with database-side lookups and,
with --yes, deletes exits to rooms that do not exist, clears keys naming
no object, removes dangling Related rows; never touches prototypes.
Applied: 62 exits deleted (no triples named them); keys were already
none; no dangling triples. 13 shops without a room left as is. Verified
the structural findings are what production runs: its world.out matches
a local compile of pr-world d7784128 byte for byte, and the recount at
that commit gives the same 2,861 / 62 / 88 / 13. Lesson recorded as
memory: work from the loaded database, no reloads, no all-ids sets.

### Commands design (2026-10-25)

`pr-be/docs/commands.org` (b544d34): the architecture for the Python
game, settled in discussion. The world lives in memory as objects
(World, Room, Exit, Character with Player and Mob, Item, Storage,
Zone) whose sets are the persisted Related triples; the database is
the save, written at the C's save points, except that any change of
location writes its triple immediately. Commands are functions with an
issuer (possibly none), not methods on an actor; a typed line or a mob
behaviour becomes a canned Action placed on the 6,000-slot event wheel
and run when its slot comes, re-checked then. Twelve reusable pieces
(find, can_see, gate/apply/narrate, narrate, relocate, capacity,
Lockable, can_wear, travel, position+lag, affect ticking, death). Nine
first-tranche steps starting with loading the world into objects;
combat, mob behaviour, specials and immortals later. Thirteen open
issues recorded in the doc. No code yet.

Scheduling settled (2026-10-25, commands.org d6028ba): a canned action
is a `functools.partial(fn, issuer, *args, **kwargs)`; the issuer is
the first argument or the bound method's owner, nothing else travels
with it. Players each have a FIFO drained at most one action per pulse
with lag honoured, as the C drains one input line per connection per
pulse; the 6,000-slot wheel holds only timed partials (mob ticks,
strikes, affects, teleports, rivers) and knows nothing about issuers.

### Identity, meta context, first behaviours, mobs as classes (2026-10-26, pr-be e13b7b1)

Persistent (id is the key) / PersistentObject (class_id-prefixed ids,
one collection per concrete class) / MetaType (bare ids; Role); Related
has no id, the triple is its key, six indexes. `Store.meta` is a
MetaContext: classes by reflection over the roots and roles from the
db, each a ByNameId (by id and by name); specializations in memory;
relation methods take role names; `find(only=...)` projects. Game
objects get behaviour in place: room(), carried(), worn(), contents(),
exits(), people(); acquire/drop/put/give/wear/remove/move_to change one
location triple immediately; per-character private caches. `mob.py`:
a kind of mob is a class (Mob abstract base with the think tick, event
hooks, flag predicates, relationship-backed hates/fears/fighting;
Shopkeeper etc. for the C specials; PeasantBoy and CityGuard as the
pattern for kinds generated once from the sources and kept as code,
each with its own class_id and collection). Decisions: no global
in-memory world; pydantic classes are the game objects and are code;
the old sources and extractor fall away when the rewrite is done.
Open: Located/Holder as classes vs functions; Shopkeeper-as-Mob;
generator for the ~3,450 mob and ~4,855 item kinds.

### Mob kinds generated (2026-10-26, pr-be)

`tools/gen_mobs.py` wrote 3,450 mob kinds as classes into
`pr_be/mobs/<area>.py` (107 modules mirroring the world .mob files, as
the bridge for anyone moving between old and new); class_ids minted once
and read back on regeneration; vnum and special-procedure name kept per
class; values as fields where they differ from Mob. Bases: Monster
(aggressive/hateful/evil, 1,528; the home of combat and aggression, in
mob.py), Citizen 50, Shopkeeper 62, Guildmaster 20, Storyteller 1, Mob
1,789. Importing the package costs ~18 s (pydantic builds 3,450 models);
pydantic's deferred build would cut it if it matters. Open: mob.race is
still the name enum, not a Race reference; the 254 specials are named,
not ported; generated classes are data only until combat exists.

### Item kinds generated (2026-10-26, pr-be)

`pr_be/item.py`: Item with every obj_data field; Weapon with Sword,
Dagger, Bludgeon, Axe, Polearm, Whip, Claw, Bow, Missile, Fireweapon and
one leaf per weapon proficiency (SmallSword is a Shortsword is a Sword
is a Weapon); Armor with a subclass per wear slot carrying the wear
flags (Helmet, Ring, Boots, Shield, ...); Container/Pouch (crack lock
fields), Light, Potion/Scroll, Wand/Staff, Food, DrinkContainer,
Key/Component, Treasure/Money, gems, Board, Audio, Trap, and Dimensioned
markers. `tools/gen_items.py` wrote 4,855 kinds into `pr_be/items/<kind>.py`
(62 modules by kind, the world source in each docstring; mobs stay by
area). Class names are global: generators reserve every persistent
class name. Importing mobs + items costs ~37 s (pydantic model builds);
pydantic deferred build is the likely fix. Open (in item.py): slot
subclasses worth it?; Container.key should be the key class;
SavedObject/ObjectPrototype remain until the instance loader builds
kinds; Mob.race still a name enum.

### Instance migration to kinds (2026-10-27, pr-be, done)

`tools/migrate_instances.py`: one-time, in the loaded database, no
reload. Every SavedObject/SavedMob document becomes an instance of the
kind its template's vnum names (pr_be.items / pr_be.mobs), inserted in
the kind's collection under a new id; an old->new id map rewrites every
Related row (subject and object) in bulk; then the old document goes.
Field names change to the kinds' (weight, wear, bits, value, rent ...);
applies change from the save file's (APPLY name, modifier) list to the
obj file's {field: value} dict via an apply table built from
constants.c; spell numbers become names; base_armor/base_stopping fold
into Defense. Item gained phaseout (timer2) and deposited (time_stamp);
Mob gained energy, rage, hit_shield, regens, remort_count, extradam,
spell_casting_vamp. Dry run: 80,711 convert (72,260 items, 8,451
mobs), 103 template-less items deleted with their relations, 0
failures. Not carried: 43 items whose type was changed in game (value
slots don't fit the kind), 5 mobs' saving-throw modifiers, 1
story_teller, 4 applies without a modifier.
Prototype collections untouched. Documents are
full objects, every field, always (store.to_doc no longer uses
exclude_unset). Ran 2026-10-27: 91,338 Related subjects and 11,047
objects rewritten, SavedObject and SavedMob now empty, 0 Related rows
name an old id. The 42 retyped items: Item gained `saved_as` (the save
file's type and slots verbatim); 41 were matched to their documents by
holder + vnum + container chain via `tools/instance_index.py` (writes
py_json/out/instance_index.json: id, kind, vnum, role, holder, top,
path for every placed item; rebuild after loads) and annotated; the one
left is wolff's account warehouse, two orbs (vnum 659), one retyped,
indistinguishable. The 103 "template-less" items were game-made things
in player inventories (3 corpses, 8 spell lights, 89 spell/butchered
food, 1 gold pile, 2 conjured bags); Sam's rule: a non-corpse item with
no vnum is broken and stays deleted, a corpse is real. Added
`Corpse(Container)` (item.py, vnum 999001, unused) and role `corpse_of`
/ `has_corpse` (one-to-one Corpse -> Character; roles.py + db).
`tools/restore_corpses.py` put the 3 corpses back in Milo's, Ogh's and
Zalen's inventories with their contents (a Barbed Blade, Apollo's Manly
Beauty) inside; all three are mob corpses so no corpse_of row. Maeve's
two keys (from a deleted bag) went to her inventory. An interrupted
first --write had left 56,978 short documents (no relations); deleted
by id. Rule from Sam: a truly homeless instantiated object or mob is
not possible.

### Prototype and saved-instance classes retired (2026-10-30, pr-be)

Removed from classes.py: the Mob prototype, ObjectPrototype, the ItemType
family (value-slot models), SavedApply/SocketApply, SavedObject and
SavedMob. Auction.forsale is an item id; its inventory is relationships.
Removed the JSONL-era tools that could only exist with those classes:
load_db, load_mongo, roundtrip, validate_jsonl, gen_items, gen_mobs,
migrate_instances, restore_corpses (all in git history; each ran once).
clean_db keeps the Exit/ObjectPrototype key checks. The ObjectPrototype
and Mob *collections* stay in the database untouched (prototypes are
never deleted); Exit.key and Container.key still hold ObjectPrototype
ids at first. Then (same day, after talking it through: a lock names the
*shape* of key that fits, a class; copies are instances with their own
state): Exit.key, Container.key on instances, and the 38 generated
container kinds' key defaults now hold the key kind's class_id (702
exits, 23 instances, 38 defaults converted; 0 prototype ids remain).
Nothing references the ObjectPrototype or Mob collections any more;
they are loading artifacts and can be dropped when Sam says. Kinds with
no instances have no collection yet; create_collections makes them on
demand.

### Viller's gear restored (2026-10-27)

Viller (account oleg, Paladin 500, 30 remorts) was killed by Pyros at The
Dragon Halls [66049] on 2026-10-12 00:27 UTC; the link dropped at 00:51 and
the save then wrote a file with no equipment or inventory (`make_corpse`
moves all worn and carried items and the carried gold into the corpse).
The corpse was in a non-saveable zone, so the 05:05 UTC reboot that same
morning (the rebuild above) destroyed it 4.6 h after the death; his next
reconnect was 14:21. A PC corpse lasts 2500 ticks x 75 s (about 52 h),
only its owner can loot it, and the Mortician mobs (vnums 5514, 102037,
60008) summon a live corpse for level x 1000 gold; none of that helps once
the corpse is gone.

Fixed by file surgery, no immortal and no restart: the server reads a
character's file only at login. `py_json/tools/restore_gear.py <base>
<donor> <out>` keeps every record of the base file (level, exp, quest
points, bank, affects ...), replaces its SUB_OBJECT and WEAR records with
the donor's, adds the donor's carried gold to the base's (that gold was
in the corpse), takes the donor's kill list when the base has none (death
frees it), re-reads the result and checks it before writing. `Options`
in `prworld.players` gained `records`, a list of (tag, start, end) for
each top-level record, which the tool uses. Base: production's
`stash/v/viller` saved 2026-10-27 12:37 UTC (he was offline after the
20:50 reboot). Donor: `stash/v/viller` from
`s3://pr-player-backup/players_2026-10-11.tar.gz`, the last pre-death
save (2026-10-07 13:45 UTC, after his 6.9M gift to Rosie): 22 worn, 369
carried, 402,350,600 gold. Installed on pr3-pr 21:42 UTC as
`stash/v/viller` (140,717 bytes, md5 165710ea...); the replaced file is
`~pr/Backups/viller/viller.2026-10-27.post-death` and the restored one
beside it. Kept outside `stash/` because anything in a letter directory
becomes a player at the next index rebuild. Fallback if it ever fails to
load: the plain pre-death file from the backup.

Verified with the real loader before he logged in, using a throwaway
harness (since deleted at Sam's request): a 70-line program linked like
`playerstats` that booted a scratch copy of the local `live/lib`, ran the
login path, `load_char` then `menu_enter`, on the character with a fake
connection and printed the result without saving. Entered game in room
64491, 22 worn, 370 carried plus 189 inside containers, values as above;
no warnings. The pre-death file through the same path gives 369 carried;
the extra item is "a note" (vnum 1000), handed out at login, not from
the file. Sam's preferred way next time: attach gdb to the running local
game and `call` those functions, which needs the game started from the
same shell or sudo (ptrace scope 1 here).

`do_reboot` now logs who scheduled, cancelled or clean-flagged a reboot
(cabarius/pr f22f1145); the 2026-10-27 20:50 UTC auto reboot had no
record of who set it. Not yet deployed to production.

### Spells, skills and class specs (2026-10-30, pr-be)

Decided with Sam: a spell is a kind (class) with definition and, in time,
behaviour; `pr_be/spell.py` has `Ability` (name, beats, min_position,
flags, targets, wore_off_msg, damage_type: Element, category, and
`cast(caster, target)` raising "not ported yet"), `Spell`, `Skill`, and
the `Element` enum (the nine resistance kinds). `tools/gen_spells.py`
wrote 235 Spell kinds and 84 Skill kinds into `pr_be/spells/`
(FireballSpell, BackstabSkill: the suffix keeps them apart from item
kinds; 59 table placeholders skipped; the C handler name is in each
docstring). Weapon proficiencies are NOT kinds: a proficiency is a pair
(weapon class name, how well) held by the character; 33 generated
kinds were dropped on Sam's point that they carry nothing.
CharacterClass: the spell/skill/prof tables became embedded specs,
plain records with no class_id: `CharacterClassAbilitySpec` base
(character_class id, min_level, difficulty, cost, max_at_guild,
max_learn, prereqs), `CharacterClassSpellSpec` (spell class_id, `pool`
mana|power and `pool_cost`: which of the character's two pools a cast
draws on; `required_items`: item kinds a member must hold to cast, the
class's study texts, NOT spell ingredients, they differ per class),
`CharacterClassSkillSpec` (skill: a Skill kind class_id or a weapon
class name; proficiencies are skill specs, no separate class).
`starting_items` by item kind class_id. All 40 classes converted:
1,749 spell specs, 1,381 skill specs (587 skills + 794 proficiencies),
nothing unresolved.

Class model rules settled with Sam the same day: (1) PersistentObject
is the root of everything that is or can be a persistent thing; those
are the classes the meta context maps, each abstract or concrete.
Concrete = `abstract = False` + its own class_id (never inherited;
PersistentObject forces class_id per class); a concrete class has
instances: Mob and its seven types (Shopkeeper, Citizen, Monster ...),
Board, BoardMessage, Room, Player all say abstract=False. Abstract =
shared shape, named by class name: Item, Sword, Ability, Character and
everything under Item/Ability without a class_id (`abstract = True` on
the root, inherited). A class with neither is refused at definition.
Mixins (Located) are plain classes outside the tree, unmarked and
unmapped. (2) a class_id only for classes with persistent or related
instances; (3) the meta context
maps every class by name (abstract ones too) and by id where it has
one, so specs name Sword by name and FireballSpell by class_id through
one map; (4) mixins are plain classes: `Located` (location/holder/
relocate) is no longer a PersistentObject; `Holder` is gone (module
function `held(holder_id, role)`); there is ONE `Item` (item.py; the
classes.py behaviour base folded in); the classes.py `Board` record
(board messages) was an error: Board is the item (concrete); a
`BoardMessage` is its own persistent thing (author, title, body,
posted, expires, priority) related to its Board by the new role
`posted_on` / `has_message`, and `Board.messages()` follows it (the
old collection was empty); the skills.tran `Skill` record class (one
junk row) removed since it collided with the Skill kinds' base. Next: Learned to
name spell/skill kinds by class_id (and weapon class names), then
SpellDefinition retires like the prototypes.

### Learned -> Character.learned (2026-10-30, pr-be)

Sam: Learned was a general proficiency instance. Now `Proficiency(Model)`
embedded: `ability` (Spell/Skill kind class_id, or weapon class name such
as Longsword for a weapon proficiency; no Proficiency kinds exist) and
`level` 0..100; `Character.learned: list[Proficiency]` with
`proficiency(ability)`. 19,926 Learned records folded onto 683 players
(all resolved), Learned class and collection gone. gen_spells.py gained
EXTRA: the remort talents 240-269 (REMORT_ADVANCED_* in const.h) as
Advanced*Spell/Skill kinds so every learned ability resolves (now 258
spells, 91 skills). Nothing references SpellDefinition any more except
gen_spells.py (its one-time source).

### pr-be/docs guide (2026-10-30)

`pr-be/docs/` now carries the guide to the Python form of the game:
README.org (index), class-model.org (identity, abstract/concrete,
class_id, meta context, full documents, the rules), class-hierarchy.org
(every family with [a]/[c]), prototypes-to-classes.org (the decision,
the generators, the instance migration and what it taught, what went,
consolidation later), fields-and-relationships.org (the rule, the 50
roles, what is a field or embedded, the cleanup), abilities.org
(spell/skill kinds, no proficiency kinds, class specs, learned, pools),
enums.org (names.py vocabularies, flags, Element), persistence.org
(documents, ids, collections, store, tools, rules). The older
role-considerations.org and commands.org stay as the working documents.

### Combat: the attack family as Character methods (2026-10-31, pr-be)

Discussion first: the C has three layers (command, one blow, the damage
sink). Sam: the general part lives in Character, subclasses add their
considerations; a skill check gates an attack but the attack is not run
from the skill; damage is computed from both sides so it is a plain
function, not `take_damage`; ticks are implementation, the actor owns its
strikes; attack first because it gives the overall shape across classes
fastest, so what is not ported yet is a TBD stub on the owning class, not
left out. First version used a `Combatant` mixin; Sam: no mixin, same
thing on Character; stat tables as dicts behind methods;
`available_locations()` for the height rule. Now: methods on `Character`
in classes.py (attack, slay, swing, round, kick, bash, batter, pummel,
backstab, assassinate, vital_stab, execute, sunder_armor, strike,
holy_strike, whirlwind, garrote, cheapshot, crippling_strike, mute_strike,
daze, ambush, slicendice, breath, cast_spell, die/make_corpse, can_see,
can_see_in_dark, available_locations, rolled_location, strength_to_hit/
_to_damage, dexterity_reaction/_defense, purity_multiplier) and the shared
pieces (_target, _may_attack, _skill_roll/_grade, _base_damage,
_special_damage, _bleed, _miss). `src/pr_be/combat.py` holds
`resolve_damage()` (the C's damage()), `weapon_check`, dice, the data as
dicts (STRENGTH, DEXTERITY, PURITY_PERCENT, HIT_LOCATIONS, race strokes,
BodyPart, remort numbers). Player and Mob override hit points, pools,
affect bits, immortality, after_death (player: spirit back with 1 hp; mob:
record and relationships deleted). Corpse for both, corpse_of only for a
player. 20 TBD stubs listed in docs/combat.org (law, affects, resistances,
messages, flee, exp/kill, weapon spells, penalties, apex, Room.is_dark,
Mob.choose_attack). Renames: Player.assassinate field -> assassinate_bonus
(alias assassinate, doc key unchanged); hit_points()/max_hit_points()/
resist_damage() to avoid Mob.hp and Player.resist. Private combat state on
Character: _aim, _hit_location, _wait, _next_strike. Mob's old fighting
methods folded in. Verified with an in-memory fake store (scratchpad) and
read-only loads of real player/mob docs. Noted: the Mob base class's
collection `Mob` shares its name with the prototype artifact collection.

### Renames: PRModel -> Model, apply location -> applies_to (2026-11-01, pr-be)

Sam, after the pulse-affect walkthrough: PRModel is just the pydantic
base for records embedded in another document, so it is now `Model`
(classes.py, store.py, item.py, docs). The C's APPLY_ "location" (which
stat, slot or resistance a modifier changes) is now `applies_to` on
Affect, and `applies_to` / `applies_to_initial` / `applies_to_finish` on
PulseAffect; the keys were renamed in place in the database: 1,341
documents in 309 collections (684 players, the rest mob instances with
affects). `EffectFields.location` (the 2011 world/SKILL effect records) renamed
the same way, in code and in its documents. Walkthrough findings kept for the affects design: the
C's one number space for "what caused it" (spell / remort talent /
weapon stroke / proficiency / skill / 57 named conditions 10084-10140
that are none of those); pulse-affect bitvectors are never set, Affect
bitvectors carry real bits (flying, true-sight, catform) plus three
unnamed tag bits (38 remort bonus, 39 double weapon spell, 46 item set
bonus); 4,048 Affects on players of which 3,842 are permanent item-set,
remort or weapon-spell markers and ~200 timed spell affects; six
players carry pulse affects. Sam's direction: pulse affects are a
schedule; land/pulse/finish become increments and decrements on the
clock list, caps by scheduling only what fits, re-landing cancels and
reschedules; proposed one `Effect` record replacing Affect and
PulseAffect, with `cause` a kind class_id or condition name and `caster`
an id. Not built.

### Effects and the clock: design (2026-11-03, pr-be docs/effects.org)

One `Effect` record (Model, `Character.effects`) to replace Affect and
PulseAffect: cause (Spell/Skill class_id or a Condition name for the 57
C states that are neither), caster id, started, duration (None =
permanent), three optional `Change`s (on_land, each_pulse, on_end:
kind buff/heal/damage/shield, applies_to, amount, area flags),
pulse_every, pulses_done, stacking (stacks, max_stacks, stack_scale,
cap, reset_on_reland), finishing spell with thresholds, sets_bits,
quiet, dispellable, message overrides, totals. Cooldowns become a dict
cause -> expiry. Verbs on Character: land, pulse, end; re-landing adds a
stack or resets. The clock, after discussion with Sam: the C's 6,000
slot wheel for anything within a revolution plus a flat far list; a
time is (cycle, slot) = (due // 6000, due % 6000), the clock a cycle
counter and slot index; at each wrap the far list is walked and entries
whose cycle matches drop into their slot. A heap was proposed and
rejected. An effect keeps at most two pending calls (next pulse, end),
rebuilt from the record on load; expired ones end quietly. Live stats:
paired increments through one `adjust`, caps applied on read, so no
rebuild-from-scratch. Migration of the stored lists sketched. Not built.

### Clock and Effect built (2026-11-05, pr-be)

`src/pr_be/clock.py`: the wheel (6,000 slots) plus far list, (cycle,
slot) times, `seconds()` from an epoch so tests drive time;
`context.clock()`. `Effect`, `Change`, `Thresholds`, `Messages`,
`Totals` in classes.py with the verbs on Effect (land/pulse/end/reland/
schedule); `Character.effects`, `cooldowns` dict, `bonuses` dict for
applies without a field, `adjust()` as the one way a stat changes,
`stat()` clamped on read (caps 99/90 players, 90/80 mobs), `wake_effects`
on load. `names.Condition` (49 members with C codes). Sam: "Embedded"
conflates a pydantic base with where instances live, so the base is now
`Model`, a plain pydantic class with the project config (renamed in
code, docs, SUMMARY). The 2011 effect-definition class `Effect` became
`EffectDefinition` and its collection was renamed (2 docs). Tests:
tests/test_clock.py (5), tests/test_effects.py (8), all passing under
`uv run pytest`. Combat still writes the old affect records; the switch
and the data migration are next, dry-run first.

### Combat on Effects; affect records migrated (2026-11-05, pr-be)

The combat methods now land `Effect`s and use `Character.cooldowns`
(combo points, stun/confuse, the bleeds with finishing spell, garrote,
ambush, slice and dice, shadowform, sunder armor, strike/ambush
after-effects, vital stab's poison); `Effect.same_as` joins re-landings
by cause + caster + what the changes apply to (the C's rule); caps
compare magnitudes so negative stacks (sunder) work; a stat-less buff
(combo points) is a tally in `land_applied`. `tools/migrate_effects.py`
dry-run then `--write`: 1,341 docs in 309 collections, 5,909 affects +
63 pulse affects -> effects (3,882 permanent markers/forms), 56 expired
cooldowns dropped, mob casters by namelist (22 by room), 7 unresolved
(no caster). Empty old fields unset from 7,807 more docs. `Affect`,
`PulseAffect`, `PulseCooldown` classes and the three fields removed from
Player and Mob. `names.Condition` gained `double_weapon_spell` (301).
Tests 13/13; combat smoke test passes; migrated players load and
`wake_effects` reschedules them.

### Equipment through adjust; recompute (2026-11-05, pr-be)

`wear`/`remove` apply and take back an item's applies (obj-file names
via `names.APPLY_BY_FIELD_NAME`, socket gems' applies), its
`spell_affect` bits, and for armour the C's apply_ac (effective_ac off
the covered part's armour, absorb onto its stopping; shield covers body
and head). `Item.applies()`, `Item.grants_bits()`. `Character.recompute
(fix)` replays base + gear + effects through `adjust` and reports what
differs; `bonuses` always recomputed. `tools/check_stats.py` read-only
over players: 447 of 697 differed before armour was wired, 37 after
(small stat differences, a few armour values); not fixed yet, causes to
look at (C clamp-on-write, remort stat bonuses outside the lists). tests/
conftest.py has the in-memory FakeStore; 17 tests.

### Stat fix run (2026-11-09)

The 37 players' differences were all traced: strength capped at 99 on
write (6), nothing ever applied over base (17 values, Tasha the clearest),
the retyped Black Knight's Hammer counted as a 34-AC shield by the C
(Kyle, Pomme, Treffert), and the immortal-built chess-set kinds edited
after the saves (most of the rest). Sam: run the fix. `check_stats.py
--fix` set every stored live value to base + current gear + effects and
saved the players; the report is now clean: 697 players, 0 differing.
`bonuses` (the applies without a field) is now stored on every player.

### Resistances (2026-11-09, pr-be)

`resist_damage` implemented: combat.py `element_of`, `stroke_flag`,
`resistance_check`, `adjusted_resistance_damage`, `resist_elemental`,
`resist_physical` (the C's CalcResistanceCheck, CheckResistanceDamageType
WithMinScale, PreProcDam, AdjustedResistanceDamage; RESIST_BASE 100.99,
SANC/RESIST/IMMUNE_STOP 50/35/100, the per-stroke stopping figures).
Character: `resistance(element)` = class resists by level/500 + race +
resist applies in `bonuses` + flag worth (`flag_resistance`, the C's
affect_resist_bits mapping); `spell_penetration`, `melee_penetration`
(soft cap), `stopping_at` (material share TBD), `sanctuary_bonus`,
`race_record` (Race by vnum, cached), `all_immune/resistant/susceptible`
incl. race flags. Mob adds its own resistances/penetration. Specials that
pre-resist pass `already_resisted=True`. The spell kinds already carried
the full GetSpellType element/category table (checked: 90 elements, 46
categories), so no regeneration; `Element.water` added. Races: only 1 of
54 has resist data; players store no base resistances (the C computes
them). Tests: tests/test_resistances.py (6); 23 total passing.

### Damage messages (2026-11-09, pr-be)

`damage_message` implemented in combat.py: `act()` (comm.c's $-codes with
sex pronouns and "you" for the viewer), `tell_three`, `weapon_message`
(dam_message: the 18 damage tiers, armour/miss/shield/death triples,
limb by race, verbs by stroke or druid form), `ability_message` (the
DamageMessage records by attack number, hit/miss/die/god, yellow wrap,
`damage_keyword` ladder), `limb_name`, `pronouns`. Colour marks kept
verbatim for the output layer. Tests: tests/test_messages.py (5); 28
passing.

### The first spells (2026-11-09, pr-be)

18 `cast` methods written by hand into spells/spells.py (fireball,
lightning bolt, burning hands, chill touch, magic missile, acid blast,
holy word; armor, bless, strength, dexterity, stone skin, shield,
sanctuary, fly, invisibility, detect invisibility; poison), each the C's
spell_<name>() for players and mobs. Spell base gained `effective_level`,
`hurt`, `bestow` (one Effect per change), `power_scale` (the C's
ScaleSpellPowertoSpell table by name), `hours()`. resolve_damage adds
spell power (class multiplier table + scaled spell power, 55%/45%) and
spell vamp. Item forms written too (bless flag on an item, invisibility
on an item, poison on food or a drink container). `Character.in_group`/
`leader()` (follows relationship),
`total_spell_power`, `Effect.grants_resistant` (stone skin's pierce
resistance). `Element` moved to names.py (import cycle). gen_spells.py
refuses to overwrite hand-written casts without --force. Tests:
tests/test_spells.py (7); 35 passing.

### Mob.choose_attack (2026-11-11, pr-be)

fight.c mob_attack ported: `Mob.magic_use()` (the `caster` field; 40 for
the assassinate-fifteen class hack), two rolls, a random pick from the
mob's skills or spells lists by name past the C's banned lists and
position rule, skipping skills with no Python method and spells with no
cast; `SKILL_METHODS`, `SELF_SKILLS`, `SELF_SPELLS` (the C's selfCast
list), class-spec cost, the mob_skill/mob_cast delays. Sam: the quips
are part of the experience; all 143 extracted from mob_attack onto the
Spell kinds as `incantation` (Ability field), used by the mob's cast. `_abilities_by_name()` maps names
to kinds. Tests: tests/test_mob_round.py (4); 39 passing.

### Rule: every message to a player is preserved (2026-11-11)

Sam: all messages sent to players in the C must exist and be sent in the
Python; a rule not to be broken (memory: preserve-all-player-messages).
Fixed what had slipped: the fireball's "You feel a blast of hot air" to
the rest of the zone (`Room.zone_people`), and the debug-flag variants
(`Character.in_debug`, PlayerFlag.debug): the number on an ability
message, the roll against the check on a resist, the percentage that
landed. Test added; 40 passing.

### All spells, batch 1: the protection spells (2026-11-11, pr-be)

Sam: all spells first, then travel and movement. Inventory of the 240
kinds without a cast: 209 have a C function (8,008 lines, dispel magic
934 of them), 31 do not (8 NULL table entries, 23 Advanced* remort
talents); for those the base `Spell.cast` now says the C's "That magic
is unimplemented/disabled." Batch 1, magic_prot.c: 30 casts (haven,
detect evil/magic, protection from evil, fireshield, invulnerability,
nosleep/nopoison/nosummon/nocharm, sense life, magic haste, haste, slow,
metalskin, heroism, protect/resist elemental fire/cold, shimmer, true
sight, infravision, aid, divine hand, shield of air, hand beyond death,
petrify (stone encase), crystal shield, aura of faith). Under the
message rule the cast_ wrappers' own lines were ported too, and the
first 18 spells gained theirs ("$N is protected.", the "Nothing seems to
happen." cases). `Spell.power_share` (calc_spell_power for buffs). The
REMORT and REMORT_ADVANCED tables corrected to the C's numbers and the
generator's Advanced-kind numbering. 48 of 258 spells cast. Tests 41.

### All spells, batch 2: the damage spells (2026-11-11, pr-be)

magic_dam.c: 26 casts (shocking grasp, colour spray, shriek, mage fire,
full harm, true word, ice lance, freeze, fire bolt, thors lightning (a
one-second Effect whose landing is the damage), repulsor, mind thrust,
disruptor, cause light/serious/critical, flamestrike, meteor swarm,
pword kill, call lightning (outdoors: `Room.is_outside`), harm,
corrosive spray, squeezed porcupine, thrown fire, thanosis word of
fire/cold (take `power=`, the C's second argument; cast_spell does not
pass extra words yet)), with their wrappers' lines. 74 of 258 cast.

### All spells, batch 3: magic.c (2026-11-11, pr-be)

magic.c: 73 casts (energy drain, dispel evil, blindness, clone, control
weather, create food, cure blind/light/serious/critical, curse, dispel
negation, detect poison, heal, regrowth, lifebloom, the five curses
(agony, corruption, doom, weakness, exhaustion: pulsing Effects that
stack per caster, a cleric keeps two going, others one; the oldest other
curse ends when over), soul link, silence, confusion, remove poison,
ventriloquate (does nothing, as the C), charm monster/person (follow +
charm Effect), the five breaths, drain vigor x3, wither, summon demon
(TBD: the burnt item and the demon), fury, calm, summon elemental (the
four midgard Elemental kinds, one in five hostile), vitalize power,
rejuvenate, age, ageing, heroes feast, full heal, the seven blessings
(group-wide, a landing buff plus a slow pulse buff to a cap, cooldown;
same family limit as the curses), divine light, shared light, faith
heal, divine shield, renew, flash heal, mystic heal, scry, sleep,
recharger, chilly, sunray, vampiric touch, vigorize x3, vitality,
farsee, fear, remove curse). Helpers in spells.py: `_crit` (the
critical-heal ladder), `_three`, `_restore`, `_cleric_purity`,
`_heal_shield`, `_shield_chance`, `_breath`, `_his/_him/_he`;
`_CURSE_IDS` / `_BLESSING_IDS` families. 148 of 258 cast.

Remort table fixed while doing it: `combat.REMORT` is now every
`REMORT_*` of const.h by lowercased name (366 entries). Eight thief
talents had wrong numbers (shadowform 306 not 112, whirlwind 358,
cheapshot 315, garrote 317, mute strike 344, crippling strike 304, daze
302, slicendice 313). The C's "advanced" checks are remort talents
(`REMORT_ADVANCED_SPELL_X`, `REMORT_ADVANCED_SKILL_X`), not the
Advanced* kinds: `Character.has_advanced(name)` and the new
`advanced_multiplier(name, divisor)` look up `advanced_spell_<name>` /
`advanced_skill_<name>` in REMORT. All 23 spell uses rewritten to
`caster.advanced_multiplier(...)`.

Tests: tests/test_spells_magic.py (5): curses pulse and are limited,
blessings land on the group and cool down, heals and renew, charm
person follows + silence/sleep/scry, vampiric touch + vigorize. 47 pass.

Next: magic2.c (24), magic_area.c (19), magic_obj.c (11), magic_relo.c
(10), spells1/2/3.c (17), DispelMagic; then travel and movement.

### All spells, batch 4: magic2.c (2026-11-11, pr-be)

magic2.c: 24 casts (mana, second wind, refresh, dispel good, turn, remove
paralysis, succor (a ScrollOfRecall), weakness, ineptitude, water
breath, know alignment, dispel magic (the 934-line C as a table of
`strip(kind, line, room_line)` calls over the same checks: self /
immortal / lower mob always, else a magic check with the resist-dispel
talent; the dispel negation stop; undispellable effects only by their
caster; I1..I5 only on oneself; the I10 extras), paralyze, conjure
elemental and cacaodemon (take `item=`; TBD: the stones/items that pick
the mob), faerie fire, green slime, pword blind, scare, find familiar
(kinds by C vnum 3090-3094; 17007 golem absent -> "You failed."), slow
poison, armour as air, replicate and mirror (a Demiwolf / Ghoul_223
reshaped as the C reshapes mob 1306 / 223)). Helpers: `_mob_kind(vnum)`,
`_summon`, `_tame`, `_charm_hours`, `_replica_names`, `_mirror_names`.
`Character.flee()` TBD stub (movement). 172 of 258 cast.

names.AffectBit: bits 38 and 39 named from const.h (`remort_bonus`,
`cacaodemon`; were bit38/bit39). Flags are stored by name, so the
Player documents were updated in place (684 had bit38, 330 bit39; 0
left). conftest `_Classes` iterates for the vnum lookup.

Tests: tests/test_spells_magic2.py (4): dispel magic strips with lines,
paralyze + weakness, replicate + familiar, refresh. 51 pass.

### All spells, batch 5: magic_area.c (2026-11-11, pr-be)

magic_area.c: 19 casts (nova (the rooms next door too, through
`Room.exits()`), firestorm, ice storm, cone of cold, chain lightning
(dealt as lightning bolt, as the C), geyser, gust of wind, faerie fog,
porcupine, bloodspines, gathered wings, sphere of no seeing, acid
cloud, clinging vines, poison cloud, all to stone (petrify on each),
speed time, inferno (untyped damage, power spent), with their wrappers'
lines). `_area(spell, caster, each)` is the C's generic_area_room: a
resistance check at modifier 10 per bystander. Casts the C fires from
a weapon take `weapon_spell=True` for the improved-weapon-spell scale.
190 of 258 cast. Tests: tests/test_spells_area.py (3). 54 pass.


## C game request: detritus search (2026-11-11, not started)

Nitemare asked for object 15442 "detritus" to be searchable: `search
detritus` rolls a D100 with vision-spell bonuses, hands out one of four
prize tiers, and sets a 1-hour cooldown on the player and on the pile.
Doable as a new `search` command plus a C object special registered for
15442 in `spec_assign.c`; the game has no attachable scripts. Full ask,
the C pieces that fit, and the questions sent back are in
`explorations/detritus-search.org`. Prize vnums 15449-15455 received
2026-11-12 (four items on a 100, not six). Top prize on a natural 100 only;
only the highest vision bonus counts; `search` on nothing says "Huh?" and
is meant for reuse (grass, etc.). Nitemare wants to set the prize table
in their own data: a `search { find {...} ... }` block in the .obj file,
modelled on the existing `touch` block. Approved and built 2026-11-13: new
`search` command, obj field 83 in the schema, loader, player cooldown as a
saved pulse cooldown, pile lock via `use_cooldown`. Tested on the local
dev pr3 (prize found, pile lock, player cooldown, "Pardon?" elsewhere).
The block for 15442 is Nitemare's to add (text in the explorations
note); the world repo is clean. src commit `2936b8e8`, deployed to pr3-pr 2026-11-13 20:14 UTC (pulled, built,
`restart_pr_server.sh`; bun reconnected within seconds). World not yet
recompiled: waiting on Nitemare's block. Her first compile failed with
"Unrecognized token: search": production's `tran` was stale (its makefile
did not depend on libPR.a). Relinked by hand 20:26 UTC; makefile fixed in
src 0c6003ce and pulled onto pr3-pr. A deploy is pull, `make all`, check
`tran` relinked, restart. Deploy code with or before the
recompiled world: the old binary exits on the unknown obj field. Test
account sbtester left in local live/lib. Pre-existing bug found: an
unchecked fopen in `save_acct` segfaults the server when
`account/<letter>/` is missing.

### All spells, batch 6: magic_obj.c, magic_relo.c, the wrapper-only kinds (2026-11-11, pr-be)

magic_obj.c (10): create water, enchant weapon, locate object (`name=`),
identify, dispel invisibility, create light, continual light, animate
dead (Zombie_100 reshaped from the corpse), portal (MistyPortal now has
`to` and `owner`), warp weapon. magic_relo.c (11): beacon
(`set_beacon=`; the beacon is a private attr, not saved, as the C),
delayed teleport (a clock call), telelook, translook, teleimage,
transmove / telemove / astral walk (the C's room picker is compiled
out, so they fail as the C does), word of recall, teleport, summon.
spells1/2/3.c wrapper-only (14): multiple magic missile, knock (an
Exit or a Container), monsum one to seven (`_create_monster`), minor
creation (`what=`), spirit war, levitate, knowledge to health / power.
Earthquake (missed in batch 5) added. **226 of 258 kinds cast**; the 32
without are the 23 Advanced kinds, offensive/defensive mastery and the
7 the C table has no handler for (phase, restore, polymorph self,
summon object, sending, golem, command): all answer with the base
"That magic is unimplemented/disabled."

Built for them:
- `Item.identify_to(viewer, percent, say)`: cmds1.c identify_new in
  full (item lore; also what the identify/lore commands, shops and
  auctions will use). TBD inside it: item sets (no record yet), the
  special-procedure note, gem removal costs.
- `Item.take_damage(attacker, owner, element)` / `scrap(owner)`:
  fight.c DamageOneItem / ItemSave / DamageItem / MakeScrap with the
  ItemSaveThrows and materials tables; `Weapon.average_damage()`,
  `Armor.reduction_rating()`, `Corpse.consents(who)`.
- classes.py: `Character.flee/look/look_at_room/death_trap/fall_down/
  drop_everything` TBD stubs (movement next), `home_room()` (bound_to),
  `clan()` (member_of), `Player.age()`, `Room.with_vnum/allows/
  magic_ok/teleport_target/is_raining(TBD)`, `Exit.reverse()`; the
  corpse now records the dead one's level and hit points (real_cost,
  value) as the C does.
- The C's `eff_level` (uncapped) vs `ELVL20`: `Spell.effective_level`
  is the capped one; locate object and create water use the level.

Tests: tests/test_spells_objects.py (4). conftest: `find` now matches
equality and $regex; roles bound_to/member_of. Whole suite: 58 pass.

Spells are done. Next: travel and movement (do_move, do_flee, look,
consider_fleeing, wander/go_home, the auto-look after teleports, the
death trap and fall rooms), which fills the stubs above.

### Travel and movement (2026-11-12, pr-be)

move.c, offensive.c do_flee, look.c, utils.c event_teleport / event_river,
trap.c, mobact.c: ported as Character, Room, Exit, Mob and Trap behaviour.

Character (classes.py, the "Travel and movement" block):
- `go(where)` (do_move), `go_through(exit)` (Move: vines, paralysis,
  confusion, stone; followers come along; autoclose doors), `raw_move`
  (RawMove: charm, capacity, the barring flags, the sector's boat / fly /
  gills and move cost, delay and exhaustion, crippling, tracks, move
  traps, the look, death and fall rooms, sector damage), `display_move`,
  `valid_move` (auto open / unlock unless manual_unlock), `enter`,
  `leave`, `go_raw` and `run(path)` (do_go: a run on the clock, each step
  after the wait less the constitution's walking bonus), `stop_running`.
  Named `go_through`, not `move`: `move` is the Player / Mob pool field.
- `flee` (do_flee in full: the fled one hunts and hates a player who
  got away, a mob fears), `fall_down` / `_fall` (the fall rooms on the
  clock, damage by rooms fallen and weight), `death_trap`, `drop_everything`.
- `move_to` now also starts the room's events on arrival: a timed
  teleport (`_teleport_event`, reading `_teleport`), a river's current
  (`_river_event`), a dispel-magic room's dispel.
- Doors on an Exit or a Container: `open_`, `close_`, `lock`, `unlock`,
  `pick`, `crack(target, guess)` (the Mastermind lock, strong and weak
  clicks, twelve tries), `has_readied(key)` (a Key kind by class name or
  id, carried, inside a container, or worn; keys with uses crack and
  crumble), `raw_open_door`, `raw_close_door`, `raw_lock_door`,
  `phys_unlock_door`.
- Positions: `stand`, `sit`, `rest`, `sleep`, `wake(other)`, `pray`;
  `follow_command(leader)` (do_follow), `max_followers`, `followers()`,
  `count_following`.
- Looking: `look(argument)` (the room: name, description unless brief or
  running, exits, "A road leads to the ...", things, people, tracks; "at",
  "in", an exit, "room"), `look_at`, `look_in`, `look_dir`, `scry_dir`,
  `look_room`, `look_at_room(room)`, `show_room`, `show_char(other, mode)`
  (room line / a look / a peek), `show_item`, `list_items` (alike things
  counted, traps by the find-trap skill), `list_people`, `item_condition`,
  `describe_pos`, `describe_flags`, `find_here(word)` (generic_find with
  n.word), `can_see_item`. `show_track` keeps its lines; the track skill
  itself is TBD.
- Still TBD inside: `remove_arena_only`, `in_contest` / `sports_cast`,
  `show_map`, `is_connected` (link dead), the player's auto-aggressive
  setting (no field yet), night darkness (`Room.is_dark` is the flag
  without a light burning).

Room: `direction_number`, `exit_toward(n)`, `exit_named(name)`,
`sector_record()` (the Sector by name, cached), `extra(key)` (the `_fall`,
`_teleport`, `_ex<n>` markers), `say(text)`, `leave_tracks` / `tracks()`
(the newest three, in memory), `spring_move_trap`, `is_lit`, `zone_id`.
Exit: `flags()` (state over info), `set_flags` / `clear_flags`, `name()`,
`first_keyword`, `has_keyword`, `is_secret`, `can_go`, `can_go_human`,
`new_crack_code`. Container: `new_crack_code`. Trap: `trigger(who)`
(TriggerTrap by level and dexterity reaction), `hurt(victim)` (the words
by kind; TBD: TrapSleep, TrapTeleport). `Position.running` added.
combat.py: `CON_SPEED_WALK`, `DEX_REACTION`, `WAIT_QTR_SEC`,
`PULSE_VIOLENCE`, `MAX_ACHIEVABLE`.

Mob (mob.py): `think()` is mobact.c act_state in order: grouping with its
kind, the special procedure's cadence, hatred decay (TBD), healer,
hunting (`hunt_step`: MobHunt with `choose_exit`, a breadth-first
find_path; Count Buntavic's `ambush_quarry`), `act_aggressive`
(`find_victim`: FindVictim's class weights), `aid_friends`, `scavenge`
(with the trap check), `maintain_position`, `act_hateful`
(`knows_hatee_location`), fear (`find_a_fearee` then flee), `wander`
(mobile_wander; a stay-zone mob without a spawn zone treats the zone it
stands in as home), `guard_master`. `go_direction` (a humanoid opens and
unlocks), `mob_initiate` (a skill before the first blow), `check_peaceful`,
`can_fight`, `blocks_move` (the hook for kinds that bar the way),
`consider_fleeing` (a wimpy mob under a fifth). TBD: `decay_hatred`,
`cast_buff_spell`, `spread_hatred`, `find_items`, `discard_items`.

Tests: tests/test_travel.py (6): walking with both rooms' lines and the
move cost, a locked door opened with a key that crumbles, followers and
flee, fall rooms and a death trap, look and the positions, a sentinel
stays while a mob wanders and a hunter finds its quarry. 64 pass.

### The remaining mob TBDs (2026-11-12, pr-be)

mob.py: timed hatred and fear (`hate`/`fear` record the expiry in
memory beside the relationship, as the C's opinion lists; `hates`/`fears`
honour it), `decay_hatred`, `spread_hatred` (the whisper, "Kill <name>
on sight!"), `forget_hatred`, `is_police` (TBD: no kinds marked),
`keeps_shop`; the item mind: `rate_effects`, `rate_armor`, `rate_object`,
`rate_weapon` (-5000 as the C), `find_good_pos`, `find_best`,
`find_items`, `discard_items`; `cast_buff_spell` (mob_cast_buff_spell
with the 44-spell `_BUFF_WORDS` table; druid forms and shadowform call
TBD stubs until the skills). The hatefield preferences (race, sex,
class, alignment) are not in the mob data, so Hates is the list alone.

classes.py, handling things (for the mobs and for the item commands to
come): `get_item` (phys_get, money counted in), `remove_item`
(phys_remove), `junk` (phys_junk), `wear_item` (obj2.c wear() in full,
every check and message), `wear_in_slot`, `wield`, `wear_keyword`,
`worn_in`, `can_carry_item`, `carry_weight_limit`, `carry_volume_limit`,
`wield_weight_limit`, `can_loot`, `can_have` (TBD: limited-item world
limit), `meets_level_limit`, `death_cry` (TBD). combat.py: `STR_CARRY`,
`STR_WIELD`, `ONE_POUND`. item.py: `Trap.send_to_sleep`, `Trap.teleport`.

Tests: tests/test_mob_minds.py (3); conftest has every wear slot role.
67 pass. docs/travel.org has the section.


### The item commands: get, drop, wear, remove (2026-11-13, pr-be)

The first commands as commands. `pr_be/command.py` is the core from
docs/commands.org: `@command(*words, position, level, lag, mobs,
disabled, arena, **options)` registers a function of (issuer, argument)
in `COMMANDS` (the C's cmd_info[] without the numbers; the options are
what the C passed as the sub-command number); `find_command` (exact,
then abbreviation in registration order), `split_line`, `one_argument`,
`two_arguments`, `only_argument`, `how_many` ("all.x" / "n*x" capped at
9); `may_run` is interpreter.c command_process's gate with every message
(Pardon?, the arena referee, disabled, creatures, paralysed, confused,
the nine position lines; stops a runner, clears hide); `interpret` (a
line to a partial, "Arglebargle, glop-glyf!?!" when unknown), `run`
(gate, function, lag), `execute` (both). The player FIFO and the wheel
are still to come; `execute` is what tests and mobs use now.

`pr_be/commands/things.py`: `get`/`take` and `getnodrop` (do_get, all
eight forms including "all corpses" and the locker refusal), `drop`
(do_drop: n*x, all*x, n x, coins, all), `wear` (do_wear, with the
eighteen body locations by prefix), `wield`/`grab`/`hold`
(do_specific_wear), `remove` (do_remove: a thing, all, or "1,3" by
position in the worn list), `junk` (do_junk). Each is the C handler as
a top-level function that reads the words and asks the objects.

classes.py, what the objects know: `isname` (utils.c isname in full:
prefix after one letter, the ' and ` forms, the trailing '.'),
`split_count`, `find_item` (get_obj_in_list_vis); on Character
`find_carried`, `find_worn`, `find_accessible` (get_obj_vis_accessible),
`worn_items` in the C's slot order (`WEAR_ORDER`), `holds_count`
(obj_count_char), `too_many` (the per-player limit; the world limit is
still TBD), `can_shift`, `can_carry` (obj1.c can_carry with its
messages; `can_carry_item` stays the bare CAN_CARRY_OBJ),
`can_get_unbound_nodrop`, `can_drop` (CAN_DROP), `_drop_timer`
(DROP_TICKS = 30 into `phaseout`, ×200 for nodrop, not for an immortal
or in an autosave room), `drop_item` (phys_drop), `drop_coins`,
`shift_item` (phys_shift), `is_auctioneer` (TBD: no kind marked).
`get_item` now uses `Money.worth` (it read a field Money never had).
item.py: `Item.owner` (the C's obj->owner, for nodrop items; it was
read by getattr before and never existed), `Money.pile(amount)`
(create_money with the coin-count guesses), `Trap.springs_on_any`,
`Trap.springs_on_get`, `Container.spring_inside_trap`. combat.py: `I6`.

Tests: tests/test_things.py (11). 78 pass. docs/commands.org has a
"Built" section pointing at the modules.

graphify: reinstalled (uv tool `graphifyy` 0.9.108, skill under
~/.claude/skills/graphify). The September graph had only src/py_json/
world; `graphify update .` with the home repo's .gitignore honoured
pruned src and pr-be (both are ignored sub-repos), so
graphify-out/.graphify_build.json now sets `"gitignore": false` with
explicit excludes (live, world, Backups, .venv, node_modules,
__pycache__). The graph covers pr-be (14k nodes) and src (4k). Use
`graphify explain "<symbol>"` for where a C or Python function lives
and what calls it, before any grep.

### Commands are a parser and an action (2026-11-13, pr-be)

Sam: the single command function mixed two levels, what the player
types and a Python function with real arguments. Rewritten: each
command is a pair. The parser is what `@command` registers; it takes
(issuer, text), does that command's word work with the C's messages for
what is missing, and returns the action, a `partial` of a level-two
function with objects (or None). The action is a plain function of
issuer and objects, or an existing object method (`drop_item`,
`drop_coins`, `wear_item`, `junk`); mobs and timers call it directly.
`interpret` is find, gate, parse; `run` is the action then the lag.
things.py: `parse_get`/`take_all`/`take_from_floor`/
`take_from_container`/`empty_container`/`loot_corpses`; `parse_drop`/
`drop_items`/`drop_all`; `parse_wear`/`wear_all`; `parse_wield`;
`parse_remove`/`remove_items`/`remove_all`; `parse_junk`. An action
skips a thing that has moved since the line was read. 79 pass.
docs/commands.org "Built" describes the shape.

### Put and give (2026-11-13, pr-be)

things.py: `parse_put` / `put_items`, `parse_give` / `give_items` (and
`Character.give_coins` for "give n coins"). On Character: `put_item`
(do_put's rules: a no-drop item or a container of them only into a
container on you, not a container, cursed, test, the insurance token,
a pouch takes only spell components or socket gems, no corpse, closed,
into itself, fit), `give_item` (can_carry for the receiver, a humanoid
mob's polite refusal via rate_armor/rate_weapon, cursed/test, the
no-drop transfer window `NODROP_TRANSFER_WINDOW` = 24 hours, a container
of someone's no-drop, the rarity log), `give_coins`, `_refuses_gift`,
`is_spell_component` (the class spell specs' required_items),
`find_person_here` (get_char_room_vis). item.py: `Container.fits`
(OBJECT_FITS_IN_OBJECT, volume and the three sorted dimensions),
`contents_volume`. Tests: 2 more in test_things.py; 81 pass.

### The door and look commands (2026-11-13, pr-be)

commands/doors.py: open, close, lock, unlock, pick, crack as parsers
returning the Character's own `open_`, `close_`, `lock`, `unlock`,
`pick`, `crack` (a container carried or here first, else `find_door`).
commands/looking.py: look/l, read, inventory/i, equipment/eq, exits,
scan, examine, describe. New on Character: `say` (comm.c do_say, with
the stupid flag, timestamps, echo), `show_inventory`, `show_equipment`
(every slot numbered, "<nothing>", dual-wield shown as wielded),
`show_exits` (cmds3.c, mortal and immortal forms), `nice_name`, `scan`
(cmds1.c with the class, race track and scan-skill bonus), `examine`
(cmds1.c do_examine on a thing: material, weight, volume, measurements,
the appraise skill's estimate with the C's hash, sockets, socket gem
lines, set name, socket bonuses, then `identify_to` for a common item or
an immortal; describe says every line to the room). `_hash_string` is
look.c hash_string. Left out: examining an item set by name (the set
bonus display is the item-set feature). Tests: tests/test_doors_looking.py
(3) over the travel world; 84 pass.

### The player queue and the wheel (2026-11-14, pr-be)

The wheel already existed (clock.py). New: `pr_be/engine.py` `Engine`
(`connect`/`disconnect`, `pulse`, `run`, `run_seconds`): each pulse ticks
the clock, then every connected player takes a turn, comm.c game_loop's
order. On Character: `_input` deque, `queue_input`, `pending_input`,
`clear_input`, `take_turn` (the C's `--wait <= 0` then one line:
interpret, run, wait = 1, idle timer reset). A new connection gets wait 1
as the C does, so its first line runs on the first pulse. Not yet:
scheduling mob `think` on the wheel, the periodic pulse blocks (zone
save/reset, affect pulse, special rooms, tic), output and prompts
(connection layer). Tests: tests/test_engine.py (3); 87 pass.

### Movement and posture commands (2026-11-22, pr-be)

commands/movement.py: north/n, east/e, south/s, west/w, up/u, down/d,
ne, se, sw, nw, enter, leave, go, flee, follow, stand, sit, rest, sleep,
wake, pray, all parsers over the existing Character methods (`go`,
`enter`, `leave`, `run`, `flee`, `follow_command`, `stand`, `sit`,
`rest`, `sleep`, `wake`, `pray`). It registers first so the one-letter
words are the directions. command.py: `priority` and `flush` on a
command; `Character.queue_input` is a heapq by (priority, arrival), the
behaviour of queue.c write_to_pq: the line's command is found on
arrival, a flushing command (flee 100) drops everything of lower
priority; `queued_lines` shows the order; `take_turn` pops the head.
Sam: use Python's priority queue, not a hand-rolled insert. Tests:
tests/test_movement_commands.py (5); 92 pass.

### Account passwords: in the database, checked at login (2026-11-22, pr-be)

The database had no password hashes: the JSONL was extracted without
`--include-secrets`, which strips `pw` from players and accounts. Sam:
they should never have been missing; the goal is players logging in with
their current credentials. In the C the login password is the account's
(nanny.c), DES crypt salted with the account name, first ten characters
kept; a character's own `pw` is only for transfers between accounts.

`pr-be/tools/load_account_passwords.py` re-reads the accounts with
secrets from the newest Backups/players_*.tar.gz (the extractor in
py_json, reached by path) and sets `pw` alone on each Account document
by `source`. Run 2026-11-22 from players_2026-09-30.tar.gz: 279 of 279
updated. No hash is written anywhere but the database.

`pr_be/passwords.py`: `des_crypt` from passlib's pure-Python des_crypt
(Python 3.14 has no crypt module; Sam: no direct dependence on the
system libcrypt, a Python module is more portable; checked against the
textbook vector), `matches_des` (the C's strncmp of ten),
`hash_password`/`matches_hash` (scrypt, stdlib, `scrypt$salt$hash`).
`Account.check_password(typed)`: the scrypt form when present, else the
DES form; a DES match calls `set_password`, which stores the scrypt form,
clears `pw` and saves, so each account moves to the new scheme at its
owner's first login. `Account.password_hash` is the new field.
Tests: tests/test_passwords.py (3); 95 pass.

### The connection layer (2026-11-23, pr-be)

The first slice: an existing player logs in with their current password
and plays. `pr_be/server.py` (asyncio listener, the pulse at 100 Hz;
`uv run python -m pr_be.server --port 4000 --lib ../live/lib`),
`pr_be/connection.py` (`Connection`: telnet stripped, lines to the login
state or `queue_input`, `send`/`flush` with colours and prompt, `page`
as comm.c show_string, `close` as close_socket), `pr_be/terminal.py`
(the `#{...}` tags against live/lib/termcap, `render`, `strip_colour`),
`pr_be/prompt.py` (make_prompt in full without MXP; the uncoloured `%h`
shows `((shield))hit` whenever alive, as the C does), `pr_be/login.py`
(nanny for an existing account: banner, name, password, reconnect,
terminal, welcome, menu, character choice, lockout, enter; the
unported menu letters answer the C's "Currently disabled for
debugging."). Player: `_connection`, `is_connected` (no longer always
True: a test player shows `[link dead]`), `tell` writes to the
connection, `attach`, `lose_link`, `reconnect`, `load_room`,
`enter_game`. Account: `characters()`, `missing_info()`. Engine:
`players` is everyone in the game, `connections`, `enter`/`leave`, the
pulse flushes connections. combat.py: the LOAD_ROOM constants.
docs/connection.org (in the README index) lists what is not yet there.
Smoke-tested against the real database on a local port: banner, unknown
account, illegal name, empty line closes. Tests:
tests/test_connection.py (7); conftest has `character_of`; 102 pass.

### Mail is the player's own (2026-11-23, pr-be)

Sam: mail belongs with the player, a Mail class with instances; it does
not land in the hands unasked; the room has no part in it; no new verb.
`Mail` now has `to` (was `character`, alias kept), `sender`, `text`
(the C's From/To/Date header stays as the first lines), `sent`,
`received` (None while unread), `header()`. Player: `mail()`,
`unread_mail()`, `list_mail()`, `read_mail(n)`, `delete_mail(n)`,
`send_mail(note, name)` (do_mail's checks and words; the note is used
up; a recipient in the game hears the daemon at once). On entry, only
when letters wait, the player alone hears "A mail daemon runs up to you
and tells you you have mail." commands/mail.py: `mail` lists, `mail
read N`, `mail delete N`, `mail <note> <player>`. tools/migrate_mail.py
run 2026-11-23: 4 of 4 records migrated (sender from the From line,
sent None, unread). Tests: tests/test_mail.py (2); 104 pass.

### Writing on a note (2026-11-29, pr-be)

The C's "string editor" is only a capture: lines appended until one
ending in '@', a limit, a callback (modify.c string_add). Now
`Connection.capture(limit, then)`, with the `] ` prompt and the C's
writing flag (`PlayerFlag.veg`) on the player meanwhile; "String too
long -- Trucated." past the limit. `Player.write_on(note)` says "Ok..
go ahead and write.. end the note with a @.", the room sees "$n begins
to jot down a note." (kept at Sam's word), and the text lands in
`note.action`. commands/mail.py `write` (do_write's checks and words:
the note, a named pen or any pen carried, nothing written already).
Board posts, replies, descriptions and plans will reuse the capture;
boards wait for item specials. Tests: one more in test_mail.py; 105 pass.

### Design: the object cache (2026-11-30, pr-be, uncommitted, not built)

Found while discussing quit and save points: `store.load` queries on
every call and returns a fresh object each time, so two lookups of a
player are two objects; only location rows write through; field changes
reach Mongo only on an explicit `save`. The fake store hides this. Sam
had been waiting for more coverage to raise it. Agreed design in
docs/cache.org: one dict id → entry (object, state new/clean/modified,
`initial` dump for the compare at write time, recency node, pending rows,
role maps) inside the Store; active players, their rooms and contents
pinned and ejected at lifecycle moments (quit, death, room emptied) with
"write if new or modified" on the way out; everything else in a bounded
`OrderedDict` LRU with the same rule; Room/Character load eagerly with
their rows and related objects in two queries; `find` resolves ids
through the cache; `relate`/`unrelate`/`relocate` keep signatures and
record added/removed rows so writes can be deferred to save points later
(`write_through` on to start; decide on measurements). Open: the recency
bound, mobs outside the 115 saveable zones, when to turn write-through
off. Next: build it, then quit and the save points on top.

### The object cache, built (2026-11-30, pr-be)

pr_be/cache.py (`Entry`, `Cache`) and the Store over it (see
docs/cache.org "Built"): one object per id, eager loading of a Room or
Character with its rows and related objects, role maps answering
`related`, write if new or modified on `flush`/`evict`/overflow,
`relate`/`unrelate` patching maps and writing or logging
(`write_through` on). `Located.relocate` now goes through
unrelate/relate. FakeStore has the entry points as no-ops. mongomock is
a dev dependency for tests/test_cache.py (5). The travel test defined its
own `BrassKey` with an invented class_id; the real Store's class table
(reflection over every PersistentObject subclass, keyed by name and id)
refuses it as a duplicate of the real kind in items/key.py. Never seen
before because no test built a Store. Fixed by using the game's own
BrassKey (Midgard 3301) in the test, not by inventing another name; a
test should use a real kind where one fits.

Data fix 2026-11-30: 684 Player documents had `remort_bonus` in
`affected_by` and `bit38` in effects, 330 had `bit39`, from the 11-11
rename of affect bits 38/39 (the loader wants the labels
`remort-bonus`/`cacaodemon`); those players could not be loaded at all.
Fixed with three targeted `update_many` on the live db; all 697 players
load. Smoke against the real db: room 3000 (46 people) loads in 124 ms
into 632 entries, a second load is the same object. 110 pass. Next:
quit and the save points as the cache's first lifecycle callers.

### Spell helpers onto Spell (2026-12-07, pr-be)

Sam: the 22 loose functions at the top of spells/spells.py were all part
of a spell's action on its targets, so they belong on Spell. Moved as
methods (static where they take no spell): `stat_spell_amount`, `crit`,
`three`, `restore`, `cleric_purity`, `heal_shield` (the receiver is the
spell whose power share applies: `self` or `FaithHealSpell()`),
`shield_chance`, `breath`, `area`, `weapon_spell_scale`, `arrive`,
`summon`, `tame`, `charm_hours`, `replica_names`, `mirror_names`,
`create_monster`, `WORLDZONES`. The pronoun trio is gone in favour of
`combat.pronouns` (imported lazily in each cast that uses it: combat and
classes import each other at module level). The vnum lookups are on the
meta context: `kind_by_vnum`, `mob_kind`, `item_kind` (FakeStore's
`_Meta` too). 240 call sites rewritten; no outside module imported the
helpers. Also found: an uncommitted IDE edit in combat.py added a
top-level `from pr_be.classes import Character` for type hints, which
made every cold import of pr_be a circular-import failure; the import
now sits under `TYPE_CHECKING`, the hints kept. 110 pass.

### classes.py split into layers (2026-12-07, pr-be)

Sam: classes.py should be broken up so `Character` can be imported and
used as a type anywhere; a `characters.py` holding Character, Player,
Mob. Done by a script that cut classes.py, combat.py and mob.py at
class boundaries; every code line landed in one new file, only import
lines were rewritten. Layers, each importing only from those above:
names → rules (combat's constants, stat tables, REMORT, BodyPart, dice,
pronouns) → model (the base classes and embedded records) → effects →
combat (the sink and messages) → characters (Character, Player, Mob and
the mob kind bases, PlayerTimes, Kill, Mail, ItemSetAbility,
RemortBonus) → rooms (Room, Exit) → accounts → world (Zone, Race, Clan,
Sector, CharacterClass, ItemSet, Shop, Storage, the tables). The two
reverse edges stay inside method bodies: Character's combat methods
import the sink lazily; rooms reaches Character through `_character()`
and accounts imports Player in the one method that loads one. combat's
`resolve_damage(attacker: Character, target: Character)` hints are
under TYPE_CHECKING, the standard form for a type from a module that
imports you. classes.py and mob.py are deleted; all 323 import sites in
src, tests and tools (201 files, mostly the generated kind files) point
at the new homes. Every module imports cold in any order. docs/README.org
has the layer table; class-hierarchy.org and combat.org repointed.
110 pass.

Then Sam: a `utils.py` for helpers like `_hash_string` that belong to no
category. Added, importing nothing from the game: `hash_string`,
`isname`, `split_count`, `find_item`, `extra_description` (utils.c,
handler.c, look.c), public names. Taken out of characters.py; the
command modules import them from utils. The item-shaped look.c helpers
(`_two_handed`, `_length`, `_wear_word`, `_condition_number`,
`_char_condition`, the wear-slot and liquid-colour tables) stay in
characters.py for now. 110 pass.

### number and dice to utils; lazy imports lifted (2026-12-08, pr-be)

Sam, reading spells.py: `number` is a general thing, not combat's, and
things used all over a module should be top-level imports. `number` and
`dice` moved from rules.py to utils.py; `Dice.roll` in model uses
`dice`. The 139 `from pr_be.combat import number`/`dice` lines inside
method bodies in characters.py, spell.py, item.py and spells/spells.py
(leftovers of the old circular import) are gone, replaced by one
top-level `from pr_be.utils import dice, number` each; combat.py and
rooms.py import `number` explicitly instead of through the rules star.
The one test that patched `pr_be.combat.number` now patches
`pr_be.characters.number`. 110 pass.

### Spell descriptions as a field (2026-12-08, pr-be)

Sam, reading the Spell kinds: the class docstring was only a C pointer,
useless inside Python; the real description sat in the cast docstring;
a field is searchable from the database. Sam asked whether the C had
described spells: not in spell_info (beats, position, flags, targets,
pointer only); the descriptions are the 167 `.topics spells` entries of
help_table, already in the db as HelpEntry (usage, type, save, tomes,
text). Those stay the player's; the new field is the designer's.
`Ability.description` added; `SpellDefinition.description` added so the
table rows carry it too. A script rewrote all 258 Spell kinds and 91
Skill kinds: the class docstring and the cast docstring's leading C
reference become one `#` comment above the class
(`# SPELL_ARMOR, spell table entry 1; C: cast_armor(); magic_prot.c
spell_armor`), the rest of the cast docstring becomes
`description: str | None = ...` after `name`, cast keeps no docstring
(one docstring-only stub, Ventriloquate, now reads `pass`). 226 kinds
have a description; the 32 without are the castless table entries.
tools/describe_spells.py wrote the 226 onto their SpellDefinition rows
by number (targeted update_one; 14 spell rows have none). 110 pass.

### The law and the arena (2026-12-28, pr-be, uncommitted)

crime.c, offensive.c CORRUPT and the arena's running pieces ported as one
clump; the arena and chaos commands, consent, the arena-only sweep and
the police mark were in already. `Character.may_harm` is CORRUPT whole:
pets ("That's X's pet.", a charmed one strikes only what its master
fights), the 500-level rule ("You don't think attacking X would be a good
idea."), the clan rules in the classic world (PK clan for clanmates, both
clans open to killing others for strangers), the arena exempt.
`find_criminal` / `note_crime` are crime.c whole: the blame rules, the
police mobs' catch by kind (3060 three in ten, 3067 seven, 3069 four),
"Ooops... you just got caught.", the shout, fifteen minutes of hatred,
the guard called, and the fifteen-minute rent lockout that is the C's
only criminal mark (`is_criminal`). **Finding: the law is dead code in
the C.** find_criminal names only a player striking a player, and
make_criminal refuses exactly that pair ("no crime for pvp"), so nothing
past the gate ever ran in the live game. Kept gate and all for Sam to
decide. The arena: `in_contest` (IN_CONTEST: a mortal in rooms 900..972),
`sports_cast` ("SPORTS NEWS: ..." to all but PLR_NOSPORTS), the
new-fight and "was defeated by" calls, `Character.arena_death` (fight.c
dieWithXPPenalty's arena branches: a mob killed there is simply gone, a
player is whisked to the mortal load room at 25 hp, restored when a
contest is on), `Engine.arena_hour` (wizard.c arena_monitor: the hourly
terms while open, the fields made unpeaceful at the start, winner takes
the pot, the end game at five hours to go, the draw splits half the pot)
scheduled by `chaos` through `Engine.start_arena`. `Corpse.consents` gains
obj1.c's PK_LOOT rule ("Join a clan that can KILL players and you can
loot :)"). Constants ARENA_START/ROOMS/ENDGAME_START/ENDGAME_ROOMS/TOT and
MIN_CHOSEN_LEVEL_DIFF in rules.py. The arena test showed
tests/test_loop_leftovers.py's corpse test depended on the random
sequence (an aggressive rat could drive the hero off before the corpse
dissolved); its rat is now peaceable. Tests: tests/test_law_and_arena.py
(6); 313 pass. Pyright on characters.py is clean: two older undefined
names fixed 2026-12-29 (`_LOCATION_SLOTS` is in model.py but the star
import skips underscore names, so it is now imported by name; `Callable`
was never imported from typing). The first was a live bug: loading a
character record that still had the old `armor[]`/`stopping[]` arrays
would have raised NameError.

**Rules met so far that look like obfuscation rather than intent** (Sam,
2026-12-28: "a lot of silly obfuscation and special case stuff"; a list to
decide on later, added to as clumps go):

- crime.c as a whole, per the finding above: a law that can never bite.
- The criminal mark is the rent lockout timer (`rent_disable`), shared
  with the arrest for vagrancy; find_criminal's "kludgey line" exempts a
  victim whose own lockout was set within the last two seconds.
- Guard catch odds hard-wired by mob vnum (3060/3067/3069) in crime.c.
- No crime in world 2 (chaos), arenas only in world 0, clan PK rules only
  in world 0: the worldzone table Sam has already set aside.
- CORRUPT's 500-level rule stops a fight only until the lower one swings
  back, so it gates the first blow and nothing else.
- Arena-only items are swept on the hourly update as well as on every
  move out of an arena room; the hourly sweep can only matter for a
  teleport or a summons.
- The arena's mazes are rebuilt from scratch at every chaos opening (the
  port does this at the command; the C at one hour to go).
- do_breath's bweapons[] is indexed from FIRST_BREATH_WEAPON (177, fire
  breath) but the table begins with geyser, so a fire breath affect
  breathes a geyser and every other breath the one before it; and its
  mana test reads the cost before the row sets it, so any listed mob at
  or below no mana only sputters. Not ported (Sam, 2026-12-29: "Do not
  keep a C error like that"): the port breathes the affect's own spell
  and tests the mana against the row's cost. Rule from here: a plain C
  bug is fixed in the port and noted, not reproduced; the C itself stays
  as it is.

### Breath and berserk on being hit (2026-12-29, pr-be, uncommitted)

The last two open lines of tasks.org's Skills section, plus the closing
of three stale ones (the druid forms, the stealth skills and track were
all ported with their commands on 2026-12-21). `Character.breath` is
offensive.c do_breath whole: a breath spell's affect on the breather
(spells 177..181) is breathed once and used up at no cost, else the
kind's row of spec_mob.c breath_monsters (`Breather.BREATHS`) at its mana
cost; the one named, else the opponent; `may_harm`, `note_crime`, then
`breath_weapon` and two seconds' wait. `choose_victims` and
`breath_weapon` moved from `Breather` up to `Character`, so a player
with a breath affect, a switched immortal and the Breather's own
SPEC_FIGHT all breathe through one path. The berserk piece of fight.c
hit_landed is in `Character._hit_landed`: a barbarian target not raging
or recovering, above sitting, whose d371 (plus up to ten for a blow over
100) beats 370 less its remort and improved-berserk terms goes berserk
for at least six seconds (the advanced talent scaling it), takes a combo
point on the striker and 25 + remorts rage, with the C's two messages.
Tests: tests/test_breath_and_berserk.py (3); 316 pass. Two tests made
deterministic on the way: the breath test pins the bystander roll (a
geyser aimed at a caught bystander killed the kitten before its own
turn), and tests/test_creation.py's second character now pins its stat
set as the first did (a rolled set may not allow class 14; it failed
about one run in three on its own, before this clump).

### The room specials (2026-12-28, pr-be 9a980b7)

spec_rooms.c beyond the bank ported, which closes the special procedures:
eight `Room.special_<name>` methods picked by the room's `special` field
(hospital, remort_altar, dump, bounce, pet_shop, pray_for_items,
christmas_tree, mtg_entry), the 20 rooms marked in the database by
tools/migrate_room_specials.py. The remort altar brought the remort
system with it: `Player.remort_at_altar` (the first remort raises two
stats to their caps, later ones one, 15,000,000 gold plus 2,000,000 per
remort), `Player.remort` (the column of fire, the corpse, the mortal start
room, the granting god), `Player.rebirth` shared with the immortal's
`iremort` (which gains the max_move bonus the port had dropped), and the
talents: pr_be/remort.py carries all 363 rows of constants.c
remortAttributes as `RemortTalent` records, their ability requirements
resolved once to Skill/Spell kind class names, with
`Player.remort_options`, `buy_talent` (remort <talent> apex|qp|life),
`may_buy_talent`, `purchase_talent`, `add_talent`. `Character.is_cleric`
/ `is_mage` and `gossip_all` (act TO_GOSSIP) added. Spell components are
not in the port, so reagent mastery needs only a caster with a spell; the
dump's idle sweep waits for the next command here. Corrected a finding
below: the C's world table is constants.c worldzone[], already in the port
as `Spell.WORLDZONES`; `WorldCrystal.arrivals` now carries every world's
arrival room. Tests: tests/test_room_specials.py (7).

### The object specials (2026-12-28, pr-be 9a980b7)

spec_obj.c ported. Shared behaviour is a class under Item that a kind
derives from beside its type, as Monster sits under Mob: TouchTeleporter
(destination is the Room's id, resolved once from the C's cost field by
tools/migrate_object_specials.py), TouchGenerator (produces, a kind by
class name), StatPotion, BottomlessDrink (a class mark replacing the
rules.py vnum tuple), the Chaos power-ups and the Nexus crystals. The
portal, the Staff of Mactans, the dispel scroll, the bakery oven and the
kills potion are methods on their kinds. The dispatcher asks the specials
before a social too (lick). Found: the C's world check (in_wrong_world)
always passes, so a player is never turned back for the wrong world;
recorded in tasks.org. Tests: tests/test_object_specials.py (5);
suite 300.

### The scripted bosses (2026-12-28, pr-be)

Fourth clump of spec_mob.c: the one-off boss scripts. Shared classes
only where kinds share a script (FortrumBoss and its warchief, elder,
priest and pyro-priest rows; TarinGuard); Zain, Maldraxion, Count
Buntavic, Valek, Auruch, Rhesa and her websacks, the Death Slaad, Dorf,
Morina, Auor, Grimlag, the king and god of Tarin and the crazy man are
methods on their kinds. Mob gained the summoning and hunting helpers
the C kept in utils.c (conjure_pals, banish_pals, SetHuntedBy,
summon_and_attack_hatee) and the mob_proc scratch. Found and fixed: a
second start_life on any character raised (pending is a property).
Tests: tests/test_boss_specials.py (7); suite 295.

### The guards (2026-12-28, pr-be, uncommitted)

Third clump of spec_mob.c: CityGuard (IS_POLICE is now a class mark on
the three Midgard guards), GateGuard with the nine gates as kind
constants, ClanGuard, the Fortrum babblers, and the tower masters whose
last death raises the Statue of Buntastein. Tests:
tests/test_guard_specials.py (3); suite 288.

### The service mobs (2026-12-28, pr-be, uncommitted)

Second clump of spec_mob.c: the mobs a player does business with by
command. Behaviour classes InsuranceSalesman, WeaponRepairer,
ArmorRepairer, Upgrader, Locksmith, BuffSeller, CorpseSummoner,
QuestTokenTaker, QuestShop and BountyHunter on Mob, 45 kinds rebased;
the elf bunny and the two deliverers on their kinds; the storyteller
reads StoryTeller records. Mobs can now set their own default position.

Found: live has no StoryFiles directory, so the C disables Khull's
storyteller at boot and the port has no story records to show; Keftab
is compiled out. tests/test_creation.py's rolled-character test is
flaky on its own (unseeded stat rolls; fails about one run in three
regardless of these changes). Tests: tests/test_service_specials.py (7);
suite 285.

### The generic fight specials (2026-12-28, pr-be, uncommitted)

First clump of spec_mob.c: the 29 C functions that are plain combat or
idle behaviour, bound to 120 of the 254 mob vnums. Each is a behaviour
class on Mob (Venomous, SpellSlinger, WarPriest, Breather, Regenerator,
Babbler, StaringBeholder and the rest) that the bound kinds inherit
alongside Monster or Citizen; a function bound to one vnum is a method
on that kind (Puff, Kalas, BananaPeel, the Balor, Hansen, Kotaru, Wai,
the medics, the jugglernaut). `Mob.mob_cast` is the specials' direct
cast. The C's spell and breath tables are class constants.

Found on the way: the C cleric never harms while unhurt (healperc
arithmetic), the shadow's chill touch names the victim as caster, and
the C's single function pointer per mob meant Zifnab was either a
shopkeeper or a magic user, never both; here he is both. Tests:
tests/test_fight_specials.py (7); suite 278.

### The bank and the reception (2026-12-24, pr-be, committed c17ba44)

The storage-and-rent clump. The bank is the first room special:
`Room.special` names it, `Room.on_command` dispatches, and the specials
hook asks the room first as the C's special() did; the three bank rooms
are marked in the db by tools/migrate_bank_rooms.py. `Player.bank` is
spec_rooms.c bank whole: coins, the character and account warehouses
(Storage records by owner name), the banker's refusals, limits, binding,
reset_to_kind on the way through. `RentClerk(Mob)` is reception.c's
receptionist; the five bound kinds are rebased onto it. `update_warehouse`
and `remove_junk` run at login in the C's order.

Finding: the C's `rent_cost` begins with `return 0`. Rent has been free
for years; every quote says 0 coins and nothing is ever handed to the
insurance salesman. Kept as the C has it, code and messages intact.
Also found: the kind registry forbids a behaviour class sharing a kind's
name (Innkeeper and Concierge are both mob kinds), hence RentClerk.
Tests: tests/test_bank_and_rent.py (2); suite 271.

### Clan officers and the junk sweep (2026-12-24, pr-be, committed 5390a09)

The tail of parity item 3. The Clan record now carries `clanmaster` and
`deputy` (25 of 29 clans have them in the data; migrated into the db by
tools/migrate_clan_officers.py), and `clan_rank` makes the named
clanmaster the owner and the deputy an officer as clan.c did. The long
TBD `Player.remove_junk` is real: reception.c's next_junk rule as
`Item.first_junk`, over hands, back, warehouse and account warehouse
(`Storage.warehouse_for`). Lockers and alchemy were already done
(2026-12-21); no stubs found in them. Still open in this family: the
bank room special and the reception (rent), which share rent_cost; they
come as one clump next, before the mob specials. Tests:
tests/test_clan_officers_and_junk.py (2); suite 269.

### The auctioneer (2026-12-24, pr-be, uncommitted)

Second clump of parity item 3. auction.c as `Auctioneer(Citizen)`, Vespa
rebased onto it: give queues a sale, tell/say min and bid run it, the
special calls the block and sells on the auction channel, coins given buy,
the seller is paid nine tenths, a bidder is held at the door, list/help/
stats answer a tell from anywhere. One `Auction` record per kind and room,
written at the C's save points. Details in docs/tasks.org. Tests:
tests/test_auction.py (2); suite 267.

### Boards (2026-12-23, pr-be, uncommitted)

First clump of parity item 3. board.c as a special on the Board item:
`Board.on_command` claims look/read/remove/post/reply where a board is,
and `command.claimed_by_special` now asks worn, carried and floor items
as well as mobs, in the C's special() order. The flags gate with the C's
words; post captures the message on the connection the way notes and
mail do; every copy of a board kind shows the same posts (`BoardMessage.board`
names the kind, as `Shop.keeper` does). No live posts existed to migrate.
Details in docs/tasks.org. Tests: tests/test_boards.py (3); suite 265.

Also this session: the porting rule in CLAUDE.md and pr-be/docs/porting.org
is now "one system at a time": a semantically coherent clump of behaviour
as the Python sees it, however many C files, with the doc entries written
once per clump. Sam, 2026-12-23: the Python's organisation never mirrors
the C's.

### The game loop's leftovers (2026-12-23, pr-be, committed 3284b27)

Second parity item. Everything tasks.org listed under "Left from
ev_update_player" and the loop's periodic work is in; the details are in
docs/tasks.org (the Game loop section) and travel.org.

The one design choice: item decay. The C armed an update event on every
object as it loaded and walked them all every tick. Items here live in
one Mongo collection per kind (2,632 of them hold instances), so a tick
over everything is out; instead an item that has anything to count
(`Item.decays()`: phase-out, biodegradable armour, corpse) keeps its own
event on the clock, armed at construction (`model_post_init`) or at
startup (`Engine.arm_decay`, from the server: the Corpse collection
whole, the few kinds that can carry a timer), and re-armed by each tick
while there is still something to count. The event holds the item's id,
so the cache wipe does not lose it. `make_corpse` now sets the C's
timers, the mob vnum and `held_for`. Findings on the way: nothing in the
Python ever set a timer or phase-out before this (corpses are the whole
of decay today); no Armor kind is biodegradable; no mob kind has sounds
(the four "sound" lines in world/MOB are prose), so `Mob.sounds` is an
empty field for builders; the C's update_hates_and_fears ran for players
only (IS_MOB is an NPC with a vnum) and players hold no hates here.

Not ported: SaveZone's ten-second round-robin zone write. The cache
commits whole at the save points (Sam's rule of 2026-12-22, the zone
reset among them); a commit every ten seconds would wipe the cache as
often. Noted in cache.org; Sam's call if a periodic commit is wanted.

Engine: Ticks gains "zone_save" (10 s); `_zone_save` (UpdateStatus),
`_audio` (MakeSound), `_modern_tic` (players; a mob's in its think),
`_tick` (boot_idle_conn) are clock events like `_hour` and
`_zone_minute`. `Engine.status_page` is the C's who-is-online HTML
whole; `status_file` is None until configured. Tests: 10 in
tests/test_loop_leftovers.py on the travel world with Rat, Bread,
LeatherTrainingHelm, Torch_16039 and SomeDust_112119.

### Shops and guilds; the sector as gate and price (2026-12-23, pr-be, uncommitted)

First of the parity systems, in Sam's order ("Everything missing for
parity must be done. All of it."). shop.c and guild.c are whole.

A Shop's keeper was a `kept_by` row pointing at the loading-time Mob
prototype record, which no game object can follow (the keeper's
`shop()` always found nothing). A keeper is a kind: every stocked
instance of it keeps the shop. So the Shop now names the kind by class
name in `keeper`, as a StockRule names kinds; `tools/migrate_shops.py`
set it from the rows (63 shops, every one a Shopkeeper subclass, 0
problems) and removed them. `Shop.kept_by_kind(kind)` (cached per
class), `room()` (shop_in), `is_open(hour)`, `trades_in(item)`,
`produces(kind)`; `item.kind_of_item` gives an Item's ItemKind for the
shop's buy_type list.

`Shopkeeper` (characters.py) is shop_keeper: `dress` hands a freshly
stocked keeper one of each produced kind (`give_inventory`); in its
shop's room `on_command` takes buy (`sell_to`), sell / value
(`buy_from`), list (`list_wares`, the six charisma greetings), browse
(`show_ware`), hit kill kick backstab steal aimed at it (`attacked_by`,
the temper), use quaff cast recite ("No magic here - kid!"); `special()`
idle away from the shop steps home or jumps there; fighting, it is a
citizen. `Character.merchant_scaling` (1200/charisma, 40..300, 300 if
stupid, 10000 for a charmed mob), `account_ok` and `transaction` (quest
points for real_cost items), `Player.set_hunted` (cityguards 3060 and
3069 take up the hunt), `Mob.citizen_fights` / `call_for_guard` /
`fighter_fights` / `fighter_move` / `stand_up` (spec_mob.c citizen,
utils.c CallForGuard, Fighter, FighterMove, StandUp). `Guildmaster` is
GuildMaster: `raise_level` (gain) and `teach` (practice with a word;
without one the existing `Player.practice` listing). Every C message is
sent; the mxp links in list are not.

The command layer gained the C's special() for SPEC_CMD:
`command.claimed_by_special(issuer, word, argument)` runs in `interpret`
after the gate and before the parser, asking every mob in the room
`on_command` with the command's first name. `Player.not_here` still
asks the same hook for the 21 words with no command of their own.

The sector, after Sam asked what one is and why a missing cost should
bar a move: the C refused by elimination (no cost for the means the
mover had), with words that admit it ("I don't know why, but you can't
go there... ask an immortal."). Now `Sector.bars(character)` is the
gate (boat, flight, gills; the C's words unchanged) and
`Sector.cost_for(character)` the price; `raw_move` asks both. Checked
against the live sectors: Air and Astral want flight, Deep Water a boat
or flight, the six submerged sectors gills.

docs: travel.org (the gate), commands.org (the hook), tasks.org (shop
and guild DONE; the stale per-file "left" lists removed). Tests:
tests/test_shops_guild.py (8, on a hand-built bakery with Rudyard,
Bread and DanishPastry, the Warrior class record from
tests/data/classes_races.json), one more in test_travel.py; 252 pass.
Uncommitted, with character creation and the class table.

### Overnight run: porting the remaining command files without stopping (2026-12-21 evening, pr-be, uncommitted)

Sam asked for every unported command file in turn, notes on problems,
no stopping between files. Order: smallest mortal-facing first,
wizard.c last. Progress and gaps are logged per file in
docs/tasks.org; this entry collects the run.

- obj2.c (drink, eat, fill, pour, sip, taste): done, 175 tests pass.
  `cfunc.py --table NAME` added for C data tables (drink_aff, drinks,
  drinknames came from it); clangd's goToDefinition on a C global
  lands on the extern in externs.h, not the table, until its
  background index covers constants.c, so the tool was the right
  answer. `Player.gain_condition` factored out of feed/sober.
- Problem noted: the cfunc dump's line numbers are the scratch file's;
  LSP positions need the C file's own line, which the dump prints as
  `// file.c:N` at each body.
- cmds1.c (15 words): done, 180 tests pass. Came with it: social.c's
  do_action as `Character.social`, tried by the interpreter before
  "Arglebargle" (there was no social executor at all); a real map
  renderer, `pr_be/roommap.py`, replacing the show_map stub; Corpse
  slices and poison chance; CorpseSlice food kind; `page` on Other and
  Book. cfunc.py's `--body` now skips prototypes with parameters (it
  used to stop at `static void f(...);`). Problem noted: pyright caught
  `_AC_APPLIES` undefined in `Character.good_buff` (dead code, now
  defined from handler.c); two of my new method names collided with
  existing ones (`report`, `clear_away`) and the suite caught both.
- skills1.c (18 words): done, 183 tests pass. The druid's five forms,
  the bear and cat stacks, bearslam/pounce/maul/rake/roar/flurry/prowl,
  disarm, doorbash, retreat, track (show_track now really tracks), fish,
  dice; all on Character since mobs use the attacks. Problems noted:
  my first insertion landed inside the Mail record class (the anchor I
  chose was Mail.header, not the end of Character); fixed by moving the
  four small record classes below the new section. `cfunc.py --body
  track` returns the command do_track, not the C helper track(); I read
  the helper another way once and have noted the tool gap in tasks.org.
  The editor's pyright still reports reportOptionalMemberAccess and
  unresolved pr_be imports in the tests, so the VS Code plugin is not
  reading pr-stuff/pyrightconfig.json (the CLI pyright does); worth a
  look at the plugin's settings.
- offensive.c (11 words): done, 185 tests pass. Five thief strikes and
  breath only needed table entries; berzerk, order, peek, preparation,
  shadowform and vanish are new Character methods. Problems noted: no
  BerzerkSkill kind exists (SKILL_BERZERK never made it into the spell
  table port), so the old berzerk is unlearnable; Effect has no
  per-phase quiet, so a pulse buff that should land silently but speak
  at its end (shadowform) also speaks its default landing line.
- cmds2.c (11) and clan.c (9): done, 188 tests pass. Clan membership
  rides the existing member_of_as_<Rank> relation; invites are
  per-session on the character as in the C. Problems noted: the
  command gate ignores the granted/revoked lists; "#{c4}"/"#{c5}" are
  not colour codes the terminal knows (zc4/zc5 are), so say's colour is
  silently dropped today; Clan has no clanmaster/deputy fields.
- zone.c (7): done, 189 tests pass. The listings print StockRules
  per room in place of the C command-list syntax; zreset/zbreset run
  Zone.restock; zpurge clears rooms through Room.purge.
- wizard.c engine side (2026-12-21 evening): shutdown and reboot end
  the server loop (exit 0 to restart, 1 to stay down) with the C's
  reboot countdown; snoop mirroring and unsnoop on the connection;
  maxplayers via allow_connection; command counts, times and the nlog.c
  action log in command.run. pr-be no longer reads live/lib at all: a
  single Game record (pr_be/game.py) holds the texts, termcap, the
  wizlocked / no-new / always_sites host lists, the trashcan patterns
  and max_players, edited by the wizard commands; bugs, ideas and typos
  are Report records; no_rent is a field on the Item kind. The loaded
  db's Game was filled from live/lib by tools/load_game.py (motd, news,
  help, prompts, five terminal types). 222 tests pass. Stand-ins left
  are listed in pr-be/docs/tasks.org.
- wizard.c (71 commands: account, adelete, advance, grant/agrant,
  revoke/arevoke, arena, as/asimm, aset, atell, chaos, clean, comment,
  data, debug, disable/enable, echo, file, fine, force, goodies,
  invisible, iremort, linkload, listapplies, listskills/listspells,
  load, lockout, logging, maxplayers, maze, mutateinfo, newbieset,
  noaffect, nohassle, nonew, norent, noshout, passwd, peace, police,
  rchar, reboot, repair, resetallplayers, resetcds, restore, return,
  runninglog, sendall, set, setall, setinfo, shutdow, shutdown, snoop,
  spy, stats, stealth, stresstest, switch, system, transfer, trashcan,
  wizlock, plus the christmas/invasion/crash/dumpmode stubs): done, 218
  tests pass. limits.c advance_level and gain_exp_regardless were added
  (advance, iremort). The connection moved from Player to Character so
  switch/return/as work on a mob body. Engine-side hooks (shutdown,
  reboot, snoop mirroring, lock lists at login, command stats) are
  flags/attributes set but not yet read (closed the same evening, see
  the entry above); every gap is in pr-be/docs/tasks.org.
- builder.c (offset, goto, at, mat, form, entrances, foreach, purge):
  done; Room.form, Mob.extract, Item.extract added. rload, rsave and
  tsave are deliberately not ported: the store is the world, redit saves
  as it edits, restarts are for code only, so there is no file cycle to
  save into or reload from (decided 2026-12-21, tasks.org builder.c).
- stat.c (rstat, stat, mstat, pstat, astat, whois): done; the four dumps
  are Player methods reading the objects' own accessors.
- cast, prompt, insult, moveto, string, exec (the one-command files):
  done; cast parses and resolves targets onto the existing cast_spell;
  moveto is a breadth-first path over exits walked by the clock.
- lockers.c (list/get/put/log_locker): done; a room's locker is a
  Storage record of kind "locker".
- objdb.c (mutateobj, objstats, oedit): done; the apply schema table and
  prototype apply statistics live in item.py, Item.mutate is the C's
  mutate_object.
- utils.c (resetplayer, worldstats): done; Item.reset_to_kind is the C's
  reset_one_item pair.
- show.c (show, zones): done; Mob gained xpr, gold_ratio and rank_string
  from mobrank.c, Zone the listing and population counts.
- obj1.c (pay, socket): done; Item gained the socket helpers and the gem
  removal cost table replaced its TBD.
- alchemy.c (potion_add, potion_make): done; the recipe table lives on
  the PotionGlobeBottle kind, the brew encoding is the one the C's
  comment described (its code had a bug).
- help.c (help, listhelp): done over the 500 HelpEntry records; the lib's
  help page is a Texts file now.
- ticks.c (ticks, timer): done; the Engine holds the tick table and the
  subsystem timers, only the zone interval is live yet.
- events.c (events, cancel): done over the clock; scheduled calls now
  carry ids.
- log.c (config, view): done. The log bits are kept on the Player; the
  in-game echo of log lines to immortals who watch a category is still
  to come with logging.
- redit.c (edit/redit with its 24 fields, rdig, roomcopy): done, 190
  tests pass. Room gained a max_tracks field. The CHK_PLAYER_ZONE
  macro's message is not reachable through cfunc (header macro), so
  the refusal wording is mine.

### pyright and clangd language servers wired into Claude Code (2026-12-21, pr-be and src, uncommitted)

Sam's idea, after the pysyms discussion: a real language server fills
the gap graphify leaves without jedi's per-call reparse, since the
server holds one index in memory. Done: `uv tool install pyright`
(pyright-langserver on PATH beside graphify); clangd was already on
the box; Sam installed the official `pyright-lsp` and `clangd-lsp`
plugins. `src/compile_flags.txt` (new, untracked in the src repo)
carries makefile.linux's flags so clangd resolves `h/` and the
NO_RUBY build with no compile database. `[tool.pyright]` in
pr-be/pyproject.toml points at the uv venv. Checked: documentSymbol
on names.py lists every enum member; hover on `obj_apply_stats` in
other.c gives its type and header. The lookup order in CLAUDE.md and
docs/porting.org now runs graph, then LSP, then pysyms, then cfunc.
Clang-tidy also now reports on the C as it is read (other.c: an
integer division in a float context at line 300, a misleading
indentation at 195); these are observations, src/ rules unchanged.

### other.c ported in one pass; pysyms.py for what the graph does not index (2026-12-21, pr-be, uncommitted)

The second file done the cfunc way. `pr-be/src/pr_be/commands/other.py`
registers all 40 unregistered words of other.c: the 21 spec-proc words
(buy, sell, deposit, rent, post ...) as `Player.not_here`, which asks
each mob in the room `Mob.on_command(who, word, argument)` (a new hook,
unclaimed until the shop, bank, guild and board files are ported) and
then says the C's "Sorry, but you cannot do that here!"; bug / idea /
typo (`Character.report`, appending to `engine.lib`); quit and camp
(`Player.leave_game` is the C's exit_game: time played, out of the
engine, saved where it stands or nowhere, back to the account menu
through `engine.login`); deafen, modes, massdie, guard; donate and
sacrifice; hide, sneak, steal; quaff, recite, use (staff and wand);
practice. Tests in `tests/test_other_commands.py` (6); suite 172 pass.
`cfunc.py --file other.c` lists nothing; 202 of 386 commands remain.
The gaps are written under other.c in docs/tasks.org: the no-rent and
indestructible item bits and the hear-sounds player bit have no names
in names.py yet; worn-item and item-set abilities in `use` are TBD;
item spells cast at the caster's level, not the item's.

Sam asked why graphify, given the AST, could not list PlayerFlag's
members or find the ChangeKind alias. It parses them and keeps only
definitions as nodes. Rather than fall back to grep (which I did once
more and was called on), `pr-be/tools/pysyms.py` now lists module-level
assignments and class-body members from the ast: `--class Name`,
`FILE --find word`. CLAUDE.md and docs/porting.org name it as the step
between the graph and the C. Sam also asked about an LSP: jedi would
do it but reparses per call; not adopted.

### cmds3.c ported in one pass; graphify's Claude hooks installed (2026-12-21, pr-be and pr-stuff, uncommitted)

The first file done the cfunc way: `cfunc.py --file cmds3.c` dumped all
32 unregistered words with their entries and bodies, and
`pr-be/src/pr_be/commands/cmds3.py` registers every one over new Player
methods in the cmds3 section of `characters.py` (`show_who`,
`show_short_who`, `show_users`, `show_linkdead`, `show_where`,
`show_info`, `show_levels`, `show_commands`, `show_socials`,
`show_wizhelp`, `show_text`, `show_world`, `set_page`, `set_terminal`,
`show_attributes`, `show_afflictions`, `show_apex`, `touch`). The
rerun of `cfunc.py --file cmds3.c` lists nothing; 242 commands remain
of 386. Supporting pieces: `rules.py` gained `REMORT_TALENTS` (the 363
rows of constants.c remortAttributes as name, flag, max upgrades),
`IMMORTAL_RANKS`, `APEX_TABLE`, `AVATAR`, I2 I3 I4; `login.Texts` now
loads every lib text (news, oldnews, credits, wizlist, donations,
services) and the server hangs it on `engine.texts`; `Engine.started`
is the C boottime. Honest gaps, noted in docs/tasks.org: set bonuses
print their header only (item sets TBD), apexlist reads 0 everywhere
because the C never saved spent apex points, `is_police` and
`in_contest` are still TBD stubs. Tests: `tests/test_cmds3_commands.py`
(7 tests); suite 166 pass.

Sam caught me grepping Python by hand again, repeatedly, when the graph
answers in one request. The cause turned out to be a missing setup step:
`graphify claude install` had never been run for pr-stuff, so no hook
forced the lookup. It is run now: `pr-stuff/CLAUDE.md` holds the
graphify rules (`graphify def NAME`, `callers`, `callees`, `outline
FILE`, `tests NAME`, `query`), and `pr-stuff/.claude/settings.json`
has PreToolUse hook-guards on Read/Glob and Bash/Grep plus a
SessionStart hook on compact. Both are new files at the home repo
root, uncommitted.

### The porting tool, and the pace of commands (2026-12-21, pr-be, uncommitted)

Sam: the data model went fast; the missing commands are slow because
I reread the C for each one instead of using the explorations, the
pr-be docs and graphify, and I should build tools where those fall
short. `pr-be/tools/cfunc.py` is that tool: for a command word or
handler it prints the entry from `explorations/commands.org` (every one
of the 386 commands has one: syntax, behaviour, data touched), the
handler's body from the C, and its message strings marked where pr_be
already has them; `--file cmds3.c` batches every unregistered command of
a file; `--missing` counts what is left (as of 2026-12-21 evening: 2 of 386,
both dead: builder.c zone and a ruby_cmds.c parse artifact; it was 274
when the tool was written). The
working method from here: one C file per pass, one test file, no
hand-reading of the C.

### Zone resets as stocking rules on rooms; the stock command (2026-12-19, pr-be, uncommitted; database migrated)

Design in `pr-be/docs/zones.org` (Sam's decisions 2026-12-18). The C's
zone lines (`in <rooms> load atmost N mob V with {...}`) are now
`StockRule` objects (own collection, class_id `fAHeFCzWF2w`), each a
`StockSpec` (kinds by class name, never vnum; count; refill = `upto`;
chance; carries; contains; alternatives = the chains) related to its
Rooms by the new `stocks` role (`z5JZCSzwm`, many-to-many). `pick_room`
is the file's `in (a | b)`, `once` is `boot_only`, `group` is
`loadgroup`, `order` keeps the file's line order. `Zone` lost `commands`
and `boot_only`; `zone_limit` names kinds. `Engine._zone_minute` ticks
every zone each real minute; `Zone.tick/restock` and `Room.restock`
fetch a room's contents once (`Room.get_contents`) and load the
shortfall; `Mob.dress` is mob_start. Immortal `stock` command (bare,
now [dry], keep/refill N kind [P%], with R kind [N] [P%], note, drop,
find kind), gated like the C's zone commands by test range below I8.

`tools/migrate_zone_rules.py` ran once against the loaded database:
129 zones, 4246 rules, 6956 rows (33 pick-a-room, 138 boot-only, 32
grouped, 89 with alternatives); 11 vnums named no kind and were dropped
(logged). The first run failed on a duplicate row (a line naming a room
twice) after rewriting the zones; the zone documents were restored by
id from `py_json/out/zones.jsonl`, the partial rules and rows deleted,
and the tool fixed (rows deduped, rules and rows written before the
zones). Live check: On the Ocean of Despair lists its three rules with
counts; Abyss dry run loads nothing (fully stocked). 159 tests pass
(test_zones.py 7, test_stock_command.py 1). Not done: `zreset`,
`stock` verbs for alternatives/pick_room, an export to file syntax.

### The hourly update and the mob's turn (2026-12-18, pr-be, uncommitted)

The C's point_update is `#if 0`: the real work is per-character events,
limits.c ev_update_player (hourly) and mobact.c event_mobile (every
second). Ported the same way, on the clock wheel. `Character.start_life`
/ `stop_life` / `_hourly_event` / `hourly_update`: Engine.enter starts a
player's (random point late in the hour, as the C), Engine.leave stops
it; a mob's starts on its first `move_to` and stops in `after_death`.
`hourly_update`: "Tick." for debug, the hunger roll (50 + sustain×5)
→ `feed(-1)` and new `sober(-1)` (gain_condition DRUNK, "You are now
sober."), the incapacitated suffer 5 / a mortally wounded player 1,
the gains up to the limits (a link dead player regains nothing),
`fade_shield` (Player and Mob rates), a stunned one `update_position`s.
Gains: `hit_gain`, `mana_gain`, `power_gain`, `move_gain` exactly as
limits.c (position shares, class flags via new `class_flag`, the race's
power_gain/refresh/move fields, poison with its damage, starving,
fast rooms, intrinsics; `is_altar` from base_alignment). Limits:
`mana_limit`, `power_limit`, `move_limit`, `hit_limit`; `max_pool` on
Player and Mob now returns them (the "bonus for now" is gone;
`pool_bonus` is the C's max_mana etc.). rules.py: `CON_REGEN`,
`WIS_REGEN`, `INT_REGEN` (constants.c regen_bonus columns, extracted
by script and verified), `MAX_MOVE`, `PULSE_PLAYER`. `Mob.turn` =
event_mobile: think, a second off the wait, reschedule by the wait
(special mobs every second). `aid_friends` compares kinds by class, not
vnum (bare Mob kinds in test_mob_minds have none). Prompt test updated:
a non-caster's max mana is 100 now. Not done from ev_update_player:
update_char_objects, check_idling, the arena sweep, combo decay, and
ev_update_obj (item decay). tests/test_point_update.py (5). 151 pass.

### Calendar and weather; time and weather commands (2026-12-18, pr-be, uncommitted)

Sam asked what time and weather needed: not a time library but the C's
own game calendar and sky. `pr_be/weather.py`: `Weather(now)` is
db.c reset_time (hour/day/month/year from BEGINNING_OF_TIME 650336715
at a real minute an hour, moon from the day, sun from the hour,
pressure 960 + a seasonal roll, sky from pressure); `hour()` is
weather_and_time: `another_hour` (sun events and messages at 3, 5, 7,
12, 18, 20, 22; day, moon, month with `season` = GetMonth, year) and
`weather_change` + `change_weather` (the pressure walk and the sky
transitions with rain/snow wording by month). `outdoors(text)` is
send_to_outdoor (connected, not veg, `Character.is_outside`).
`time_lines()` and `sky_line()` are do_time and do_weather's text; the
C's weekday and month names kept. Engine owns one Weather
(`context.weather()` / `use_weather`) and `_hour` reschedules itself
every 60 s on the clock wheel. `Room.is_raining` now reads the sky;
is_dark's TBD removed (the C never set a room's `dark`, so night does
not darken rooms there either). `commands/calendar.py`: time,
weather (`show_time`, `show_weather`; a room's `_weather` extra wins,
inside has "no feeling"). tests/test_weather.py (4). 146 pass.

### Commands: information (2026-12-18, pr-be, uncommitted)

`commands/information.py`: score, consider, kills, spells, skills,
proficiencies. On Character: `score` (every line of do_score; Player's
`score_extra` adds time played and saves; Mob's `score_opinions` lists
hates and fears via the new module function `how_much_longer`),
`consider` (`_mock` = set_mock, the rounds/to-hit/speed sums, the
thirteen verdicts, the height line through rules.height_class),
`show_kills` (MAX_KILL_SHOW 20; rating = 1 + rank × min(30, kills) /
1000 a kind; the hall rooms' kills table is not kept), `show_spells`,
`show_skills`, `show_proficiencies` over the class's spell_specs and
skill_specs (a skill spec naming no Skill kind is a weapon class, so a
proficiency), `class_by_abbrev` (which_class with its listing).
Also ported for score: `hit_earned`, `hp_cap`, `rage_limit`,
`energy_limit` (limits.c) and `rules.graf`, `MAX_HIT`, `MAX_KILL_SHOW`.
`clan_rank_description` reads the member_of_as_<rank> role. The fake
store's class registry gained `by_id`/`by_name` to match the real one.
Not done: time and weather (no game calendar in pr-be yet),
afflictions (the effect listings). tests/test_information_commands.py
(4). 142 pass.

### Commands: settings and groups (2026-12-18, pr-be, uncommitted)

`commands/settings.py`: brief, compact, noexits, notell (one
`Player.toggle(flag, on, off)`), title (`set_title`), save (`save_now`),
gold (`show_gold`), abort, qui, hi, ignore / unignore (`Player.ignore`,
`unignore`: the account's ignore_list, "account\tcharacter" entries as
the C's; `ignoring` now matches the account name exactly), group
(`Character.show_group` with the C's coloured pool line, `group_with`:
enrol, kick, disband, the immortal rules, the level spread 50 + low or
2 × low) and makeleader (`make_leader`: every player follower and the
old leader re-follow the new one; the charisma follower cap). Left for
their subsystems: quit and camp (exit_game, rent rooms, save points),
time and weather (the clock's calendar), afflictions (effect listings).
tests/test_settings_commands.py (4). 138 pass.

### Commands: speech (2026-12-18, pr-be, uncommitted)

cmds2.c and cmds1.c do_gsay: `commands/speech.py` registers say ('),
shout, tell, reply (=), tellmore (-), whisper, ask, emote (, :),
gossip, gsay/gtalk, channel, beep, cls, reset. The methods are
Character's (`say` rewritten on shared helpers `too_stupid`,
`speech_stamp`, `hears_back`, `room_hears`; new `shout`, `tell_to`,
`whisper`, `ask`, `emote`, `gossip`, `group_say`, `find_player_anywhere`,
`on_tell` hook for mob specials) with Player's `reply`, `tellmore`,
`set_channel` (the C channels table), `account_record`, `account_has`,
`ignoring` (account.c is_ignoring_char), `is_away` / `clear_away`, and
private `_last_tell_from` / `_last_tell_to` / `_away`. Every C refusal
kept (stupid, noshout, silenced, not tuned in, asleep, link dead, veg,
notell both ways, questing, ignoring both ways, away notice, "VEGGED...
sent anyways"). Design: `context.engine()` added beside `clock()` and
`store()`; Engine registers itself on construction; speech reaches the
players in game through it. Spoken text is never $-expanded
(`room_hears`). tests/test_speech_commands.py (6). 134 pass.

### Commands: fighting (2026-12-18, pr-be, uncommitted)

Sam: "Get on with implementing commands." First the offensive.c
family whose Character methods already exist. `commands/fighting.py`
registers hit, kill (the same for mortals), slay (level 2009), bash,
kick, batter, pummel, backstab, assassinate, vital, execute, sunder,
strike, holy_strike, whirlwind, daze, ambush, slicendice, rescue, assist
and wimp, with the C table's positions, levels, priority and flush. The
parsers only find the person; the attack methods keep the C rule (a
name that is nobody here falls back to the opponent, "Bash who?" with
none). New on Character: `rescue` (do_rescue in full: warriors only, the
skill roll with fail_skill, 3 + dex reaction attackers at most, the three
banzai messages, the fight handed over, a second's wait each), `assist`
(do_assist: the group member fighting here when unnamed, the charmed-mob
rule), `group_member_fighting`. On Player: `set_wimpy` (do_wimp; a file
without the level counts as off). shadowform stays unregistered until
the skill is written. tests/test_fighting_commands.py (5); Pal in the
travel fixture is link dead, so the hit test gives them a connection or
the first blow has divine forces rescue them. 128 pass. Lapse: the
shadowform removal was done with a Python one-liner, not Edit.

### docs/tasks.org: the parity task list (2026-12-16, pr-be, uncommitted)

Sam asked for an org task file of what pr-be still needs for parity
with the C game. Surveyed: the 72 remaining markers (characters.py 39,
spells.py 21, item.py 4, combat.py 4, rooms.py 3, spell.py 1), the docs'
"not yet" sections, the C heartbeat (comm.c game_loop), the command
table (388 CommandDefinition rows against the 38 commands registered:
339 missing, grouped by C file), the special procedures (128 functions,
332 assignments, none ported), skills (91 kinds, 16 with Character
methods, no commands), spells (258 kinds, 226 casts), and the systems
with data loaded but no behaviour (shops 63, help 500, socials 140,
clans, boards, auctions, lockers, bank, rent). Written as TODO headings
with checklists by subsystem; linked from README.org. Notable: nothing
yet gives a mob its turn (Mob.think is only called by a group leader),
there is no regeneration, zone reset or weather, and no save schedule
beyond relocate and save.

### Resolving the not-ported markers: hunting and hunger (2026-12-11, pr-be, uncommitted)

Fourth group, the mob-mind leftovers. The hate and fear durations turned
out to be done already on Mob (`_hate_until` / `_fear_until`, opinion.c
in full); only the Character base docstrings still said TBD. `hunt` is
utils.c SetHunting: the hunting flag and `_persist` = level + 1..50; the
C records no quarry (the hunt step follows the hate list), so the
never-read `hunts` relationship is removed; an immortal or debug quarry
hears ">>X is hunting you from <room>". `feed` is limits.c gain_condition
(hunger, thirst) and gain_fullness: players with the hunger config only,
the mortal -1→0 and the -1 no-change rule, the "getting hungry/thirsty"
and "hungry/thirsty" lines, fullness clamped for mortals. 123 pass.
characters.py markers 28 → 24.

### Resolving the not-ported markers: the kill's reward (2026-12-10, pr-be, uncommitted)

Third group: experience and levelling, read from fight.c damage() (the
killer's side after the death check), group_gain, modify_exp, limits.c
gain_exp / drop_level, offensive.c add_kill, cmds3.c gain_apex_points
and mobrank.c get_mob_rank. `Character.on_kill`: a mob killed outside the
arena pays experience, through `group_gain` when grouped (the room's
grouped players' levels summed, worth × (1 + 0.16 per extra player)
shared per level, "You receive N experience of a total M.") else the solo
"You gain N experience." in the same zone with the PK-clan fifth; each
award fades by the kill record (`modify_exp`: a fifth per 20 kills of the
kind, 5% past 100), is capped at level × 3000, then APEX points at 500+
with 6+ remorts (`apex_gain`: the C bands over `Mob.rank`, the mobrank
formula on the kind's prototype values via `Mob._proto`) and
`change_alignment` (players, not for a Daevish victim; worn gear
re-applied). `gain_exp` is limits.c's in full; `drop_level` takes the
level's hit-point share under 420 and re-reckons (`change_max_hit` on
Player and Mob). New: `Player.kills: list[KillCount]` (kind class_id,
count; most recent first, 125 kept) with `record_kill` / `num_kills`;
`rules.exp_needed(level, mult)`, GROUP_XP_BONUS, MAX_KILL_KEEP;
`Mob.has_special`. The SPEC_DEATH special is `Mob.on_death`, already
called from `die`. tests/test_experience.py (7) on the real kinds: Rat
(ershteep, worth 14729) and Thermang (asgard, level 860, rank 84.7
billion, 50 APEX). Sam: no invented test kinds when real ones exist. 123
pass. characters.py markers 31 → 28.

### Resolving the not-ported markers: the small Character stubs (2026-12-09, pr-be, uncommitted)

Second group: the ten characters.py stubs that needed only a C function
or table. `remove_affect_bit` ends every effect that sets the bit (with
its wearing-off message). `death_cry` is fight.c's: this room hears
"$n's death cry", every room an open exit leads to hears "someones";
`die` now calls it instead of a stand-in line that was not in the C.
`can_cast_in_form` is the humanoid form check. `has_affect_bit_from_spell`
deleted; its one caller asks `has_effect(ShimmerSpell)`. The weapon break
in the hit roll scraps the weapon (`Item.scrap`) rather than taking it
off. `stealth_penalty` and `power_penalty` are obj1.c's, on new
`Item.metal_weight` / `iron_weight` (recursive through contents; the iron
share per material is `_IRON_PERCENT`, constants.c materials[].iron).
`stopping_at` adds obj1.c worn_stopping_bonus (material toughness, metal's
fighter-purity bonus, barbarian two thirds, the weighted average for a
location without a slot). `fail_skill` is skills1.c FailSkill against the
class spec's max_at_guild / max_learn, teaching a point through a new
`Character.learn` (set_skill: add, or set at 100+). `DEX_SKILL`
(dex_app_skill) in rules.py with `dex_skill(column)`; slicendice now
counts the hide column. `gold_to_corpse` puts a `Money.pile` in the
corpse. 116 pass. characters.py markers 45 → 31.

### Resolving the not-ported markers: the damage sink (2026-12-09, pr-be, uncommitted)

Sam: "there are a lot of not ported comments all over the place. start
resolving them." Inventory: ~100 markers; 15 are the C's own unnamed item
flag bits in names.py and two are class ids that spell "tbd"; the real
ones are characters.py 45, spells.py 21 (in descriptions), combat.py 10,
item.py 5, rooms.py 3. combat.py first, all ten in resolve_damage, read
against fight.c damage(): shimmer; a follower struck by its master stops
following (a player follower may resist at modifier 10) and
Character.stop_following is now the C's stop_follower in full (charm
break with its three messages and the charm effect's end, else the quiet
stop for a stealthy player); crystal shield (strength = remaining hours,
a tenth of the blow plus 5 wears it, shatter leaves
Condition.anti_magic_crystal 25 hours, the blow then does 1); stone
encase is PetrifySpell (number 204, the C table's name); the
invulnerability globe (quarter damage paid from mana, the attacker's own
talents read as the C does, or the globe fades); the six blessing
multipliers (a stroke = any DamageType; the bare hit is None); soul link
through a new Effect.share field (the C's af.modifier, capped 20) with the
linked caster taking that share unresisted; equipment damage
(damage_equipment: one of the 15 worn slots neck..hold for a stroke over
its kind's threshold, everything worn and carried for an elemental spell
except the seven no-scrap spells; Item.take_damage/scrap were already
there); fireshield (fireshield_burns, with WIS_BONUS added to rules.py,
the C's wis_app[].bonus which it indexes by dexterity; the burn is the
FireshieldSpell when the delay roll is 0, else Condition.fireshield_nofrag).
Character.consider_fleeing: whimping out under the wimpy level, the
linkdead rescue (flee, "rescued by divine forces", home room, saved);
Mob adds "Acting wimpy." Left inline: the law checks (crime system) and
sports_cast (arena). One C text fixed: shimmer's TO_VICT line said "$N's
blow", naming the victim; $n. tests/test_damage_sink.py (6);
test_travel's hero now has a stub connection (a linkdead hero was being
rescued mid-fight), Pal stays link dead. 116 pass.

### Monster summoning by kind, spell.py imports lifted (2026-12-09, pr-be)

Sam: `create_monster`'s vnum-range randomness and the 240→239 / 249→250
swaps are opaque; each `<=` band should be a random choice from a list of
Mob classes. The C's prototypes 201-249 are world/MOB/_Midgard_tunnels.mob
(goblin .. rattlesnake) and 250-262 _Shark.mob (giant spider .. troll),
both compiled into ALLMOB and present as kinds in mobs/midgard_tunnels.py
and shark.py. `Spell.create_monster(caster, level)` now lists each band
by kind name and resolves the pick through the store's class registry
(no mob imports in spell.py); the room check comes first and a kind that
is not there is the C's "You failed." The seven monsum kinds' descriptions
name their monsters. A MonsumSpell base with per-kind bands was built
first and reverted: Sam wanted the lists inside the method, nothing more.
spell.py's eleven in-method imports (random, context, combat, effects,
names) lifted to the top; only CharmPersonSpell stays lazy, because
spells.py imports spell.py. 110 pass.

### Absolute imports (2026-12-07, pr-be be316e6)

Sam: `from pr_be.x import`, never `from .x import`; the standard form and
Sam's own habit. All 361 relative imports in 22 files converted, none
left; a module can now run as a script. Convention saved in memory.

### C game report: Moses lost 98 levels at Zain (2026-12-07/09, src 5445cb1f, not deployed)

Report: killing Zain Misraria (mob 92028, EyeofTerror, `eot_zain`), Moses
lost ~250M exp and 98 levels; not reproduced by N. Unproven, but the only
path found that can take that many levels is energy drain:
`energy_drain_pc` (magic.c) -> `drop_level` (limits.c), one level per
drain, exp clamped down with it. Zain casts it and at level 600 skips the
50% throttle for mobs under 500 (fight.c SPELL_ENERGY_DRAIN). The
SPELL_EDRAIN_PROTECTION affect caps it at 20 per window (roll
`number(1,20) > modifier`), lasting ~10 ticks (60 s each) after the last
drain, then it resets; 98 levels needs four resets, about an hour at
Zain in total. Ruled out: death penalty (max ~4.5M), a negative kill
award (mob exp too small to overflow s32; damage clamped at 0).
Open question for Moses: gradual during the fight, or all at once at the
kill? If all at once, look again at the death proc (it extracts helpers
92035/92036 mid-kill).

Done: each successful drain now logs under LOG_DEATH,
`<victim> energy drained by <caster> [vnum] (<spell|potion|wand|staff|
scroll|weapon spell>, <cast|backfire>) at <room>, fighting <opponent>
[vnum]: level a -> b, exp x -> y, protection n/20`. `energy_drain_pc`
takes the spell type and cast/backfire to say so. Builds clean; not run
in game.

Side finding, not fixed: `modify_exp` (fight.c:27) pays exactly 0 on the
101st solo kill of a mob (`> 100` should be `>= 100` for the 5% floor),
and `gain_exp` treats a 0 gain as a loss and runs the level-drop loop.
Harmless unless exp is already below the level's threshold.
