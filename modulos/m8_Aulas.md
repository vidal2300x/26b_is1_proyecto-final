
# MÓDULO 8: ASIGNACIÓN DE AULAS

> **Equipo 5**  
> Jorge Uriel Vidal Morales, Melany Joana Toledo Escamilla, Alan Daniel Salas Gutierrez y Samuel Riveroll Vargas

## Resumen

El **Módulo de Asignación de Aulas** gestiona la infraestructura escolar, sus capacidades y equipamiento, y las solicitudes y asignaciones de espacios para clases, exámenes y eventos. Permite consultar aulas y horarios, coordinar reservas, evitar empalmes y comprobar el aforo antes de confirmar el uso de un espacio.

## Objetivo y Alcance

### Objetivo

Administrar los espacios institucionales y coordinar su asignación para actividades académicas, verificando la disponibilidad y el aforo para evitar conflictos de horarios y sobrecupos.

### Alcance

Incluye el registro y mantenimiento de aulas, auditorios y otros espacios; sus capacidades y recursos; consultas de catálogo y ocupación; solicitudes; asignación y validación de reservas; y modificación o cancelación de asignaciones. Se integra conceptualmente con Inscripciones, Calendario de Exámenes y Alumnos. No administra las inscripciones ni la programación académica propia de los módulos externos.

## Requerimientos funcionales

1. **RF-01. Registro y administración de espacios:** Permitir al Administrador / Coordinador registrar, actualizar y dar de baja aulas, auditorios y espacios institucionales, con identificador, edificio, tipo, capacidad máxima y estado.
2. **RF-02. Administración de recursos e instalaciones:** Permitir registrar y actualizar recursos de cada espacio, como proyectores, computadoras, mobiliario y demás equipamiento.
3. **RF-03. Detección de conflictos de horarios:** Impedir la confirmación de asignaciones vigentes con intervalos de ocupación superpuestos para un mismo espacio e informar el conflicto.
4. **RF-04. Validación de aforo y capacidad:** Comprobar que el número previsto de asistentes no exceda la capacidad máxima del espacio y rechazar asignaciones con sobrecupo.
5. **RF-05. Consulta de aulas y recursos disponibles:** Permitir a usuarios autorizados consultar espacios, ubicación, capacidad, tipo, estado y recursos.
6. **RF-06. Consulta de horarios y asignaciones:** Permitir consultar bloques de ocupación y disponibilidad de los espacios por fecha y horario.
7. **RF-07. Solicitud de espacios académicos:** Permitir al Profesor y al Administrador / Coordinador solicitar espacios para clases, exámenes o eventos, indicando actividad, fecha, horas, asistentes y recursos requeridos.
8. **RF-08. Asignación y confirmación de espacios:** Permitir al Administrador / Coordinador seleccionar el espacio y confirmar su asignación solo después de validar disponibilidad y aforo.
9. **RF-09. Modificación y cancelación de asignaciones:** Permitir cambios sujetos a nuevas validaciones y cancelaciones que liberen el bloque de ocupación y conserven el registro histórico.

### Actores

| Actor | Descripción |
|---|---|
| Administrador / Coordinador | Personal autorizado para registrar infraestructura y equipamiento, coordinar solicitudes y asignar, modificar o cancelar reservas. |
| Profesor | Personal docente que consulta espacios y horarios y puede solicitar instalaciones para actividades académicas. |
| Alumno | Estudiante que consulta la ubicación, características y ocupación de los espacios según sus permisos. |

## Diagrama de casos de uso

El diagrama general presenta ocho casos de uso. **UC07 — Validar disponibilidad y aforo** es un proceso incluido por **UC06 — Asignar y coordinar espacios** y también debe ejecutarse al modificar una reserva cuando cambian las condiciones de ocupación.

![Casos de uso - Asignación de Aulas](resources/imgs/m8_asignacion_aulas/m8_Aulas_casos_uso.png)

**Código fuente UML:** [m8-aulas-casos-uso.uml](resources/uml/m8_asignacion_aulas/m8-aulas-casos-uso.uml)

