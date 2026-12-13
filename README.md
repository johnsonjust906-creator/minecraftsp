# MinecraftSP — teardown notes

<img width="400" height="360" alt="hqdefault" src="https://github.com/user-attachments/assets/4cf90b42-992f-4556-8ac8-fb865a3c5ef1" />
<img width="400" height="360" alt="image" src="https://github.com/user-attachments/assets/a3a811af-a95d-4c1c-a1c1-b043a43f1b28" />

## What the .exe is

exe4j-wrapped Java launcher, PE32 i386, 695,296 bytes. Built by AnjoCaido
(`anjocaido/` package, ~2010–2012). The native stub only locates a JRE and calls
`JNI_CreateJavaVM`; all real logic is Java.

### Extraction

The jar is in the PE overlay at `0x79C58`, every byte **XOR 0x88**. That defeats
signature scanning — `PK\x03\x04` is stored as `\xC3\xD2\x8B\x8C`. Deobfuscated
span is 196,186 bytes → valid 63-entry zip.

The binary lives in `exe/` (all executables are collected there).

```python
d = open("exe/MinecraftSP.exe", "rb").read()
x = bytes(b ^ 0x88 for b in d[498688:694874])
open("launcher.jar", "wb").write(x[x.find(b"PK\x03\x04"):x.rfind(b"PK\x05\x06") + 22])
```

Layout: `.text` 127 KB · `.rsrc` 348 KB (icons) · overlay 195 KB (config + jar).
The exe4j config sits in the clear at the overlay head: main class
`net.minecraft.MinecraftLauncher`, classpath `exe4jlib.jar;i4jdel.exe;MinecraftSP.jar;`,
JRE search order `EXE4J_JAVA_HOME` → `JAVA_HOME` → `JDK_HOME` → registry.

## Safety audit

Clean. Four network constants, all accounted for: the S3 asset prefix, two
minecraft.net link-buttons, and the author's YouTube credit. No unknown hosts, no
IP literals, no dynamically built URLs, no obfuscated strings.

Three APIs looked alarming and all resolve as benign:

| Flag | Reality |
|---|---|
| `Cipher` in `LoginForm` | encrypts the saved-password file locally; no stream leaves the host |
| `ProcessBuilder` in `MinecraftLauncher` | relaunches *itself* via `getProtectionDomain()` for a bigger `-Xmx` |
| `SocketPermission` + `setAccessible` | rebuilds the applet sandbox policy; standard for the era |

No keylogger, registry writes, or persistence. Caveat: this covers the launcher
only — `minecraft.jar` is not inside the .exe and was never part of it.

## GameUpdater pipeline (568 lines decompiled)

`loadJarURLs` → `downloadJars` → `extractNatives` → `updateClassPath` → `createApplet`,
progressing through `STATE_*` 1–10 that drive the progress bar.

1. **`loadJarURLs`** — one hardcoded prefix, `http://s3.amazonaws.com/MinecraftDownload/`,
   plus `minecraft.jar`, `lwjgl.jar`, `lwjgl_util.jar`, `jinput.jar`, and one of four
   `<os>_natives.jar.lzma` chosen by a four-branch `if/else` on `os.name`.
2. **`downloadJars`** — `HEAD` each URL for `getContentLength()` to size the progress
   bar, then GET with `Cache-Control: no-cache`, 64 KB buffer, 3 retries per file.
   `.lzma` goes through the bundled `SevenZip` decoder; `.pack` through Pack200.
3. **`extractNatives`** — unpacks the natives jar to `natives/`, skipping any entry
   containing `/` (flat by design, so a zip-slip path can't escape).
4. **`unloadNatives`** — reflects into `ClassLoader.loadedLibraryNames` and strips
   entries under the natives path, so a relaunch can reload them. Genuinely clever,
   and completely unsupported.
5. **`updateClassPath`** — `URLClassLoader` with an overridden `getPermissions`
   granting `SocketPermission("www.minecraft.net", "connect,accept")` and
   `FilePermission("<<ALL FILES>>", "read")`.
6. **`createApplet`** — `loadClass("net.minecraft.client.MinecraftApplet").newInstance()`.

### Why it's dead

Two independent failures, both upstream of anything fixable in the launcher:

- The S3 bucket was retired years ago — step 2 fails first.
- `net.minecraft.client.MinecraftApplet` no longer exists; the applet entry point
  was removed when the game left the browser.

`LoginForm` never contacts an auth server. It renders the username/password box,
then `Launcher` supplies a locally minted `sessionId` with `canPlayOffline` set.
That is the license bypass, and it's why the launcher was not repaired here.

## What's here

Only what the .exe itself contained.

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/349e52ab-4e9d-42cc-9314-d58cdc0a4815" />


```
exe/MinecraftSP.exe              the binary
extracted(working)/
  MinecraftSP-launcher.jar       the embedded jar, XOR-decoded from the overlay
  launcher_full/                 its 63 entries: net/ anjocaido/ SevenZip/
                                 META-INF/ java.policy.applet dirt.png favicon.png
  icons/                         5 .ico from the PE resource section
  resources/                     9 raw resource blobs (dialog, manifest, version)
  hidden/Unknown.class           com.exe4j.Controller$ConnectionException
decompiled/                      the launcher's 17 sources, CFR 0.152
```

All 48 classes in the jar are extracted and all 17 top-level ones decompiled, with
no CFR failures. `Unknown.class` is exe4j runtime plumbing, not launcher code.

The runtime game install the launcher had downloaded (`minecraft.jar` 1.5.2, lwjgl,
jinput, natives, worlds, caches) was never part of this binary and has been deleted.
