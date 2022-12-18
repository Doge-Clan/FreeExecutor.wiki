## About
Welcome to the FreeExecutor wiki! FreeExecutor is a software that started as an experiment in 2021 but was quickly dropped. However, it got a rewrite in 2022 with 0.3+ being the "modern" FreeExecutor model with various integrated APIs and built in components that allow basic usage. This software however, is very WIP and won't be fully released for quite a bit.

## Included APIs (Since 0.3)
- Virtual Filesystem (KeyFS) @ `window.fs` (0.4-rc2+)
- WebSockets @ `window.NetworkInterface` (0.4-rc1+)
- Improved Math @ `window.Math` (0.4-rc1+)
- Current Time @ `window.time` (0.4-rc1+)
- Page Info @ `window.page` (0.3+)
- WebWorkers/Threads @ `window.thread` (0.3+)
- FreeExecutor State @ `window.fe` (0.3+)
- FreeExecutor Package Manager **(WIP)** @ `window.fepkg` (0.3+)

## Libnix (0.3 - 0.4-rc1)
Libnix is a boot script loader that enables various patches to be saved and loaded at runtime (before the `console` object is patched for textMode). These patches can be saved with the `savelibnix` command where you can execute scripts within the scope of FreeExecutor.

## PatcherInstance (0.4-rc2+)
PatcherInstance is a new more modern script loader which is faster than Libnix and uses `KeyFS` rather than `localStorage` for a backend. 0.4-rc2 and beyond do not have Libnix what so ever and instead use this. Some advantages of this model include:
- No 5MB Limit for programs (Firefox/Chrome limit `localStorage` to 5MB)
- Can use imported functions *and* VFS Strings
- Patches are not committed until `.applyPatches()` is called
- Reusable Object (Although, it is not exposed to the scope of the developer)