### Descripción

- **UC01. Consultar aulas y recursos disponibles:** Alumno, Profesor y Administrador / Coordinador consultan el catálogo de espacios y sus recursos.
- **UC02. Consultar horarios y asignaciones de espacios:** Los usuarios autorizados revisan la ocupación de aulas y auditorios para un periodo o intervalo seleccionado.
- **UC03. Solicitar espacio para clases, exámenes o eventos:** El Profesor o Administrador / Coordinador registra datos de una solicitud; no equivale todavía a una reserva confirmada.
- **UC04. Registrar infraestructura (aulas y auditorios):** El Administrador / Coordinador da de alta espacios, comprueba datos y evita identificadores duplicados.
- **UC05. Gestionar capacidad y recursos disponibles:** El Administrador / Coordinador actualiza el aforo máximo y el equipamiento asociado a cada espacio.
- **UC06. Asignar y coordinar espacios:** El Administrador / Coordinador propone aula y horario; antes de confirmar ejecuta UC07.
- **UC07. Validar disponibilidad y aforo (`<<include>>`):** Verifica empalmes de horarios y que los asistentes previstos no superen el cupo permitido; no registra la asignación por sí mismo.
- **UC08. Modificar o cancelar asignación de espacio:** Cambia una reserva, revalidando cuando proceda, o la cancela y libera el espacio.

## Diagramas de Contexto (Nivel 0 y Nivel 1)

El nivel 0 muestra las dependencias con Alumnos, Inscripciones y Calendario de Exámenes. El nivel 1 identifica la interfaz web/móvil, los servicios de infraestructura, reservas, consultas y validación, así como la persistencia, caché, mensajería y notificaciones.

![Contexto niveles 0 y 1 - Asignación de Aulas](resources/imgs/m8_asignacion_aulas/m8_Aulas_contexto.png)

**Código fuente UML:** [m8-aulas-contexto.uml](resources/uml/m8_asignacion_aulas/m8-aulas-contexto.uml)

### Descripción

### Diagrama de Nivel 0 (Contexto)

- **Administrador / Coordinador:** Administra infraestructura, capacidad, recursos y asignaciones.
- **Módulo de Alumnos:** Consulta ubicación de aulas y datos de aforo para las operaciones académicas autorizadas.
- **Módulo de Inscripciones:** Solicita o consulta espacios para clases regulares; las inscripciones se administran en su propio módulo.
- **Módulo Calendario de Exámenes:** Solicita disponibilidad o reserva para evaluaciones y recibe confirmaciones o rechazos.

### Diagrama de Nivel 1 (Contenedores / Subsistemas)

- **Aplicación web/móvil:** Canal de consulta y gestión por los actores autorizados.
- **Servicio de Infraestructura (`infraSvc1`):** Mantiene el inventario de espacios, capacidad máxima y recursos.
- **Servicio de Asignación y Reservas (`reserSvc1`):** Gestiona solicitudes, confirmaciones, modificaciones y cancelaciones.
- **Servicio de Consulta (`consultaSvc1`):** Recupera el catálogo y horarios de ocupación.
- **Validador de Disponibilidad y Aforo (`validSvc1`):** Comprueba empalmes y cupo, conforme a RF-03, RF-04 y RNF-01.
- **Base de datos, caché de horarios y cola de eventos:** Componentes propuestos para persistencia, consulta y distribución de cambios; el diagrama describe una arquitectura conceptual, no una implementación verificada.

## Diagramas de componentes (uno por cada caso de uso)

### UC01. Consultar aulas y recursos disponibles

**Descripción:** Presenta la interfaz de consulta, el catálogo de espacios y la infraestructura donde se registran características y equipamiento.

![Diagrama de componentes UC01 - Consultar aulas y recursos disponibles](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dco-cu01.png)

**Código fuente UML:** [n1-m8-aulas-dco-cu01.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dco-cu01.uml)

### UC02. Consultar horarios y asignaciones de espacios

**Descripción:** Identifica los servicios que recuperan horarios y reservas vigentes y permiten consultar la ocupación por aula y fecha.

