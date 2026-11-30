# Clase 30 · Glosario del profesor

Cada término: **qué es** (palabras simples) · **analogía** · 🎓 **trampa** (dónde se confunde).

| # | Término | Qué es | Analogía | 🎓 Trampa |
|---|---|---|---|---|
| 1 | Despliegue (deploy) | Poner el sistema donde otros lo pueden usar | Abrir el local | Publicar no es lo mismo que "ya está listo" |
| 2 | Guía de ejecución | Documento para que otra persona corra el proyecto | La receta que cualquiera sigue | Si el autor debe explicarla, falló |
| 3 | Prueba del compañero | Otra persona sigue la guía desde cero sin ayuda | Que otro panadero haga tu receta | Se prueba con alguien que no participó |
| 4 | Entorno | Lugar donde corre el sistema con su propia configuración | Cocina de pruebas y mostrador real | Mezclarlos es la causa de muchos incidentes |
| 5 | Desarrollo / pruebas / producción | Entorno de construcción, de ensayo y de uso real | Ensayo, ensayo general, función | "Producción" no es "mi computadora" |
| 6 | Variable de entorno | Valor de configuración fuera del código | La tarjeta con la clave del local, no pegada en la puerta | Si está en el prompt, ya no es variable de entorno |
| 7 | `.env` y `.env.example` | `.env`: valores reales (no se sube). `.env.example`: lista con valores falsos (sí se sube) | Llave real vs foto de la llave | Subir `.env` al repositorio es la filtración más común |
| 8 | Secreto | Dato que da acceso (clave, contraseña) | La llave de la caja fuerte | Una clave en un repositorio público se da por perdida |
| 9 | Rotar una clave | Cambiarla por una nueva y revocar la vieja | Cambiar la cerradura | Borrar el archivo no la quita del historial de Git |
| 10 | Registro de funcionamiento (log) | Diario de lo que hace el sistema | El cuaderno del encargado | No es el registro de auditoría |
| 11 | Nivel de registro | Cuánto detalle (INFO, ADVERTENCIA, ERROR, CRÍTICO) | Subir o bajar el volumen | Más detalle = más datos personales en riesgo |
| 12 | Identificador de conversación | Código para seguir un caso sin ver el texto | Número de ticket | Debe ser inventado, no la cédula |
| 13 | Métrica | Número que se mide con el tiempo | El termómetro del horno | Muchas métricas sin dueño estorban |
| 14 | Latencia | Tiempo que tarda una respuesta | Espera en la fila | Un error rápido y uno lento son distintos ✅ |
| 15 | Tráfico | Cuánta demanda recibe el sistema | Gente que entra al local | Mucho tráfico no es mala señal por sí solo |
| 16 | Tasa de errores | Fracción de peticiones que fallan | Panes quemados por cada 100 | Una respuesta "200 OK" con contenido equivocado también es error ✅ |
| 17 | Saturación | Qué tan lleno está un recurso (cuota, memoria) | La fila llega a la puerta | En plan gratis: cuánta cuota diaria usaste |
| 18 | Observabilidad | Capacidad de entender por qué el sistema hace lo que hace, mirando sus registros y métricas | El panel de control del horno | No es "tener muchos gráficos" |
| 19 | Alerta | Aviso a una persona cuando algo importante pasa | La alarma del horno | Una alerta ignorable es ruido ✅ |
| 20 | Fatiga de alertas | Ignorar avisos por exceso | El que grita "¡lobo!" | Se cura quitando alertas, no sumando |
| 21 | Modo degradado | Servicio reducido pero honesto cuando algo falla | Atender por la ventana cuando se va la luz | No es "seguir con el modelo improvisando" |
| 22 | Tiempo máximo (timeout) | Cuánto se espera antes de rendirse | "No espero más de 20 s" | Sin timeout, el bot puede quedarse colgado |
| 23 | Reintento con espera creciente | Reintentar pocas veces esperando más cada vez | Volver a llamar a los 1, 3 y 10 minutos | Reintentar sin límite empeora la caída |
| 24 | Disyuntor (circuit breaker) | Dejar de insistir tras varios fallos y pasar a otro modo | El fusible de la casa | Hay que decidir cuándo volver a probar |
| 25 | Idempotencia | Repetir una acción no produce un segundo efecto | Anotar el mismo pedido dos veces con el mismo número | Sin ella, un reintento duplica pedidos |
| 26 | Runbook | Guía de pasos para actuar ante un incidente | El plan de evacuación | Debe ser tan simple que sirva a las 3 a. m. |
| 27 | Incidente y postmortem sin culpables | Hecho que afecta el servicio y su informe, que busca causas de fondo | Informe de accidente de aviación | "Error humano" no es una causa de fondo |
| 28 | Simulacro (game day) | Practicar un incidente antes de que ocurra | Simulacro de incendio | Un plan nunca ensayado es una suposición |
