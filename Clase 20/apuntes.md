# Clase 22·
> Marcas: ✅ verificado · ⚠️ por verificar · 🧪 ejemplo inventado · 🎓 para ti (profundidad extra).
> Los enlaces de cada dato están en `fuentes.md`. **Fecha de consulta: 2026-11-18.** Los planes gratis y sus límites cambian: se revisan la semana de la clase.
> Nombres, claves y números de "La Espiga Dorada" son 🧪 inventados. Las claves de ejemplo son siempre falsas (`CLAVE_DE_EJEMPLO`). **Nunca se abre ni se copia un archivo `.env` real.**

---

## 0. Idea que sostiene la clase

**Entregar no es que funcione en tu computadora. Entregar es que otra persona pueda ejecutarlo, que tú sepas si está sano y que ambos sepan qué hacer cuando algo falle.**

Tres preguntas que resumen la clase:

1. **¿Quién más puede correrlo?** (guía de ejecución)
2. **¿Cómo sé que está bien?** (registros, métricas, alertas)
3. **¿Qué hago cuando se cae algo de lo que dependo?** (modo degradado y plan de recuperación)

Frase para el alumno: *un sistema que nadie más puede ejecutar y que nadie vigila no está en producción, está en tu computadora con esperanza.*

---

## 1. Guía para que otra persona ejecute el proyecto

### 1.1 La "prueba del compañero"

Una guía es buena si **otra persona la sigue desde cero sin preguntarte nada**. Si te llama, la guía falló. Se prueba así: le das la carpeta a un compañero, no le explicas nada y observas dónde se traba.

**Analogía.** Una receta que solo entiende el chef que la escribió no es una receta, es un recuerdo.

### 1.2 Qué lleva `GUIA-EJECUCION.md`

| Sección | Qué responde | Ejemplo 🧪 |
|---|---|---|
| **Qué es** | Para qué sirve el proyecto, en 3 líneas | "Chatbot de atención de La Espiga Dorada. Responde precios, horarios y pedidos" |
| **Qué necesitas** | Programas, cuentas y permisos | VSCode, cuenta del curso, acceso al repositorio |
| **Pasos para ejecutarlo** | Numerados, uno por acción, sin saltos | "1. Abre la carpeta. 2. Copia `.env.example` como `.env`. 3. Pon tu clave de ejemplo…" |
| **Variables** | Cuáles hay, para qué sirven, cuáles son secretas | Tabla con ejemplos falsos |
| **Cómo comprobar que funciona** | Una prueba rápida con resultado esperado | Correr los 12 casos de `tests/` (Clase 28); deben pasar los de gravedad Alta |
| **Cómo detenerlo** | Pasos para pararlo sin dañar datos | — |
| **Qué hacer si falla** | Enlace al runbook | `RUNBOOK-CAIDA-PROVEEDOR.md` |
| **Límites conocidos** | Lo que NO hace o NO soporta | "No cobra. No responde alergias. No guarda más de 30 días" |
| **A quién avisar** | Contactos y roles (sin datos personales reales) | "Encargado de turno: Rol A" |
| **Versión y fecha** | Qué versión de prompt, modelo y catálogo | prompt v2, modelo (nombre), catálogo 2026-11-18 |

### 1.3 Estructura de carpeta recomendada

```text
espiga-bot/
├─ README.md                      (qué es, en 5 líneas, y enlace a la guía)
├─ docs/
│  ├─ GUIA-EJECUCION.md
│  ├─ RUNBOOK-CAIDA-PROVEEDOR.md
│  └─ PRIVACIDAD.md               (Clase 29)
├─ prompts/                       (bot-v1.md, bot-v2.md; Clase 11)
├─ tests/                         (casos, resultados; Clase 28)
├─ incidentes/                    (INC-001.md ...)
├─ .env.example                   (claves FALSAS)
└─ .gitignore                     (incluye .env)
```

🎓 **Por qué `.gitignore` incluye `.env`:** el archivo con claves reales **nunca** se sube al repositorio (Clase 6, 7 y 18). Se sube `.env.example` con valores falsos para mostrar qué variables existen.

**Qué dudar:** una guía "completa" que nadie probó. Una guía que dice "instala lo necesario" sin decir **qué** tampoco sirve.

---

## 2. Entornos: dónde corre cada cosa

