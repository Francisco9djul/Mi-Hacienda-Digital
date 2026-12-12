# 03 — Alcance y Requisitos

> Equivalente a las Actividades 4a y 4b de la guía de la cátedra.

## Índice

1. [Descripción del proyecto](#1-descripción-del-proyecto)
2. [Descripción del producto](#2-descripción-del-producto)
3. [Objetivo](#3-objetivo)
4. [Documentación de lo relevado](#4-documentación-de-lo-relevado)
5. [Técnicas de elicitación](#5-técnicas-de-elicitación)
6. [Roles del sistema](#6-roles-del-sistema)
7. [Alcance](#7-alcance)
8. [Requisitos del sistema](#8-requisitos-del-sistema)
9. [EDT](#9-edt)

---

## 1. Descripción del proyecto

El proyecto consiste en analizar, diseñar, desarrollar e implementar **Mi Hacienda Digital**, una aplicación web para la gestión integral del rodeo bovino del establecimiento Los Álamos (Bs. As.), en el marco de la Práctica Supervisada de Ingeniería en Sistemas de Información de la UTN FRLP.

Hoy la administración del rodeo se hace en papel o en planillas dispersas. Eso dificulta conocer el historial de cada animal, cumplir el calendario sanitario, hacer el seguimiento reproductivo y calcular stock e índices. El proyecto busca digitalizar y centralizar esa información, con alertas automáticas y reportes que apoyen las decisiones del productor.

El trabajo se hará con un enfoque híbrido (PMI para la gestión, iterativo e incremental para el producto), con una carga estimada de 230 horas y validación continua con el productor.

## 2. Descripción del producto

**Mi Hacienda Digital** será una **aplicación web responsive** que se usa desde el navegador, sin instalación, **optimizada para computadora**: allí es donde el productor carga los datos al llegar a su casa. También podrá consultarse desde celular o tablet.

La interfaz se diseñará para un usuario **con poca experiencia tecnológica**: textos grandes, lenguaje de campo, pocos pasos para las tareas frecuentes y carga por jornada para pasar rápido lo anotado en la manga.

## 3. Objetivo

Desarrollar una aplicación web para la gestión integral del rodeo bovino del establecimiento Los Álamos, que permita llevar un registro centralizado y actualizado de los animales y optimizar el control sanitario, reproductivo y productivo, con alertas automáticas y reportes.

Los objetivos específicos (OE-01 a OE-06) están en la [propuesta](01-propuesta.md#7-objetivos-específicos-smart).

## 4. Documentación de lo relevado

Información obtenida hasta ahora (propuesta de PS, conversaciones del alumno con el productor y [entrevista](relevamiento/guia-entrevista-productor.md#respuestas-obtenidas), bloques A a F, preguntas 46 y 48 a 56):

- Los registros del rodeo se llevan en **papel o planillas dispersas**.
- El productor necesita el **registro individual** de cada animal (caravana, categoría, raza, etc.).
- Necesita controlar **vacunaciones y tratamientos** y recibir **alertas de vencimientos**.
- Necesita controlar **celos, servicios, preñeces y pariciones**.
- Quiere **reportes**: índices reproductivos, muertes y stock.
- Se requiere **gestión de usuarios con distintos roles**.
- El productor **carga los datos en la computadora** cuando llega a su casa.
- **No está acostumbrado al celular** y el suyo es un modelo viejo.
- En los últimos años el establecimiento hizo **solo cría**, con **90 a 103 vacas**, 4 toros y 80 a 90 terneros por año (entre unas 110 y 200 cabezas según la época), de raza **Aberdeen Angus**. El productor quiere que el sistema contemple también recría e invernada.
- El productor es también **veterinario**: él mismo valida sanidad y reproducción.
- No hay personal fijo: trabaja solo o con un **peón**. En la manga anota en **papel** él o el peón, y al llegar a su casa pasa los datos.
- El sistema lo usará **solo el productor**, que entra como Administrador. La **familia** podría consultarlo.
- Confirma que **olvidar una vacuna** y **detectar tarde una vaca vacía** son riesgos reales.
- **No usa ningún otro sistema** ni programa ganadero.
- Mueve la hacienda entre potreros muy seguido, pero **no le interesa saber en qué potrero está cada animal**.
- Los animales salen del campo por **venta**, **muerte** o **traslado a otro de sus campos**.
- Hace **servicio natural**.
- Usa una PC con **Windows y Chrome**, tiene **buena conexión** en su casa y tiene **impresora** (le podría interesar imprimir).
- Usa **solo la caravana de SENASA**. Los terneros **se caravanean al destete**, no al nacer ni en la yerra; muchas veces eso coincide con la venta. Algunos comprados en cabañas **ya vienen con caravana**, y un animal puede **perderla**: el productor lo reconoce por sus señas y, al recaravanearlo, le cambia la caravana sin perder su historia (aclaración del alumno, 2026-11-07; decisión del 2026-12-12).
- Desteta en **dos tandas entre febrero y mayo** (por ejemplo, 21/2 y 25/4), en general **al vender** los terneros, y **pesa en la venta**.
- Lo que más le cuesta encontrar hoy son las **fechas del plan sanitario** (vacunas y desparasitaciones). Dictó su [calendario de vacunación](relevamiento/plan-sanitario-establecimiento.md).
- Registra el **pelaje**; la **madre y el padre**, a veces sí y a veces no; la **causa de muerte**, si la conoce.
- Castra a los machos al mes de nacer y a veces deja alguno para toro.
- El rodeo **baja de febrero a mayo** por las ventas y **sube desde julio** con las pariciones. A veces compra vacas en marzo o abril.
- **Servicio de fines de agosto a principios de enero** (por ejemplo, del 27/8 al 11/1), con **4 toros juntos** con las vacas: no sabe qué toro sirvió a cada vaca. No usa inseminación artificial.
- Hace **tacto en marzo – abril** (lo hace él) y **no anota los meses de preñez**. Los celos los anota solo si los ve.
- Anota los partos a medida que los ve, los **partos asistidos** y los **terneros que mueren al nacer**.
- Quiere ver la **mortalidad** y el **% de terneros enfermos de diarrea y de neumonía**, con **sus causas**.
- La v1.0 es **solo web**. El **costo de operación tiene que ser cero**: todo con planes gratuitos.
- Para él **todos los módulos son importantes**.
- En la venta **pesa el lote entero** y saca el promedio. Anota **kilos, precio por kilo, total, comprador y fecha de cobro** (se cobra a 30 – 60 días).
- En el destete distingue a los terneros **por pelaje y sexo**, no por la madre.
- Las compras y ventas nuevas usan **caravana electrónica** de SENASA. Con el paso a la electrónica obligatoria, un mismo animal puede tener la caravana de número y el chip (el **binomio**), o recibir el chip años después de su caravana de número.
- Los animales trasladados a otro de sus campos **pueden volver**.
- Hace **raspaje a los toros** (enfermedades venéreas), que es **obligatorio**, y **sangrado** a vacas y toros (brucelosis), este último cada año o año por medio.
- Las vacunas las aplica él y **registra la marca, la serie y el vencimiento** del producto (la dosis no le interesa), para saber con qué vacunó si un ente regulador lo pide. El laboratorio puede cambiar de un frasco a otro de la misma vacuna, así que la marca va con cada serie y no con el producto. Los **tratamientos son individuales** y quiere que el sistema le **avise para revisar** al animal tratado. La vacunación es **masiva, por categoría**: no la carga animal por animal. Siempre respeta el **período de retiro** antes de vender. Quiere los avisos **2 meses, 1 mes y 1 semana antes** del vencimiento y el día que vence, tanto de las vacunas del plan como de los productos que tiene guardados (pedido del 2026-12-02; antes eran 30 días).
- Desparasita **todo el rodeo**: los **internos** de forma estratégica (1 o 2 veces al año, rotando drogas) y los **externos** con fechas bastante fijas (mosca en verano, 3 veces como mínimo; piojo, de mayo a agosto, 2 veces como mínimo; sarna cuando aparece).
- En la caravana, **AB123** es el código del establecimiento y **B081** el número del animal.
- A los terneros al pie los reconoce **por el pelaje o por señas**, pero al caravanearlos no sabe de qué madre es cada uno. Por eso el sistema no los registra uno por uno: suman a un contador de animales sin identificar (RN-034).
- **Anota el precio de compra** de los animales que compra.
- **Cuaderno de campo** (fotos analizadas el 2026-11-03): anota a diario partos con totales por pelaje y sexo, **mellizos**, castraciones en grupo, tratamientos, muertes, **ventas con desbaste, comisión y cobro en cuotas (30 y 60 días)**, compras de **vacas con su ternero al pie**, animales **apartados** para vender y la **alimentación** del rodeo (rollos, silo, parcelas de avena o maíz, con el stock de rollos). Excepcionalmente registra un servicio con un toro conocido y calcula la fecha probable de parto.
- Aftosa, carbunclo y brucelosis son **obligatorias** todos los años. La aftosa de junio a terneros es **estratégica**: solo si vende antes.

> ⚠️ **Supuesto — a validar con el productor.** Lo que sigue en este documento y no figura en esta lista es una propuesta del alumno basada en prácticas habituales de la ganadería bovina. Se valida con la [guía de entrevista](relevamiento/guia-entrevista-productor.md).

## 5. Técnicas de elicitación

| Técnica | Aplicación | Estado |
|---|---|---|
| Análisis documental | Lectura de la propuesta de PS y de los registros actuales del productor (papel) | Propuesta: hecho. Registros: hecho (fotos del cuaderno de campo, 2026-11-03) |
| Entrevista semiestructurada | Con el productor, según la [guía de entrevista](relevamiento/guia-entrevista-productor.md) | En curso: bloques A, C, E y F completos; B, D y H en parte; G pendiente |
| Observación directa | Presenciar una jornada de trabajo en la manga y la carga posterior de datos | Pendiente |
| Entrevista al veterinario | Validar sanidad y reproducción | No corresponde por separado: el productor es veterinario (se cubre con los bloques D y E) |
| Prototipado | Validar los [mockups](07-modelado/mockups.md) con el productor antes de desarrollar | Pendiente |

## 6. Roles del sistema

| Rol | Descripción |
|---|---|
| **Administrador** | El productor (que también es el veterinario del establecimiento). Acceso total: configura el establecimiento, gestiona usuarios, carga y anula registros, ve todos los reportes. |
| **Peón** | Para el peón que a veces ayuda en la manga. Carga eventos de rutina (jornadas, pesadas, pariciones). No puede dar de baja animales ni anular registros. |
| **Consulta** | Solo lectura (familia del productor; también contador o asesor). Ve fichas y reportes. |

El detalle está en la [matriz de roles y permisos](07-modelado/roles-y-permisos.md).

> ✅ **Validado en la entrevista.** Al inicio el sistema lo usa solo el productor, como Administrador. Los roles Peón y Consulta quedan disponibles para cuando los necesite. El rol Veterinario se quitó el 2026-11-06: no hay un veterinario aparte, porque el productor cubre esa tarea como Administrador.

## 7. Alcance

### 7.1 Alcance del proyecto

El proyecto incluye:

- Relevamiento y análisis de requisitos con el productor.
- Documentación de gestión: propuesta, plan, alcance, EDT, cronograma, presupuesto y riesgos.
- Modelado de la solución: historias de usuario, DER, diagrama de clases, mockups, plan de pruebas y roles.
- Elección y justificación de la plataforma tecnológica.
- Desarrollo del frontend, el backend y la base de datos.
- Pruebas unitarias, de integración y de aceptación con el productor.
- Despliegue en un servidor en la nube.
- Migración de los datos existentes, mediante importación desde planillas.
- Capacitación al productor y manual de usuario.
- Informes de avance y documentación final para la facultad.

**Alcance geográfico:** únicamente el establecimiento Los Álamos.

### 7.2 Alcance del producto

La versión 1.0 incluirá:

- **Registro de animales:** alta, modificación y baja con motivo; ficha individual con todo el historial; búsqueda y filtros; categorías; pesadas; genealogía (madre y padre).
- **Importación inicial:** carga masiva de animales desde una planilla Excel o CSV, para no cargar a mano el rodeo existente.
- **Carga por jornada:** registrar un mismo evento (vacuna, tacto, pesada, destete o venta) para muchos animales en una sola operación.
- **Sanidad:** vacunaciones, tratamientos y desparasitaciones; plan sanitario anual con ventanas de meses y condiciones por edad, sexo y preñez; control de períodos de retiro; alertas de vencimientos escalonadas; **productos guardados** con su serie y vencimiento; **casos de enfermedad** (diarrea, neumonía u otra) con su causa probable.
- **Reproducción:** temporada de servicio con los toros en grupo; tactos; pariciones con alta automática de la cría y registro de los terneros que nacen muertos; abortos y destetes; período de parición esperado; alertas reproductivas; celos (opcional).
- **Reportes:** tablero de inicio con resumen y alertas; stock por categoría; índices reproductivos; mortandad y bajas; **mortalidad y enfermedades de terneros**, con sus causas; cobertura sanitaria; filtros; exportación a PDF y Excel.
- **Usuarios:** inicio de sesión, recuperación de contraseña, roles y auditoría de operaciones críticas.
- **Configuración:** datos del establecimiento, catálogos y respaldo de datos.

### 7.3 Limitaciones y restricciones

- **Uso principal en PC:** las pantallas se diseñan primero para computadora. En celular serán usables, pero no se optimizan para carga intensiva en el campo.
- **Requiere conexión a internet:** la versión 1.0 no funciona sin conexión, tampoco en una notebook llevada al campo.
- **Conectividad rural:** el productor tiene buena conexión en su casa, pero el sistema igual debe ser liviano (ver RNF-009).
- **Usuario con poca experiencia tecnológica:** limita la complejidad de las pantallas y obliga a capacitar.
- **Un solo desarrollador y 230 horas:** el alcance debe ajustarse a esa capacidad. Las funcionalidades no esenciales pasan a la v2.0.
- **Costo de operación cero:** es un pedido del cliente, así que el sistema tiene que funcionar con planes gratuitos de hosting y base de datos, con sus limitaciones (por ejemplo, puede tardar en responder después de un rato sin uso).
- **Un solo establecimiento:** el sistema no es multi-empresa en la v1.0.

### 7.4 Supuestos

- El productor dispone de una **computadora con Windows y Chrome** y **buena conexión a internet** en su casa (validado en la entrevista).
- El productor y, si corresponde, el veterinario **participan** del relevamiento, las demos y las pruebas.
- Los **registros previos** están en papel y pueden pasarse a una planilla para importarlos. Con unas 100 vacas y sus terneros, la carga inicial también puede hacerse a mano en pocas horas. ⚠️
- Los animales están **identificados con la caravana oficial de SENASA**, salvo los terneros al pie, que la reciben al destete o en la venta (validado en la entrevista). Si un animal pierde la caravana, queda marcado como "Perdió la caravana" hasta que se le pone una nueva, y conserva su historia (RN-021).
- El sistema **registra uno por uno solo a los animales con caravana**. Los que no la tienen (terneros al pie y cualquier otro) son un **único número de animales sin identificar**, que el productor fija y corrige, y que la parición y las altas mueven solos (RN-034). La caravana se carga al dar de alta al animal (decisión del alumno, 2026-12-08). ⚠️
- El sistema se aloja en **planes gratuitos**: el cliente pidió costo de operación cero (validado en la entrevista).
- La operatoria del establecimiento **no cambia sustancialmente** durante el proyecto.

### 7.5 Exclusiones

No forman parte de la versión 1.0:

- **Aplicación móvil nativa** (Android o iOS).
- **Funcionamiento sin conexión (offline)** y sincronización: previstos como PWA en la v2.0. La v1.0 solo deja la base preparada (RNF-015).
- **Lectores RFID**, bastones electrónicos o balanzas electrónicas. El número de la caravana electrónica sí se puede cargar a mano.
- **Integración con SENASA / SIGSA** o generación de DT-e.
- **Gestión económica:** costos, compras de insumos y de productos veterinarios, facturación, liquidaciones o impuestos. Sí se registran los datos comerciales de cada venta de hacienda y su cobro (RF-041) y de cada compra de animales (RF-043).
- **Inseminación artificial y pajuelas:** el productor hace solo servicio natural. Solo se anota, al dar de alta un animal, si nació por servicio natural o por inseminación y, en este caso, el nombre del toro y del establecimiento, si se saben (RF-005); no hay registro de inseminaciones ni de pajuelas.
- **Qué toro sirvió a cada vaca:** no se conoce, porque los toros están juntos con las vacas.
- **Potreros:** catálogo de potreros, movimientos entre potreros y ubicación de cada animal. El productor mueve la hacienda muy seguido y no le interesa saber en qué potrero está cada animal.
- **Gestión agrícola o de pasturas:** siembra, cosecha y ventas de granos. Solo se registra la suplementación que recibe la hacienda y el stock de rollos y silo (RF-046).
- **Gestión de otras especies** (ovinos, equinos, porcinos).
- **Notificaciones** por email, SMS o WhatsApp: en la v1.0 las alertas se ven dentro del sistema.
- **Multi-establecimiento.**
- **Soporte y mantenimiento formal** después del cierre de la PS (se puede acordar aparte).

### 7.6 Módulos

| Módulo | Descripción |
|---|---|
| **M1 — Usuarios y seguridad** | Inicio y cierre de sesión. Recuperación de contraseña. ABM de usuarios. Asignación de roles. Control de acceso por rol. Auditoría de operaciones críticas. |
| **M2 — Animales** | Alta de animales con caravana, de a uno, modificación y baja con motivo. Contador de animales sin identificar. Reingreso de animales que vuelven de otro campo propio. Ficha con historial completo. Búsqueda y filtros. Cambio de categoría (manual y sugerido). Pesadas. Genealogía. Importación desde planilla. Animales apartados para vender o descartar. Selección de varios animales para cargar una jornada, incluida la venta con sus datos comerciales y su cobro. |
| **M3 — Sanidad** | Vacunaciones (individuales o por jornada). Tratamientos con período de retiro. Casos de enfermedad (diarrea, neumonía u otra) con causa probable y evolución. Análisis (raspaje de toros, sangrado) con resultado. Plan sanitario anual por categoría, con ventanas de meses, frecuencia y condiciones de edad, sexo y preñez. Alertas de próximas dosis, análisis positivos y fin de retiro. Historial sanitario. |
| **M4 — Reproducción** | Temporada de servicio (fechas de entrada y salida de los toros, vacas y toros del grupo) y servicio individual como excepción. Tacto (preñada o vacía) y período de parición esperado. Parición (también mellizos), que suma las crías vivas a los animales sin identificar, y registro de terneros muertos al nacer. Castración por jornada. Aborto. Destete. Alertas reproductivas. Celo (opcional). |
| **M5 — Reportes** | Tablero de inicio. Stock por categoría. Índices de preñez, parición, destete e intervalo entre partos. Conteo de partos por pelaje y sexo. Mortandad y bajas por causa. Mortalidad y enfermedades de terneros (diarrea, neumonía) con sus causas. Cobertura sanitaria. Filtros por período y categoría. Exportación a PDF y Excel. |
| **M6 — Configuración** | Datos del establecimiento (nombre, RENSPA). Catálogos: razas, categorías, productos sanitarios, toros y enfermedades. Respaldo y exportación completa de datos. |

## 8. Requisitos del sistema

### 8.1 Requisitos funcionales

| Código | Módulo | Descripción |
|---|---|---|
| RF-001 | M1 | El sistema deberá permitir que los usuarios registrados inicien y cierren sesión. |
| RF-002 | M1 | El sistema deberá permitir que los usuarios recuperen su contraseña. |
| RF-003 | M1 | El sistema deberá permitir al administrador crear, modificar, deshabilitar usuarios y asignarles un rol. |
| RF-004 | M1 | El sistema deberá registrar una auditoría de las operaciones críticas (bajas, anulaciones, cambios de usuarios). |
| RF-005 | M2 | El sistema deberá permitir dar de alta un animal con una o dos caravanas: el usuario elige qué caravana tiene (de número, electrónica o las dos) y carga cada una en su campo; en la de número escribe solo el número del animal, porque el código del establecimiento lo completa el sistema, salvo que el animal venga de otro campo; categoría (de la que salen el sexo y, en los machos, si está castrado; el sexo se elige solo en los terneros), edad (fecha de nacimiento, edad aproximada o por los dientes, RN-035), que tiene que coincidir con la categoría (RN-036), raza, pelaje, origen (del campo o comprado), madre (opcional, si se conoce) y cómo nació: **por servicio natural** (el valor por defecto; toro del campo, con el padre opcional si se sabe) o **por inseminación** (nombre del toro, establecimiento y una observación, todos opcionales). Cada animal del campo resta 1 a los animales sin identificar (RN-034). Son obligatorios la caravana (al menos una), la categoría, el sexo (en los terneros), el origen, la edad, la raza, el pelaje y cómo nació; son opcionales la madre, el padre, los datos de la inseminación y las observaciones. El animal empieza su historial con el alta. |
| RF-006 | M2 | El sistema deberá permitir modificar los datos de un animal, marcar que perdió la caravana y cambiarle la caravana cuando se lo recaravanea (RN-021). |
| RF-007 | M2 | El sistema deberá permitir registrar la baja de un animal indicando fecha y motivo (venta, muerte, traslado a otro campo propio, otro), con el peso si es una venta y la causa si es una muerte y se conoce, conservando su historial. |
| RF-008 | M2 | El sistema deberá permitir buscar y filtrar animales por caravana (de número o electrónica, entera o una parte), categoría, sexo, raza, pelaje y estado. El listado muestra el principio de las observaciones de cada animal, cortado si es largo, para reconocerlo por sus señas (por ejemplo, si perdió la caravana), y permite buscar por las señas: escribiendo cualquier parte del texto (por ejemplo, "blanca"), sin importar mayúsculas ni tildes, aparecen los animales cuya observación la contiene, con lo encontrado resaltado. La búsqueda y los filtros se resuelven en el servidor sobre **todos** los animales del establecimiento, no solo sobre la página visible: se combinan entre sí, el contador muestra el total de coincidencias y los resultados se paginan conservando la búsqueda y los filtros al cambiar de página. |
| RF-009 | M2 | El sistema deberá mostrar la ficha de cada animal con su historial completo: sanitario, reproductivo, pesadas y cambios de categoría. |
| RF-010 | M2 | El sistema deberá permitir cambiar la categoría de un animal y sugerir cambios según edad, sexo y eventos; son automáticos el paso de ternero a vaquillona o torito y de ternero capado a novillito a los 12 meses y de novillito a novillo y de torito a toro a los 24 (RN-036). |
| RF-011 | M2 | *Excluido de la v1.0.* Registrar movimientos de animales entre potreros. Al productor no le interesa saber en qué potrero está cada animal (entrevista, pregunta 20). Se conserva el código para no renumerar. |
| RF-012 | M2 | El sistema deberá permitir registrar pesadas de animales. |
| RF-013 | M2 | El sistema deberá permitir registrar, si se conocen, la madre y el padre (toro) de un animal, y corregir la madre cuando se anotó mal (RN-025). La madre se indica con su caravana de número o su chip, y el sistema verifica que exista un animal con esa caravana y que sea hembra (activa o dada de baja): si no existe o no es hembra, no deja guardar. |
| RF-014 | M2 | El sistema deberá permitir importar animales desde una planilla Excel o CSV, validando los datos e informando los errores por fila. La planilla tiene los mismos datos, obligatorios y reglas que el alta (RF-005): al menos una caravana (en la de número de un animal del campo alcanza con el número y se completa el código del establecimiento), sexo en los terneros (en las demás categorías no puede contradecirla), edad de una de las tres formas que coincida con la categoría (RN-035, RN-036), raza, pelaje, origen y cómo nació (vacío = servicio natural). El origen no mueve el contador de sin identificar. Las filas con error no se importan. |
| RF-015 | M2 | El sistema deberá permitir seleccionar varios animales (por filtro o lista de caravanas) para registrar un mismo evento en una jornada. Cada caravana de la lista puede ser la de número (con o sin el código del establecimiento) o el chip de la electrónica: el sistema reconoce cuál es y busca el animal (RN-013). En la venta solo se eligen animales con caravana (RN-018). |
| RF-016 | M3 | El sistema deberá permitir registrar vacunaciones de forma masiva, eligiendo una, varias o todas las categorías, con la fecha de la jornada, el producto y una o más series, cada una con su marca o laboratorio, número y vencimiento (por ejemplo, si se terminó un frasco y abrió otro de otra serie o de otro laboratorio). La vacuna cumple el plan sea del laboratorio que sea. Se podrán indicar los animales que no se vacunaron por una o varias caravanas o, si no se sabe cuáles fueron, por categoría con pelaje, observación y cantidad (RN-027). También se podrá indicar cuántos animales sin identificar se vacunaron (RN-023). No hay vacunas sueltas: a un animal que no pasó por la manga y se vacunó después se lo **suma a la jornada ya cargada** (desde su detalle o al resolver su aviso), con la fecha en que se le aplicó, el mismo producto y la serie de la jornada u otra (RN-027). |
| RF-017 | M3 | El sistema deberá permitir registrar tratamientos veterinarios individuales sobre un caso de enfermedad (RF-038, RN-030), al cargarlo o después, con producto, forma de aplicación, dosis, duración y período de retiro, y desparasitaciones de forma masiva por categoría (con los animales que faltaron por una o varias caravanas o, si no se sabe cuáles fueron, por categoría con pelaje, observación y cantidad, RN-027, y cuántos animales sin identificar se desparasitaron, RN-023), indicando contra qué parásito es (internos, mosca, piojo, sarna), el producto con una o más series, cada una con su marca, número y vencimiento (obligatorios, como en la vacunación) y mostrando la droga usada la vez anterior, para poder rotarlas. Como en la vacunación, no hay desparasitaciones sueltas: un animal que faltó se suma a la jornada ya cargada (RN-027). |
| RF-018 | M3 | El sistema deberá permitir definir un plan sanitario anual indicando, para cada producto y dosis, la ventana de meses de aplicación, una o más categorías, la frecuencia en años (1 o 2), la cantidad mínima de aplicaciones en la ventana (por ejemplo, 3 contra la mosca) y condiciones opcionales de edad, sexo y preñez. Los ítems pueden quedar inactivos (por ejemplo, la aftosa estratégica de junio). El sistema vendrá con el [plan de Los Álamos](relevamiento/plan-sanitario-establecimiento.md) precargado. |
| RF-019 | M3 | El sistema deberá generar alertas de próximas vacunaciones y refuerzos, vacunas atrasadas, productos guardados por vencer o vencidos (RN-010), animales que no se vacunaron o desparasitaron, identificados o no (RN-027), y fin de períodos de retiro. |
| RF-020 | M3 | El sistema deberá permitir consultar el historial sanitario por animal y por jornada, y buscar qué animales recibieron un producto, una marca o una serie determinada (la marca sale de la serie). |
| RF-021 | M4 | El sistema deberá permitir registrar celos de las hembras (opcional: el productor los anota solo si los ve). |
| RF-022 | M4 | El sistema deberá permitir registrar la temporada de servicio natural: fechas de entrada y salida de los toros, hembras que entraron en servicio y, opcionalmente, los toros del grupo. Como excepción, se podrá registrar un servicio individual de una hembra con un toro conocido y su fecha. |
| RF-023 | M4 | El sistema deberá permitir registrar el tacto con su resultado (preñada o vacía) y, opcionalmente, los meses de gestación, y mostrar el período de parición esperado (RN-008). |
| RF-024 | M4 | El sistema deberá permitir registrar pariciones como evento de la madre (fecha, tipo de parto, una o dos crías en caso de mellizos, y sexo, pelaje y estado de cada cría) y sumar cada cría viva a los animales sin identificar (RN-005, RN-034). |
| RF-025 | M4 | El sistema deberá permitir registrar abortos y pérdidas de preñez. |
| RF-026 | M4 | El sistema deberá permitir registrar destetes como una jornada con la fecha, la cantidad de terneros destetados y una observación, sin elegir animales ni registrar el destete en cada ficha (RN-018). |
| RF-027 | M4 | El sistema deberá generar alertas reproductivas: inicio de la temporada de parición, vacas preñadas que no parieron al terminar esa temporada, vacas vacías del último tacto y crías de la temporada en edad de destete que siguen sin identificar (según las fechas de los partos y el contador, RN-034). |
| RF-028 | M5 | El sistema deberá mostrar el stock actual por categoría, más una línea con los animales sin identificar (RN-034), y el stock a una fecha determinada. |
| RF-029 | M5 | El sistema deberá calcular los índices reproductivos de una temporada (% de preñez, % de parición, % de destete e intervalo entre partos) y mostrar el conteo de la parición: terneros nacidos por pelaje y sexo, vacas paridas, mellizos y vacas que faltan parir. |
| RF-030 | M5 | El sistema deberá generar un reporte de mortandad y bajas por causa y período, que incluya la mortalidad de terneros (también los que nacen muertos). |
| RF-031 | M5 | El sistema deberá generar un reporte de cobertura sanitaria (animales vacunados y pendientes por plan, incluidos los que faltaron, identificados o no, y en una línea aparte los animales sin identificar que se vacunaron). |
| RF-032 | M5 | El sistema deberá permitir filtrar los reportes por período y categoría. |
| RF-033 | M5 | El sistema deberá permitir exportar los reportes y listados a PDF (listo para imprimir en A4) y Excel. |
| RF-034 | M5 | El sistema deberá mostrar un tablero de inicio con resumen del stock (incluidos los animales sin identificar) y alertas pendientes. |
| RF-035 | M6 | El sistema deberá permitir al administrador gestionar los catálogos: razas, categorías, productos sanitarios, toros y enfermedades. Los productos sanitarios vienen precargados con los del plan sanitario del establecimiento, y el administrador puede agregar uno nuevo desde la vacunación o la desparasitación sin perder lo cargado en la jornada. |
| RF-036 | M6 | El sistema deberá permitir configurar los datos del establecimiento (nombre, RENSPA, localidad y código de caravana SENASA del establecimiento). |
| RF-037 | M6 | El sistema deberá permitir al administrador descargar una copia completa de los datos (respaldo / exportación). |
| RF-038 | M3 | El sistema deberá permitir registrar casos de enfermedad de un animal por caravana o sin identificar, con categoría, pelaje y observación (RN-021): enfermedad (diarrea, neumonía u otra del catálogo), fecha, causa probable, uno o varios tratamientos opcionales (RF-017) y evolución (en curso, recuperado o muerto). Un caso en curso queda en Pendientes hasta finalizarlo (RN-029). |
| RF-039 | M5 | El sistema deberá generar un reporte de mortalidad y enfermedades de terneros por temporada de parición: % de terneros muertos, % de terneros enfermos de diarrea, de neumonía y de otras enfermedades, y su distribución por causa probable. |
| RF-040 | M3 | El sistema deberá permitir registrar análisis sanitarios (raspaje de toros, sangrado para brucelosis u otros), individuales o por jornada, con el resultado de cada animal (negativo, positivo o sospechoso), y generar una alerta ante un resultado positivo. |
| RF-041 | M2 | El sistema deberá permitir registrar los datos comerciales de cada venta: comprador, kilos del lote, % de desbaste, precio por kilo, % de comisión, gastos, total bruto y neto, y una o más cuotas de cobro con su fecha (por ejemplo, 30 y 60 días); marcar cada cuota como cobrada; y listar las ventas del período con las cuotas pendientes. Al cargar la venta, avisa si algún animal está en período de retiro (RN-009), sin impedirla. |
| RF-042 | M2 | El sistema deberá permitir registrar el reingreso de un animal que había sido dado de baja por traslado a otro campo propio, conservando su historia. Se registra desde la ficha del animal (que se busca en el listado con el estado "Dados de baja") o al escribir su caravana en un alta, donde el sistema lo reconoce y ofrece el reingreso. |
| RF-043 | M2 | El sistema deberá permitir registrar una compra de animales como jornada: dar de alta varios animales comprados (caravana, categoría y edad aproximada, por los dientes o con la fecha, que tiene que coincidir con la categoría, RN-035 y RN-036), indicar cuántos terneros al pie sin caravana vinieron con las vacas (suman a los animales sin identificar, RN-034) y cargar los datos comerciales (vendedor, cantidad, kilos opcionales, precio por kilo o por cabeza, total, forma y fecha de pago). |
| RF-044 | M3 | El sistema deberá permitir crear recordatorios de seguimiento para un animal o un caso sin identificar (por ejemplo, "revisar en 3 días" al cargar un tratamiento o un caso de enfermedad) y mostrarlos en Pendientes el día indicado hasta marcarlos como hechos. |
| RF-045 | M2 | El sistema deberá permitir marcar animales como apartados para venta o para descarte, con fecha y motivo, listarlos y cargarlos directamente en una jornada de venta. |
| RF-046 | M2 | El sistema deberá permitir registrar de forma simple la alimentación del rodeo o de un grupo de animales (rollos, silo, parcela de avena o maíz, con cantidad y fecha) y llevar el stock de rollos y silo. |
| RF-047 | M3 | El sistema deberá permitir resolver cada animal que no se vacunó o desparasitó en una jornada: identificarlo eligiendo entre los animales ya cargados, con los de su categoría y pelaje primero; registrar que ya se le aplicó, con la fecha; cerrarlo con un motivo; y agregar o corregir su pelaje y observación mientras siga sin identificar (RN-027). |
| RF-048 | M5 | El sistema deberá mostrar en una sola pantalla todos los pendientes (sanidad, animales en tratamiento, reproducción, cobros y reservas), agrupados por urgencia y con filtro por tipo, con el acceso para resolver cada uno. |
| RF-049 | M1 | El sistema deberá permitir al administrador anular una jornada completa o el registro de un animal, indicando el motivo: el registro queda visible como anulado en el historial y no cuenta en stock, alertas ni reportes (RN-011). También, anular el alta de un animal cargado por error y deshacer una baja mal hecha (RN-037). |
| RF-051 | M3 | El sistema deberá guardar las series que se cargan al vacunar o desparasitar, con su marca y vencimiento, y avisar cuando una serie que quedó guardada esté por vencer (RN-010). Al guardar la jornada pregunta, por cada serie, si quedó producto: si quedó, la serie queda guardada y avisa; si no, queda terminada. La próxima vez, la serie se elige de las guardadas y la marca y el vencimiento se completan solos. En Sanidad se ven las series guardadas y se marcan como terminadas o descartadas; también se pueden ver las ya terminadas y descartadas, con la fecha. El detalle de cada jornada muestra las series usadas, si quedó producto y cómo está cada una hoy. |
| RF-052 | M2 | El sistema deberá mostrar, arriba del listado de animales, el total de cabezas, los animales con caravana, los sin identificar y el último conteo, y en una pestaña del listado el historial de cambios (fecha, cambio, motivo y usuario), y permitir al administrador cargar un conteo del total de cabezas, del que se calculan los sin identificar, con un aviso y una observación obligatoria si contó menos que lo esperado (RN-034). |
| RF-050 | M1 | El sistema deberá aplicar los permisos de cada rol (Administrador, Peón y Consulta) según la [matriz de permisos](07-modelado/roles-y-permisos.md), validándolos en el servidor y mostrando solo las acciones permitidas. |

### 8.2 Requisitos no funcionales

| Código | Categoría | Descripción |
|---|---|---|
| RNF-001 | Compatibilidad | El sistema deberá funcionar en las versiones vigentes de Chrome (el navegador del productor), Edge y Firefox en computadoras con Windows. |
| RNF-002 | Portabilidad | La interfaz deberá adaptarse a pantallas desde 360 px de ancho (celular) hasta escritorio, manteniendo las funciones de consulta. |
| RNF-003 | Usabilidad | La interfaz deberá usar tipografía base de al menos 16 px, buen contraste, lenguaje de campo sin jerga técnica y llegar a las cargas frecuentes en no más de 3 clics desde el inicio. |
| RNF-004 | Usabilidad | Después de una capacitación de 1 hora, el productor deberá poder dar de alta un animal en menos de 2 minutos sin ayuda. |
| RNF-005 | Seguridad | Las contraseñas se almacenarán con un algoritmo de hash seguro (bcrypt o Argon2). |
| RNF-006 | Seguridad | Toda comunicación entre cliente y servidor se hará por HTTPS. |
| RNF-007 | Seguridad | El acceso a cada funcionalidad se controlará según el rol del usuario, tanto en la interfaz como en el servidor. |
| RNF-008 | Confiabilidad | La base de datos se respaldará automáticamente al menos una vez por día, conservando 30 días de respaldos, sin costo (por ejemplo, con una tarea programada que guarde la copia fuera del proveedor). |
| RNF-009 | Rendimiento | Las pantallas de listado deberán cargar en menos de 3 segundos con hasta 5.000 animales y una conexión de 2 Mbps. |
| RNF-010 | Localización | Fechas en formato dd/mm/aaaa, números con formato argentino e interfaz en español rioplatense. |
| RNF-011 | Disponibilidad | El sistema deberá estar disponible al menos el 95% del tiempo mensual. Por usar planes gratuitos, se acepta que el primer acceso después de un rato sin uso tarde hasta 1 minuto. |
| RNF-012 | Costo | El costo mensual de operación de la v1.0 deberá ser **USD 0**: hosting, base de datos y respaldos en planes gratuitos, sin dominio pago. |
| RNF-013 | Mantenibilidad | El sistema deberá separar el frontend de una API REST, para que pueda incorporarse una PWA (v2.0) sin reescribir la lógica de negocio. |
| RNF-014 | Integridad | Ningún registro de animal ni de evento se eliminará físicamente: se anula o se da de baja, conservando la trazabilidad. |
| RNF-015 | Mantenibilidad | Para incorporar la carga offline (v2.0), los registros usarán identificadores UUID que puede generar el cliente, reenviar un alta con el mismo identificador no la duplicará, y la fecha del hecho se guardará separada de la fecha de carga. |

### 8.3 Reglas de negocio

| Código | Descripción |
|---|---|
| RN-001 | Todo animal registrado tiene al menos una caravana vigente y como mucho una de cada tipo: la de número y la electrónica. Cada caravana vigente de un animal activo es única dentro del establecimiento. Los animales sin caravana (como los terneros al pie) no se registran uno por uno: cuentan en los animales sin identificar (RN-034). |
| RN-002 | Un animal dado de baja no admite nuevos eventos. Su historial se conserva y puede consultarse. La única excepción es el reingreso de un animal trasladado (RN-019). |
| RN-003 | Solo las hembras pueden tener eventos de celo, servicio, diagnóstico de preñez, parición o aborto. |
| RN-004 | El servicio es natural, con los toros en grupo: se registra por temporada (hembras que entraron y toros del grupo), sin indicar qué toro sirvió a cada hembra. Como excepción, se puede registrar un servicio individual con un toro conocido y su fecha: en ese caso el padre de la cría queda registrado. |
| RN-005 | La parición es un evento de la madre: guarda la fecha, el tipo de parto y, de cada cría (una, o dos si son mellizos), el sexo, el pelaje y si nació viva o muerta. No da de alta ningún animal: cada cría viva suma 1 a los animales sin identificar (RN-034), porque al caravanearla no se va a saber de qué madre era. La castración se registra después, en una jornada de yerra. ⚠️ Supuesto — a validar con el productor (decisión del alumno, 2026-12-08). |
| RN-006 | La categoría sugerida se calcula según sexo, edad y eventos: ternero (una sola categoría para machos y hembras: la distinción la hace el sexo); vaquillona (la hembra pasa **sola** de ternero a vaquillona al superar los 12 meses y sigue vaquillona hasta su primera parición); vaca (hembra con al menos una parición); ternero capado (ternero macho castrado, hasta los 12 meses: pasa solo a novillito al cumplirlos, RN-036); novillito (macho castrado de 12 a 24 meses) o novillo (macho castrado de más de 24 meses: el novillito pasa solo a novillo al cumplirlos, RN-036); torito (macho entero de 12 a 24 meses, todavía sin los rasgos de adulto; se vende para su primer servicio) o toro (macho entero adulto de 24 meses o más: el torito pasa solo a toro al superarlos, RN-036). La categoría define el sexo (salvo ternero, que se elige) y si el macho está castrado: no hay un dato "castrado" aparte. El ternero macho no está castrado: pasa a ternero capado **solo cuando se castra** (el destete no lo cambia); si no se lo castra, pasa **solo** a torito al superar los 12 meses. **Cambios automáticos por tiempo** (RN-036): ternero → vaquillona (hembra) o torito (macho sin castrar) y ternero capado → novillito a los 12 meses; novillito → novillo y torito → toro a los 24. **Cambios por evento:** castración → ternero capado (los terneros machos con caravana que se incluyen en una jornada de **yerra**, donde se castra, pasan solos a ternero capado, y el cambio queda en su ficha con la jornada; los que no tienen caravana quedan solo como cantidad, RN-034. La yerra guarda además, como dato, la cantidad de vaquillonas que hay; ⚠️ a validar con el productor qué cuenta como vaquillonas, decisión del alumno del 2026-12-12); primer parto → vaca (se sugiere y el productor confirma). Es una propuesta del alumno: el productor no maneja una regla fija (entrevista, pregunta 16), así que el sistema solo sugiere y el productor decide. |
| RN-007 | La fecha de un evento no puede ser futura ni anterior a la fecha de nacimiento del animal. |
| RN-008 | El tacto no informa meses de gestación, así que para una vaca preñada se muestra un **período de parición esperado**: desde el inicio de la temporada de servicio + 283 días hasta su fin + 283 días (servicio del 27/8 al 11/1 → partos del 6/6 al 21/10, aproximadamente). Si hay un servicio individual con fecha o se cargan meses de gestación, se calcula además una fecha probable de parto. |
| RN-009 | Un animal al que se le aplicó un producto con período de retiro (tratamiento, desparasitación o vacuna) queda marcado como **no apto para venta o faena** hasta que termine ese período, y se ven los días que le quedan. Es un aviso, no un bloqueo: si se lo incluye en una venta, el sistema avisa cuántos días de retiro le quedan y deja confirmarla igual (pregunta 62). |
| RN-010 | Cada vencimiento sanitario genera **un solo aviso que sube de nivel**: 60 días antes ("vence en 2 meses"), 30 días antes ("vence en 1 mes"), 7 días antes ("última semana") y desde el día del vencimiento ("vencido"), hasta que se resuelve. Se cuenta hasta la fecha de vencimiento: el cierre de la ventana del plan, el plazo máximo de la 2.ª dosis (RN-032) o el último día del mes de vencimiento de un producto guardado (RF-051). Si la ventana todavía no abrió, el aviso lo indica ("abre el 01/09"). Los días son configurables (60, 30 y 7 por defecto). ✅ Validado con el productor el 2026-12-02 (reemplaza los 30 días de la pregunta 26). |
| RN-011 | Solo el administrador puede dar de baja animales, anular registros y gestionar usuarios. Toda anulación queda auditada con usuario, fecha y motivo. |
| RN-012 | Los índices reproductivos se calculan por temporada de servicio (en Los Álamos, de fines de agosto a principios de enero; las fechas cambian cada año), tomando como base las hembras que entraron en servicio en esa temporada. |
| RN-013 | La caravana sigue el formato oficial de SENASA: 2 letras, 3 números, 1 letra y 3 números (por ejemplo, AB123 B081). Se guarda en mayúsculas y sin espacios, y se muestra con un espacio en el medio. La primera parte (2 letras y 3 números) es el código del establecimiento y la segunda (1 letra y 3 números), el número del animal: al caravanear animales nacidos en el campo, el sistema completa el código del establecimiento (AB123). La caravana electrónica (el chip) tiene un número de 15 dígitos. ⚠️ *Validar los dos formatos con la normativa de SENASA antes de implementar.* Al cargar un animal, el usuario elige qué caravana tiene (de número, electrónica o las dos). El código del establecimiento (CUIG) se configura una vez (RF-036) y el sistema lo completa en las caravanas de número: el usuario escribe solo el número del animal (B092), salvo que el animal venga de otro campo, y la caravana se guarda y se muestra **completa** (AB123 B092). Si después se cambia el código en la configuración, las caravanas ya cargadas **no cambian**: el código solo se usa para completar las nuevas. Las caravanas tienen fecha desde y hasta: recaravanear cierra la caravana de número vigente y deja la electrónica como está; agregar el chip deja la de número como está (por ejemplo, al ponerle el chip a una vaca que ya tenía caravana de número). Las caravanas anteriores quedan en el historial del animal y se pueden buscar. La **caravana electrónica es única del animal**: no se reemplaza; si se cargó mal escrita, solo se **corrige** el número (queda en la auditoría). Desde **Editar** (la ficha solo muestra los datos), la caravana de número se **cambia** por uno de dos motivos: **se cargó mal escrita**, y entonces se corrige el número sin dejar caravana anterior (el cambio queda en la auditoría); o **le pusieron una caravana nueva** (recaravaneo, por ejemplo a un animal comprado cuando se le vence la caravana del otro campo y se le pone la del establecimiento), y entonces se cierra la vigente del mismo tipo con la fecha y se abre la nueva. En los dos casos se valida que la nueva no sea de otro animal activo (RN-001). |
| RN-014 | Solo se venden animales con caravana. Si el productor caravanea terneros para venderlos, primero los da de alta de a uno (RF-005) y después carga la venta. Al vender terneros, el sistema registra el peso promedio (RN-020) y la baja por venta, y los terneros vendidos cuentan como destetados en el % de destete de su temporada (RN-018). |
| RN-015 | La dosis no se elige al cargar: el sistema la asigna a cada animal. Su primera aplicación del producto en la campaña es la 1.ª dosis y la siguiente, la 2.ª. La 2.ª se pide solo a los animales que recibieron la 1.ª en la misma campaña, y su plazo se cuenta desde la fecha de la 1.ª (RN-032), no desde los meses del plan. |
| RN-016 | Un ternero que nace muerto (dato de la parición) o que muere antes del destete (caso sin identificar con categoría ternero, o animal con caravana) cuenta en la mortalidad de terneros de su temporada de parición. |
| RN-017 | En el % de terneros enfermos, cada ternero con caravana cuenta una sola vez por enfermedad y temporada, aunque tenga varios casos. Cada caso sin identificar cuenta como un ternero distinto (RN-021). |
| RN-018 | La venta se carga con las caravanas de animales ya dados de alta, como cualquier jornada: no se puede vender un animal sin identificar. Caravanear terneros en el destete o la venta es un dato del campo; en el sistema, la caravana se carga en el alta (RF-005). El **destete**, como la castración, es **solo una cantidad**: se registran la fecha y cuántos terneros se destetaron, sin trazabilidad por animal, porque el productor desteta al vender, pesa en la venta y no sabe la madre (entrevista, preguntas 33 y 53). El % de destete suma los terneros de las jornadas de destete y los terneros vendidos. ⚠️ Supuesto — a validar con el productor (decisión del alumno, 2026-12-08; destete como cantidad, 2026-12-11). |
| RN-019 | Un animal dado de baja por traslado a otro campo propio puede reingresar: vuelve a estar activo con su misma caravana e historia, y el reingreso queda registrado con fecha. |
| RN-020 | En una venta se carga el peso total del lote y el % de desbaste. Kilos netos = kilos × (1 − desbaste); bruto = kilos netos × precio por kilo; neto = bruto − comisión − gastos. Cada animal vendido queda con el peso promedio (kilos netos ÷ cantidad), marcado como promedio. |
| RN-021 | Un caso de enfermedad identifica al animal de una de dos formas: **por caravana** o **sin identificar**, con su categoría y, de forma opcional, pelaje y observación. Por caravana queda en la ficha del animal y en el historial de enfermedades. Si un animal perdió una de sus caravanas pero conserva la otra (por ejemplo, el chip), se lo sigue identificando por esa. Si perdió todas, cuando el productor nota que le falta la caravana (en la manga o en un conteo), marca en su ficha **"Perdió la caravana"**, con la fecha: **no es una baja** ni cambia los animales sin identificar. El animal sigue activo, en el stock y en su categoría, con su historia, y se le siguen cargando eventos desde la ficha; el productor lo reconoce por sus señas (las observaciones, que se ven en el listado, RF-008). Su caravana sigue vigente, así que no se puede usar para otro animal y el buscador lo sigue encontrando; en una jornada, si se escribe esa caravana, el sistema avisa que la perdió y deja seguir. Cuando se lo recaravanea, se cambia la caravana en Editar ("Le pusieron una caravana nueva", RF-006): la anterior se cierra con la fecha y el animal vuelve a la normalidad. Si la caravana aparece, "La encontré" quita la marca. (Decisión del alumno, 2026-12-12.) Uno sin identificar, como un ternero al pie, queda solo en ese historial (con sus tratamientos, "aplicado a 1 animal sin identificar"), no se puede identificar después y, en un ternero, cuenta como un ternero distinto en el % de enfermos. Su categoría es un dato descriptivo para los reportes: no mueve el stock. Si lleva un producto con retiro, no se controla la RN-009, porque no se sabe qué animal es. |
| RN-022 | Un ítem del plan con varias aplicaciones mínimas (por ejemplo, 3 contra la mosca en verano) sigue pendiente hasta que se completan todas dentro de la ventana. El pendiente muestra cuántas van ("mosca: 1 de 3"). |
| RN-023 | Una vacunación o desparasitación por categoría se registra para todos los animales activos de las categorías elegidas (y que cumplan las condiciones del ítem del plan), en la fecha de la jornada. Una jornada es un día de trabajo: si una categoría se hizo otro día, se carga en otra jornada, que puede repetir los datos de la anterior (producto, serie y vencimiento). En una categoría en la que parte de los animales ya recibió ese ítem del plan en la campaña, se registra solo a los que les falta, y la pantalla muestra cuántos son ("3 pendientes de 92"). Los animales que no pasaron por la manga se excluyen por caravana o, si no se sabe cuáles fueron, se indican por categoría, con pelaje y observación opcionales (RN-027). Además se puede indicar cuántos **animales sin identificar** se vacunaron o desparasitaron (no más que los que hay, RN-034): quedan en la jornada y como una línea aparte en la cobertura, sin ficha, y cuando se los da de alta no heredan esas aplicaciones. |
| RN-024 | Un recordatorio de seguimiento aparece en el tablero y en Pendientes desde su fecha hasta que se marca como hecho. Los avisos se ven dentro del sistema (no hay correo ni WhatsApp en la v1.0). |
| RN-025 | La madre de un animal, si se cargó en el alta, se puede corregir (por ejemplo, "era otra vaca"). El cambio queda en la auditoría con fecha, usuario y motivo, y los índices se recalculan. |
| RN-026 | Una venta puede cobrarse en varias cuotas. Queda pendiente de cobro hasta que se cobran todas, y cada cuota vencida sin cobrar aparece en Pendientes. |
| RN-027 | Todo animal que no se vacuna o desparasita en una jornada por categoría queda con un **aviso** en Pendientes y en el tablero hasta que se resuelve, esté identificado o no. **Identificado:** se indican una o varias caravanas, cada una con su aviso, y no se les registra el evento ("Piojo: AB123 B081 sin desparasitar"); el aviso también aparece en su ficha. **Sin identificar:** se indica la categoría y, de forma opcional, el pelaje, una observación y la cantidad (1 por defecto), por ejemplo "vaca colorada, la que estaba renga" ("Carbunclo: 1 vaca colorada, sin identificar"). Cada animal de la cantidad queda como un faltante aparte; el total por categoría no puede superar los animales de esa categoría en la jornada menos los excluidos por caravana. El evento se registra igual para toda la categoría, pero el faltante no cuenta como vacunado en la cobertura. Un animal con este aviso no se repite en los avisos del plan ni cuenta dos veces en la cobertura. **Identificar** no cierra el aviso, porque el animal sigue sin vacunar: se elige entre los animales con caravana, con los de esa categoría y pelaje primero; su evento de esa jornada queda como *no aplicado* y el aviso pasa a mostrar la caravana. El aviso se cierra con **ya se le aplicó** (con fecha y, si está identificado, sumándolo a la jornada: su evento queda dentro de esa jornada, con su propia fecha, el mismo producto y la serie de la jornada u otra, y cuenta para el plan) o **no se va a aplicar** (con motivo). Mientras siga sin identificar se pueden agregar o corregir el pelaje y la observación. Puede hacerlo quien carga vacunas y queda en la auditoría. |
| RN-028 | Si un animal sin identificar muere, el caso queda como muerto en el historial de enfermedades y cuenta una vez en la mortalidad. Los animales sin identificar bajan en 1 (RN-034); si ya estaban en 0, el sistema avisa y quedan en 0. Al anular el caso, vuelven a subir en 1. |
| RN-029 | Todo caso de enfermedad con evolución en curso, identificado o no, figura en Pendientes y en el tablero hasta que se finaliza en Sanidad, indicando la fecha y si el animal se recuperó o murió; no vence con el tiempo. Pendientes solo avisa y lleva a Sanidad: el aviso se actualiza solo. Si se recuperó, el caso sigue en el historial y sale de Pendientes. Si murió, se da de baja con la enfermedad como causa o, sin identificar, se aplica la RN-028; por la RN-011, esta opción es solo del administrador. Si un animal identificado se da de baja por otro motivo, su caso deja de figurar en Pendientes. |
| RN-030 | Todo tratamiento individual pertenece a un caso de enfermedad y toma de él al animal: no hay tratamientos sueltos. Un caso puede no tener tratamiento o tener varios, cargados con el caso o después, en Sanidad. La evolución es del caso, no de cada tratamiento. Si hay varios con retiro, el animal queda no apto hasta que termine el último (RN-009). |
| RN-033 | Si alguna fecha de aplicación de una vacunación o desparasitación es posterior al mes de vencimiento de alguna de sus series, el sistema avisa antes de guardar. Si se confirma, se registra igual y queda marcada como "serie vencida" en el historial y en la búsqueda por serie. |
| RN-031 | Una vacunación, desparasitación o análisis del plan cuenta para la campaña cuya ventana está más cerca de la fecha en que se aplicó, aunque sea antes o después de la ventana: el animal no vuelve a figurar como pendiente por algo que ya recibió. Si se aplicó fuera de la ventana, queda marcada "adelantada" o "fuera de término". Las condiciones del ítem (edad, sexo, preñez) se evalúan a la fecha de aplicación. Si esa campaña ya estaba cumplida para el animal, o si al cargarla se marca como vacuna extra, "no cuenta para el plan" (por ejemplo, por un brote), queda solo en el historial. ⚠️ Supuesto — a validar con el productor. |
| RN-032 | El ítem del plan de una 2.ª dosis indica entre cuántos días después de la 1.ª se da (por defecto, el intervalo de refuerzo del producto). La 2.ª dosis figura como pendiente durante el plazo, con los avisos escalonados hasta el máximo (RN-010), y atrasada cuando termina. Si se carga antes del mínimo, el sistema avisa y, si se confirma, la registra como 2.ª. Si se carga después del máximo, cuenta como 2.ª "fuera de término", sin reiniciar el esquema. Un animal que recibe su primera aplicación en la ventana de la 2.ª (por ejemplo, una vaca comprada) la recibe como 1.ª, y su 2.ª se pide después. Una tercera aplicación en la campaña queda solo en el historial. ⚠️ Supuesto — a validar con el productor (plazos de cada vacuna). |
| RN-034 | **Animales sin identificar.** El establecimiento lleva un único número de animales sin caravana, sin separar por categoría (al caravanear no se sabe cuál era cada uno ni en qué categoría está ahora). El productor no lo escribe directamente: carga un **conteo del total de cabezas** que contó, con fecha, y el sistema calcula los sin identificar como el conteo menos los animales con caravana activos a esa fecha (RF-052). La diferencia con lo que esperaba el sistema queda como un movimiento "Conteo". El conteo no puede ser menor que los animales con caravana (si lo es, falta cargar alguna baja). Si es menor que lo esperado (con caravana + sin identificar), el sistema avisa cuántas cabezas faltan y pregunta si las contó bien: si no, vuelve a contar; si las contó bien, tiene que escribir en la observación por qué hay menos, y recién ahí deja guardar. Entre un conteo y otro, cambia solo: **+1** por cada cría viva de una parición (RN-005) y por cada ternero al pie que viene con una compra (RF-043); **−1** por cada animal del campo que se da de alta con caravana (RF-005) y por cada muerte sin identificar (RN-028). **Un evento con fecha igual o anterior al último conteo no mueve el número**, porque ese conteo ya lo incluía: la parición, la compra con terneros al pie o la muerte sin identificar quedan en el historial con cambio 0 ("ya incluido en el conteo del 10/12"), y lo mismo al anularlas. Un alta o una baja de un animal con caravana con esa fecha solo cambia cuántos tenían caravana a la fecha del conteo: los sin identificar se recalculan (conteo − con caravana a esa fecha) y el total de esa fecha sigue siendo el contado. Un animal comprado no lo cambia. Nunca baja de 0: si una carga lo dejaría en negativo, el sistema avisa ("no quedan animales sin identificar, revisá la cantidad"), deja guardar y queda en 0. Cada cambio queda en un historial (fecha, cambio, motivo, registro que lo originó y usuario), que sirve para calcular el stock a una fecha. Los animales sin identificar **no tienen trazabilidad**: los eventos que los incluyen (casos y tratamientos, vacunaciones y desparasitaciones, castración, muertes) quedan en la jornada o en el historial como "sin identificar", sin ficha, y no se heredan al darlos de alta. ⚠️ Supuesto — a validar con el productor (decisión del alumno, 2026-12-08). |
| RN-035 | **Edad del animal.** En el alta, la edad se carga de una de tres formas: **fecha de nacimiento**; **edad aproximada** (años y meses), si no se sabe la fecha; o **por los dientes** (dentición), eligiendo el estado de la boca. La edad **no se guarda: se calcula** cada vez desde la fecha de nacimiento (real o estimada), así que avanza sola con el tiempo. Con la edad aproximada, la fecha estimada es la del alta menos esa edad; por los dientes, la del alta menos **la edad más alta del estado** elegido, y se guarda el estado que se vio en el alta. Si se cargó por los dientes, el **estado actual de la boca** también se calcula con la edad de hoy y avanza solo: diente de leche de ternero (hasta 1 año), diente de leche (más de 1 y hasta 1,5 años), 2 dientes (más de 1,5 y hasta 2), 4 dientes (hasta 2,5), 6 dientes (hasta 3), boca llena (hasta 4), rasamiento de pinzas (hasta 6), de 1.os medianos (hasta 7), de 2.os medianos (hasta 8), de extremos (hasta 9) y sin dientes (más de 9; se carga con 10). Por ejemplo, una vaca cargada con boca llena el 08/12/2026 arranca con 4 años; el 08/12/2027 tiene 5 años y rasamiento de pinzas, y con 7 años, rasamiento de 1.os medianos. La edad y la boca calculadas se muestran como "estimadas". La edad es **obligatoria**: si no se sabe la fecha, se carga aproximada o por los dientes. ⚠️ **Supuesto — a validar con el productor** (que use la dentición y estas edades). |
| RN-036 | **Edad y dientes según la categoría.** Cada categoría admite un rango de edad y ciertos estados de la boca: **ternero**, hasta 12 meses y diente de leche de hasta 1 año; **vaquillona**, de 6 meses a 3 años, de diente de leche a 6 dientes; **vaca**, 2 años o más, de 2 dientes en adelante; **ternero capado**, hasta 12 meses y diente de leche de hasta 1 año; **novillito**, de 12 a 24 meses, diente de leche o 2 dientes; **novillo**, más de 24 meses, de 4 dientes en adelante; **torito**, de 12 a 24 meses, diente de leche; **toro**, 24 meses o más, de 2 dientes en adelante (con 2 dientes ya es toro). Al cargar un animal por los dientes, solo se ofrecen los estados de su categoría. Si la edad cargada por fecha o aproximada no entra en el rango, el sistema muestra un error ("Con 8 años no puede ser novillito") con un botón para cambiar a la categoría que corresponde y **no deja guardar** hasta que coincidan. Con el paso del tiempo, el **ternero que supera los 12 meses pasa solo a vaquillona** (hembra) **o a torito** (macho sin castrar), el **ternero capado, a novillito**, y el **novillito que supera los 24 meses pasa solo a novillo** y el **torito, a toro** (cambio de categoría automático, con fecha); en las demás categorías, si la edad queda fuera del rango, se avisa para revisar la categoría (RN-006). Los rangos se guardan en el catálogo de categorías y el administrador los puede ajustar. Los de ternero capado, novillito, novillo, torito y toro los definió el alumno; ⚠️ **Supuesto — a validar con el productor** (los de ternero, vaquillona y vaca). |
| RN-037 | **Anular el alta y deshacer una baja.** Como ningún animal se borra (RNF-014), el administrador corrige los errores así, siempre con motivo y con registro en la auditoría (RN-011). **Anular el alta** (en la ficha es un motivo más de la ventana "Dar de baja": "Se cargó por error", pero no se registra como baja), para un animal que no existe (por ejemplo, el mismo animal cargado dos veces con caravanas distintas por un error de tipeo): si el animal tiene eventos vigentes, se anulan junto con el alta, con el mismo motivo (solo el registro de ese animal en cada jornada; el resto de la jornada no cambia). El animal queda `ANULADO`: no cuenta en el stock ni en los reportes de ninguna fecha, no aparece en las búsquedas (salvo en la auditoría), sus caravanas quedan libres y, si era del campo, el movimiento de los sin identificar de su alta se anula (vuelve +1, RN-034). **Deshacer la baja**, para una baja mal hecha (animal equivocado, motivo o fecha mal cargados): el animal vuelve a activo, sus caravanas se reabren y la baja queda anulada en su historial. Si la baja venía de una jornada de venta, se anula también su registro en esa jornada. No se puede deshacer si otro animal activo ya tiene su caravana. Si el animal volvió de verdad de otro campo propio, no se deshace la baja: se registra el reingreso (RF-042). |

### 8.4 Matriz de trazabilidad

Ver [04 — Matriz de trazabilidad](04-matriz-trazabilidad.md).

## 9. EDT

Ver [05 — EDT](05-edt.md).

## Historial de versiones

| Versión | Fecha | Autor | Cambios |
|---|---|---|---|
| 0.1 | 2026-10-10 | Francisco Garcia Martinez | Versión inicial |
| 0.2 | 2026-10-10 | Francisco Garcia Martinez | Relevado, técnicas de elicitación, roles (Encargado pasa a Peón) y supuestos actualizados con la entrevista (bloques A y B); potreros opcionales |
| 0.3 | 2026-10-10 | Francisco Garcia Martinez | Potreros fuera de la v1.0 (RF-011 excluido); motivo de baja por traslado; equipo, conexión e impresión validados (entrevista, preguntas 19, 20, 27, 36 a 38) |
| 0.4 | 2026-10-10 | Francisco Garcia Martinez | Caravana SENASA y terneros sin caravana hasta el destete; jornada de venta; plan sanitario con ventanas y condiciones; RN-013 a RN-015 (entrevista, bloques C y D) |
| 0.5 | 2026-10-10 | Francisco Garcia Martinez | Servicio por temporada con toros en grupo; IA fuera de la v1.0; tacto sin meses y período de parición; casos de enfermedad (RF-038) y reporte de terneros (RF-039); costo de operación cero; RN-016 y RN-017 (entrevista, bloques E, F y H) |
| 0.6 | 2026-10-10 | Francisco Garcia Martinez | Cría con soporte de ciclo completo; RF-040 (análisis), RF-041 (datos de venta y cobro), RF-042 (reingreso); caravana electrónica; destete y venta por sexo y pelaje; RN-018 a RN-020 (entrevista, preguntas 48 a 56) |
| 0.7 | 2026-10-10 | Francisco Garcia Martinez | RN-010 a 30 días; raspaje obligatorio; lote y período de retiro validados (preguntas 23 a 26) |
| 0.8 | 2026-10-10 | Francisco Garcia Martinez | Desparasitaciones (RF-017, RF-018, RN-022); código del establecimiento en la caravana; seña de los terneros (RN-021); RF-043 jornada de compra (preguntas 22 y 57 a 60) |
| 0.9 | 2026-10-10 | Francisco Garcia Martinez | Piojo: de mayo a agosto |
| 0.10 | 2026-10-10 | Francisco Garcia Martinez | Vacunación masiva por categoría con fecha por categoría y serie (RF-016, RN-023) |
| 0.11 | 2026-10-10 | Francisco Garcia Martinez | Tratamientos individuales; desparasitación por categoría; marca, serie y vencimiento de la vacuna; RF-044 recordatorios de revisión; RN-024 |
| 0.12 | 2026-11-03 | Francisco Garcia Martinez | Cambios del cuaderno del productor: tamaño del rodeo y fechas; servicio individual; mellizos; castración; conteo de partos por pelaje y sexo; venta con desbaste, comisión y cuotas; compra de vaca con ternero; RF-045 (apartados) y RF-046 (alimentación); RN-025 y RN-026 |
| 0.13 | 2026-11-03 | Francisco Garcia Martinez | Nombre del proyecto: Mi Hacienda Digital (antes Mi Yerra Digital) |
| 0.14 | 2026-11-03 | Francisco Garcia Martinez | Análisis documental de los registros del productor: hecho |
| 0.15 | 2026-11-03 | Francisco Garcia Martinez | Datos del productor reemplazados por datos ficticios (nombre, establecimiento, ubicación, códigos SENASA y montos) para publicar el repositorio |
| 0.16 | 2026-11-04 | Francisco Garcia Martinez | Animales que faltaron vacunar o desparasitar sin identificar: nueva RN-027; RF-016, RF-017, RF-019, RF-031 y RN-023 actualizados |
| 0.17 | 2026-11-06 | Francisco Garcia Martinez | Faltantes con pelaje y observación, y aviso para todo animal no vacunado o no desparasitado (RN-027 reescrita; RN-023, RF-016, RF-017, RF-019 y RF-031 actualizados); nuevos RF-047 a RF-050 |
| 0.18 | 2026-11-06 | Francisco Garcia Martinez | RN-027 y RF-047: la observación es solo para los animales sin identificar, no para los que se cargan por caravana |
| 0.19 | 2026-11-06 | Francisco Garcia Martinez | Se quita el rol Veterinario: quedan Administrador, Peón y Consulta (sección 6 y RF-050) |
| 0.20 | 2026-11-06 | Francisco Garcia Martinez | RN-027, RF-016 y RF-017: se pueden cargar varias caravanas de animales que no se vacunaron o desparasitaron |
| 0.21 | 2026-11-06 | Francisco Garcia Martinez | RF-038 y RN-021: el animal enfermo se carga con caravana, categoría, pelaje y observación |
| 0.22 | 2026-11-07 | Francisco Garcia Martinez | RN-021: identificación por caravana, por la madre o sin identificar; nueva RN-028 (muerte sin identificar); RF-017, RF-038 y RF-044; cuándo un animal queda sin caravana |
| 0.23 | 2026-11-07 | Francisco Garcia Martinez | RN-029 y RF-038, RF-048: los animales en tratamiento quedan en Pendientes hasta finalizarlos |
| 0.24 | 2026-11-07 | Francisco Garcia Martinez | RN-030: el tratamiento pertenece al caso de enfermedad, con una sola carga; RF-017, RF-038 y RN-021 |
| 0.25 | 2026-11-07 | Francisco Garcia Martinez | RN-029 y RN-030: agregar tratamientos y finalizar se hace en Sanidad; Pendientes se actualiza solo |
| 0.26 | 2026-11-28 | Francisco Garcia Martinez | RNF-015: base preparada para la carga offline de la v2.0 |
| 0.27 | 2026-11-28 | Francisco Garcia Martinez | RN-015 (la dosis la asigna el sistema); nuevas RN-031 (aplicación fuera de la ventana) y RN-032 (plazo de la 2.ª dosis) |
| 0.28 | 2026-11-28 | Francisco Garcia Martinez | RN-023: fecha general de la jornada y categorías vacunadas a medias |
| 0.29 | 2026-11-28 | Francisco Garcia Martinez | Nueva RN-033: aviso de serie vencida |
| 0.30 | 2026-11-28 | Francisco Garcia Martinez | RF-017 y RN-033: serie y vencimiento en la desparasitación (pregunta 61) |
| 0.31 | 2026-11-28 | Francisco Garcia Martinez | RF-016 y RN-023: una sola fecha por jornada; otro día es otra jornada |
| 0.32 | 2026-11-29 | Francisco Garcia Martinez | RN-009: retiro de tratamientos, desparasitaciones y vacunas; aviso sin bloqueo en la venta (pregunta 62); RF-041 |
| 0.33 | 2026-12-02 | Francisco Garcia Martinez | RN-010: avisos a 60, 30 y 7 días y el día del vencimiento (pedido del productor); nuevo RF-051 (productos guardados); RF-019 y RN-032 actualizados |
| 0.34 | 2026-12-02 | Francisco Garcia Martinez | RF-016 y RF-017: una o más series por jornada, con vencimiento obligatorio también en la desparasitación; RF-051: las series se cargan en la jornada y se pregunta si quedó producto; RN-033 (decisión del alumno) |
| 0.35 | 2026-12-02 | Francisco Garcia Martinez | RF-005: el animal puede marcarse como nacido por inseminación, con una observación del toro de la cabaña (pedido del productor) |
| 0.35 | 2026-12-02 | Francisco Garcia Martinez | RF-051: series terminadas y descartadas a la vista, y series usadas en el detalle de la jornada |
| 0.36 | 2026-12-02 | Francisco Garcia Martinez | RF-035: productos precargados con los del plan y alta de un producto desde la jornada |
| 0.37 | 2026-12-02 | Francisco Garcia Martinez | RF-016, RF-017, RF-020 y RF-051: la marca o laboratorio va con cada serie, no con el producto |
| 0.38 | 2026-12-08 | Francisco Garcia Martinez | Animales sin identificar como un único número (nueva RN-034 y RF-052): la parición ya no da de alta a la cría y la caravana se carga solo en el alta (de uno o de varios animales); RN-001, RN-005, RN-014, RN-016 a RN-018, RN-021, RN-023, RN-025, RN-027, RN-028, RF-005, RF-013, RF-015 a RF-017, RF-024, RF-026 a RF-028, RF-031, RF-034, RF-038 y RF-043 actualizados (decisión del alumno) |
| 0.39 | 2026-12-08 | Francisco Garcia Martinez | Caravanas de número y electrónicas: RF-005 (una o dos caravanas), RN-001 (al menos una vigente y como mucho una de cada tipo), RN-013 (formato electrónico, un solo campo, historial con fechas), RN-021 (se identifica por la caravana que conserva); nuevo RF-053 (agregar caravanas electrónicas a varios animales) |
| 0.40 | 2026-12-08 | Francisco Garcia Martinez | RF-005 y RN-013: el usuario elige qué caravana tiene (de número, electrónica o las dos); en la de número escribe solo el número del animal y el código del establecimiento lo completa el sistema; cambiar el código no modifica las caravanas ya cargadas |
| 0.41 | 2026-12-08 | Francisco Garcia Martinez | Se quita el alta de varios animales a la vez de RF-005 (cada animal se carga de a uno; las compras siguen por jornada, RF-043) y se quita RF-053; RN-014 actualizada (decisión del alumno) |
| 0.42 | 2026-12-08 | Francisco Garcia Martinez | RF-007: nuevo motivo de baja "Perdió la caravana"; RN-021 y RN-034: el animal pasa a los sin identificar, sin salir del stock (decisión del alumno) |
| 0.43 | 2026-12-08 | Francisco Garcia Martinez | RN-031: la casilla se llama "Es una vacuna extra (no cuenta para el plan)" |
| 0.44 | 2026-12-08 | Francisco Garcia Martinez | RF-005 y RN-006: el sexo sale de la categoría (se elige solo en los terneros) y no hay dato "castrado": novillito y novillo están castrados, el toro no |
| 0.45 | 2026-12-08 | Francisco Garcia Martinez | RN-006 y RN-016: una sola categoría Ternero para machos y hembras |
| 0.46 | 2026-12-08 | Francisco Garcia Martinez | RN-006: la hembra pasa de ternero a vaquillona según la edad, no por el destete |
| 0.47 | 2026-12-08 | Francisco Garcia Martinez | RN-006: la hembra pasa de ternero a vaquillona en el destete (se deja sin efecto el paso por edad) |
| 0.48 | 2026-12-08 | Francisco Garcia Martinez | RN-006: el ternero macho pasa a novillito solo con la castración, no con el destete |
| 0.49 | 2026-12-08 | Francisco Garcia Martinez | Nueva RN-035 (edad por fecha, edad aproximada o dientes); RF-005 la referencia |
| 0.50 | 2026-12-08 | Francisco Garcia Martinez | RN-035: la edad se calcula y avanza sola; por los dientes arranca con la edad más alta del estado y el estado de la boca también avanza |
| 0.51 | 2026-12-08 | Francisco Garcia Martinez | RF-005: nacimiento por monta (padre opcional) o por inseminación (toro y cabaña obligatorios, observación opcional) |
| 0.52 | 2026-12-08 | Francisco Garcia Martinez | Nueva RN-036 (edad y dientes según la categoría, con bloqueo); RN-006, RF-005 y RF-010: el novillito pasa solo a novillo a los 24 meses |
| 0.53 | 2026-12-09 | Francisco Garcia Martinez | RN-013: cambiar la caravana por error de carga o por recaravaneo; RF-005 y alcance: en la inseminación, toro y establecimiento (antes "cabaña") opcionales; RN-035 y RN-036: diente de leche de ternero (hasta 1 año) |
| 0.54 | 2026-12-09 | Francisco Garcia Martinez | Nueva categoría torito (macho entero de 12 a 24 meses): RN-006, RN-036 (torito y toro con sus edades y dientes; el torito pasa solo a toro a los 24 meses) y RF-010 |
| 0.55 | 2026-12-09 | Francisco Garcia Martinez | RN-036: el torito solo con diente de leche; con 2 dientes ya es toro |
| 0.56 | 2026-12-09 | Francisco Garcia Martinez | RN-006, RN-036 y RF-010: ternera → vaquillona y ternero sin castrar → torito pasan a ser automáticos a los 12 meses (decisión del alumno); resumen de cambios por tiempo y por evento |
| 0.57 | 2026-12-09 | Francisco Garcia Martinez | RN-006 y RN-036: toro desde los 24 meses, para que coincida con 2 dientes |
| 0.58 | 2026-12-09 | Francisco Garcia Martinez | RF-014 y RF-043: la importación y la compra usan las tres formas de edad y el control de RN-036 |
| 0.59 | 2026-12-09 | Francisco Garcia Martinez | RN-013: la caravana electrónica es única del animal y no se reemplaza; solo se corrige si se cargó mal (decisión del alumno) |
| 0.60 | 2026-12-09 | Francisco Garcia Martinez | Nueva RN-037 (anular el alta de un animal y deshacer una baja); RF-049 la referencia |
| 0.61 | 2026-12-09 | Francisco Garcia Martinez | Edad, raza, pelaje y cómo nació (por defecto servicio natural) obligatorios en el alta (RF-005, RN-035); "monta" pasa a "servicio natural" (RF-005, RF-022, RN-004, alcance); RF-014 con los mismos obligatorios y reglas que el alta (decisión del alumno) |
| 0.62 | 2026-12-09 | Francisco Garcia Martinez | RN-013: la caravana se cambia desde Editar; la ficha es solo de lectura |
| 0.63 | 2026-12-10 | Francisco Garcia Martinez | RN-037: anular el alta se elige como motivo "Se cargó por error" en Dar de baja, sin contar como baja |
| 0.64 | 2026-12-10 | Francisco Garcia Martinez | RN-037: al anular el alta se anulan también los eventos del animal, sin tocar al resto de sus jornadas |
| 0.65 | 2026-12-10 | Francisco Garcia Martinez | RF-016 y RF-017: sin vacunas ni desparasitaciones sueltas desde la ficha; el animal que faltó se suma a la jornada ya cargada (RN-027) |
| 0.66 | 2026-12-10 | Francisco Garcia Martinez | RF-008: la búsqueda por caravana incluye la electrónica |
| 0.67 | 2026-12-10 | Francisco Garcia Martinez | RN-034 y RF-052: los sin identificar se calculan de un conteo del total de cabezas (conteo − con caravana); entre conteos se ajustan solos; pestaña en Animales (decisión del alumno) |
| 0.68 | 2026-12-11 | Francisco Garcia Martinez | RN-034: un evento con fecha igual o anterior al último conteo no mueve el número; RN-034 y RF-052: al contar menos que lo esperado, aviso y observación obligatoria (decisión del alumno) |
| 0.69 | 2026-12-11 | Francisco Garcia Martinez | RF-052: el total de cabezas, los con caravana, los sin identificar y el último conteo se ven arriba del listado de animales; el historial, en su pestaña |
| 0.70 | 2026-12-11 | Francisco Garcia Martinez | RF-008: filtro por pelaje |
| 0.71 | 2026-12-11 | Francisco Garcia Martinez | RF-026, RN-018 y RN-014: el destete es una jornada con la cantidad de terneros, sin trazabilidad por animal; RF-015: solo la venta elige animales con caravana (decisión del alumno); RN-003 sin el destete |
| 0.72 | 2026-12-11 | Francisco Garcia Martinez | RN-006: la jornada de castración pasa a novillito a los terneros con caravana que incluye, con el cambio en su ficha (decisión del alumno) |
| 0.73 | 2026-12-11 | Francisco Garcia Martinez | RF-015: en las jornadas, cada caravana puede ser la de número o el chip |
| 0.74 | 2026-12-12 | Francisco Garcia Martinez | RF-008: el listado muestra el principio de las observaciones |
| 0.75 | 2026-12-12 | Francisco Garcia Martinez | "Perdió la caravana" deja de ser una baja: es una marca del animal, que sigue activo con su historia y vuelve a la normalidad al cambiarle la caravana (RF-006, RF-007, RN-021, RN-034, RN-037; decisión del alumno) |
| 0.76 | 2026-12-12 | Francisco Garcia Martinez | RF-008: búsqueda por señas en las observaciones |
| 0.77 | 2026-12-12 | Francisco Garcia Martinez | RF-008: búsqueda y filtros sobre todos los animales, combinados y paginados |
| 0.78 | 2026-12-12 | Francisco Garcia Martinez | La jornada de castración pasa a llamarse yerra y registra también la cantidad de vaquillonas (RN-006; decisión del alumno, supuesto a validar); RN-005: la castración se registra en la yerra |
| 0.79 | 2026-12-12 | Francisco Garcia Martinez | Nueva categoría ternero capado (macho castrado hasta los 12 meses): la yerra pasa al ternero con caravana a ternero capado y a los 12 meses pasa solo a novillito, que queda de 12 a 24 meses (RN-006, RN-036, RF-010; decisión del alumno) |
| 0.80 | 2026-12-12 | Francisco Garcia Martinez | RF-013: la madre se busca por caravana de número o chip y tiene que existir y ser hembra; si no, no deja guardar |
| 0.81 | 2026-12-12 | Francisco Garcia Martinez | RF-042: el reingreso también se registra desde la ficha del animal dado de baja, buscándolo en el listado |
