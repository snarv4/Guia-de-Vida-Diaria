# Guía de Vida Diaria

## 1. Encabezado e Identidad

**Nombre del proyecto:** Guía de Vida Diaria


**Integrantes:**
- Maximiliano Espin
- Mateo Lojan
- Emilio Ruiz
- Sebastian Narvaez

**Fecha:** 01/12/2026

---

## 2. Objetivo

Guía de Vida Diaria es una aplicación web diseñada para centralizar la organización personal, el desarrollo de hábitos y el crecimiento personal en una única plataforma. El problema principal que busca resolver es la dispersión de información que muchas personas experimentan al utilizar múltiples herramientas para gestionar tareas, notas, objetivos, hábitos, reflexiones y planificación diaria. La solución permitirá que el usuario capture rápidamente pensamientos, pendientes e ideas mediante una bandeja de entrada con un formulario rápido minimalista que facilite la clasificación inmediata por tipo, prioridad y área de vida.

El sistema estará orientado a proporcionar una experiencia integral de gestión de vida personal, ayudando a los usuarios a organizar sus responsabilidades, realizar seguimiento de hábitos saludables, registrar frases e ideas importantes, mantener una planificación diaria basada en niveles de energía y realizar revisiones periódicas sobre su progreso. Además, incorporará mecanismos de gamificación mediante un sistema de experiencia (XP) para incentivar la constancia y el cumplimiento de objetivos.

La plataforma incluirá paneles visuales con métricas relevantes, revisiones diarias y semanales guiadas por plantillas estructuradas, organización por áreas de vida, metas de largo plazo y un sistema de crecimiento personal que permita registrar aprendizajes, habilidades desarrolladas y avances significativos. También contará con una funcionalidad de descarga mental mediante plantillas guiadas que permitan al usuario volcar y organizar sus pensamientos de forma ágil e intuitiva sin depender de procesamiento externo.

Como beneficio principal, los usuarios dispondrán de una herramienta unificada para tomar control de su tiempo, mantener claridad sobre sus prioridades, fortalecer hábitos positivos y construir un sistema sostenible de mejora continua adaptado a diferentes edades, contextos y niveles de energía.

---

## 3. Alcance

### El sistema sí hará
- Gestión de tareas personales.
- Planificación diaria por niveles de energía.
- Seguimiento de hábitos.
- Registro de notas y frases.
- Descarga mental mediante plantillas guiadas y organización manual ágil.
- Gamificación mediante XP.
- Metas de largo plazo.
- Revisión diaria y semanal guiada por plantillas con gráficos comparativos.
- Dashboard personal de productividad.
- Organización por áreas de vida.

### El sistema NO hará
- Gestión empresarial o corporativa avanzada.
- Contabilidad personal o financiera detallada.
- Redes sociales integradas.
- Terapia psicológica o asesoramiento profesional.
- Gestión de equipos de trabajo compleja.
- Automatizaciones externas avanzadas en la primera versión.
- Procesamiento mediante inteligencia artificial o modelos de lenguaje.

---

## 4. Usuarios / Stakeholders

### Usuario Principal
Personas que desean mejorar su organización personal, productividad y bienestar.

### Perfiles contemplados
- Estudiantes.
- Profesionales.
- Emprendedores.
- Personas jubiladas activas.
- Usuarios que desean desarrollar hábitos saludables.

### Consideraciones de accesibilidad
- Diseño adaptable para diferentes edades.
- Interfaz accesible para usuarios con diferentes niveles de experiencia tecnológica.
- Contrastes adecuados y tipografía legible.
- Navegación intuitiva.
- Diseño compatible con usuarios de energía baja, media o alta.

---

## 5. Requerimientos Funcionales (RF)

### Gestión general
- RF-01: Registrar usuarios mediante correo y contraseña.
- RF-02: Permitir inicio y cierre de sesión.
- RF-03: Recuperar contraseña.
- RF-04: Gestionar perfil de usuario.

### Captura y recopilación
- RF-05: Permitir capturar tareas, ideas, notas y frases desde una bandeja de entrada universal.
- RF-06: Mostrar un formulario rápido minimalista (modal o barra fija) con un campo de título y selectores rápidos de tipo (Tarea, Nota, Idea, Frase), prioridad, fecha y área de vida, con valores por defecto configurables por el usuario.
- RF-07: Permitir al usuario editar y personalizar las categorías, tipos y parámetros de clasificación disponibles en el formulario de captura.

