<div align="center">
  <img src="banner.svg" alt="Luma Weather" width="880">
  <p><sub><a href="../README.md">🇺🇸 English</a> · <strong>🇪🇸 Español</strong></sub></p>
  <p>
    <a href="https://github.com/Santiagoc57/LumaWeather/actions"><img src="https://github.com/Santiagoc57/LumaWeather/actions/workflows/build.yml/badge.svg" alt="Compilación"></a>
    <img src="https://img.shields.io/badge/Android-8.0%2B-3ddc84?logo=android&logoColor=white" alt="Android 8.0+">
    <img src="https://img.shields.io/badge/sin%20cuentas-sin%20API%20keys-1e88e5" alt="Sin cuentas ni API keys">
    <a href="../LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-green" alt="MIT"></a>
  </p>
</div>

# Luma Weather (Luma Clima)

App Android de **clima, radar de lluvia y alarmas**. Sin cuentas ni API keys: usa servicios abiertos (Open-Meteo, RainViewer y USGS).

> Paquete `com.lumacontrol.clima` · Android 8+ (objetivo Android 14) · Java.

## Qué hace

| | |
|---|---|
| **Pronóstico** | Ahora, las próximas 24 horas en un gráfico (temperatura y lluvia), 7 días, sol, UV, calor del suelo, riesgo de incendio y consejos prácticos. Fondo vivo según el clima y la hora. |
| **Radar** | Radar de lluvia animado (RainViewer y SIATA) en un mapa Leaflet, con zoom, línea de tiempo y resumen en palabras. |
| **Avisos** | Lluvia en tu radio cada 30 minutos, reporte de la mañana (6:30) y de la noche (7:30 p. m.), sismos notables cerca (USGS). |
| **Lugares** | Varios lugares guardados, comparados lado a lado en una sola consulta. |
| **Widget** | Reloj, próxima alarma y clima, redimensionable. |
| **Alarmas** | Varias alarmas con nombre y días, sonido del teléfono o de YouTube, subida gradual de volumen, pantalla completa con posponer y deslizar para detener, y respaldos para que siempre suene. |

## Cómo funciona

```mermaid
flowchart LR
  loc["Ubicación aproximada"] --> om["Open-Meteo<br/>pronóstico · geocodificación"]
  om --> app["Luma Clima<br/>pronóstico · gráfico 24 h · fondo vivo"]
  rv["RainViewer + SIATA"] --> radar["Radar<br/>mapa Leaflet"]
  usgs["Feed de USGS"] --> alerts["Avisos<br/>lluvia · sismos · reportes"]
  app --> widget["Widget de reloj"]
  app --> prov["WeatherProvider<br/>para Luma Panel"]
  alarm["Alarmas<br/>sonido o YouTube"] --> widget
```

Todo se pide directo a servicios públicos desde el teléfono. No hay servidor propio.

## Compilar

Necesitas JDK 21, el SDK de Android 34 y Gradle 8.7.

```bash
gradle :app:assembleDebug
```

El APK queda en `app/build/outputs/apk/debug/app-debug.apk`.

Cada push compila en **GitHub Actions** y deja el APK como artefacto `LumaWeather-APK`. Para firmar siempre con la misma clave, guarda en los secretos `LUMA_KEYSTORE_B64` y `LUMA_KEYSTORE_PASSWORD`. Sin ellos se firma con la clave de depuración. La clave **nunca** se guarda en el repositorio.

## Estructura

```
app/src/main/java/com/lumacontrol/clima/
  WeatherActivity, Weather, HourChart, SkyView, SceneView   pronóstico y fondo vivo
  RadarActivity (+ assets/radar.html)                       radar
  RainAlert, Reports, Quakes, Places                        avisos y lugares
  ClockWidget, WeatherProvider                              widget y proveedor para otras apps Luma
  LumaAlarm, AlarmSetupActivity, AlarmRingActivity, AlarmFire, AlarmSafety, AlarmImport   alarmas
```

`WeatherProvider` comparte el clima actual con las otras apps Luma firmadas con la misma clave (`content://com.lumacontrol.clima.weather/now`).

## Privacidad

Ubicación aproximada, nunca la exacta. Sin cuentas ni analítica.

## Créditos

| Servicio o recurso | Uso |
|---|---|
| [Open-Meteo](https://open-meteo.com) (CC BY 4.0) | pronóstico y geocodificación |
| [RainViewer](https://www.rainviewer.com/api.html) | radar de lluvia |
| [SIATA](https://siata.gov.co) | radar local (Valle de Aburrá) |
| [USGS Earthquake feeds](https://earthquake.usgs.gov/earthquakes/feed/) | sismos |
| [Leaflet](https://leafletjs.com) (BSD-2) | mapa |
| Esri World Canvas | mapa base |
| [NASA GIBS](https://earthdata.nasa.gov/gibs) | capa de satélite |

Licencia del código: [MIT](../LICENSE).
