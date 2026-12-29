# Guía de Trabajo e Ingresos en la Ciudad · ARA 6079

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6079/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6079/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Trabajo e Ingresos en la Ciudad logo">

**Guía de cursos gratuitos de cualificación.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía de cursos gratuitos de cualificación. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Compara por certificado, horario y trayecto — un curso gratuito al que no llegas tres noches por semana no es gratuito.
- Verifica quién emite el certificado y si los empleadores de tu zona lo reconocen antes de inscribirte.
- El progreso es información, no presión: una semana más lenta es un dato para el plan, y la vida real marca el ritmo antes que cualquier plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:60790> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Cursos gratuitos por comparar en la guía** = `45.0`
- **Ya comparados** = `15.0`
- **Cursos comparados por semana** = `3.0`
- **Semanas de comparación** = `7.0`

Salidas:

- **Falta comparar**: `30.0`
- **Necesario por semana**: `4.29`
- **Proyección de comparados**: `36.0`
- **Progreso hasta aquí (%)**: `33.33`

```console
$ ./bin/ara6079 demo
Guía de Trabajo e Ingresos en la Ciudad
{"agent": "ara6079", "name": "City Work & Income Guide", "inputs": [45.0, 15.0, 3.0, 7.0], "result": [30.0, 4.29, 36.0, 33.33]}
$ ./bin/ara6079 calculate 45.0 15.0 3.0 7.0 1
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6079","port":60790}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números. Ruta desconocida responde JSON 404, método incorrecto en ruta conocida JSON 405, entrada inválida JSON 400.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus datos nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, y ningún dato de ingresos o búsqueda de empleo sale de este dispositivo. No garantiza empleo ni ingresos y no es asesoría financiera personalizada; las cifras son tus propias estimaciones. Verifica quién emite el certificado y si los empleadores de tu zona lo reconocen antes de inscribirte.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de variante, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (60xx · Barrio, Ciudad y Vida Urbana).