### Descarga mental
- RF-08: Implementar funcionalidad de descarga mental mediante una plantilla guiada que presente secciones predefinidas en pantalla (Pendientes, Ideas, Frases/Notas) para que el usuario vuelque cada pensamiento directamente en su categoría.
- RF-09: Permitir al usuario editar, añadir o eliminar las secciones de la plantilla de descarga mental.
- RF-10: Permitir convertir elementos capturados en la descarga mental en tareas, hábitos, notas o frases con un clic.

### Gestión de tareas
- RF-11: Crear tareas manualmente.
- RF-12: Editar tareas existentes.
- RF-13: Eliminar tareas.
- RF-14: Asignar prioridad a tareas.
- RF-15: Asignar fechas límite.
- RF-16: Cambiar estado entre Pendiente, En curso, Completada y Pospuesta.
- RF-17: Asociar tareas a metas y áreas de vida.

### Agenda y planificación
- RF-18: Planificar actividades según energía alta, media o baja.
- RF-19: Mostrar agenda diaria.
- RF-20: Mostrar agenda semanal.
- RF-21: Reorganizar actividades mediante interacción visual (drag & drop).

### Hábitos
- RF-22: Crear hábitos personalizados.
- RF-23: Definir frecuencia de hábitos.
- RF-24: Configurar dificultad del hábito.
- RF-25: Registrar cumplimiento diario.
- RF-26: Calcular racha actual.
- RF-27: Calcular mejor racha.
- RF-28: Calcular porcentaje de cumplimiento.

### Frases y reflexiones
- RF-29: Registrar frases destacadas.
- RF-30: Asociar reflexiones personales.
- RF-31: Buscar frases por categoría.
- RF-32: Filtrar frases por fecha.

### Crecimiento personal
- RF-33: Registrar aprendizajes.
- RF-34: Registrar habilidades desarrolladas.
- RF-35: Registrar metas de largo plazo.
- RF-36: Vincular tareas con metas.

### Revisión diaria
- RF-37: Ejecutar cierre diario guiado.
- RF-38: Registrar productividad diaria.
- RF-39: Registrar nivel de energía.
- RF-40: Registrar estado de ánimo.
- RF-41: Registrar calidad de descanso.

### Revisión semanal
- RF-42: Generar revisión semanal guiada mediante una plantilla que muestre las estadísticas de la semana (tareas completadas, rachas de hábitos, promedios de energía, ánimo y descanso) y formule preguntas al usuario (¿Qué funcionó?, ¿Qué mejorar?, Foco de la próxima semana).
- RF-43: Mostrar gráfico comparativo semanal que visualice la evolución de productividad, energía, ánimo y descanso a lo largo de la semana.

### Gamificación
- RF-44: Otorgar experiencia por tareas completadas.
- RF-45: Otorgar experiencia por hábitos completados.
- RF-46: Mostrar progreso acumulado.

### Dashboard
- RF-47: Mostrar tareas pendientes.
- RF-48: Mostrar hábitos del día.
- RF-49: Mostrar agenda diaria.
- RF-50: Mostrar objetivo semanal.
- RF-51: Mostrar frase destacada.
- RF-52: Mostrar estadísticas de progreso.

### Notificaciones
- RF-53: Enviar recordatorios de tareas.
- RF-54: Enviar recordatorios de hábitos.
- RF-55: Enviar recordatorio de revisión nocturna.

---

## 6. Requerimientos No Funcionales (RNF)

- RNF-01: Aplicación web responsive con soporte sin scroll horizontal en viewports desde **360 px** (móvil) hasta **1920 px** (escritorio).
- RNF-02: Tiempo de respuesta **p95 menor a 2 segundos** en carga de vistas/dashboard y **menor a 500 ms** en acciones de guardado rápido (captura de tarea o registro de hábito).
- RNF-03: **100%** de la comunicación cliente-servidor mediante **HTTPS (TLS 1.2 o superior)** con redirección automática desde HTTP.
- RNF-04: Contraseñas almacenadas exclusivamente mediante hash seguro (**Argon2id** o **bcrypt** con factor de costo **>= 12**), nunca en texto plano.
- RNF-05: Compatibilidad verificada con las **últimas 2 versiones estables** de Google Chrome, Microsoft Edge, Mozilla Firefox y Safari.
- RNF-06: Interfaz accesible conforme a **WCAG 2.1 nivel AA**, garantizando relación de contraste mínima de **4.5:1** en texto normal y navegación completa por teclado.
- RNF-07: Arquitectura modular preparada para crecimiento futuro mediante API REST/JSON versionada (`/api/v1`) y cobertura de pruebas automatizadas **>= 70%** en módulos críticos.
- RNF-08: Base de datos respaldada automáticamente de forma **diaria**, con retención mínima de **30 días** y prueba de restauración al menos **1 vez al mes**.
- RNF-09: Diseño intuitivo y de bajo esfuerzo cognitivo: captura rápida de tarea o pensamiento en **<= 3 pasos** (o **<= 15 segundos**) y límites explícitos de caracteres (título **<= 120**, descripción/nota **<= 2000**).
- RNF-10: Disponibilidad objetivo **>= 99.0% mensual** (máximo ~7.2 horas de inactividad al mes), excluyendo ventanas de mantenimiento programado.