![Diagrama de componentes UC02 - Consultar horarios y asignaciones de espacios](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dco-cu02.png)

**Código fuente UML:** [n1-m8-aulas-dco-cu02.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dco-cu02.uml)

### UC03. Solicitar espacio para clases, exámenes o eventos

**Descripción:** Muestra los clientes y módulos solicitantes, el servicio de reservas y el registro de la solicitud, sin confirmar todavía el aula.

![Diagrama de componentes UC03 - Solicitar espacio para clases, exámenes o eventos](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dco-cu03.png)

**Código fuente UML:** [n1-m8-aulas-dco-cu03.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dco-cu03.uml)

### UC04. Registrar infraestructura (aulas y auditorios)

**Descripción:** Identifica la interfaz administrativa y el servicio que registra y modifica el catálogo institucional de espacios.

![Diagrama de componentes UC04 - Registrar infraestructura (aulas y auditorios)](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dco-cu04.png)

**Código fuente UML:** [n1-m8-aulas-dco-cu04.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dco-cu04.uml)

### UC05. Gestionar capacidad y recursos disponibles

**Descripción:** Representa el mantenimiento del aforo y del equipamiento de cada espacio mediante el servicio de infraestructura.

![Diagrama de componentes UC05 - Gestionar capacidad y recursos disponibles](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dco-cu05.png)

**Código fuente UML:** [n1-m8-aulas-dco-cu05.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dco-cu05.uml)

### UC06. Asignar y coordinar espacios

**Descripción:** Representa el servicio de reservas, el validador UC07, la persistencia y la emisión de notificaciones posteriores a una asignación.

![Diagrama de componentes UC06 - Asignar y coordinar espacios](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dco-cu06.png)

**Código fuente UML:** [n1-m8-aulas-dco-cu06.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dco-cu06.uml)

### UC07. Validar disponibilidad y aforo

**Descripción:** Identifica el validador de ocupación y aforo, sus consultas a infraestructura y su respuesta al servicio que solicita la validación.

![Diagrama de componentes UC07 - Validar disponibilidad y aforo](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dco-cu07.png)

**Código fuente UML:** [n1-m8-aulas-dco-cu07.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dco-cu07.uml)

### UC08. Modificar o cancelar asignación de espacio

**Descripción:** Representa la actualización o liberación de una reserva; las modificaciones requieren volver a consultar el validador.

![Diagrama de componentes UC08 - Modificar o cancelar asignación de espacio](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dco-cu08.png)

**Código fuente UML:** [n1-m8-aulas-dco-cu08.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dco-cu08.uml)

## Diagramas de secuencia (uno por caso de uso)

Los archivos de esta sección se enlazan **provisionalmente desde su ubicación real** en `docs/architecture/diagrams/` del repositorio oficial. La revisión de nombres y el diagrama específico de validación UC07 quedan pendientes para una actualización posterior. Los archivos UC01 a UC06 corresponden a los casos respectivos; el archivo existente denominado `UC07` representa actualmente la operación de **UC08 (modificar o cancelar)**.

### UC01. Consultar aulas y recursos disponibles

**Descripción:** El usuario consulta espacios y recursos; el sistema solicita el catálogo y muestra los resultados.

![Diagrama de secuencia - Consultar aulas y recursos disponibles](../docs/architecture/diagrams/m8_secuencia_aulas_UC01.png)

**Código fuente UML:** [m8_secuencia_aulas_UC01.uml](../docs/architecture/diagrams/m8_secuencia_aulas_UC01.uml)

### UC02. Consultar horarios y asignaciones de espacios

**Descripción:** El usuario filtra horarios; el sistema consulta las asignaciones programadas y devuelve la ocupación.

![Diagrama de secuencia - Consultar horarios y asignaciones de espacios](../docs/architecture/diagrams/m8_secuencia_aulas_UC02.png)

**Código fuente UML:** [m8_secuencia_aulas_UC02.uml](../docs/architecture/diagrams/m8_secuencia_aulas_UC02.uml)

