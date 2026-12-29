# Planificador de Huerta y Huerto Rural · ARA 5925

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5925/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5925/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador de Huerta y Huerto Rural logo">

**Planificador de huerta rural por estación.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planificador de huerta rural por estación. La demo es offline y determinista: misma entrada, misma salida, siempre.

- El plazo se vuelve un número semanal: tareas del campo restantes divididas por las semanas del plan. Ajusta el ritmo a la estación, nunca saltes la tarea de la que depende el cultivo.
- La huerta y el huerto rurales recompensan la paciencia: plantines, injertos y podas registrados por estación, semillas criollas guardadas con su historia y cosechas pesadas antes de ser recordadas.
- El progreso es información, no presión: una semana de campo más lenta es un dato para el plan, y la estación marca el ritmo antes que cualquier plazo. Para decisiones de animales, plagas, salud o emergencia, busca un profesional calificado o servicios de emergencia.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu propiedad, animales, clientes o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:59250> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Tareas de la huerta y el huerto planificadas** = `30.0`
- **Ya hecho** = `7.5`
- **Hecho por semana** = `1.0`
- **Semanas del plan** = `6.0`

Salidas:

- **Falta hacer**: `22.5`
- **Necesario por semana**: `3.75`
- **Proyección al plazo**: `13.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5925 demo
Rural Garden & Orchard Planner
{"agent": "ara5925", "name": "Rural Garden & Orchard Planner", "inputs": [30.0, 7.5, 1.0, 6.0], "result": [22.5, 3.75, 13.5, 25.0]}
$ ./bin/ara5925 calculate 30.0 7.5 1.0 6.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5925","port":59250}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu propiedad, cultivos, animales y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y no reemplaza a un agrónomo, veterinario o servicios de emergencia, no da recomendación agronómica o veterinaria personalizada y no promete rendimiento ni precio. Manejo animal, plagas, salud y emergencia son solo educativos. La huerta y el huerto rurales recompensan la paciencia: plantines, injertos y podas registrados por estación, semillas criollas guardadas con su historia y cosechas pesadas antes de ser recordadas.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (59xx · Campo, Agricultura y Vida Rural).
