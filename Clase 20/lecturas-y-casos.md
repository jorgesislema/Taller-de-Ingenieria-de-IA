# Clase 30 · Lecturas y casos

Cada caso: **qué pasó · hecho verificado ✅ · duda o matiz ⚠️ · qué aprendemos · pregunta para clase**. Fecha de consulta: 2026-11-18.

---

## Caso 1 · La caída de AWS en la región us-east-1 (19–20 de octubre de 2025)

**Qué pasó.** Un fallo en el sistema automático que gestiona los registros DNS del servicio de bases de datos DynamoDB dejó vacío el registro de su dirección regional. Los programas y los otros servicios de AWS que dependían de DynamoDB en esa región no pudieron conectarse. La falla se propagó a otros servicios (lanzamiento de servidores, balanceadores de carga, funciones, contenedores).

**Hecho verificado ✅** (resumen oficial de AWS)
- El evento duró de las 11:48 p. m. del 19 de octubre a las 2:20 p. m. del 20 de octubre (hora del Pacífico), con tres periodos de impacto distintos.
- Causa: una "condición de carrera" latente en la automatización de DNS de DynamoDB; dejó un registro vacío que la automatización no pudo reparar y requirió intervención manual.
- Los servidores que ya estaban en marcha siguieron sanos; lo que falló fue **lanzar servidores nuevos** y otras operaciones.
- AWS desactivó esa automatización en todo el mundo mientras corregía el fallo y anunció medidas para los otros componentes afectados.

**Duda o matiz ⚠️**
- Las listas de aplicaciones y empresas afectadas (juegos, mensajería, bancos) vienen de la prensa. No se verificó cada una.
- Estimaciones de costo económico o de usuarios afectados varían y no están en el resumen oficial. No las uses.

**Qué aprendemos**
1. Tu bot depende de un proveedor que depende de otros. La cadena puede romperse en un eslabón que no ves.
2. Lo que ya corría siguió; lo **nuevo** no pudo arrancar. Piensa qué pasa con tu sistema si no puede iniciar algo nuevo.
3. La recuperación tuvo **efectos en cascada** (colas acumuladas, límites de ritmo). Reiniciar todo de golpe puede empeorar.

**Pregunta para clase:** si tu proveedor de IA se cae por esta razón, ¿qué parte de tu bot sigue funcionando sin él?

---

## Caso 2 · Cloudflare, 18 de noviembre de 2025: un archivo que se duplicó

**Qué pasó.** El 18 de noviembre de 2025, a las 11:20 UTC, la red de Cloudflare empezó a fallar al entregar tráfico, y miles de sitios mostraron páginas de error. Al principio el equipo sospechó un ataque masivo. Luego se halló la causa: un cambio de permisos en una base de datos hizo que el sistema generara un archivo de configuración (para el sistema de gestión de bots) con el doble de tamaño; el software tenía un límite menor y falló.

**Hecho verificado ✅** (informe propio de Cloudflare, citado también por Ars Technica)
- No fue un ciberataque ni actividad maliciosa; fue un cambio interno.
- El archivo creció más allá del límite que el software esperaba.
- Se detuvo la propagación y se volvió a una versión anterior del archivo.

**Duda o matiz ⚠️**
- Los detalles de horas de restauración total (alrededor de las 17:06 UTC) y la cantidad exacta de entradas aparecen en resúmenes de terceros. ⚠️ Confirmar en el informe oficial antes de dar horas exactas.

**Qué aprendemos**
1. La causa fue un **cambio de configuración**. La primera pregunta en un incidente debe ser "¿qué cambió?".
2. El equipo pensó primero en un ataque (la explicación más dramática), pero no era. No supongas la causa.
3. Un límite pensado como "seguro" (tamaño máximo) se convirtió en el punto de falla. Los límites necesitan un plan de qué hacer al superarlos.

**Pregunta para clase:** si cambias el catálogo del bot y de pronto casi todas las respuestas fallan, ¿qué revisas primero?

---

## Caso 3 · La caída de ChatGPT, la API y Sora (OpenAI, 11 de diciembre de 2024)

**Qué pasó.** El 11 de diciembre de 2024 ChatGPT, la API para desarrolladores y Sora sufrieron una interrupción grave. OpenAI explicó que un nuevo servicio de telemetría (para recoger métricas de Kubernetes) generó tantas operaciones que sobrecargó el servidor de control de sus grandes clústeres. Eso afectó la resolución de nombres (DNS) de la que dependían muchos servicios.

**Hecho verificado ✅** (TechCrunch, a partir del análisis publicado por OpenAI)
- La interrupción empezó cerca de las 3 p. m. (hora del Pacífico) y tardó alrededor de tres horas en restaurarse del todo.
- La causa no fue un ataque ni un lanzamiento de producto, sino la configuración de un nuevo servicio de telemetría.
- Recuperar fue lento porque el equipo tuvo dificultades para acceder a los servidores que debía arreglar ("efecto de bloqueo").
- OpenAI se comprometió a mejorar los despliegues por fases, la monitorización de cambios de infraestructura y el acceso de emergencia.

**Duda o matiz ⚠️**
- Algunos resúmenes dicen "cuatro horas"; la nota de prensa citada indica "unas tres horas" para restaurar todo. ⚠️ Revisar el análisis oficial de OpenAI para la duración exacta y no repetir una cifra sin fuente.
- Ni los clientes afectados ni las pérdidas están cuantificados en las fuentes consultadas.

**Qué aprendemos**
1. Un proveedor de IA grande **sí se cae**. Tu bot necesita un modo degradado.
2. Una herramienta pensada para **vigilar** causó la caída: la observabilidad también puede romper.
3. El "acceso de emergencia" (poder entrar a arreglar) debe existir aunque todo lo demás falle.

**Pregunta para clase:** ¿dónde guardarías el runbook para poder abrirlo aunque se caiga tu propio sistema?

---

## Caso 4 · Cuando no se cae pero empeora: tres errores degradaron a Claude (agosto–septiembre de 2025)

**Qué pasó.** Entre agosto y principios de septiembre de 2025, tres errores de infraestructura degradaron de forma intermitente la calidad de las respuestas de Claude. El servicio no estaba caído: respondía, pero peor. Anthropic publicó un análisis posterior.

**Hecho verificado ✅**
- El análisis oficial de Anthropic atribuye la degradación a tres errores de infraestructura entre agosto y principios de septiembre de 2025.
- Resúmenes de prensa técnica (InfoQ) describen un enrutamiento equivocado de peticiones, una salida corrupta en cierto hardware y un error de compilación en un cálculo aproximado.

**Duda o matiz ⚠️**
- Los porcentajes de peticiones afectadas se leen en resúmenes de terceros. ⚠️ Confirmar en el texto oficial.
- Se retoma de la Clase 28, donde se vio como "regresión". Aquí interesa la **detección**.

**Qué aprendemos**
1. No hay mensaje de error: hay un cliente que recibe peor servicio. Hace falta **medir calidad**, no solo disponibilidad.
2. La métrica "resultado semanal del conjunto dorado" y la "tasa de no sé" son alertas de calidad.
3. Si algo "se siente peor", se corre la prueba antes de culpar al usuario.

**Pregunta para clase:** ¿qué dos métricas de tu bot cambiarían si la calidad cayera pero no hubiera errores?

---

## Lectura sugerida para el alumno (cinco minutos)

Elegir un caso y responder en tres líneas: ¿qué cambió o falló?, ¿qué señal habría avisado primero? y ¿qué diría el mensaje fijo del bot de la panadería en ese momento?
