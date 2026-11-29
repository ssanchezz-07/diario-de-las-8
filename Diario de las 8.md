---
tipo: proyecto
estado: en uso
actualizado: 2026-11-29
tags: [proyecto, noticias, github-actions]
---
# Diario de las 8

> Periódico personal de cada mañana (Mundo, España, Málaga, Economía y mercados, Fiscal y laboral, Tecnología e IA, Cofrade) que se genera solo, sin Claude, con GitHub Actions.

## Estado actual
- 🟢 Publicado. Desde el 30-nov lo lanza el vigía de Cloudflare a las 7:00 (desplegado el 29-nov; falta ver la primera mañana). Hasta el 29-nov salía por la tarde: https://ssanchezz-07.github.io/diario-de-las-8/ (repo `ssanchezz-07/diario-de-las-8`, Pages desde `main` /docs). Acceso «Diario de las 8» del Escritorio apunta ahí.
- 29-nov: la edición del 28 salió a las 15:12 de Madrid y a las 12:14 del 29 aún no había edición nueva. El contenido está bien (7 secciones con 37 noticias, 12 mercados); lo único que falla es la hora. Arreglo preparado, probado y sin desplegar (ver Pendientes).
- Sustituye al artefacto «Diario de las 8» (https://claude.ai/artifact/DLHMxfj9Kdh6HMh9n9uWKF), que tenía los datos escritos a mano y se quedó en el 4 de octubre.

## Dónde está cada cosa
| Ruta | Qué es |
|---|---|
| `generar.py` | Lee RSS (El País, BBC Mundo, Expansión, Xataka, Google News por tema) y Yahoo Finance; quita duplicados; escribe `docs/index.html`. Solo biblioteca estándar |
| `plantilla.html` | Diseño (el del artefacto antiguo); `__DATOS__` se sustituye por el JSON del día |
| `docs/` | Lo que publica GitHub Pages (`index.html`, manifiesto e icono para instalarlo en el móvil) |
| `.github/workflows/diario.yml` | Tarea diaria a las 05:15 UTC (07:15 en verano, 06:15 en invierno) + botón manual |

## Cómo se ejecuta
```
python generar.py      # genera docs/index.html en local
```
En GitHub: pestaña Actions → «Diario de las 8» → Run workflow.

## Decisiones y reglas
- GitHub Actions + Pages y no una tarea de Claude: Pablo pidió que se actualice «sin ti». Gratis y visible desde el móvil.
- La tarea hace un commit diario: así GitHub no la desactiva por inactividad (lo hace a los 60 días sin cambios).
- Sin resúmenes con IA: titular + entradilla del medio. Si se quisiera resumir, haría falta una clave de API (de pago).
- Si una fuente cae, la sección sale con las demás; si la edición no es de hoy, la página lo avisa.
- Plazos de la AEAT (1-20 de abril, julio y octubre; 1-30 de enero) como aviso en Fiscal.

## Pendientes
- [ ] **Que salga a su hora (25-nov).** El aviso programado de GitHub (cron `15 5 * * *`) llega cada día entre las 11:00 y las 16:00 UTC, de 6 a 10 horas tarde; comprobado en la API de Actions. Arreglo preparado y sin desplegar: el vigía de Cloudflare de Ocho Capitales (`ocho-capitales-vigia`, rama `vigia-diario` del repo de Ocho Capitales, commit e6cfda8d) lanza `diario.yml` a las 7:00 de Madrid y lo reintenta a las 7:30 y a las 8:30 si en la API de Actions no hay ninguna ejecución en marcha ni una terminada bien desde las 6:55 (no mira la página, que tiene caché). Usa los disparos que ya tiene: el plan gratuito da 5 y están todos usados. Falta, de Pablo:
  1. dar al token `ocho-capitales-vigia` acceso también a `diario-de-las-8` (GitHub › Settings › Developer settings › Fine-grained tokens › Repository access);
  2. iniciar sesión de Cloudflare para desplegar (`npx wrangler login`; este PC no tiene sesión) y dar el sí al despliegue y a subir la rama.
  3. ~~dar el sí a subir el commit `8fcdda3` y la rama~~ Hecho el 29-nov con el sí de Pablo: `8fcdda3` está en `origin/main` del Diario (el aviso de la tarde ya no rehace la edición si la de la mañana está hecha; sin vigía no cambia nada) y la rama `vigia-diario` está en GitHub (no dispara ninguna tarea). **Vigía desplegado el 29-nov** desde la rama `vigia-diario`, versión `17684b08`, con los 5 disparos de siempre. El que había era el del 1-nov, igual que b3c51bd4, así que no se pierde nada. Paso 2 hecho: wrangler tiene sesión en la cuenta `Pablossanchez.02@gmail.com's Account`.
  - **Paso 1 hecho (29-nov, con el sí de Pablo):** el token `ocho-capitales-vigia` tiene acceso a `ssanchezz-07/ocho-capitales` y a `ssanchezz-07/diario-de-las-8` (Actions: Read and write, Metadata: Read). El token es el mismo, así que en Cloudflare no hay que cambiar nada.
  - **Comprobar el 30-nov:** a las 7:00 de Madrid (06:00 UTC) tiene que aparecer en Actions una ejecución `workflow_dispatch` y salir la edición hacia las 7:02. Si no, mirar los registros del vigía (`npx wrangler@4.148.0 tail` desde `workers/vigia-noticias`) o el correo de aviso.
  - El vigía ya está en `main` de Ocho Capitales (29-nov, commits 7ed8e4ff, bad47fa6 y 7c19b81a, auditor `auditor-web`: APTO tras corregir una fecha de la guía). El de `main` es igual, byte a byte, al desplegado; quien despliegue desde `main` no quita el Diario.
  - El cron de GitHub se queda de respaldo: si a la tarde no hay edición de hoy, la genera.
  - 29-nov: la rama `vigia-diario` (commit 57c78afe) lleva todo lo del vigía de `origin/main` (último cambio, b3c51bd4) y además lo del Diario: desplegarla no quita nada. Repasada con 9 casos simulados (7:00 en invierno y en verano, reintentos de las 7:30 y las 8:30, token sin acceso, sin token): se porta bien en todos.
- [x] Comprobar que la tarea de mañana (05:15 UTC) se ejecuta en la pestaña Actions: se ejecuta, pero tarde (ver arriba).
- [ ] Pablo: abrir la dirección en el móvil → «Añadir a pantalla de inicio».

## Relacionado
- [[00 Índice]] · [[Artefactos publicados]]

## Historial
- 2026-10-04: última edición manual en artefacto.
- 2026-10-22: generador automático con GitHub Actions.
- 2026-10-22: publicado en GitHub Pages con el visto bueno de Pablo.
- 2026-11-25: Pablo: «no se actualiza cada mañana a las 8». La causa es el retraso del cron de GitHub: las ediciones del 31-oct al 24-nov salieron entre las 10:55 y las 15:58 UTC. Se prepara el lanzamiento desde el vigía de Cloudflare, probado en 11 casos simulados y con la página real; queda pendiente del token y del despliegue (ver Pendientes).
- 2026-11-29: Pablo: «hay que arreglarlo». Sigue saliendo tarde: del 25 al 28-nov, entre las 14:12 y las 15:53 UTC. Causa confirmada: el aviso programado de GitHub llega con retraso. El arreglo del 25-nov sigue sin desplegar; se repasa con 9 casos simulados y se pone el commit local encima de las ediciones nuevas (rebase, sin subir). Falta lo de Pablo: el token, la sesión de Cloudflare y el sí.
- 2026-11-29: con el sí de Pablo se suben el commit `8fcdda3` del Diario y la rama `vigia-diario`. Pablo abre su sesión de Cloudflare en Chrome; se autoriza wrangler y se despliega el vigía (versión `17684b08`). Después se da al token acceso a `diario-de-las-8`. Solo falta ver que el 30-nov sale a las 7:00.
- 2026-11-29: «arregla» (llevar el vigía a main): pasa el auditor de Alojamiento y se sube a `main` de Ocho Capitales. El auditor vio que el freno de `diario.yml` fallaba: el checkout bajaba un solo commit y, si se subía algo después de la edición de las 7:00, la tarde la rehacía. Se arregla con `fetch-depth: 0`, comprobado con un repositorio de prueba.
