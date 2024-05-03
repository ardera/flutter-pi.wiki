_NOTE: This is WIP._

Flutter-pi has native integration for the official flutter sentry plugin. This enables reporting of flutter-pi crashes (e.g. Segmentation faults), in additional to normal flutter exceptions. Using it is pretty straightforward:

### Setup
1. First, install sentry specific deps:
```
sudo apt install libcurl4-openssl-dev
```

2. Build flutter-pi with sentry support:
```shell
cmake ... -DBUILD_SENTRY_PLUGIN=On
```

3. Install the normal sentry_flutter package:
  ```shell
  flutter pub add sentry_flutter
  ```

- Except you need to use a custom platform checker, to enable the native integration:
```dart
import 'dart:ffi' as ffi;

class FlutterpiCompatiblePlatformChecker extends PlatformChecker {
  FlutterpiCompatiblePlatformChecker({
    super.platform,
    ffi.Abi? platformAbi,
    super.isWeb,
  }) : this.platformAbi = platformAbi ?? ffi.Abi.current();

  late final ffi.Abi platformAbi;

  bool get isFlutterPi {
    // potentially use a more fine-grained check here
    return platformAbi == ffi.Abi.linuxArm64 || platformAbi == ffi.Abi.linuxArm;
  }

  @override
  bool get hasNativeIntegration {
    if (isFlutterPi) {
      return true;
    }

    return super.hasNativeIntegration;
  }
}

void main() async {
  await SentryFlutter.init(
    (options) {
      options.dsn = sentryDsn;
      // Set tracesSampleRate to 1.0 to capture 100% of transactions for performance monitoring.
      // We recommend adjusting this value in production.
      options.tracesSampleRate = 1.0;
      // The sampling rate for profiling is relative to tracesSampleRate
      // Setting to 1.0 will profile 100% of sampled transactions:
      options.profilesSampleRate = 1.0;

      options.debug = kDebugMode;
    },
    appRunner: () => runApp(MyApp()),
    
    // Needed because sentry doesn't use the platform checker configured in the options
    // for enable the native integration.
    // ignore: invalid_use_of_internal_member
    platformChecker: FlutterpiCompatiblePlatformChecker(),
  );
}
```

Done.

### C/C++ Stack Traces
To get useful C/C++ stack traces in sentry, you will need to upload all relevant debug info files with `sentry-cli debug-files upload`. That includes:
- flutter-pi, built with debug symbols, so either use `-DCMAKE_BUILD_TYPE=RelWithDebInfo` or `-DCMAKE_BUILD_TYPE=Debug`
- flutter app, also built with debug symbols. If you use flutterpi_tool, you can just use `flutterpi_tool build --debug-symbols` and upload the whole app bundle.

### Issues
Currently, only if the app crashes completely (not for exceptions thrown in dart code), the dart frames in the stack traces won't be symbolicated. Though, since most of the native crashes come from C/C++ code instead of dart, that shouldn't be too much of a problem. Somehow crashpad doesn't detect the flutter app ELF as a valid module, so sentry will show all the dart frames as coming from some unknown module.