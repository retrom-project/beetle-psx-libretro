# Beetle PSX HW Web Core Build for Retrom

This directory builds the single-threaded EmulatorJS WebAssembly bundle (`mednafen_psx_hw-wasm.data`) for `retrom-runtime` with on-demand HTTP Range Content I/O support.

## What this fork changes

- `libretro.cpp`: Defaults `cdimagecache = false` under `EMSCRIPTEN` instead of forcing `chd_precache()` full-disc RAM buffering at startup.
- Builds single-threaded (`EMULATORJS_THREADS=0` / `HAVE_THREADS=0`) and links with pinned `EmulatorJS/RetroArch` (`6dd4353937ef48b6ec0bfbdbb15d1c5992d86927`) using `-s ASYNCIFY_STACK_SIZE=65536 -s ASYNCIFY_IMPORTS=wasi_snapshot_preview1.fd_read`, `HAVE_CHD=0` (core-owned `libchdr`), and `INITIAL_HEAP=536870912`.
- Patches `mednafen_psx_hw_libretro.js` via `expose-content-io-asyncify.py` to expose `Module.retromContentIOAsyncify` and `Module.retromWhenAsyncifyDone`, suppress premature `MainLoop.resume()` while `Module.retromContentIOStartupPending` is set, and keep multi-iovec `doReadv` rewind-safe across Asyncify unwinds.

## Local commands

```bash
python3 .github/rpg-runtime/test-expose-content-io-asyncify.py
mkdir -p /tmp/beetle-psx-candidate
.github/rpg-runtime/build-candidate.sh /tmp/beetle-psx-candidate
```