---

## 7. Casos de Uso

### CU-01 Crear tarea
**Actor:** Usuario

**Precondiciones:**
- Usuario autenticado con sesión activa.
- Catálogo de áreas de vida disponible en el sistema.

**Flujo principal:**
1. Accede al módulo de tareas o utiliza el formulario rápido de captura.
2. Ingresa título y selecciona tipo, prioridad, fecha y área de vida.
3. Guarda la tarea.
4. El sistema registra la tarea y confirma su creación.

**Flujos alternativos:**
- **FA-1 Campos vacíos o incompletos:** Si el usuario intenta guardar sin título o sin un campo obligatorio, el sistema bloquea el envío, resalta los campos faltantes con un mensaje específico (ej. *"El título es obligatorio"*) y conserva los datos ya ingresados.
- **FA-2 Datos inválidos:** Si la fecha tiene formato inválido o es anterior a la permitida, o si el título supera los 120 caracteres, el sistema rechaza el guardado, indica el formato/límite válido y mantiene el formulario editable sin perder información.
- **FA-3 Error de guardado o red:** Si falla la petición al servidor o ocurre un timeout, el sistema muestra un mensaje de error recuperable, conserva los datos en el formulario (o borrador local) y permite reintentar.

### CU-02 Registrar hábito
**Actor:** Usuario

**Precondiciones:**
- Usuario autenticado con sesión activa.
- Módulo de hábitos disponible.

**Flujo principal:**
1. Accede al módulo de hábitos.
2. Define nombre, frecuencia y dificultad.
3. Guarda la información.
4. El sistema registra el hábito.

**Flujos alternativos:**
- **FA-1 Campos vacíos o incompletos:** Si falta el nombre, la frecuencia o la dificultad, el sistema impide el registro, señala los campos requeridos y mantiene los valores capturados.
- **FA-2 Datos inválidos:** Si el nombre ya existe para el usuario, supera los 120 caracteres o se envía una dificultad/frecuencia fuera de catálogo, el sistema muestra el motivo de rechazo y permite corregir sin limpiar el formulario.
- **FA-3 Error de guardado o red:** Si ocurre un fallo de persistencia o conexión, el sistema notifica el error, conserva los datos ingresados y habilita el reintento.

### CU-03 Cierre diario
**Actor:** Usuario

**Precondiciones:**
- Usuario autenticado con sesión activa.
- Existencia de actividad registrada durante el día (o acceso habilitado al cierre del día en curso).

**Flujo principal:**
1. Accede al cierre diario.
2. Responde preguntas de evaluación.
3. Registra energía, ánimo y descanso.
4. El sistema genera resumen con las estadísticas del día.

**Flujos alternativos:**
- **FA-1 Sin actividad previa en el día:** Si no existen tareas ni hábitos registrados en el día, el sistema informa el estado vacío y permite igualmente completar la evaluación subjetiva (energía, ánimo, descanso) o cancelar.
- **FA-2 Campos vacíos o preguntas sin responder:** Si el usuario intenta finalizar omitiendo preguntas obligatorias o indicadores de energía/ánimo/descanso, el sistema marca los pendientes y no genera el cierre hasta completarlos.
- **FA-3 Datos inválidos:** Si algún indicador numérico (energía, ánimo, descanso) está fuera del rango permitido o una respuesta excede los 2000 caracteres, el sistema solicita corrección antes de guardar.
- **FA-4 Error de guardado o red:** Si falla el almacenamiento del cierre, el sistema muestra un mensaje de error, conserva las respuestas en borrador local y permite reintentar.

### CU-04 Descarga mental
**Actor:** Usuario

**Precondiciones:**
- Usuario autenticado con sesión activa.
- Plantilla guiada de descarga mental disponible.

