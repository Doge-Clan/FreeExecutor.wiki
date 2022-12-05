## About
Welcome to the FreeExecutor wiki! FreeExecutor is a software that started as an experiment in 2021 but was quickly dropped. However, it got a rewrite in 2022 with 0.3+ being the "modern" FreeExecutor model with various integrated APIs and built in components that allow basic usage. This software however, is very WIP and won't be fully released for quite a bit.

## Included APIs (0.3+)
- WebSockets @ `window.NetworkInterface` (0.4-rc1+)
- Improved Math @ `window.Math` (0.4-rc1+)
- Current Time @ `window.time` (0.4-rc1+)
- Page Info @ `window.page` (0.3+)
- WebWorkers/Threads @ `window.thread` (0.3+)
- FreeExecutor State @ `window.fe` (0.3+)
- FreeExecutor Package Manager **(WIP)** @ `window.fepkg` (0.3+)

## Libnix (1.1+)
Libnix is an API that enables various patches to be saved and loaded at runtime (before the `console` object is patched for textMode). These patches can be saved with the `savelibnix` command where you can execute scripts within the scope of FreeExecutor. A proper API adding apps will be added in a later version (by full 1.0 release).