### 2.1 Qué es un entorno

Un **entorno** es un lugar donde corre el sistema, con su propia configuración, datos y claves.

| Entorno | Para qué | Datos | Claves | Quién lo usa |
|---|---|---|---|---|
| **Desarrollo** (tu computadora) | Construir y probar cambios | **Ficticios** | Claves de pruebas con tope bajo | Tú |
| **Pruebas / ensayo** (staging) | Ensayar antes de publicar, con la misma forma que producción | Ficticios o muy parecidos | Claves propias de pruebas | Equipo |
| **Producción** | Atender clientes reales | Reales (con las reglas de la Clase 29) | Claves propias, protegidas, con tope y rotación | Clientes |

**Analogía.** La cocina de pruebas (donde ensayas la receta nueva), el mostrador de ensayo (donde la pruebas con amigos) y el mostrador real (donde vendes). No ensayas una receta nueva directamente en el mostrador con clientes.

### 2.2 Qué cambia entre entornos

| Elemento | Desarrollo | Producción |
|---|---|---|
| Datos | Ficticios | Reales |
| Clave del proveedor | De pruebas, con tope | De producción, otra distinta |
| Modelo | El que elijas | Uno **fijado** por nombre y versión cuando se pueda ⚠️ |
| Nivel de registro | Detallado | Mínimo necesario (Clase 29) |
| Alertas | Apagadas | Encendidas, con responsable |
| Quién puede cambiar | Tú | Solo con prueba (Clase 28) y aprobación |

**Reglas:**
1. **Nunca** datos reales en desarrollo.
2. **Nunca** la misma clave en dos entornos (si se filtra una, no se compromete la otra).
3. **Nunca** pruebas destructivas en producción.
4. **Todo cambio de producción pasa primero por pruebas** (conjunto dorado de la Clase 28).

**Para el curso:** el alumno tiene dos entornos mínimos: **su computadora** (todo ficticio) y, si publica una demo, **un entorno público de demostración** (ficticio, con tope de uso). No hay producción con clientes reales.

---

## 3. Variables y claves

### 3.1 Qué es una variable de entorno

Un valor de **configuración** que vive **fuera del código** (en un archivo `.env` o en la configuración de la plataforma) y cambia según el entorno. Sirve para no escribir claves ni direcciones dentro del prompt ni del código.

### 3.2 Variables del bot de la panadería 🧪

| Variable | Para qué | ¿Secreta? | Valor de ejemplo (falso) |
|---|---|---|---|
| `PROVEEDOR_URL` | Dirección del servicio del modelo | No | `https://api.ejemplo.invalid/v1` |
| `PROVEEDOR_CLAVE` | Clave para usar el servicio | **Sí** | `CLAVE_DE_EJEMPLO` |
| `MODELO_NOMBRE` | Qué modelo usa | No | `modelo-ejemplo-2026-11` |
| `MODELO_RESPALDO` | Modelo o proveedor alterno | No | `modelo-local-ejemplo` |
| `MODO_RESPALDO` | `normal`, `degradado` o `apagado` | No | `normal` |
| `TIEMPO_MAXIMO_SEG` | Cuánto se espera una respuesta | No | `20` |
| `REINTENTOS_MAXIMOS` | Cuántas veces se reintenta | No | `2` |
| `TOPE_DIARIO_PETICIONES` | Freno de costo o cuota | No | `300` |
| `NIVEL_REGISTRO` | Cuánto detalle se registra | No | `info` |

`.env.example` (se sube al repositorio; los valores son falsos):

```text
PROVEEDOR_URL=https://api.ejemplo.invalid/v1
PROVEEDOR_CLAVE=CLAVE_DE_EJEMPLO
MODELO_NOMBRE=modelo-ejemplo-2026-11
MODO_RESPALDO=normal
TIEMPO_MAXIMO_SEG=20
REINTENTOS_MAXIMOS=2
TOPE_DIARIO_PETICIONES=300
NIVEL_REGISTRO=info
```

### 3.3 Reglas de oro de las claves