**Flujo principal:**
1. Accede al módulo de descarga mental.
2. Visualiza la plantilla guiada con secciones predefinidas (Pendientes, Ideas, Frases/Notas).
3. Escribe cada pensamiento en la sección correspondiente.
4. Convierte los elementos capturados en tareas, hábitos, notas o frases con un clic.

**Flujos alternativos:**
- **FA-1 Personalización previa:** El usuario personaliza las secciones de la plantilla antes de comenzar a escribir.
- **FA-2 Bloque vacío o incompleto:** Si el usuario intenta convertir en tarea/hábito un bloque sin texto, el sistema deshabilita o rechaza la conversión e indica que debe ingresar contenido primero.
- **FA-3 Datos inválidos:** Si un pensamiento excede el límite de 2000 caracteres, el sistema muestra una alerta de longitud máxima antes de permitir la conversión o guardado.
- **FA-4 Error de guardado o conversión:** Si falla la creación de la tarea/hábito/nota por error de red o servidor, el sistema mantiene el texto original en la descarga mental sin perderlo y permite reintentar.

### CU-05 Revisión semanal
**Actor:** Usuario

**Precondiciones:**
- Usuario autenticado con sesión activa.
- Existencia de historial de actividad durante la semana.

**Flujo principal:**
1. Accede a la revisión semanal.
2. Visualiza las estadísticas consolidadas y el gráfico comparativo semanal.
3. Responde las preguntas guiadas (¿Qué funcionó?, ¿Qué mejorar?, Foco de la próxima semana).
4. El sistema almacena la revisión.

**Flujos alternativos:**
- **FA-1 Sin historial semanal:** Si no hay actividad registrada en la semana evaluada, el sistema muestra un estado vacío informativo en el área de gráficos y permite registrar igualmente las reflexiones semanales.
- **FA-2 Campos vacíos o incompletos:** Si el usuario intenta guardar la revisión sin responder las preguntas guiadas obligatorias, el sistema resalta las secciones faltantes y conserva lo ya escrito.
- **FA-3 Datos inválidos:** Si alguna respuesta excede el límite de 2000 caracteres, el sistema notifica el exceso y solicita ajustarla antes de guardar.
- **FA-4 Error de guardado o red:** Si ocurre un error al almacenar la revisión, el sistema muestra un aviso recuperable, preserva las respuestas en borrador local y permite reintentar.

---

## 8. Criterios de Aceptación

### CA-01 Registro de tarea
**Dado** que el usuario está autenticado
**Cuando** registra una tarea mediante el formulario rápido o el módulo de tareas
**Entonces** la tarea debe almacenarse correctamente con su tipo, prioridad, fecha y área de vida.

### CA-02 Registro de hábito
**Dado** que existe un hábito configurado
**Cuando** el usuario marca su cumplimiento
**Entonces** el sistema actualiza la racha y estadísticas.

### CA-03 Descarga mental
**Dado** que el usuario accede a la plantilla guiada de descarga mental
**Cuando** escribe sus pensamientos en las secciones correspondientes y los convierte en elementos del sistema
**Entonces** cada elemento se almacena correctamente en su categoría (tarea, nota, idea o frase).

### CA-04 Revisión semanal
**Dado** que existe historial semanal
**Cuando** el usuario inicia la revisión semanal
**Entonces** el sistema muestra las estadísticas consolidadas, el gráfico comparativo y las preguntas guiadas, y almacena las respuestas del usuario.

### CA-05 Notificaciones
**Dado** que existen recordatorios configurados
**Cuando** llega la hora programada
**Entonces** el sistema envía la notificación correspondiente.

### CA-06 Formulario rápido de captura
**Dado** que el usuario accede a la bandeja de entrada
**Cuando** utiliza el formulario rápido minimalista
**Entonces** puede clasificar el elemento seleccionando tipo, prioridad, fecha y área de vida mediante selectores rápidos con valores por defecto configurables.

---

## 9. Stack Tecnológico Sugerido

### Frontend
- Svelte 5

Justificación:
- Excelente rendimiento.
- Menor complejidad.
- Alta velocidad de carga.
- Ideal para aplicaciones modernas y reactivas.

### Backend
- Python + FastAPI

Justificación:
- Alto rendimiento.
- Documentación automática.
- Escalabilidad adecuada.

### Base de Datos

#### PostgreSQL
Motivos para su uso:
- Producción.
- Escalabilidad futura.
- Mejor rendimiento concurrente.
- Mayor robustez.