### UC03. Solicitar espacio para clases, exámenes o eventos

**Descripción:** El profesor o coordinador envía una solicitud, se validan los campos y se registra o informa el error.

![Diagrama de secuencia - Solicitar espacio para clases, exámenes o eventos](../docs/architecture/diagrams/m8_secuencia_aulas_UC03.png)

**Código fuente UML:** [m8_secuencia_aulas_UC03.uml](../docs/architecture/diagrams/m8_secuencia_aulas_UC03.uml)

### UC04. Registrar infraestructura (aulas y auditorios)

**Descripción:** El coordinador registra un espacio; el sistema consulta duplicados, valida y confirma o rechaza el alta.

![Diagrama de secuencia - Registrar infraestructura (aulas y auditorios)](../docs/architecture/diagrams/m8_secuencia_aulas_UC04.png)

**Código fuente UML:** [m8_secuencia_aulas_UC04.uml](../docs/architecture/diagrams/m8_secuencia_aulas_UC04.uml)

### UC05. Gestionar capacidad y recursos disponibles

**Descripción:** El coordinador propone cambios de capacidad o recursos; el sistema valida los valores y actualiza el inventario.

![Diagrama de secuencia - Gestionar capacidad y recursos disponibles](../docs/architecture/diagrams/m8_secuencia_aulas_UC05.png)

**Código fuente UML:** [m8_secuencia_aulas_UC05.uml](../docs/architecture/diagrams/m8_secuencia_aulas_UC05.uml)

### UC06. Asignar y coordinar espacios

**Descripción:** El coordinador propone aula y horario; la asignación incluye validación de empalmes y aforo antes de guardarse.

![Diagrama de secuencia - Asignar y coordinar espacios](../docs/architecture/diagrams/m8_secuencia_aulas_UC06.png)

**Código fuente UML:** [m8_secuencia_aulas_UC06.uml](../docs/architecture/diagrams/m8_secuencia_aulas_UC06.uml)

### UC07. Validar disponibilidad y aforo — pendiente de integración de secuencia

El caso UC07 está descrito en los diagramas de casos de uso, componentes y actividades, y se invoca desde UC06. **Todavía no existe un archivo propio de secuencia UC07 con este contenido en las rutas verificadas del repositorio**: el archivo actualmente nombrado `m8_secuencia_aulas_UC07` describe UC08. Para este avance se conserva la evidencia disponible y no se inventa un enlace al archivo faltante.

### UC08. Modificar o cancelar asignación de espacio (archivo provisional UC07)

**Descripción:** El diagrama fuente todavía se llama UC07, pero su contenido corresponde a UC08: modificar o cancelar la asignación.

![Diagrama de secuencia - Modificar o cancelar asignación de espacio](../docs/architecture/diagrams/m8_secuencia_aulas_UC07.png)

**Código fuente UML:** [m8_secuencia_aulas_UC07.uml](../docs/architecture/diagrams/m8_secuencia_aulas_UC07.uml)

## Diagrama de estados

### Ciclo de vida de una asignación o reserva de aula

**Descripción:** Representa el proceso desde **Solicitada** y **ValidandoDisponibilidad** hasta **Asignada**, **Rechazada**, **Activa**, **Cancelada** o **Completada**. La modificación de una reserva asignada exige una nueva validación. La cancelación libera el bloque horario; el rechazo no produce una asignación confirmada.

![Diagrama de estados de la reserva de aula](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-des-asignacion.png)

**Código fuente UML:** [n1-m8-aulas-des-asignacion.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-des-asignacion.uml)

## Diagramas de actividades

Los diagramas describen el flujo principal y los escenarios alternativos de los **ocho casos de uso** del Módulo 8. Son representaciones de diseño de los procesos, no evidencia de un sistema implementado.

### UC01. Consultar aulas y recursos disponibles

**Descripción:** El usuario autorizado aplica filtros y consulta el catálogo, con salidas para resultados encontrados, ausencia de coincidencias o datos incorrectos.