1. **Nunca** en el prompt, el repositorio, capturas de pantalla ni chats.
2. **Una clave por entorno**, con el permiso y el tope más bajos posibles.
3. **Rotarla** (cambiarla) si alguien sospecha que se filtró o si una persona sale del equipo.
4. **Si una clave aparece en un repositorio público, se considera perdida**: se revoca primero y se limpia después. 🎓 Borrar el archivo del repositorio no borra la clave del historial de Git.
5. **El alumno nunca abre ni copia el `.env` real de nadie.** En el curso se usan siempre claves falsas.

🎓 **Una página estática no puede guardar una clave.** Todo lo que se descarga en el navegador (una página HTML con su JavaScript) lo puede leer cualquiera. Si pones ahí tu clave del proveedor, es pública. Por eso un bot que usa clave necesita un **servidor intermedio** donde la clave viva como secreto (sección 9). Es la idea clave para elegir dónde publicar.

---

## 4. Registros (logs)

### 4.1 Qué es y qué cuidar

Un **registro de funcionamiento** (log) es el diario de lo que hace el sistema por dentro: qué petición llegó, cuánto tardó, qué falló. **No es el registro de auditoría** de la Clase 29 (quién accedió a qué), aunque pueden convivir.

| | Registro de funcionamiento (Clase 30) | Registro de auditoría (Clase 29) |
|---|---|---|
| Pregunta | ¿Qué hizo el sistema y cómo le fue? | ¿Quién hizo qué y con qué permiso? |
| Lo lee | Quien opera el sistema | Quien audita o investiga |
| Se conserva | Corto plazo | Según la regla definida |

### 4.2 Niveles

| Nivel | Cuándo | Ejemplo 🧪 |
|---|---|---|
| INFO | Funcionamiento normal | "Respuesta enviada en 2,1 s" |
| ADVERTENCIA | Algo raro pero se resolvió | "Reintento 1 de 2 al proveedor" |
| ERROR | Falló una petición | "Proveedor respondió 503" |
| CRÍTICO | Falla grave del servicio | "Modo degradado activado" |

### 4.3 Qué registrar en un bot (y qué no)

| Registrar | No registrar |
|---|---|
| Fecha-hora y un **identificador de conversación** (para seguir un caso sin ver el texto) | El texto completo de la persona |
| **Versión del prompt y del modelo** (Clase 28) | Cédulas, tarjetas, claves |
| Duración de la respuesta | Datos de salud o de menores |
| Tipo de resultado: ok, error del proveedor, tiempo agotado, derivado a persona | Fotos o audio |
| **Cantidad de tokens** usados (costo, Clase 3 y 31) | |
| Código del error del proveedor (429, 503…) | |
| Modo en que estaba (normal / degradado) | |

**Regla:** el que lee el registro necesita **entender qué pasó** sin ver datos personales. Un identificador de conversación basta.

### 4.4 Ejemplo de registro 🧪 (ficticio)

```text
2026-11-18 10:02:11 INFO   conv=0457 modelo=X prompt=v2 resultado=ok dur=2.1s tokens=412
2026-11-18 10:03:40 WARN   conv=0458 modelo=X prompt=v2 resultado=reintento intento=1 error=503
2026-11-18 10:03:48 ERROR  conv=0458 modelo=X prompt=v2 resultado=falla error=503 dur=8.0s
2026-11-18 10:03:48 CRIT   modo=degradado motivo=proveedor_503_repetido
```

---

## 5. Métricas

### 5.1 Qué es

Una **métrica** es un número que se mide con el tiempo (por minuto, por hora). Los registros cuentan cada hecho; las métricas resumen.

### 5.2 Las cuatro señales de oro

El libro de ingeniería de confiabilidad de Google propone que, si solo puedes medir cuatro cosas de un servicio, midas ✅:

| Señal | Qué es | En el bot de la panadería 🧪 |
|---|---|---|
| **Latencia** | Cuánto tarda en responder (y distinguir respuestas buenas de errores) | Segundos por respuesta; **un error lento es peor que uno rápido** ✅ |
| **Tráfico** | Cuánta demanda recibe | Conversaciones por hora |
| **Errores** | Cuántas peticiones fallan (incluye "respondió 200 pero con contenido equivocado") ✅ | Proveedor 5xx/429, tiempo agotado, respuestas vacías |
| **Saturación** | Qué tan "lleno" está | Cuánta de la cuota diaria del plan gratis se usó |

### 5.3 Métricas propias de un bot con IA 🧪

