Ripes with two fixes to the cache view, for the GDS course.

The cache view now shows stored values right after a store when stepping (mortbopet/Ripes#511). Unaligned accesses that span two cache lines access both lines (mortbopet/Ripes#512).

The packages are not signed. On macOS, unzip the archive, then right-click Ripes.app and choose Open; or run `xattr -dr com.apple.quarantine Ripes.app` once. On Windows, unzip the archive and start Ripes.exe; if SmartScreen warns, choose "More info" and "Run anyway". On Linux, make the AppImage executable with `chmod +x` and start it.

A version that runs in the browser is at https://hkarl.github.io/Ripes/.