![Diagrama de actividades UC01 - Consultar aulas y recursos disponibles](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dac-cu01.png)

**Código fuente UML:** [n1-m8-aulas-dac-cu01.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dac-cu01.uml)

### UC02. Consultar horarios y asignaciones de espacios

**Descripción:** El usuario selecciona fechas y espacios, el sistema revisa filtros y presenta los bloques disponibles y ocupados.

![Diagrama de actividades UC02 - Consultar horarios y asignaciones de espacios](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dac-cu02.png)

**Código fuente UML:** [n1-m8-aulas-dac-cu02.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dac-cu02.uml)

### UC03. Solicitar espacio para clases, exámenes o eventos

**Descripción:** El profesor o coordinador captura los datos de la solicitud; el sistema los valida y guarda la petición como Solicitada o informa el problema.

![Diagrama de actividades UC03 - Solicitar espacio para clases, exámenes o eventos](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dac-cu03.png)

**Código fuente UML:** [n1-m8-aulas-dac-cu03.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dac-cu03.uml)

### UC04. Registrar infraestructura (aulas y auditorios)

**Descripción:** El coordinador registra un recinto, el sistema valida capacidad e identificador y comprueba duplicados antes de almacenarlo.

![Diagrama de actividades UC04 - Registrar infraestructura (aulas y auditorios)](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dac-cu04.png)

**Código fuente UML:** [n1-m8-aulas-dac-cu04.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dac-cu04.uml)

### UC05. Gestionar capacidad y recursos disponibles

**Descripción:** El coordinador consulta un espacio y modifica aforo o recursos; los datos se validan antes de actualizar el inventario.

![Diagrama de actividades UC05 - Gestionar capacidad y recursos disponibles](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dac-cu05.png)

**Código fuente UML:** [n1-m8-aulas-dac-cu05.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dac-cu05.uml)

### UC06. Asignar y coordinar espacios

**Descripción:** El coordinador propone aula y horario; antes de confirmar la asignación el sistema invoca UC07 y verifica que el guardado se efectúe correctamente.

![Diagrama de actividades UC06 - Asignar y coordinar espacios](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dac-cu06.png)

**Código fuente UML:** [n1-m8-aulas-dac-cu06.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dac-cu06.uml)

### UC07. Validar disponibilidad y aforo

**Descripción:** Proceso interno que comprueba entradas válidas, ausencia de empalmes y aforo suficiente, devolviendo aprobación o motivo de rechazo.

![Diagrama de actividades UC07 - Validar disponibilidad y aforo](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dac-cu07.png)

**Código fuente UML:** [n1-m8-aulas-dac-cu07.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dac-cu07.uml)

### UC08. Modificar o cancelar asignación de espacio

**Descripción:** El coordinador modifica una reserva con nueva validación de disponibilidad o la cancela para liberar el espacio, según el estado permitido.

![Diagrama de actividades UC08 - Modificar o cancelar asignación de espacio](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dac-cu08.png)

**Código fuente UML:** [n1-m8-aulas-dac-cu08.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dac-cu08.uml)

## Diagrama de clases

### Descripción

El modelo incluye `Espacio`, `Recurso`, `RecursoEspacio` y `ReservaEspacio`; los servicios de infraestructura, consulta, reserva y validación; y referencias a usuarios y actividades académicas de otros módulos. El ciclo de `ReservaEspacio` coincide con el diagrama de estados: comienza como solicitud, se valida y puede convertirse en asignación, rechazarse, cancelarse o completarse. Mientras la solicitud no esté asignada, la referencia al espacio puede permanecer vacía. El modelo representa un diseño conceptual y debe contrastarse con el esquema de persistencia definitivo.

![Diagrama de clases de Asignación de Aulas](resources/imgs/m8_asignacion_aulas/n1-m8-aulas-dcl.png)

**Código fuente UML:** [n1-m8-aulas-dcl.uml](resources/uml/m8_asignacion_aulas/n1-m8-aulas-dcl.uml)

## Consideraciones de integración