| Métrica | Qué avisa |
|---|---|
| **Tokens por día / costo estimado** | Gasto o agotamiento de cuota |
| **Tasa de "no sé"** (respuestas que dicen que no tienen el dato) | Catálogo incompleto o búsqueda rota (Clase 25) |
| **Tasa de derivación a persona** | Casos difíciles o ataques; un salto súbito merece mirar |
| **Resultado semanal del conjunto dorado** (Clase 28) | Regresión o deriva del modelo ✅ (caso Anthropic 2025) |
| **Tiempo de espera de la cola de revisión humana** (Clase 29) | La revisión humana se vuelve cuello de botella |
| **Tasa de pedidos rechazados por el validador** (Clase 23) | El modelo produce salidas inválidas |

🎓 **Promedio vs "cola".** Un promedio de 2 segundos puede esconder que 1 de cada 100 respuestas tarda 20 segundos ✅. Mide también el tramo lento (por ejemplo, el percentil 99) cuando puedas.

**Qué dudar:** un panel con 40 gráficos que nadie mira. Las señales sin dueño se quitan ✅ (recomendación de ingeniería de confiabilidad).

---

## 6. Alertas

### 6.1 Qué es una alerta buena

Una **alerta** es un aviso a una persona. Cada aviso cuesta atención. Si avisan demasiado, la gente los ignora y se pierde el aviso real ✅.

**Preguntas antes de crear una alerta** (adaptadas de la guía de confiabilidad de Google ✅):
1. ¿Detecta algo **urgente, accionable y que ya afecta o va a afectar** a clientes?
2. ¿Habrá veces que pueda **ignorarla** sin riesgo? Si sí, no es alerta: es un registro.
3. ¿Indica **seguro** que hay clientes afectados?
4. ¿Sabe la persona **qué hacer** al recibirla (hay runbook)?

**Síntoma, no causa:** alertar por lo que **ve el cliente** (respuestas fallan, tardan) y no por "el uso de CPU está alto" ✅.

### 6.2 Alertas para la panadería 🧪

| Alerta | Condición | Severidad | A quién | Qué hace |
|---|---|---|---|---|
| Proveedor caído | Más del 20 % de peticiones con error durante 5 min | **Alta** | Encargado de turno | Runbook de caída (sección 7) |
| Cuota por agotarse | 80 % de la cuota diaria usada antes de las 15:00 | Media | Encargado | Reducir tráfico o activar modo degradado |
| Respuestas lentas | 1 de cada 10 tarda más de 15 s por 10 min | Media | Encargado | Revisar el estado del proveedor |
| Salto de derivaciones | El doble de lo normal en una hora | Baja | Responsable de datos | Revisar si hay ataque o error |
| Conjunto dorado falla | Un caso de gravedad Alta falla en la corrida semanal | **Alta** | Responsable del bot | No cambiar nada; investigar |

**Fatiga de alertas:** si una alerta suena 10 veces por semana y nadie hace nada, se **cambia o se elimina**.

---

## 7. La caída de un proveedor

### 7.1 Formas de caída (no solo "se cae")

| Forma | Cómo se ve | Ejemplo 🧪 |
|---|---|---|
| **Caída total** | Todo da error 5xx o no conecta | El proveedor no responde |
| **Lentitud** | Responde, pero tarda mucho | 20 segundos por respuesta |
| **Límite de uso** | Error 429 ("demasiadas peticiones") o cuota diaria agotada | Se acabó el plan gratis del día |
| **Degradación silenciosa** | Todo "funciona" pero la calidad baja ✅ | Caso Anthropic 2025 (Clase 28) |
| **Cambio del modelo o del plan** | Algo que andaba deja de andar | Quitan un modelo del plan gratis ⚠️ |
| **Cuenta suspendida o clave revocada** | Error de autenticación | Se filtró una clave |
| **Caída de un proveedor "más abajo"** | Todo lo que depende de él falla | Caso AWS 2025 ✅ |

### 7.2 Qué debe hacer el bot cuando el proveedor falla

