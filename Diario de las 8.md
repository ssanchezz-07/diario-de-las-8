---
tipo: proyecto
estado: en uso
actualizado: 2026-10-22
tags: [proyecto, noticias, github-actions]
---
# Diario de las 8

> Periódico personal de cada mañana (Mundo, España, Málaga, Economía y mercados, Fiscal y laboral, Tecnología e IA, Cofrade) que se genera solo, sin Claude, con GitHub Actions.

## Estado actual
- 🟢 Publicado: https://ssanchezz-07.github.io/diario-de-las-8/ (repo `ssanchezz-07/diario-de-las-8`, Pages desde `main` /docs). Acceso «Diario de las 8» del Escritorio apunta ahí.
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
- [ ] **Que salga a su hora (25-nov).** El aviso programado de GitHub (cron `15 5 * * *`) llega cada día entre las 11:00 y las 16:00 UTC, de 6 a 10 horas tarde; comprobado en la API de Actions. Arreglo preparado y sin desplegar: el vigía de Cloudflare de Ocho Capitales (`ocho-capitales-vigia`, rama `vigia-diario` del repo de Ocho Capitales, commit e6cfda8d) lanza `diario.yml` a las 7:00 de Madrid y lo reintenta a las 7:30 y a las 8:30 si la página no lleva la fecha de hoy. Usa los disparos que ya tiene: el plan gratuito da 5 y están todos usados. Falta, de Pablo:
  1. dar al token `ocho-capitales-vigia` acceso también a `diario-de-las-8` (GitHub › Settings › Developer settings › Fine-grained tokens › Repository access);
  2. iniciar sesión de Cloudflare para desplegar (`npx wrangler login`; este PC no tiene sesión) y dar el sí al despliegue y a subir la rama.
  - El cron de GitHub se queda de respaldo y vuelve a generar el Diario por la tarde.
- [x] Comprobar que la tarea de mañana (05:15 UTC) se ejecuta en la pestaña Actions: se ejecuta, pero tarde (ver arriba).
- [ ] Pablo: abrir la dirección en el móvil → «Añadir a pantalla de inicio».

## Relacionado
- [[00 Índice]] · [[Artefactos publicados]]

## Historial
- 2026-10-04: última edición manual en artefacto.
- 2026-10-22: generador automático con GitHub Actions.
- 2026-10-22: publicado en GitHub Pages con el visto bueno de Pablo.
- 2026-11-25: Pablo: «no se actualiza cada mañana a las 8». La causa es el retraso del cron de GitHub: las ediciones del 31-oct al 24-nov salieron entre las 10:55 y las 15:58 UTC. Se prepara el lanzamiento desde el vigía de Cloudflare, probado en 11 casos simulados y con la página real; queda pendiente del token y del despliegue (ver Pendientes).
