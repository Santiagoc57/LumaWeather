# Luma Clima

Check the next 24 hours and follow the rain radar.

**[Get started](#build)** · [Español](docs/README.es.md) · [Contact](https://github.com/Santiagoc57/LumaWeather/issues/new?title=Contact%20%7C%20Luma%20Clima) · [![CI](https://github.com/Santiagoc57/LumaWeather/actions/workflows/build.yml/badge.svg)](https://github.com/Santiagoc57/LumaWeather/actions/workflows/build.yml)

**Try it.** Open the hourly forecast on Android and compare it with the rain radar. Forecast and radar updates need a network connection. Check the coverage area below.

<img src="docs/assets/social-preview.png" width="480" alt="Luma Clima · Android · Forecast">

**Luma Weather** (called *Luma Clima* inside the app) shows the weather the way you want to read it in the morning:
the next 24 hours as one smooth chart, an animated rain radar, warnings when rain gets close, and alarms that can wake
you up with a YouTube video. It talks directly to public services (Open-Meteo, RainViewer, SIATA and USGS) from the
phone; there is no server in between.

> [!NOTE]
> Package `com.lumacontrol.clima` · Android 8+ (targets Android 14) · plain Java. The interface is in Spanish, and the
> local radar layer covers the Aburrá Valley (Medellín, Colombia).

## Features

| Feature | Description |
| --- | --- |
| **Forecast** | Now, the next 24 hours in one chart (temperature and rain), 7 days, sun, UV, ground heat, fire risk and practical tips. A live background that follows the weather and the time of day. |
| **Radar** | Animated rain radar (RainViewer and SIATA) on a Leaflet map, with zoom, a timeline and a summary in words. |
| **Warnings** | Rain within your radius every 30 minutes, a morning (6:30) and evening (7:30 p.m.) report, and notable earthquakes nearby (USGS). |
| **Places** | Several saved places, compared side by side with a single request. |
| **Widget** | Clock, next alarm and weather, resizable. |
| **Alarms** | Several named alarms with days, phone sound or YouTube, gradual volume, full screen with snooze and swipe to stop, and fallbacks so it always rings. |
| **Welcome and help** | An animated first-run tour, how to use the app, what happens to your data, a way to share the app, and a button to erase everything. |

## How it works

```mermaid
flowchart LR
  loc["Approximate location"] --> om["Open-Meteo<br/>forecast · geocoding"]
  om --> app["Luma Clima<br/>forecast · 24 h chart · live background"]
  rv["RainViewer + SIATA"] --> radar["Radar<br/>Leaflet map"]
  usgs["USGS feed"] --> alerts["Warnings<br/>rain · earthquakes · reports"]
  app --> widget["Clock widget"]
  app --> prov["WeatherProvider<br/>for Luma Panel"]
  alarm["Alarms<br/>sound or YouTube"] --> widget
```

Everything is requested straight from public services on the phone. There is no server of its own.

## Build

You need JDK 21, the Android SDK 34 and Gradle 8.7.

```bash
git clone https://github.com/Santiagoc57/LumaWeather.git
cd LumaWeather
gradle :app:assembleDebug
```

The APK ends up in `app/build/outputs/apk/debug/app-debug.apk`.

Every push is built in **GitHub Actions** and the APK is attached as the `LumaWeather-APK` artifact. To always sign
with the same key, add the secrets `LUMA_KEYSTORE_B64` and `LUMA_KEYSTORE_PASSWORD`. Without them the debug key is
used. The key is **never** stored in the repository.

## Project structure

```text
app/src/main/java/com/lumacontrol/clima/
  WeatherActivity, Weather, HourChart, SkyView, SceneView   forecast and live background
  RadarActivity (+ assets/radar.html)                       radar
  RainAlert, Reports, Quakes, Places                        warnings and places
  ClockWidget, WeatherProvider                              widget and provider for other Luma apps
  LumaAlarm, AlarmSetupActivity, AlarmRingActivity, AlarmFire, AlarmSafety, AlarmImport   alarms
  WelcomeActivity, HelpActivity                             welcome, help and sharing
```

`WeatherProvider` shares the current weather with the other Luma apps signed with the same key
(`content://com.lumacontrol.clima.weather/now`).

## Privacy

Approximate location, never the exact one. No accounts and no analytics.

## Credits

| Service or resource | Used for |
| --- | --- |
| [Open-Meteo](https://open-meteo.com) (CC BY 4.0) | forecast and geocoding |
| [RainViewer](https://www.rainviewer.com/api.html) | rain radar |
| [SIATA](https://siata.gov.co) | local radar (Aburrá Valley) |
| [USGS Earthquake feeds](https://earthquake.usgs.gov/earthquakes/feed/) | earthquakes |
| [Leaflet](https://leafletjs.com) (BSD-2) | map |
| Esri World Canvas | base map |
| [NASA GIBS](https://earthdata.nasa.gov/gibs) | satellite layer |

Code license: [MIT](LICENSE). Part of the [Luma](https://github.com/Santiagoc57/LumaBright) family of Android apps.

## Contact and contributions

Interested in Luma Clima or a collaboration? [Feel free to contact me on GitHub](https://github.com/Santiagoc57/LumaWeather/issues/new?title=Contact%20%7C%20Luma%20Clima).

[Report a bug](https://github.com/Santiagoc57/LumaWeather/issues/new?template=bug.md) or [suggest a feature](https://github.com/Santiagoc57/LumaWeather/issues/new?template=feature.md). For a first contribution, try the setup guide and send a correction for any step that was unclear.

Issues are public. Leave out personal data and credentials. If this helped, consider a star or [explore my other projects](https://github.com/Santiagoc57?tab=repositories).
