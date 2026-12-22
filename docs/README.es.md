# Luma Clima

Consulta las próximas 24 horas y sigue el radar de lluvia.

**[Cómo empezar](#compilar)** · [English](../README.md) · [Contacto](https://github.com/Santiagoc57/LumaWeather/issues/new?title=Contacto%20%7C%20Luma%20Clima) · [![CI](https://github.com/Santiagoc57/LumaWeather/actions/workflows/build.yml/badge.svg)](https://github.com/Santiagoc57/LumaWeather/actions/workflows/build.yml)

**Primera prueba.** Abre el pronóstico por hora en Android y compáralo con el radar de lluvia. Ambos necesitan conexión para actualizarse. Consulta la cobertura más abajo.

<img src="assets/social-preview.png" width="480" alt="Luma Clima · Android · Forecast">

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
| **Bienvenida y ayuda** | Un recorrido animado la primera vez, cómo se usa, qué pasa con tus datos, pasarle la app a alguien y un botón para borrar todo. |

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
  WelcomeActivity, HelpActivity                             bienvenida, ayuda y compartir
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

## Contacto y colaboración

¿Te interesa Luma Clima o quieres colaborar? [No dudes en contactarme por GitHub](https://github.com/Santiagoc57/LumaWeather/issues/new?title=Contacto%20%7C%20Luma%20Clima).

[Reporta un error](https://github.com/Santiagoc57/LumaWeather/issues/new?template=bug.md) o [propón una mejora](https://github.com/Santiagoc57/LumaWeather/issues/new?template=feature.md). Para empezar, prueba la guía y envía una corrección con el paso que te generó dudas.

Los reportes son públicos. Omite datos personales y credenciales. Si te resultó útil, puedes dejar una estrella o [ver mis otros proyectos](https://github.com/Santiagoc57?tab=repositories).