- Las solicitudes originadas por Inscripciones y Calendario de Exámenes pueden requerir reservas para clases y evaluaciones; la administración de esos eventos permanece en el módulo solicitante.
- El módulo de Aulas administra la disponibilidad, el aforo y el identificador de reserva; los demás módulos consumen esa información sin duplicar su catálogo.
- Los identificadores de usuarios, grupos o actividades provenientes de otros módulos funcionan como referencias lógicas sujetas a validación.
- Cuando una modificación o cancelación cambia la ocupación, los consumidores y la caché de horarios deben recibir el nuevo estado.
- El resultado de la reserva debe registrarse de manera consistente con la petición externa; ante errores, se requiere conciliación o reintento controlado según el diseño acordado.
- Una reserva cancelada conserva su historial, pero deja de bloquear el horario para nuevas asignaciones.

## Modelo entidad-relación

### Descripción

El modelo entidad-relación separa los **datos propios** de Aulas (`ESPACIO`, `RECURSO`, asociaciones entre espacios y recursos, y solicitudes/reservas) de las **referencias externas** a usuarios y actividades académicas. Las asociaciones permiten registrar inventario, recursos requeridos y ocupación de espacios. El diagrama constituye una propuesta de diseño documental, no un esquema SQL ya implementado.

![Modelo entidad-relación del Módulo 8](resources/imgs/m8_asignacion_aulas/n2-m8-aulas-der.png)

**Código fuente UML:** [n2-m8-aulas-der.uml](resources/uml/m8_asignacion_aulas/n2-m8-aulas-der.uml)

### Cardinalidades y restricciones principales

| Relación | Cardinalidad lógica | Explicación |
|---|---|---|
| Espacio → inventario de recursos | 1 a 0..N | Un recinto puede contar con varios tipos de equipamiento; la relación registra cantidades. |
| Recurso → inventario por espacio | 1 a 0..N | Un recurso puede estar disponible en varios espacios. |
| Usuario externo → solicitudes | 1 a 0..N | Un usuario autorizado puede registrar múltiples solicitudes de espacio. |
| Solicitud/Reserva → Espacio | 0..1 espacio por solicitud antes de confirmar | Una solicitud puede estar sin espacio asignado; al confirmarse, debe referenciar uno. |
| Espacio → reservas | 1 a 0..N | Un aula puede tener varias reservas en fechas u horarios diferentes, sin empalmes vigentes. |
| Solicitud/Reserva → recursos requeridos | 1 a 0..N | Se pueden indicar distintos recursos y cantidades requeridas. |

La existencia de una relación no sustituye la validación de empalmes y capacidad: esas comprobaciones se realizan antes de confirmar o modificar una asignación.

## Datos, metadatos y reglas

### 1. Datos del módulo

El Módulo 8 mantiene el catálogo de espacios y su equipamiento, y los datos necesarios para solicitudes y asignaciones. Los expedientes de alumnos, datos académicos y las definiciones de evaluaciones no pertenecen a Aulas.

| Entidad o conjunto | Propósito | Responsable |
|---|---|---|
| `Espacio` | Identificador, edificio, tipo, aforo y estado de cada recinto | Módulo 8 |
| `Recurso` / `RecursoEspacio` | Equipamiento disponible por recinto y sus cantidades | Módulo 8 |
| `ReservaEspacio` | Solicitud, horario, asistentes, estado y espacio asignado, si procede | Módulo 8 |
| Referencia a `Usuario` | Solicitante y responsable de una petición | Autenticación / módulo de usuarios |
| Referencia a actividad o grupo | Clase, examen o evento para el que se requiere espacio | Módulo académico correspondiente |

### 2. Diccionario de datos y metadatos

Los campos siguientes son una **propuesta documental** basada en RF-01 a RF-09 y el diagrama de clases; los nombres exactos deben validarse con el diseño de base de datos.

#### 2.1. `Espacio`