| Medida | Qué es | Detalle |
|---|---|---|
| **Tiempo máximo** | No esperar para siempre | 20 s 🧪, y luego dar por fallida la petición |
| **Reintento limitado con espera creciente** | Volver a intentar pocas veces, esperando más cada vez | 2 reintentos; esperar 1 s, luego 3 s 🧪 |
| **Disyuntor** | Tras varios fallos seguidos, **dejar de insistir** un rato y pasar a otro modo | Como el fusible de la casa |
| **Modo degradado** | Un servicio reducido pero honesto | "Menú, precios y horario fijos + contacto humano". Sin IA |
| **Mensaje fijo y honesto** | Un texto escrito de antemano, sin pedirle al modelo | "Nuestro asistente no está disponible. Puedes ver el menú aquí o escribirnos a `hola@laespigadorada.example`" |
| **Alternativa** | Otro proveedor o un modelo local pequeño | ⚠️ Probar antes (Clase 28), porque es otro modelo con otro comportamiento |
| **Cola o aviso de pedido** | Guardar la intención del pedido para que una persona lo atienda | Una persona llama al cliente |

**Analogía.** Se va la luz en la panadería: no cierras. Sacas la vela, atiendes por la ventana y anotas los pedidos en un cuaderno. No inventas precios.

### 7.3 Cuidados que se olvidan

1. **Reintentar sin límite empeora todo.** Si el servicio está sobrecargado, tus reintentos lo sobrecargan más. Y si usas un plan gratis con cuota diaria, **los reintentos pueden agotarla**. Un usuario del foro del proveedor de Gemini reportó que errores 503 parecían consumir la cuota diaria del plan gratis ⚠️ (informe de un usuario, no confirmado por la empresa).
2. **No duplicar pedidos.** Si el bot reintenta "crear pedido" y la primera ya se creó, quedan dos. El pedido debe llevar un identificador único para que repetirlo no cree otro (idempotencia).
3. **El modo degradado no debe inventar.** No pedirle al mismo modelo que "improvise" sin conexión. Es un texto fijo.
4. **Una alternativa probada, no supuesta.** Un modelo de respaldo con otro estilo puede romper reglas (Clase 28: corre el conjunto dorado).
5. **No guardar datos personales en el mensaje de error.** (Clase 29).
6. **Un modelo local gratis** (por ejemplo con Ollama, que corre en tu computadora ✅) sirve como respaldo de práctica, pero necesita hardware suficiente, es más lento y menos capaz, y **no es "sin riesgo"**: sigue necesitando pruebas ⚠️.

### 7.4 El plan de recuperación (runbook)

Un **runbook** es una lista de pasos que cualquiera del equipo puede seguir a las 3 de la mañana sin pensar mucho.

```text
RUNBOOK · Caída del proveedor del modelo (La Espiga Dorada)

1. DETECTAR: alerta "Proveedor caído" o aviso de un cliente. Hora de inicio: ____
2. CONFIRMAR: ¿falla el proveedor o nuestro sistema? Revisar página de estado del proveedor ⚠️ (una fuente externa) y probar una petición manual.
3. DECIDIR: ¿más de 5 minutos con errores? → pasar a MODO DEGRADADO (cambiar MODO_RESPALDO=degradado).
4. COMUNICAR: mensaje fijo en la página y aviso al personal de caja: "el asistente no está; atender por teléfono".
5. PROTEGER: no reintentar sin límite; revisar tope de cuota; pausar tareas automáticas.
6. REGISTRAR: abrir el incidente INC-___ con hora, síntoma y primeras acciones.
7. RECUPERAR: cuando el proveedor responda bien durante 10 min, pasar a MODO NORMAL y correr 3 casos del conjunto dorado (G-01, G-07, G-08).
8. CIERRE: avisar al personal. Revisar si se perdieron pedidos (¿cola?). Escribir el informe del incidente en 48 h.
```

**Ideas de planificación (en palabras simples):**
- **¿Cuánto tiempo aguanto sin el servicio?** (tiempo objetivo de recuperación). Para la panadería, 1 hora sin bot es tolerable; 1 día no.
- **¿Cuántos datos puedo perder?** (punto objetivo de recuperación). Los pedidos no deben perderse: se guardan fuera del proveedor del modelo.
- **Respaldos:** una copia de los pedidos y del catálogo, y **comprobar** que se puede restaurar. Un respaldo que nunca se restauró es una suposición.

### 7.5 El informe del incidente sin culpables

Después de un incidente se escribe un **informe sin buscar culpables** (blameless). Se pregunta "¿por qué el sistema permitió que esto pasara?" y no "¿quién se equivocó?".

