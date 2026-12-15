# AA Torque fork add-ons

This commit adds two practical items to this fork:

- `custom-pids/BMW_G31_B47_520d_TorquePro_PIDs.csv`: the nine BMW B47 PID definitions supplied for Torque Pro.
- `.github/workflows/build-apk.yml`: build Debug automatically on pushes and manually choose Debug or Release in Actions.

## Run the build

1. Open the repository's **Actions** tab.
2. Select **Build AA Torque APK**.
3. Choose **Run workflow**, then select `debug` or `release`.
4. Download the APK from the run's **Artifacts** section.

Pushes to any branch also start a Debug build. The workflow uses JDK 19, which matches this repository's Java/Kotlin target, and initializes the public SpeedView submodule through HTTPS.

## BMW PIDs

Import the CSV into Torque Pro first. AA Torque's PID selector reads the live PID list from Torque Pro; see `custom-pids/README.md`.

## Full-screen work

See `FULLSCREEN_PORT_REVIEW.md`. The current service is based on the legacy Auto SDK. The suggested NavigationTemplate solution requires a separate AndroidX Car App Library service and a real dashboard renderer/lifecycle bridge; adding manifest permissions alone would not make this app full-screen.
