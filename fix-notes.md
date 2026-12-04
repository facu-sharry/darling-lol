# Fix notes — clang compiler selection in `scripts/build.sh`

A compact record of a fix and the context around it, kept so the change can be
re-applied or understood after re-syncing `main` with the upstream repository.
No credentials or personal identifiers are recorded in this file.

## The fix

`./scripts/build.sh` failed at the CMake configure step on hosts where the
default `cc` is GCC (Debian, Ubuntu):

```
error: #error "Not running on a clang compiler!"
This could indicate that `/usr/bin/cc` is either not a clang compiler ...
```

Darling only builds with clang, but `build.sh` configured CMake without
`-DCMAKE_C_COMPILER` / `-DCMAKE_CXX_COMPILER`, so CMake used the host default
`cc` (GCC) and `clang_version_check` rejected it.

### Changes (4 files, +92/-2)

- `scripts/build.sh` — resolve `clang`/`clang++` (honoring `CC`/`CXX`) and pass
  them to CMake explicitly; drop a stale `CMakeCache.txt` when the compiler
  changed.
- `scripts/preflight.py` — add a `clang` check that fails with an actionable
  message when `clang`/`clang++` is missing.
- `tests/test_build_cache_warning.py` — tests for the compiler selection, the
  `CC`/`CXX` overrides and the cache invalidation.
- `tests/test_preflight.py` — tests for the new `clang` check.

### Key change (`scripts/build.sh`)

```sh
cc=${CC:-clang}
cxx=${CXX:-clang++}
# ... a stale cache configured with a different compiler is removed ...
cmake -S build/darling-src -B build/darling-src/build -G 'Unix Makefiles' \
  -DCMAKE_C_COMPILER="$cc" -DCMAKE_CXX_COMPILER="$cxx" \
  -DCMAKE_BUILD_TYPE= -DTARGET_i386=OFF -DCMAKE_INSTALL_PREFIX=/usr/local \
  -DENABLE_METAL=ON \
  -DCMAKE_C_FLAGS="-O3 -march=native -mtune=generic -pipe" \
  -DCMAKE_CXX_FLAGS="-O3 -march=native -mtune=generic -pipe"
```

### Commit and branch

- Branch: `fix/select-clang-compiler`
- Commit subject: `fix(build): select clang instead of the host default cc`

## Re-applying after a main re-sync

The commit lives on its own branch, independent of `main`, so a plain
`git pull --rebase upstream main` does not touch it. If the branch is ever
lost, re-apply the fix with:

```sh
git fetch origin
git cherry-pick 98da85d        # or:
git checkout -b fix/select-clang-compiler origin/fix/select-clang-compiler
```

## Validation

- `python3 scripts/validate.py` — PASS
- `python3 -m unittest discover -s tests` — 1957 tests, OK

## Context: installing on Debian 13

See `Debian13Tinkers.md` for the full Toolbox path. In short, the native
installer requires Debian 14+ (FFmpeg 8/9), so Debian 13 installs through a
Fedora Toolbox container:

```sh
sudo apt install podman-toolbox
bash scripts/install-native.sh --toolbox --region <REGION>
toolbox enter darling-lol
sh scripts/run.sh
```

## Gotchas hit along the way

- The native build was missing build dependencies (bison, flex, lld,
  libfuse-dev, libudev-dev, the X11 dev libraries, ...).
- Reusing `build/darling-src/build` between a native build and a Toolbox build
  poisons the CMake cache (stale absolute library paths); wipe it with
  `rm -rf build/darling-src/build` before switching environments.
- Unrelated to the fix: bit-level data corruption (bit 6 flips) was observed on
  the host during install; that was a hardware problem (RAM/storage), not a bug.