| Sección | Qué lleva |
|---|---|
| Resumen | Qué pasó, en tres líneas |
| Impacto | A cuántos clientes y por cuánto tiempo |
| Línea de tiempo | Hora por hora: qué se vio, qué se hizo |
| Causa | La causa inmediata y las **causas de fondo** |
| Qué salió bien / mal | Para no perder lo que funcionó |
| Acciones | Cada una con responsable y fecha |
| Qué detectamos tarde | Falta de alerta, falta de prueba |

---

## 8. Casos reales (resumen para la clase; detalle en `lecturas-y-casos.md`)

| Caso | Qué pasó | Lección para el bot |
|---|---|---|
| **AWS, 19–20 de octubre de 2025** ✅ | Un fallo en la automatización de DNS dejó vacío el registro del servicio DynamoDB en la región us-east-1. Los servicios que dependían de él fallaron en cadena. El evento duró de las 11:48 p. m. del 19 a las 2:20 p. m. del 20 (hora del Pacífico) | Tu sistema depende de proveedores que dependen de otros. Lo que ya corría siguió corriendo; **lo nuevo no pudo arrancar** |
| **Cloudflare, 18 de noviembre de 2025** ✅ | Un cambio de permisos en una base de datos duplicó un archivo de configuración; superó un límite del software y falló el tráfico. Al principio se sospechó un ataque | Un cambio de configuración, no un ataque, causó la caída. Primero revisa **qué cambió** |
| **OpenAI, 11 de diciembre de 2024** ✅ | Un nuevo servicio de telemetría sobrecargó el control de Kubernetes. ChatGPT, la API y Sora cayeron alrededor de tres horas; el acceso para arreglarlo también estaba afectado | Los proveedores de IA también se caen. Prepara el modo degradado |
| **Anthropic, agosto–septiembre de 2025** ✅ | Tres errores de infraestructura degradaron la calidad de respuestas sin caer el servicio | La calidad puede bajar sin que haya error: **corre tus pruebas de forma periódica** (Clase 28) |

**Mensaje común:** casi ninguna caída grande fue un ataque; casi todas fueron **cambios internos y cadenas de dependencias**. Y las empresas grandes también las sufren.

---

## 9. Dónde publicar gratis (a 2026-11-18)

**Advertencia:** los planes gratis cambian. Todo lo de esta sección se vuelve a revisar en la página oficial la semana de la clase ⚠️.

### 9.1 La pregunta que decide: ¿tu bot usa una clave?

| Tipo de proyecto | Necesita | Opciones típicas |
|---|---|---|
| **Página estática** (tarjeta de la panadería, Clase 1; documentación) | Solo archivos | GitHub Pages, Cloudflare Pages, Render (sitio estático) |
| **Bot que llama a un modelo con clave** | Un **servidor** donde la clave quede como secreto | Streamlit Community Cloud, Render (servicio web gratis), Cloudflare Workers ⚠️ |
| **Bot local** (modelo en tu computadora) | Tu computadora encendida | Ollama u otra herramienta local ⚠️ |

### 9.2 Opciones y límites verificados en la documentación oficial

