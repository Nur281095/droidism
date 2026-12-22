# droidsim (apksim): running Android apps natively on a Mac, without an emulator

*Measured on an M-series MacBook, Android CLI 1.1.17205650, December 2026. This is reverse-engineered from a 1.1 pack. There is no official documentation, so treat every internal detail below as a snapshot that may change.*

## 1. What it is, and the headline numbers

droidsim (the subcommand is `android apksim`) runs an Android APK as a native host process. It ships inside the Android CLI as a downloadable pack. It is not a virtual machine and not a Robolectric-style shadow layer. It runs the real AOSP `android-17.0.0_r1` (API 37) framework on a host build of ART, with the system services replaced by in-process fakes.

The CLI accepts two hosts: **macOS arm64** (Apple Silicon) and **Linux x86_64**. Its `isSupportedPlatform` check rejects everything else (Windows, Linux on ARM, Intel Macs). All measurements here are from an M-series MacBook; the Linux build was not tested.

Claims, in order of how much they matter:

- **Cheap.** About 0.5 GB resident (engine 385 MB plus CLI 93 MB), against 4.1 GB for the qemu process of an API 37 emulator.
- **Fast to start.** A warm launch to first frame takes about 0.95 s. The first run takes about 6 s, including install. `adbd` mode reaches a usable adb serial in about 1 s. The emulator booted from a snapshot in about 10 s on the same machine.
- **Usable for real test suites.** In adbd mode it takes `adb install` and `am instrument`. A production Jetpack Compose app's smoke journeys ran 4/4 in 10-11 s, and a single journey took 1.8 s against 5.4 s on an emulator.
- **Limited.** There is no Google Play Services, one app per process, a phone profile only in adbd mode, and several gaps in the shell and UI Automator. Section 4 lists what to keep on an emulator.

In practice it works as the default device for launch checks, smoke tests, most Compose UI journeys and Room or logic instrumented tests. You keep an emulator or a phone for the rest, and for a final pre-release smoke run.

## 2. Benchmarks

All numbers come from one machine on one day. Each chart states what was measured and on what. These are single runs or small sets, not statistics. Read them as orders of magnitude, not as precise ratios.

### 2.1 Resident memory

Process memory of a running idle device. The droidsim figure is `apksim_engine` plus the CLI process. The emulator figure is the qemu process of an API 37 Google APIs AVD. Lower is better.

```mermaid
xychart-beta
    title "Memory while running (GB), lower is better"
    x-axis ["droidsim (engine + CLI)", "Emulator API 37 (qemu)"]
    y-axis "GB" 0 --> 5
    bar [0.5, 4.1]
```

The emulator RAM floors do not shrink with `hw.ramSize`: about 4 GB for API 37, 2.7 GB for API 36 and 1.7 GB for API 26. On a 32 GB Mac that decides how many parallel agents or test runs fit next to Gradle.

### 2.2 Whole instrumented package

`am instrument` of the entire instrumented package of a production Jetpack Compose app (maps, location, ~22 UI journeys), 27 tests, run once on each device. Seconds to completion, lower is better.

```mermaid
xychart-beta
    title "Full instrumented run, 27 tests (seconds)"
    x-axis ["droidsim (14/27 pass)", "Emulator (20/27 pass)"]
    y-axis "seconds" 0 --> 500
    bar [185, 432]
```

The pass counts matter as much as the time. The 6 extra emulator passes are tests that need Play Services, a network toggle, background lifecycle or deep links (see section 4), so the time comparison covers different amounts of work.

### 2.3 Single journey

One journey (`SearchJourney`), run through the same app's journey runner on each device. Seconds, lower is better.

```mermaid
xychart-beta
    title "Single Compose journey (seconds)"
    x-axis ["droidsim", "Emulator"]
    y-axis "seconds" 0 --> 6
    bar [1.8, 5.4]
```

### 2.4 Startup

Time from command to a usable device or first frame. Seconds, lower is better.

```mermaid
xychart-beta
    title "Startup (seconds)"
    x-axis ["droidsim warm launch to first frame", "droidsim adbd to serial ready", "droidsim first run incl. install", "Emulator snapshot boot"]
    y-axis "seconds" 0 --> 12
    bar [0.95, 1, 6, 10]
```