| Campo | Tipo | ¿Obligatorio? | Origen / regla |
|---|---|---|---|
| `idEspacio` | UUID | Sí | Identificador propio único (PK) |
| `clave` o `identificador` | String | Sí | Identificador institucional no duplicado |
| `nombre` | String | Según catálogo | Denominación del aula o auditorio |
| `edificio` | String | Sí en espacios físicos | Ubicación institucional |
| `tipo` | TipoEspacio | Sí | Aula, auditorio u otro tipo previsto |
| `capacidadMaxima` | Integer | Sí | Mayor que cero para espacios asignables |
| `estado` | EstadoEspacio | Sí | Disponible, no disponible o inactivo, según reglas acordadas |

#### 2.2. `Recurso` y `RecursoEspacio`

| Campo | Tipo | ¿Obligatorio? | Origen / regla |
|---|---|---|---|
| `idRecurso` | UUID | Sí | Identificador de tipo de equipamiento (PK) |
| `nombre` | String | Sí | Nombre de equipo o instalación |
| `descripcion` | String | Opcional | Detalles del recurso |
| `idEspacio` | UUID | Sí en asociación | Referencia al espacio |
| `cantidadDisponible` | Integer | Sí en asociación | Entero no negativo |

#### 2.3. `ReservaEspacio`

| Campo | Tipo | ¿Obligatorio? | Origen / regla |
|---|---|---|---|
| `idReserva` | UUID | Sí | Identificador propio único (PK) |
| `idSolicitante` | UUID | Sí | Referencia al profesor, coordinador o servicio solicitante autorizado |
| `idResponsable` | UUID | Cuando exista asignación administrada | Identificador del responsable de asignar o modificar |
| `idActividad` | UUID | Según origen | Referencia a clase, examen o evento externo |
| `idEspacio` | UUID | No mientras esté solicitada o rechazada | Obligatorio al confirmar una asignación |
| `fecha` | Date | Sí para solicitud completa | Día de la actividad |
| `horaInicio` y `horaFin` | Time | Sí para solicitud completa | Inicio anterior al fin |
| `asistentesPrevistos` | Integer | Sí | Valor positivo y no mayor al aforo cuando se confirma |
| `estado` | EstadoReserva | Sí | Solicitada, ValidandoDisponibilidad, Rechazada, Asignada, Activa, Cancelada o Completada |

#### 2.4. Metadatos transversales

| Metadato | Significado | Aplicación |
|---|---|---|
| Identificador único | Clave estable que enlaza registros | Espacios, recursos y reservas |
| Estado | Situación del recurso o de la reserva | Consulta y reglas de transición |
| Procedencia | Módulo que originó la solicitud o el identificador externo | Trazabilidad e integración |
| Fecha y horario | Intervalo temporal solicitado | Búsqueda y comparación de ocupación |
| Permisos | Actor que puede ejecutar una operación | Administración y consultas autorizadas |
| Historial de cambios | Registro de altas, modificaciones y cancelaciones | Auditoría y conciliación de reservas |

### 3. Reglas de negocio

| ID | Regla | Casos |
|---|---|---|
| RN-01 | La clave de cada espacio debe ser única; el registro de infraestructura requiere datos válidos. | UC04 |
| RN-02 | Las capacidades máximas deben ser positivas; las cantidades de recursos no deben ser negativas. | UC04, UC05 |
| RN-03 | No se confirma una asignación para un espacio inactivo o no disponible. | UC06, UC07 |
| RN-04 | Las reservas vigentes no pueden empalmarse para el mismo recinto y el mismo intervalo. | UC06, UC07, UC08 |
| RN-05 | Los asistentes previstos no pueden superar la capacidad máxima de la instalación. | UC05, UC06, UC07, UC08 |
| RN-06 | Una solicitud puede registrarse antes de tener aula asignada; registrar una solicitud no implica confirmarla. | UC03, UC06 |
| RN-07 | Una asignación solo se confirma tras validación satisfactoria de disponibilidad y aforo. | UC06, UC07 |
| RN-08 | Las modificaciones relevantes de aula, fecha, horario o asistentes vuelven a ejecutar las comprobaciones de UC07. | UC08 |
| RN-09 | La cancelación conserva el registro e impide que continúe bloqueando el horario. | UC08 |
| RN-10 | Los recursos y características consultados deben corresponder al inventario institucional vigente. | UC01, UC05 |
| RN-11 | Las consultas de ocupación identifican correctamente intervalos disponibles y reservados. | UC02 |
| RN-12 | Las operaciones administrativas requieren autorización del Administrador / Coordinador. | UC04, UC05, UC06, UC08 |

