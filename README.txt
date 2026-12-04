ZEKO VPN — Dart SDK workflow correction

This ZIP contains only two replacement files, not the complete app.

Copy these files directly into the ROOT of your existing GitHub repository, preserving paths:
- pubspec.yaml
- .github/workflows/build-apk.yml

Overwrite the old versions. Do not upload the outer folder as a nested directory.
Keep lib/ and the rest of the app unchanged.

The workflow explicitly installs Flutter 3.29.3 (bundled Dart 3.7.2), prints the installed Dart version, and stops with a clear message if Dart is below 3.7. Then it generates Android files and runs pub get.

After committing, open Actions and run "Build ZEKO VPN APK".
If the log still shows Dart 3.5.4, GitHub is running a different/old workflow file: check .github/workflows for duplicate YAML workflows and disable/delete the old one.

This patch has not been built in this environment.