A re-measurement for this article: 5 repeated `adbd` starts on a fresh instance, timed from process spawn until `adb shell getprop ro.droidsim` answered `1`. Results were 1.15, 1.48, 1.50, 1.38 and 1.38 s. That is slightly above the ~1 s figure because the poll loop includes `adb connect` round trips at 0.1 s granularity.

### 2.5 Test suite results on three apps

| App | Suite | droidsim result |
|---|---|---|
| Production Jetpack Compose app (maps, location, ~22 UI journeys) | Journey runner, smoke set | 4/4 in 10-11 s |
| same | Journey runner, all journeys | 16/22 in 164 s |
| a Compose app template | Room/DAO and feature instrumented tests | 16/16 in about 1 min |
| a Compose app template | Self-instrumenting `:benchmark` UI Automator smoke | 0/2 |
| a Compose SSH/WebView client app | Launch | OK (MainActivity resumed) |
| a Compose SSH/WebView client app | Instrumented tests | 0/16 (11 WebView tests: no WebView under `am instrument`; 5 drag tests: input injection) |
| a minimal WebView test app | Launched with `am start`, local HTML | Renders text, CSS and SVG; JS and `evaluateJavascript` work (needs the gpu-rasterization flag) |

The failures are not random. Each one has a cause that section 4 and section 7 explain.

How much droidsim helps depends on where an app's device tests live. The production app's journeys mostly moved to droidsim. The client app's only device tests are the two instrumented classes above, so for it droidsim is a launch check and a way to look at screens (WebView screens included), while its device tests stay on an emulator.

## 3. How to use it

### 3.1 Install

```sh
android update          # fetches the apksim pack: ~277 MB download, ~590 MB on disk
# pack location: ~/.android/cli/packs/<version>/apksim
# instance data: ~/.apksim/run/<instance>
```

The binary refuses to run outside the CLI, so every call goes through `android apksim` with the environment flag:

```sh
export ANDROID_CLI_APKSIM=1
android --no-metrics apksim -- <args>
```

### 3.2 Run an APK directly

```sh
android apksim -- app.apk                       # opens a window
android apksim -- app.apk --headless --timeout 20 --instance a1 --profile phone
```

Flags: `--headless`, `--timeout S`, `--instance N`, `--profile phone|phone-small|foldable|tablet|tv|wear|auto`, `--fresh`, `--trace-services`.

Exit codes:

| Code | Meaning |
|---|---|
| 0 | OK |
| 1 | App crashed |
| 2 | Could not start |
| 3 | ANR |
| 124 | Timeout, and the app was still running |

124 is the pass case for a launch check: the app started and stayed up. A CI launch check is `--headless --timeout 15` with `[ $? -eq 124 ]`.

Tools, all after `android apksim --`:

```sh
screenshot out.png
input tap X Y | input swipe ... | input key KEYCODE | input text "hello"
ctl <instance> windows
ctl <instance> dump-views
ctl <instance> quit
ctl <instance> location set 52.2297 21.0122
ctl <instance> location route loop "52.22,21.01,5;52.23,21.02,5"   # "lat,lon,secs;..."
ctl <instance> location enable | disable
logcat
am ...
dumpsys ...
help <cmd>
version
```

### 3.3 adbd mode: instrumented tests and journeys

```sh
export ADB_MDNS=0 ADB_MDNS_OPENSCREEN=0
ANDROID_CLI_APKSIM=1 android --no-metrics apksim -- \
  adbd --port 5585 --headless --instance mydev &

adb connect 127.0.0.1:5585
adb -s 127.0.0.1:5585 install -r app-debug.apk
adb -s 127.0.0.1:5585 install -r app-debug-androidTest.apk
adb -s 127.0.0.1:5585 shell am instrument -w \
  com.example.app.test/androidx.test.runner.AndroidJUnitRunner
```

Three rules:

1. **`--instance` is required for instrumented tests.** Without it each package gets its own sandbox, and instrumentation fails with `Unable to find instrumentation target package`. The app and its test APK must share one instance.
2. **Pick a port.** The default serial is `emulator-5554`, which collides with a real emulator. With a port you get `127.0.0.1:<port>`. Always use `adb -s`.
3. **Skip droidsim-incompatible tests explicitly.** `getprop ro.droidsim` returns `1`, so `assumeFalse` works:

```kotlin
private val onDroidsim: Boolean =
    Runtime.getRuntime().exec(arrayOf("getprop", "ro.droidsim"))
        .inputStream.bufferedReader().readText().trim() == "1"

@Before fun skipWhereUnsupported() = assumeFalse("needs Play Services", onDroidsim)
```

The adb shell is a subset: `pm`, `am`, `settings`, `getprop`, `wm`, `input`, `ls`, `echo`. Others fail. There is no `sha256sum`, and `sh -c ...` returns exit 127 with `not supported by droidsim adbd`.

### 3.4 A generic wrapper: start/stop by port

Parallel agents or CI jobs each need their own port and instance. A small script is enough. This is a generic pattern, not a drop-in tool.

```sh
#!/usr/bin/env bash
# droidsim.sh start|stop|serial  [PORT]   (default port 5584)
set -euo pipefail
export ADB_MDNS=0 ADB_MDNS_OPENSCREEN=0 ANDROID_CLI_APKSIM=1
PORT="${2:-5584}"; SERIAL="127.0.0.1:$PORT"
PIDFILE="$HOME/.apksim/wrapper-$PORT.pid"

start() {
  mkdir -p "$(dirname "$PIDFILE")"
  android --no-metrics apksim -- adbd --port "$PORT" --headless --instance "dev$PORT" \
    >"$PIDFILE.log" 2>&1 &
  echo $! >"$PIDFILE"
  for _ in $(seq 1 100); do
    adb connect "$SERIAL" >/dev/null 2>&1 || true
    [ "$(adb -s "$SERIAL" shell getprop ro.droidsim 2>/dev/null | tr -d '\r')" = 1 ] && { echo "$SERIAL"; return; }
    sleep 0.2
  done
  echo "droidsim did not become ready" >&2; exit 1
}

kill_tree() {   # android-cli -> apksim -> apksim_engine
  for c in $(pgrep -P "$1" 2>/dev/null); do kill_tree "$c"; done
  kill "$1" 2>/dev/null || true
}

stop() {
  adb disconnect "$SERIAL" >/dev/null 2>&1 || true
  [ -f "$PIDFILE" ] && kill_tree "$(cat "$PIDFILE")" && rm -f "$PIDFILE"
}

"${1:?start|stop|serial}"
```

Give each agent or CI job a distinct port and the tests then run as `ANDROID_SERIAL=127.0.0.1:$PORT ./gradlew connectedDebugAndroidTest`. Stop by PID, not by pattern (see section 7).

### 3.5 Controlling location

```sh
android apksim -- ctl mydev location set 50.0647 19.9450
android apksim -- ctl mydev location route loop "50.06,19.94,3;50.07,19.95,3"
```

The platform `LocationManager` works on droidsim. An app listening for updates got the new fix within 0.5 s of `location set`.

## 4. When NOT to use it

Use droidsim as the default device. Use an emulator or a real phone for these:

- **Google Play Services:** fused location, Google Maps SDK, Firebase services that need GMS.
- **Runtime permission flows:** permissions start granted, `pm revoke` is ignored, and there is no permission dialog.
- **WebView inside instrumented tests** (it works in launched apps, see section 6).
- **Cross-package UI Automator.**
- **Network-offline toggles.** `svc wifi` and `svc data` do nothing.
- **Background/lifecycle checks.** In one app the activity never reached the stopped state.
- **Deep links.**
- **Postures, insets and non-phone sizes in adbd mode.** The adbd mode only has the phone profile (411 dp).
- **R8/minified release checks.**
- **Performance numbers.** It is a host-ART build with an ANGLE-on-Metal renderer. Its timings do not predict device timings.
- **Camera and real GPS.**
- **A final smoke run on an emulator or device before every release.**

Concretely, on the production Compose app these were the droidsim-only failures: three location-permission journeys (they rely on Play Services fused location), the offline journey, the background-lifecycle journey, and the deep-link journey. A tablet test was auto-skipped.

