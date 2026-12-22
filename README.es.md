# Diario de Trayectos · ARA 3893

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Diario de Trayectos logo">

**Diario local de barreras y logros en transporte accesible con línea de tiempo.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Diario local de barreras y logros en transporte accesible con línea de tiempo. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Una barrera registrada con fecha y lugar es evidencia sobre la que un equipo puede actuar.
- Los logros también importan en el diario: muestran qué adaptaciones funcionaron.
- Tu diario queda en esta máquina: exporta solo lo que elijas compartir.
- Busca barreras repetidas: los patrones señalan la corrección de mayor valor.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:38930> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Registros en el diario** = `48.0`
- **Barreras registradas** = `7.0`
- **Logros registrados** = `18.0`
- **Días cubiertos** = `30.0`

Salidas:

- **Parte de barreras en los registros (%)**: `14.58`
- **Parte de logros en los registros (%)**: `37.5`
- **Registros por día**: `1.6`
- **Saldo logros menos barreras**: `11.0`

```console
$ ./bin/ara3893 demo
Journey Diary
{"agent": "ara3893", "name": "Journey Diary", "inputs": [48.0, 7.0, 18.0, 30.0], "result": [14.58, 37.5, 1.6, 11.0]}
$ ./bin/ara3893 calculate 48.0 7.0 18.0 30.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3893","port":38930}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación y práctica, no auditoría profesional de accesibilidad ni consejo de salud: cada número lo escribes tú, la demo es determinista sin conexión y ninguna tecnología de apoyo, lector de pantalla, subtitulado o servicio de lengua de señas corre dentro de este agente. La accesibilidad real se verifica con personas con discapacidad usando su propia tecnología; los deberes legales (por ejemplo afirmaciones de conformidad WCAG o la ley local de accesibilidad) piden profesionales cualificados y fuentes oficiales.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, textos alternativos - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
