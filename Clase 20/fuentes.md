# Clase 30 · Fuentes

**Fecha de consulta:** 2026-11-18. **Los planes gratis, límites y modelos cambian: revisar la semana de la clase.**
**Confianza:** alta = documentación oficial o informe de la propia organización · media = prensa o análisis serio · baja = blog o foro, solo pista.

## Incidentes y buenas prácticas

| # | Tema | Qué respalda | Enlace | Confianza | Revisar de nuevo |
|---|---|---|---|---|---|
| 1 | Caída de AWS, octubre de 2025 | Resumen oficial: horas, causa (condición de carrera en la automatización de DNS de DynamoDB), servicios afectados, medidas | [AWS: resumen posterior al evento](https://aws.amazon.com/message/101925/) | Alta | No vence |
| 2 | Caída de Cloudflare, 18 nov 2025 | Informe de Cloudflare: cambio de permisos en base de datos, archivo duplicado, no fue un ataque | [Cloudflare: outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage) | Alta (se leyó el extracto del buscador) | No vence |
| 3 | Caída de Cloudflare | Sospecha inicial de ataque DDoS y fix al volver a la versión anterior del archivo | [Ars Technica, 19 nov 2025](https://arstechnica.com/tech-policy/2025/11/cloudflare-broke-much-of-the-internet-with-a-corrupted-bot-management-file/) | Media | No vence |
| 4 | Caída de OpenAI, 11 dic 2024 | Servicio de telemetría que sobrecargó Kubernetes; ~3 horas; bloqueo de acceso | [TechCrunch, 13 dic 2024](https://techcrunch.com/2024/12/13/openai-blames-its-massive-chatgpt-outage-on-a-new-telemetry-service/) | Media (cita el análisis de OpenAI) | Buscar el análisis oficial de OpenAI |
| 5 | Degradación de Claude, 2025 | Tres errores de infraestructura entre agosto y septiembre de 2025 | [Anthropic: A postmortem of three recent issues](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues) y [InfoQ](https://infoq.com/news/2025/10/anthropic-infrastructure-bugs) | Alta (solo se leyó el resumen) / media | Releer el texto oficial |
| 6 | Cuatro señales de oro; alertas | Latencia, tráfico, errores, saturación; "síntoma vs causa"; preguntas antes de crear una alerta; fatiga de alertas | [Google SRE Book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) | Alta | No vence |
| 7 | Sesgo de una cuota en un plan gratis | Informe de un usuario: errores 503 parecen consumir cuota diaria | [Foro de desarrolladores de Gemini](https://discuss.ai.google.dev/t/184644) | **Baja** (un reporte de usuario) | Confirmar con el proveedor o descartar |

## Dónde publicar gratis

| # | Tema | Qué respalda | Enlace | Confianza | Revisar de nuevo |
|---|---|---|---|---|---|
| 8 | GitHub Pages | Disponible en repos públicos del plan gratuito; 1 GB; límite blando de 100 GB/mes y 10 compilaciones/hora; no para comercio ni SaaS; no enviar contraseñas ni tarjetas | [Documentación de GitHub: límites de Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) | Alta | 3 meses |
| 9 | Cloudflare Pages | 500 compilaciones al mes; 20.000 archivos; 25 MiB por archivo; 100 proyectos | [Documentación de Cloudflare: límites de Pages](https://developers.cloudflare.com/pages/platform/limits/) | Alta | 3 meses |
| 10 | Render | Servicios gratis: se duermen a los 15 min, 750 horas/mes, disco efímero, Postgres gratis expira a los 30 días, no para producción | [Documentación de Render: Deploy for Free](https://render.com/docs/free) | Alta | 3 meses |
| 11 | Streamlit Community Cloud | Gratis, desde GitHub (repos públicos o privados); secretos en la configuración de la app | [Documentación de Streamlit](https://docs.streamlit.io/deploy/streamlit-community-cloud) y [secretos](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/secrets-management) | Alta | 3 meses |
| 12 | Hugging Face Spaces | Estáticos gratis para todos; Gradio y Docker requieren plan de pago para crear (excepción ZeroGPU); en hardware gratis el espacio se duerme | [Documentación de Spaces](https://huggingface.co/docs/hub/spaces-overview) | Alta | 1 mes (cambió) |
| 13 | Comparativas de hosting gratis | Panorama general (Vercel Hobby no comercial, Cloudflare Workers 100.000 peticiones/día, etc.) | [Free Tier: best free cloud hosting 2026](https://freetier.co/articles/best-free-cloud-hosting-2026) | **Baja** (comparativa de terceros) | Confirmar cada dato en la página oficial |
| 14 | Modelos locales | Ollama: herramienta gratis y de código abierto para correr modelos en tu equipo | [Qué es Ollama (Scaler)](https://www.scaler.com/topics/what-is-ollama/) | **Baja** (secundaria) | Confirmar en la web oficial de Ollama y revisar requisitos |
| 15 | Límites gratis del proveedor de IA | La API de Gemini tiene nivel gratis con límites que cambian | [Documentación de límites de Gemini](https://ai.google.dev/gemini-api/docs/rate-limits) | Alta (no se pudo leer: redirige a otro dominio) | Antes de la clase |

## Datos de memoria o sin fuente firme ⚠️ (pendientes de confirmar)

| Dato | Qué hay que buscar |
|---|---|
| Duración exacta de la caída de OpenAI del 11 de diciembre de 2024 (algunos dicen ~4 horas; TechCrunch dice ~3 horas) | Análisis oficial de OpenAI |
| Hora de recuperación total y cifras del archivo de Cloudflare (17:06 UTC, 60 vs 200 entradas) | Informe oficial de Cloudflare |
| Porcentajes de peticiones afectadas en el caso Anthropic | Texto oficial del análisis |
| Límites vigentes del plan gratis del proveedor de IA del curso (peticiones por día y por minuto, modelos incluidos) | Página oficial del proveedor el día de la clase |
| Vercel Hobby: uso no comercial y límites | [vercel.com/docs](https://vercel.com/docs) |
| Cloudflare Workers: 100.000 peticiones/día en plan gratis | Documentación oficial de Workers |
| Ollama: instalación en Windows, requisitos de memoria y modelos que caben | Web oficial de Ollama |
| Si los 503 consumen cuota gratis del proveedor (informe de un usuario) | Proveedor |
| Que "la clave en una página estática queda pública" | Es un hecho técnico general; se puede demostrar en clase abriendo el código de una página de ejemplo ficticia |
| Cómo fijar la versión del modelo en cada proveedor | Documentación de cada proveedor; en chats gratis no suele poder |
| Términos de privacidad de los planes gratis de los alojamientos y del proveedor de IA | Páginas oficiales |

## Reglas de uso

- Todo límite de plan gratis se enseña con **"a 2026-11-18, según la documentación oficial"** y la advertencia de que cambia.
- Los datos de causa de un incidente se enseñan como "según el informe de la empresa", no como "se sabe".
- No se inventan duraciones, cifras de pérdidas ni nombres de clientes afectados.