The recommended pattern for the location case is a debug-only `LocationManager` provider behind your own location interface. It is selected when `GoogleApiAvailability` returns anything other than `SUCCESS`, and it is paired with a placeholder map renderer. We added exactly that to the production app: a ~60-line `LocationManager` client behind the existing location interface, selected only in debuggable builds without Play Services (release builds skip the check entirely). On droidsim the home screen then received the profile's fix and loaded its location-based content, and the smoke set stayed 4/4. The three permission-flow journeys still need an emulator, for a different reason: droidsim starts apps with location already granted, `pm revoke` has no effect, and no permission dialog exists, so a "please grant location" UI state can't be reached. Test the code paths that depend on a fix on droidsim; test the permission UX on an emulator.

## 5. How it is built and how it works

**The framework is the real AOSP.** The pack contains AOSP `android-17.0.0_r1` (API 37), distribution version `0.1.0-bazel`, under `lib/apksim/DIST`. The framework jars come from `lib/apksim/sysroot/` (`apex/*/javalib`, `system/framework`). They are the genuine `framework.jar` and friends, not shadows, which is why Compose, AndroidX and most framework behavior match a device.

**The engine is host ART.** `host/bin/apksim_engine` (self-name `droidsim_launcher`) is ART built for the host; on the Mac pack it is an arm64 Mach-O. Rendering goes through ANGLE on Metal (`host/lib64/angle`). The only third-party licence file that ships is SDL2's.

**System services are faked in-process.** Instead of booting `system_server`, `sysroot/system/framework/droidsim-bootstrap.jar` registers about 53 hand-written `com.droidsim.services.*` classes (`LocationService`, `WebViewUpdateService`, `InputService`, `PackageService`, and so on), plus about 210 more that return defaults. A `ServiceRegistry` answers `IServiceManager.getService2`. A custom ActivityTaskManager logs as `droidsim-atm`.

**Native code** is loaded by `libdroidsim_nativeloader.dylib`. It maps an app's arm64 Android ELF `.so` straight out of the APK and links it against Mac shims of bionic and the NDK libraries in `host/lib64/droidsim/bionic/` (libc, EGL, GLES, libandroid and others). `launcher.conf` sets the ABI to `arm64-v8a`, so the host's native arm64 code runs directly. A Flutter release APK's `libflutter.so`, `libapp.so` and `libsqlite3.so` loaded and rendered. Missing: `libvulkan`, `libneuralnetworks`, and `mremap`.

**Two hosts, one origin.** `DIST` names the AOSP lunch target `aosp_cf_x86_64_phone-cp2a-userdebug` (Cuttlefish x86_64), and the stock `droidsim.prop` lists `x86_64` as the ABI; the Mac instance's `launcher.conf` overrides that to `arm64-v8a`. That suggests the sysroot was built for x86_64 and adapted for Apple Silicon. On Linux x86_64 an app would presumably need x86_64 `.so` files in its APK, and rendering cannot be Metal; neither was verified. Linux x86_64 is also the usual CI runner, which could make droidsim a KVM-free CI device, if it holds up there.

**WebView** is a bundled Chromium 145 (`lib/apksim/webview/webview.apk`, 226 MB, `com.android.webview` 145.0.7632.218). Its `libwebviewchromium.so` goes through the same ELF loader, with GPU glue in `libwebviewchromium_plat_support.dylib`.

**One app per process.** The runtime hosts a single app. That is the root of the Play Services problem in section 6.

## 6. Nerdy details

### Service tracing

`--trace-services` writes `<instance>/data/local/tmp/droidsim-services.{trace,report}`. It counts implemented versus `UNIMPL` calls per service. When an app misbehaves, this shows which fake returned a default.

### WebView

WebView works in launched apps: JavaScript runs, `evaluateJavascript` works, and the user agent is `...; wv ... Chrome/145`. Two catches:

- Pages draw blank because `AHardwareBuffer` allocation fails, unless `--enable-gpu-rasterization` is added to `<instance>/data/local/tmp/webview-command-line`. The defaults are `_ --force-prefers-reduced-motion --disable-webgl --disable-webgl2`. droidsim writes the file only if it is missing, so edit it afterwards.
- Under `am instrument` the test VM is never told where the WebView APK is. Only the run-mode path calls `InstalledPackages.setSharedWebViewApk`, and `--webview-apk` is rejected in instrument mode. `WebViewUpdateService` hard-codes `com.android.webview`. A reflection shim that called `setSharedWebViewApk` before `com.droidsim.Bootstrap` made 10 of 11 WebView tests pass, so this looks like a small upstream gap and not a fundamental limit.

