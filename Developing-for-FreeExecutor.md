## Developing for FreeExecutor (WIP)
Developing for FreeExecutor requires some ES6+ JavaScript knowledge and some knowledge of its APIs. Currently, this guide will not be ready until 1.0 release but for now you can see its progress.

## Versions 0.2.1 and Below
Just don't. These versions are old, dated, and will never EVER be supported again. Not only this, but it has awful code quality and basically no documentation. They were merely PoC-ish.

## Versions 0.3 to 0.4-rc1

**0.3 is not supported! Please develop for the latest version until a full _stable version_ is ready!**

Versions 0.3 to 0.4-rc1 require usage of Libnix to save boot scripts using the `savelibnix` command. Some tips for developing include:
- Using an IIFE (Ex: `(function(){[CODE_GOES_HERE]})();`)
- Test, test, TEST before using them as a boot script. Error announcing is poor and 0.3 has a bug which can cause bad scripts to brick the FreeExecutor instance!
- Do not reinvent the wheel and use Native APIs whenever possible. FreeExecutor adds a bunch that will be loaded within the scope of the Boot Script.
- Optimize to prevent boot time from lagging! This is because FreeExecutor loads the script whenever it loads! Having it become too slow will cause bad UX.
- Be aware of your storage limits. Due to Libnix being developed without VFS support, it is very minimalistic and has the 5MB-ish localStorage limit most browsers impose.

## Version 0.4-rc2
Version 0.4-rc2 does not have any command based way to save patches. However, it could be loaded in via a developer who saves their function to VFS in the path `/boot/patches` with the file extension `.bpatch`

## Future Versions
Future Versions will likely have a new service daemon (`systemd`-ish) included to boot various scripts and even give callbacks. However, it will be a bit until this is implemented (0.5/0.6). But other than that, please do not ask about future versions, just pull and test from the `develop` branch.

## API Documentation
Coming Soon(TM), just let all the big features be implemented first before documentation comes out.