### 4. Reglas de captura y permisos

| Actor | Operaciones permitidas | Restricción |
|---|---|---|
| Administrador / Coordinador | Consultar catálogo y horarios, registrar espacios, actualizar recursos, solicitar, asignar, modificar y cancelar | Debe contar con autorización administrativa |
| Profesor | Consultar espacios y horarios y registrar solicitudes | No confirma ni cancela asignaciones administradas por coordinación |
| Alumno | Consultar espacios y horarios autorizados | No registra infraestructura ni asignaciones |
| Módulos externos | Consultar disponibilidad o enviar solicitudes mediante integración autorizada | No modifican directamente el catálogo de Aulas |

## Relación con otros módulos

Los siguientes intercambios describen **interfaces de diseño**; no implican APIs implementadas.

| Módulo relacionado | Información intercambiada | Operación en Aulas | Casos |
|---|---|---|---|
| Autenticación / inicio de sesión | Identidad y rol del solicitante | Autorizar consultas y acciones administrativas | UC01–UC08 |
| Alumnos | Consulta del espacio asignado y aforo | Proporcionar ubicación y condiciones del aula | UC01, UC02, UC07 |
| Inscripciones | Solicitudes de espacios para clases; referencia a grupo y asistentes | Revisar aforo y gestionar reservas de clases | UC03, UC06, UC07, UC08 |
| Calendario de Exámenes | Requerimiento de aula para evaluaciones y referencia a reserva | Confirmar, cambiar o liberar aulas para exámenes | UC03, UC06, UC07, UC08 |
| Asignaturas / oferta académica | Referencias de grupos y actividades | Identificar el uso académico de los espacios sin duplicar la oferta | UC03, UC06 |
| Servicio de Notificaciones | Evento de cambio, confirmación o cancelación | Comunicar estado de reservas a consumidores autorizados | UC03, UC06, UC08 |

## Glosario y abreviaturas

| Término | Descripción |
|---|---|
| AUL-TEO | Aula teórica, recinto destinado a clases regulares. |
| AUD-CEN | Auditorio central, espacio de mayor capacidad para evaluaciones o eventos. |
| CAP-AUL | Capacidad máxima o aforo permitido de un espacio. |
| Aforo | Número máximo de asistentes autorizados para un espacio. |
| Empalme | Superposición de intervalos de ocupación del mismo recinto. |
| Solicitud de espacio | Petición de uso que todavía no equivale a una reserva confirmada. |
| Asignación / reserva | Confirmación de que un espacio estará ocupado durante un intervalo. |
| UML | Lenguaje Unificado de Modelado. |

## Requerimientos no funcionales

1. **RNF-01. Tiempo de respuesta en validaciones:** La comprobación de disponibilidad y aforo debe realizarse en menos de 5 segundos durante la programación de horarios y exámenes.
2. **RNF-02. Seguridad y permisos (propuesta):** Las altas, bajas, cambios y asignaciones se reservan a actores autorizados; las consultas respetan los permisos del usuario.
3. **RNF-03. Integridad y consistencia (propuesta):** Las confirmaciones y modificaciones de reserva no deben producir dobles asignaciones ni dejar ocupaciones contradictorias.
4. **RNF-04. Trazabilidad (propuesta):** El diseño deberá permitir identificar el actor y los cambios realizados en espacios y reservas.
5. **RNF-05. Sincronización de consultas (propuesta):** La información de ocupación utilizada en búsquedas y cachés debe reflejar los cambios confirmados y las cancelaciones.
6. **RNF-06. Usabilidad (propuesta):** Las consultas y validaciones deberán informar con claridad el espacio, fecha, horario y motivo de cualquier rechazo.
