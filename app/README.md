# Wear OS Application (`app/`)

Native Kotlin & Jetpack Compose for Wear OS application running on **Samsung Galaxy Watch4** to sample raw multi-wavelength optical PPG (Green 530 nm, Red 660 nm, IR 940 nm) and 3-axis IMU accelerometer streams via the Samsung Privileged Health Sensor SDK.

## Source Architecture (`src/main/java/com/example/watch4rawppg/`)

| Module | File | Responsibility |
| :--- | :--- | :--- |
| **Sensor Service** | `service/HealthSensorService.kt` | Foreground Android service managing `HealthTrackingService` connections, multi-wavelength PPG + accelerometer listeners, wake locks, ADB Logcat telemetry emission, and Health Connect batch dispatch. |
| **DSP Engine** | `processing/PpgSignalProcessor.kt` | Real-time physiological signal processing: DC removal, bandpass filtering, adaptive **NLMS** motion-artifact cancellation using 3-axis accelerometer reference, peak detection, HR, HRV (RMSSD / SDNN), SpO₂ ratio-of-ratios, and Signal Quality Index (SQI). |
| **Health Sync** | `health/HealthConnectPublisher.kt` | Publishes computed cardiopulmonary records to Android **Health Connect**. |
| **Wear UI** | `presentation/MainActivity.kt`, `presentation/theme/Theme.kt` | 60-FPS Jetpack Compose Wear OS dashboard displaying live vitals, sensor lock status, permission prompts, and service controls. |

## Dependencies & SDK

- `libs/samsung-health-sensor-api-1.4.1.aar` — Samsung Privileged Health Sensor SDK archive.
- `build.gradle.kts` — Android Gradle module configuration targeting Wear OS.
- `lint.xml` & `src/main/keepRules/rules.keep` — Lint and ProGuard/R8 keep rules for sensor reflection classes.

See the root [`../README.md`](../README.md) for ADB wireless debugging, build commands, and live Python plotting (`../live_ppg_plot.py`).