### Location

The platform `LocationManager` works for `gps`, `network`, `fused` (the framework provider, not the Play Services one) and `passive`. `getCurrentLocation` works, updates arrive every 1 s, and `ACCESS_FINE_LOCATION` is pre-granted. The default position from the profile JSON `location` block is 37.4220, -122.0841, and `ctl <inst> location set` overrides it live.

### Google Play Services

Absent. Two attempts to fill it in failed for structural reasons:

- droidsim runs one app per process, so binding another package's service fails with `not the running app; droidsim runs one app per process`.
- microG v0.3.18 installs, but is rejected: with no signature spoofing, you get `Invalid GmsCore APK` and `SERVICE_INVALID`.

The Google Maps SDK reports `no map view`. Hence the debug `LocationManager` provider and placeholder map pattern in section 4.

### Extension points (unofficial)

These came from reading the binaries and may change without notice. Only the first group was exercised.

- Run `apksim_engine` directly with `--config <copy of launcher.conf>`.
- Run your own code before bootstrap: `--set 'classpath = yours.jar:...droidsim-bootstrap.jar' --main your.Main`.
- Set system properties: `--set 'sysprop = k=v'`.
- Use a modified sysroot copy by changing `var.SYSROOT` in a copied `launcher.conf`.
- Environment variables seen in the binaries but untested: `DROIDSIM_ROOT`, `DROIDSIM_CONFIG` (`~/.config/droidsim/config.json`), `DROIDSIM_VM_OPTIONS`, `DROIDSIM_NDK_DIR`, `DROIDSIM_GPU*`, `DROIDSIM_AUDIO*`, `DROIDSIM_WEBVIEW_APK` (run mode only).

The help text references a `docs/WEBVIEW.md` that is not shipped.

## 7. Gotchas

- **Stopping it:** `pkill -f 'apksim -- adbd'` did not match in testing (the `--` in the command line gets in the way). Kill the process tree by PID: `android-cli` then `apksim` then `apksim_engine`. Killing only the parent can leave an engine running.
- **`--instance` is mandatory for `am instrument`**, or you get `Unable to find instrumentation target package`.
- **Default serial `emulator-5554`.** Use `--port`, and always pass `adb -s`.
- **adb server noise:** set `ADB_MDNS=0 ADB_MDNS_OPENSCREEN=0` if your adb server restarts repeatedly.
- **Shell subset.** `sh -c` fails with exit 127. Wrap multi-step shell logic on the host, not on the device.
- **UI Automator is single-process.** Cross-package UI Automator sees only the instrumented process, and `executeShellCommand("am start")` never reaches droidsim's adbd. A self-instrumenting `:benchmark` smoke test of a template app went 0/2 for this reason.
- **Compose input injection can fail:** in a Compose SSH/WebView client app, instrumented Compose tests failed 0/16 with `NoSuchMethodException: android.hardware.input.InputManager.getInstance`, on top of the missing WebView in instrument runs. Other Compose apps (production app, template app) ran fine, so this depends on the injection path your test library uses.
- **Phone profile only in adbd mode.** Tablet and foldable tests need run mode or an emulator.
- **`svc wifi/data` are no-ops.** Do not trust a test that toggles connectivity.
- **Missing native pieces:** `libvulkan`, `libneuralnetworks`, `mremap`.
- **Version drift.** Everything here was observed on a 1.1 pack. Re-check after `android update`.

## 8. Conclusion

droidsim does one thing well: it makes an Android device cost about half a gigabyte and about a second to start, which changes how many agents, CI jobs or local test loops you can run on one Mac. For the ordinary part of an app (Compose UI, navigation, Room, state, most journeys) it behaves like a device, because it runs the real framework. For everything that depends on Google's proprietary layer, on process boundaries, or on hardware, it does not, and the failures are loud and explainable.

A workable policy: droidsim by default; mark GMS-dependent tests with `assumeFalse(onDroidsim)` or give them a debug `LocationManager` path; keep one emulator or phone for the cases in section 4; and run a real-device smoke before each release. It is early software with no public documentation, so keep your use behind a small wrapper that you can adjust when the pack changes.