| Opción | Qué ofrece gratis | Límites importantes | Para el bot |
|---|---|---|---|
| **GitHub Pages** ✅ | Sitios estáticos de repositorios **públicos** con el plan gratuito | Sitio de hasta 1 GB; límite blando de 100 GB de transferencia al mes y 10 compilaciones por hora; **no se permite** para negocios en línea, comercio o software como servicio; no enviar contraseñas ni tarjetas | Tarjeta o documentación. **No** sirve para esconder una clave |
| **Cloudflare Pages** ✅ | Sitios estáticos con construcción desde Git | 500 compilaciones al mes; 20.000 archivos por sitio; 25 MiB por archivo; 100 proyectos por cuenta | Igual que arriba. Las funciones tienen otras reglas ⚠️ |
| **Render** ✅ | Sitio estático y servicio web gratis | El servicio web gratis **se duerme tras 15 min sin tráfico** y tarda cerca de un minuto en despertar; 750 horas gratis al mes; **el disco se borra** al reiniciar o reconstruir; la base Postgres gratis **expira a los 30 días**; Render dice que no se usen para producción | Sirve para una **demo** con variables secretas. La primera respuesta tarda |
| **Streamlit Community Cloud** ✅ | Publica apps de Streamlit desde GitHub (repos públicos o privados) | Guarda secretos en la configuración de la app; pensado para demos | Demo con clave guardada como secreto. Requiere una app escrita en Streamlit (hecha con apoyo del asistente) |
| **Hugging Face Spaces** ✅ | **Solo los espacios estáticos son gratis para todos**; los de Gradio y Docker requieren un plan de pago para crearse (con una excepción de ZeroGPU para cuentas gratis) | En hardware gratis el espacio "se duerme" si no se usa; hardware básico 2 vCPU y 16 GB | **Cambio importante**: ya no es la opción gratis universal para apps con servidor ⚠️ (verificar) |
| **Vercel (plan Hobby)** ⚠️ | Hosting con funciones | Es para uso **no comercial** ⚠️ (fuente secundaria) | Comprobar términos en la página oficial |
| **Cloudflare Workers** ⚠️ | Funciones en el borde de la red | Una guía secundaria menciona 100.000 peticiones diarias gratis ⚠️ | Opción técnica; comprobar en la documentación oficial |
| **Tu computadora + modelo local** ⚠️ | Sin costos de uso | Depende de tu hardware y de que esté encendida; más lento | Respaldo y práctica |

**Cómo elegir (guía para la clase):**
1. ¿Es solo una página? → GitHub Pages o Cloudflare Pages.
2. ¿Necesita clave del modelo? → servidor con secretos: Streamlit Community Cloud o Render (demo).
3. ¿Hay datos de personas? → solo ficticios mientras sea demo público (Clase 29).
4. ¿Algún cliente real depende de esto? → **un plan gratis no es producción** (Render lo dice ✅; GitHub prohíbe usos comerciales ✅). Eso se retoma en la Clase 31.

🎓 **Costo oculto de lo gratis:** se duerme, borra el disco, tiene tope de horas, puede cambiar sin avisarte. Para un bot de panadería real, el costo no está en el servidor sino en **qué pasa cuando el plan gratis cambia** (se ve en la Clase 31).

🎓 **Aviso sobre aplicaciones que usan clave en el navegador:** si ves un tutorial que pone la clave de un modelo en una página HTML y la "publica en Pages", el tutorial está mal: la clave queda a la vista.

---

## 10. Cuándo esto NO sirve (o es excesivo)

| Situación | Por qué | Qué hacer |
|---|---|---|
| Una demo del curso con datos ficticios | No hace falta alerta por turnos | Basta con guía, runbook y registro simple |
| Alertas sin responsable | Nadie actúa | Cada alerta, un dueño y un runbook |
| Guía "completa" que nadie probó | Falla al usarla | Prueba del compañero |
| Respaldo "por si acaso" sin probar | Puede no funcionar | Simulacro (como el de hoy) |
| Pedir al modelo que se "autocure" | No hay garantía | Reglas fijas y personas |

---

## 11. Mitos y malentendidos

| Mito | Realidad |
|---|---|
| "Si funciona en mi computadora, está listo" | Falta guía, vigilancia y plan de falla |
| "Los proveedores grandes no se caen" | Se cayeron AWS (2025), Cloudflare (2025) y OpenAI (2024) ✅ |
| "Reintentar siempre arregla" | Sin límite, empeora y puede agotar la cuota ⚠️ |
| "El plan gratis sirve para producción" | Render y GitHub lo desaconsejan o lo prohíben para ciertos usos ✅ |
| "Si no hay error, está bien" | La calidad puede degradarse sin errores ✅ |
| "Guardar todo en los logs es más seguro" | Más datos guardados = más riesgo (Clase 29) |
| "Una alerta por cada cosa rara" | Genera ruido y se ignoran las reales ✅ |
| "La clave en una página web es inofensiva" | Cualquiera puede leerla |

---

## 12. El Ing. de IA en esta clase

El ingeniero de IA entrega algo que **otra persona puede operar** y que **dice la verdad cuando falla**:

- Escribe una guía y la prueba con alguien más.
- Separa entornos y protege claves.
- Mide pocas señales, útiles, con dueño.
- Diseña el modo degradado **antes** del incidente y lo ensaya.
- Escribe informes sin culpables y convierte cada falla en una mejora (y en un caso de prueba nuevo).

---


