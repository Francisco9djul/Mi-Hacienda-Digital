# Historias de Usuario

> Anexo 1, punto 1 de la guía de la cátedra. Cada historia de usuario (HU) corresponde a un requisito funcional con el mismo número (HU-05 ↔ RF-005) y a un caso de prueba (CP-005).

**Formato:** *Como* [rol], *quiero* [acción], *para* [beneficio].
**Prioridad (MoSCoW):** **M** = Must (imprescindible), **S** = Should (importante), **C** = Could (deseable, se hace si sobra tiempo).
**Estimación:** puntos de historia (1, 2, 3, 5, 8).

## Índice por módulo

- [M1 — Usuarios y seguridad](#m1--usuarios-y-seguridad) (HU-01 a HU-04, HU-49 y HU-50)
- [M2 — Animales](#m2--animales) (HU-05 a HU-15, HU-41 a HU-43, HU-45, HU-46, HU-52 y HU-54)
- [M3 — Sanidad](#m3--sanidad) (HU-16 a HU-20, HU-38, HU-40, HU-44, HU-47 y HU-51)
- [M4 — Reproducción](#m4--reproducción) (HU-21 a HU-27)
- [M5 — Reportes](#m5--reportes) (HU-28 a HU-34, HU-39 y HU-48)
- [M6 — Configuración](#m6--configuración) (HU-35 a HU-37)

---

## M1 — Usuarios y seguridad

### HU-01 — Iniciar y cerrar sesión
**Como** usuario registrado, **quiero** ingresar con mi email y contraseña, **para** acceder a los datos del establecimiento de forma segura.
- RF-001 · Prioridad **M** · 2 pts
- **Criterios de aceptación:**
  - Con credenciales válidas, ingreso al tablero de inicio.
  - Con credenciales inválidas, veo "Email o contraseña incorrectos" sin que se indique cuál de los dos falló.
  - Después de 5 intentos fallidos seguidos, la cuenta se bloquea 15 minutos.
  - Puedo cerrar sesión desde cualquier pantalla.
  - Un usuario deshabilitado no puede ingresar.

### HU-02 — Recuperar contraseña
**Como** usuario, **quiero** recuperar mi contraseña si me la olvido, **para** no quedarme sin acceso.
- RF-002 · Prioridad **S** · 3 pts
- **Criterios de aceptación:**
  - Ingreso mi email y recibo un enlace de recuperación válido por 1 hora.
  - El mensaje es el mismo exista o no el email, para no revelar qué cuentas existen.
  - El administrador también puede asignar una contraseña temporal a otro usuario.

### HU-03 — Gestionar usuarios
**Como** administrador, **quiero** crear, modificar y deshabilitar usuarios y asignarles un rol, **para** controlar quién accede y qué puede hacer.
- RF-003 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - Puedo crear un usuario con nombre, email y rol (Administrador, Peón o Consulta).
  - El email es único.
  - Puedo deshabilitar un usuario sin borrarlo.
  - No puedo deshabilitarme a mí mismo si soy el único administrador.

### HU-04 — Auditoría de operaciones críticas
**Como** administrador, **quiero** ver quién hizo cada baja, anulación o cambio de usuarios, **para** tener control sobre los datos.
- RF-004 · Prioridad **S** · 2 pts
- **Criterios de aceptación:**
  - Cada operación crítica registra usuario, fecha y hora, acción, registro afectado y motivo (si corresponde).
  - Puedo filtrar la auditoría por fecha, usuario y tipo de acción.
  - Los registros de auditoría no se pueden modificar ni eliminar.

### HU-49 — Anular un registro o una jornada
**Como** administrador, **quiero** anular una jornada completa o el registro de un animal, **para** corregir lo que se cargó mal sin perder el rastro.
- RF-049 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - Puedo anular toda una jornada desde su detalle, o el registro de un solo animal desde la jornada o desde su ficha.
  - Para anular tengo que indicar el motivo.
  - El registro anulado sigue visible en el historial, tachado y con su motivo, pero no cuenta en stock, alertas ni reportes.
  - Solo el administrador puede anular (RN-011), y cada anulación queda en la auditoría con usuario, fecha y motivo.
  - Antes de anular una jornada veo a cuántos animales afecta y tengo que confirmar.
  - Desde **Dar de baja**, con el motivo "Se cargó por error (anular el alta)", puedo **anular el alta** de un animal que no existe (por ejemplo, cargado dos veces con caravanas distintas por error de tipeo): si tiene eventos, se anulan con él (solo su registro en cada jornada). Deja de contar en stock y reportes, su caravana queda libre y, si era del campo, vuelve +1 a los sin identificar. No cuenta como baja ni aparece en los reportes de bajas (RN-037).
  - Puedo **deshacer una baja** mal hecha: el animal vuelve a activo y la baja queda anulada en su historial. Si el animal volvió de otro campo propio, uso el reingreso (RN-037).

### HU-50 — Trabajar según los permisos de mi rol
**Como** administrador, **quiero** que cada usuario vea y haga solo lo que corresponde a su rol, **para** que nadie cambie o borre lo que no debe.
- RF-050 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - Cada rol tiene los permisos de la [matriz](roles-y-permisos.md).
  - El usuario no ve los botones de las acciones que no puede hacer: Consulta solo lee, y Peón no anula ni da de baja.
  - Si intenta entrar a una pantalla sin permiso, ve un mensaje claro y no los datos.
  - El servidor rechaza las operaciones sin permiso aunque se intente saltear la pantalla (RNF-007).

## M2 — Animales

### HU-05 — Dar de alta un animal
**Como** productor, **quiero** registrar un animal con su caravana y datos básicos, **para** tenerlo identificado en el sistema.
- RF-005 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - Campos obligatorios: caravana, categoría, origen (del campo o comprado), edad, raza, pelaje y cómo nació (viene elegido servicio natural). Solo se registran animales con caravana (RN-001). El sexo se elige solo si la categoría es ternero (la categoría es una sola y el sexo dice si es ternero o ternera); en las demás sale de la categoría, igual que la castración (el ternero capado, el novillito y el novillo están castrados; el torito y el toro, no). La edad la cargo eligiendo cómo la sé: fecha de nacimiento, edad aproximada (años y meses) o por los dientes, con un estado de la boca que da una edad estimada (RN-035). Opcionales: madre (si la conozco) y observaciones. Debajo de la madre elijo cómo nació: **por servicio natural**, con el padre (un toro del campo) si lo sé, o **por inseminación**, donde puedo anotar, si los sé, el nombre del toro y el establecimiento, y una observación. Así distingo si el animal es hijo de un toro mío o de un toro de cabaña.
  - La edad y, si la cargué por los dientes, el estado de la boca se actualizan solos con el tiempo: una vaca cargada con boca llena (4 años), al año figura con 5 años y rasamiento de pinzas (RN-035).
  - La edad tiene que coincidir con la categoría (RN-036): por los dientes solo veo los estados de la categoría (en un novillito, diente de leche o 2 dientes), y si pongo una edad que no corresponde (un novillito de 8 años), me avisa, me ofrece cambiar a la categoría correcta y no me deja guardar.
  - Si la caravana ya existe en un animal activo, el sistema avisa y no deja guardar (RN-001).
  - Elijo qué caravana tiene: **de número** (la tradicional), **electrónica** (chip) o **las dos** (el binomio), y aparece el campo de cada una (RN-013).
  - En la de número escribo solo el número del animal (B092): el código de mi establecimiento (AB123) lo pone el sistema desde la configuración. Si el animal viene de otro campo, toco "¿Viene de otro campo?" y escribo también el código de ese campo. La caravana se ve siempre completa (AB123 B092).
  - Si cambio el código del establecimiento en la configuración, las caravanas que ya cargué no cambian.
  - El número del animal tiene que ser 1 letra y 3 números, y el del chip, 15 números; si no, me avisa con un ejemplo.
  - Al guardar, se abre la ficha del animal.
  - La raza viene preseleccionada en Aberdeen Angus, la raza del establecimiento, y se puede cambiar.
  - Cargo los animales de a uno (los terneros que caravaneo para vender, también en la carga rápida, HU-54). Si el origen es "del campo", cada animal resta 1 a los **animales sin identificar** y el sistema me muestra cuántos quedan. Si no alcanzan, me avisa ("no quedan animales sin identificar, revisá la cantidad") y me deja guardar (RN-034). Un animal comprado no los cambia.
  - El animal empieza su historial con el alta: no hereda lo que se le aplicó cuando estaba sin identificar.

### HU-06 — Modificar datos de un animal
**Como** productor, **quiero** corregir los datos de un animal, **para** mantener la información correcta.
- RF-006 · Prioridad **M** · 1 pt
- **Criterios de aceptación:**
  - La ficha solo muestra los datos: todas las modificaciones se hacen en **Editar**, para no confundir ver con cambiar.
  - En **Editar** corrijo los datos mal cargados: categoría (solo si se cargó mal; si el animal cambió de categoría, uso Cambiar categoría), sexo del ternero, edad, raza, pelaje, cómo nació y observaciones. El control de edad y categoría es el mismo que en el alta (RN-036). No edito el historial de eventos ni el origen (ya restó de los sin identificar). La caravana y la madre (RN-025) se cambian con su botón, en la misma pantalla. Cada cambio queda en la auditoría.
  - En Editar, con **Cambiar** en la caravana de número, elijo por qué: **se cargó mal escrita** (se corrige el número y no queda como anterior) o **le pusieron una caravana nueva** (recaravaneo, por ejemplo una vaca comprada a la que le pongo la caravana del campo cuando se le vence la suya: cargo la fecha y la anterior queda en su historial). En los dos casos se valida que no la tenga otro animal activo (RN-001, RN-013).
  - Si un animal **perdió la caravana**, lo marco desde su ficha con la fecha ("Perdió la caravana"): no es una baja, sigue activo con su historia, no cambia los sin identificar y en la ficha y el listado aparece la marca. Lo reconozco por sus observaciones. Cuando lo recaravaneo, cambio la caravana en Editar ("Le pusieron una caravana nueva") y vuelve a la normalidad; si la caravana aparece, uso "La encontré" (RN-021).
  - En Editar puedo **agregarle la caravana electrónica** a un animal que solo tenía la de número, con la fecha en que se la puse: queda con las dos. El chip es único del animal y no se reemplaza: si lo cargué mal escrito, lo corrijo con **Corregir** al lado del número, y el cambio queda en la auditoría (RN-013).
  - Un animal dado de baja no puede editarse; si la baja estuvo mal, el administrador la deshace (RN-037).

### HU-07 — Dar de baja un animal
**Como** administrador, **quiero** registrar que un animal salió del rodeo y por qué, **para** que el stock sea real sin perder su historia.
- RF-007 · Prioridad **M** · 2 pts
- **Criterios de aceptación:**
  - Indico fecha y motivo: venta, muerte, traslado a otro campo propio u otro. Si es muerte, puedo cargar la causa si la conozco.
  - Si es venta, puedo cargar el peso. Para vender varios animales juntos uso la jornada de venta (HU-15).
  - El animal deja de contarse en el stock desde esa fecha. Perder la caravana no es una baja (HU-06).
  - Su ficha e historial siguen consultables (RN-002).
  - La baja queda registrada en la auditoría.

### HU-08 — Buscar y filtrar animales
**Como** productor, **quiero** encontrar rápido un animal o un grupo, **para** consultar o cargar datos.
- RF-008 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - Busco por caravana (total o parcial), de número o electrónica (por ejemplo, el final del chip), desde un buscador visible en todas las pantallas.
  - Filtro por categoría, sexo, raza, pelaje y estado (activo o baja).
  - El listado muestra la cantidad de resultados y se puede exportar (RF-033).
  - Cada fila muestra el principio de las observaciones del animal, cortado con "…" si es largo; el texto completo se ve al pasar el mouse o en la ficha. Me sirve para reconocer un animal por sus señas, por ejemplo uno que perdió la caravana.
  - Busco por señas escribiendo una parte de la observación (por ejemplo, "blanca" encuentra "Cara blanca…" y "mancha blanca en la ubre"), sin importar mayúsculas ni tildes: el listado se filtra mientras escribo y resalta lo encontrado.
  - La búsqueda y los filtros abarcan **todos** los animales, no solo los de la página que estoy viendo, y se combinan entre sí (por ejemplo, "blanca" + Vacas + Activos). El contador muestra el total de coincidencias y, si son muchas, se paginan sin perder la búsqueda al pasar de página.

### HU-09 — Ver la ficha completa de un animal
**Como** productor, **quiero** ver en una sola pantalla todo lo que le pasó a un animal, **para** decidir qué hacer con él.
- RF-009 · Prioridad **M** · 5 pts
- **Criterios de aceptación:**
  - La ficha muestra los datos básicos, la edad calculada, la categoría y el estado.
  - Tiene pestañas para Sanidad, Reproducción, Pesadas y Cambios de categoría, ordenadas por fecha (la más reciente primero).
  - Muestra las alertas activas del animal, por ejemplo "en período de retiro hasta 20/11/2026" o "sin desparasitar contra piojo" (RN-027).
  - En hembras, muestra el estado reproductivo actual (vacía, servida, preñada con período de parición esperado) y sus crías.

### HU-10 — Cambiar la categoría de un animal
**Como** productor, **quiero** que el sistema me sugiera los cambios de categoría y poder aplicarlos, **para** tener el stock por categoría al día.
- RF-010 · Prioridad **S** · 3 pts
- **Criterios de aceptación:**
  - Puedo cambiar la categoría manualmente, con fecha.
  - El sistema lista los animales cuya categoría sugerida difiere de la actual (por ejemplo, vaquillona con parición → vaca) y permite aplicar el cambio en bloque.
  - Cada cambio queda en el historial del animal.
  - Pasan solos de categoría, y el cambio queda en su historial como automático (RN-036): el ternero que supera los 12 meses, a vaquillona (hembra) o a torito (macho sin castrar), y el ternero capado, a novillito; el novillito y el torito que superan los 24 meses, a novillo y a toro. El paso a vaca (primer parto) se sugiere.

### HU-11 — Mover animales entre potreros *(excluida de la v1.0)*
**Como** productor, **quiero** registrar que moví animales de un potrero a otro, **para** saber dónde está cada uno.
- RF-011 · **Excluida de la v1.0** · 2 pts
- El productor mueve la hacienda muy seguido, pero no le interesa saber en qué potrero está cada animal (entrevista, pregunta 20). Se conserva como referencia por si lo pide más adelante.
- **Criterios de aceptación:**
  - Puedo mover uno o varios animales (por jornada, RF-015) indicando potrero destino y fecha.
  - El potrero actual del animal se actualiza y el movimiento queda en su historial.

### HU-12 — Registrar pesadas
**Como** productor, **quiero** registrar el peso de los animales, **para** seguir su evolución.
- RF-012 · Prioridad **S** · 2 pts
- **Criterios de aceptación:**
  - Registro peso (kg) y fecha, individual o por jornada.
  - Hoy el productor pesa en la venta: el peso de venta también aparece como pesada en la ficha.
  - La ficha muestra las pesadas y la ganancia diaria promedio entre la última y la anterior.

### HU-13 — Registrar la genealogía
**Como** productor, **quiero** indicar la madre y el padre de un animal, **para** conocer su origen.
- RF-013 · Prioridad **S** · 2 pts
- **Criterios de aceptación:**
  - La madre se elige entre las hembras del establecimiento, activas o dadas de baja: escribo su caravana de número (o solo el número, si es del campo) o su chip, y el sistema me muestra cuál es. Si no hay ningún animal con esa caravana o chip, o si es un macho, me avisa y no me deja guardar. Lo mismo al corregirla.
  - El padre, si se conoce, es un toro del establecimiento. Con los toros en grupo normalmente queda desconocido.
  - Madre y padre son opcionales: el productor a veces los anota y a veces no.
  - Al nacer por parición, la genealogía se completa sola (RN-005).
  - Si la madre se anotó mal, puedo corregirla indicando el motivo; el cambio queda auditado (RN-025).

### HU-14 — Importar animales desde una planilla
**Como** productor, **quiero** cargar mi rodeo actual desde una planilla Excel, **para** no tener que cargar animal por animal.
- RF-014 · Prioridad **M** · 5 pts
- **Criterios de aceptación:**
  - Puedo descargar una planilla modelo, y la pantalla explica cada columna: cuáles son obligatorias (las mismas que en el alta), qué valores acepta y sus reglas (RF-014).
  - Al subir la planilla, veo una vista previa con las filas válidas y las que tienen errores (caravana repetida, mal escrita o faltante; categoría inexistente; falta un dato obligatorio, como el sexo de un ternero o el pelaje; sexo que contradice la categoría; fecha inválida; edad o dientes que no coinciden con la categoría según RN-036), indicando la fila y el motivo.
  - Puedo confirmar la importación solo de las filas válidas.
  - Las razas y categorías que no existen se pueden crear desde la misma pantalla.

### HU-15 — Cargar una jornada para varios animales
**Como** productor, **quiero** elegir varios animales y cargarles el mismo evento de una vez, **para** pasar rápido al sistema lo que anoté en la manga.
- RF-015 · Prioridad **M** · 8 pts
- **Criterios de aceptación:**
  - Selecciono animales por filtro (categoría, sexo), por selección en el listado o **escribiendo o pegando una lista de caravanas**. La vacunación no usa caravanas: se elige por categoría (HU-16).
  - Las caravanas inexistentes se informan antes de confirmar.
  - Tipos de jornada: vacunación, desparasitación, enfermos, análisis, tacto, servicio, **yerra** (castración), **venta**, **compra**, pesada y alimentación.
  - La **yerra** (castración) se carga en pasos, como la vacunación: primero la fecha, el **total de terneros castrados**, la **cantidad de vaquillonas que hay** (solo como dato) y una observación; después, las caravanas de los que **tienen caravana**; al final confirmo el resumen. Los demás (total menos los con caravana) quedan solo como cantidad en la jornada (RN-034) y, al caravanearlos, los doy de alta como terneros capados (o novillitos, si ya tienen un año). Los con caravana quedan con la castración en su ficha y pasan solos a ternero capado y, al cumplir 12 meses, a novillito (RN-006); si incluyo un animal que no es ternero macho, el sistema me avisa y no lo deja guardar. Al **corregir la yerra** puedo cambiar la fecha, las cantidades, las vaquillonas, la observación y también **agregar o sacar terneros con caravana**: el que agrego pasa a ternero capado y el que saco vuelve a ternero. Los tratamientos se cargan con el animal enfermo (HU-38).
  - En la jornada de venta elijo el **tipo de venta**: **de terneros** o **general**. En la venta general (por ejemplo, 8 vacas viejas) agrego cada animal por su caravana o su chip y veo su categoría, edad y último tacto; queda dado de baja con toda su historia. Al guardar cualquiera de las dos veo el registro de la venta, con sus datos y sus animales, y lo puedo corregir o anular.
  - En la venta solo elijo animales con caravana: los que no la tienen primero los doy de alta (HU-05 o, los terneros, en la carga rápida, HU-54). Los terneros los elijo por rango de chips de la caravana electrónica (sexo, desde, hasta y los que salteo) y el sistema me muestra los rangos que quedan para vender (RN-038). Un ternero con un chip fuera de los rangos, u otro animal, lo agrego suelto por su chip o caravana. Los terneros sin caravana de la yerra son solo una cantidad.
  - En la jornada de venta cargo la fecha, la cantidad y los **kilos totales del lote**: cada animal queda con el peso promedio (RN-020). Los animales se dan de baja por venta. Los datos comerciales se cargan en el mismo paso (HU-41).
  - Para tacto, pesada y venta puedo cargar un valor distinto por animal en una tabla.
  - Al confirmar, se crea un evento por animal, todos vinculados a la misma jornada.

### HU-41 — Registrar los datos de la venta y el cobro
**Como** productor, **quiero** anotar a quién vendí, los kilos, el precio por kilo, el total y cuándo cobro, **para** tener las ventas en un solo lugar y no olvidarme de ningún cobro.
- RF-041 · Prioridad **S** · 5 pts
- **Criterios de aceptación:**
  - En la jornada de venta cargo comprador, kilos del lote, precio por kilo en pesos, el dólar del día si quiero, % de comisión y gastos. El sistema calcula el peso promedio y el bruto y el neto en pesos; si cargué el dólar, también el precio por kilo y los totales en dólares (RN-020).
  - Cargo una o más cuotas de cobro (por ejemplo, 50 % a 30 días y 50 % a 60 días) y marco cada una como cobrada (RN-026).
  - Veo un listado de las ventas del período (cabezas, kilos, bruto y neto) con las cuotas pendientes y vencidas.
  - Si algún animal de la venta está en período de retiro, el sistema me avisa cuál y cuántos días le quedan, pero me deja confirmar la venta (RN-009).

### HU-42 — Registrar el reingreso de un animal
**Como** productor, **quiero** volver a dar de alta un animal que había mandado a otro de mis campos, **para** no perder su historia.
- RF-042 · Prioridad **S** · 2 pts
- **Criterios de aceptación:**
  - Si cargo una caravana que pertenece a un animal dado de baja por traslado, el sistema me ofrece registrar el reingreso.
  - También puedo buscar al animal en Animales (estado "Dados de baja"), entrar a su ficha y registrar el reingreso desde ahí, con la fecha en que volvió y una observación.
  - El animal vuelve a estar activo con su historia y el reingreso queda con fecha en la ficha (RN-019).
  - No se puede reingresar un animal dado de baja por venta o muerte.

### HU-43 — Registrar una compra de animales
**Como** productor, **quiero** dar de alta de una vez las vacas que compré y anotar a quién se las compré y cuánto pagué, **para** no cargarlas una por una y tener el costo de la reposición.
- RF-043 · Prioridad **S** · 5 pts
- **Criterios de aceptación:**
  - Cargo fecha, vendedor, cantidad, kilos (opcional), precio por kilo o por cabeza y fecha de pago. El sistema calcula el total.
  - Cargo las caravanas de los animales (la de número, con su código de establecimiento de origen, y la electrónica si la tienen, en dos columnas), la categoría y la edad (aproximada, por los dientes o con la fecha, RN-035). Si la edad no coincide con la categoría, la fila queda marcada y no puedo confirmar (RN-036). Todos quedan con origen "Comprado".
  - Si compro vacas con su ternero al pie, cargo las vacas con su caravana e indico cuántos terneros sin caravana vinieron: suman a los animales sin identificar (RN-034).
  - Puedo anotar la forma de pago (por ejemplo, cheque).
  - La compra aparece en el reporte de ventas y compras.

### HU-45 — Apartar animales para vender o descartar
**Como** productor, **quiero** marcar los animales que aparto para vender o descartar, **para** tenerlos a mano cuando cargue la venta.
- RF-045 · Prioridad **S** · 2 pts
- **Criterios de aceptación:**
  - Marco uno o varios animales como apartados para venta o para descarte, con fecha y motivo (por ejemplo, "vacía", "vieja", "no parió").
  - Veo la lista de apartados y puedo filtrar el listado de animales por esa marca.
  - Desde la lista inicio una jornada de venta con esos animales ya elegidos.

### HU-46 — Registrar la alimentación y las reservas
**Como** productor, **quiero** anotar lo que le doy de comer al rodeo y cuántos rollos me quedan, **para** no tener que llevarlo en el cuaderno.
- RF-046 · Prioridad **C** · 3 pts
- **Criterios de aceptación:**
  - Registro la fecha, a quién (todo el rodeo o un grupo) y qué recibió: rollos (cantidad), silo o una parcela de avena o maíz.
  - El sistema descuenta los rollos del stock y muestra cuántos quedan ("quedan 9 rollos").
  - Puedo cargar la entrada de rollos o silo al stock.

### HU-52 — Ver los animales sin identificar y cargar el conteo de cabezas
**Como** productor, **quiero** ver cuántos animales sin caravana tengo y cargar el total cuando cuento la hacienda, **para** que el total del sistema coincida con el que cuento en el campo.
- RF-052 · Prioridad **M** · 2 pts
- Decisión del alumno (2026-12-08; conteo del total, 2026-12-10). ⚠️ Supuesto — a validar con el productor.
- **Criterios de aceptación:**
  - Veo un único número de animales sin identificar, sin categoría, en el tablero, en el stock y arriba del listado de Animales, junto con el total de cabezas, los que tienen caravana y el último conteo (RN-034). En la pestaña **Sin identificar** del listado veo su historial.
  - Veo el historial de cambios: fecha, cambio (+1, −3…), motivo (parición, alta, compra, muerte, conteo) y quién lo hizo.
  - Al cargar el conteo, el sistema me recuerda registrar antes todo lo que pasó hasta ese día (partos, caravaneos, ventas, compras, traslados y muertes), y que lo cargue cuando el total del sistema no coincide con el del campo.
  - Si soy administrador, cargo el **total de cabezas que conté**, con la fecha, y el sistema calcula los sin identificar (por ejemplo, conté 191 y hay 174 con caravana: quedan 17, y me muestra la diferencia con lo que esperaba). Queda en la auditoría.
  - Si cargo menos cabezas que las que tienen caravana, no me deja guardar y me avisa que revise si falta cargar alguna baja.
  - Si cargo menos cabezas que las que esperaba el sistema, me avisa cuántas faltan y me pregunta si las conté bien. Si no, vuelvo a contar; si las conté bien, tengo que escribir por qué hay menos para poder guardar.
  - Entre un conteo y otro, el número se ajusta solo con los partos, las compras, las altas y las muertes.
  - Si cargo un parto, una compra o una muerte con fecha igual o anterior al último conteo, el número no cambia, porque ese conteo ya lo incluía: queda en el historial como "ya incluido en el conteo".
  - Nunca queda en negativo: si una carga lo dejaría por debajo de 0, el sistema avisa y queda en 0.

### HU-54 — Cargar rápido los terneros que caravaneo para vender
**Como** productor, **quiero** dar de alta de una vez los terneros que caravaneo para vender, solo con el chip de la caravana electrónica y el sexo, **para** no cargarlos de a uno cuando son 50.
- RF-054 · Prioridad **M** · 3 pts
- Decisión del alumno (2026-12-14). ⚠️ Supuesto — a validar con el productor.
- **Criterios de aceptación:**
  - Cargo la fecha del caravaneo y uno o más rangos de chips: sexo, raza, desde y hasta (por ejemplo, machos Aberdeen Angus 032000000001010 a 034 y hembras 032000000001035 a 060). La raza se aplica a todos los terneros del rango; si en el medio hay otra raza, lo parto en dos rangos. El desde lo escribo completo; el hasta, solo con los últimos 3 números, porque los chips son correlativos, y debajo veo el chip completo (RN-038).
  - Si una caravana del rango se rompió o se perdió, pongo su chip en **Saltear** y no se carga.
  - El sistema me sugiere el desde: el chip que sigue al último que cargué, o al hasta del rango anterior.
  - Veo la lista de terneros que se van a cargar. Si alguno tiene un chip fuera de los rangos, lo agrego aparte con su sexo.
  - Si un chip ya está cargado en otro animal, o se repite, el sistema me lo marca y no me deja guardar.
  - Veo el resumen (por ejemplo, 24 terneros + 26 terneras = 50) y cuánto bajan los sin identificar; si no alcanzan, me avisa y quedan en 0 (RN-034).
  - Los terneros entran como Ternero o Ternera, con la raza de su rango y nacidos en el campo, sin pelaje ni madre ni caravana de número; los puedo completar después en Editar animal.
  - Después los vendo por tandas en la jornada de venta, eligiéndolos por rango (HU-15).

## M3 — Sanidad

### HU-16 — Registrar vacunaciones
**Como** productor, **quiero** registrar las vacunas aplicadas, **para** tener el historial sanitario y cumplir el calendario.
- RF-016 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - Elijo la vacuna y, por cada frasco, el **laboratorio**, la **serie** (de las guardadas, HU-51, o una nueva) y su **vencimiento**. Si se terminó un frasco y abrí otro de otra serie, aunque sea de otro laboratorio, agrego la segunda serie en la misma jornada. Para el plan cuenta igual, sea del laboratorio que sea.
  - Elijo una, varias o **todas las categorías**, con la **fecha** de la jornada.
  - Si una categoría la vacuné otro día (por ejemplo, vacas el 08/10 y vaquillonas el 09/10), la cargo en otra jornada; al guardar puedo empezar la siguiente con la misma vacuna, serie y vencimiento.
  - La vacuna queda registrada para todos los animales de esas categorías (RN-023): no tengo que cargar caravanas.
  - Si en una categoría ya vacuné a una parte, veo cuántos faltan ("3 pendientes de 92") y cuáles son, y la vacuna se registra solo a esos (RN-023).
  - Si sé cuáles no pasaron por la manga, cargo sus **caravanas**, sin más datos: cada una va en su propio campo y agrego otro cuando lo necesito, tantos como quiera. Si hay más de un campo, puedo quitar el que no corresponda.
  - Al cargar cada caravana, el sistema me avisa si no existe, si no es de las categorías elegidas o si ya la cargué.
  - Si no me acuerdo de la caravana, cargo el animal por **categoría** y, si quiero, con **pelaje**, **observación** y **cantidad** (1 por defecto), para reconocerlo después; por ejemplo, "vaca, colorada, la que estaba renga" (RN-027). No puedo poner más de los que hay en esa categoría.
  - Si faltaron varios sin ningún dato, cargo una sola fila (por ejemplo, "3 vacas") y más adelante le agrego el detalle a cada una.
  - Todo animal que no se vacunó me queda con un **aviso**, esté identificado o no, hasta que lo resuelvo (HU-47).
  - No se carga la dosis. No vacuno animales sueltos desde la ficha: si uno no pasó por la manga (estaba apartado, enfermo) y lo vacuno después, lo **sumo a la jornada** ya cargada, con la fecha en que se le aplicó y la serie de la jornada u otra, y cuenta para el plan (RN-027). Lo mismo con las desparasitaciones.
  - No elijo la dosis: el sistema sabe si a cada animal le toca la 1.ª o la 2.ª y me muestra cuántos de cada una (RN-015).
  - Si la fecha está fuera de la ventana del plan, la vacuna igual cuenta para esa campaña y queda marcada como adelantada o fuera de término (RN-031). Si es una vacuna extra (por ejemplo, por un brote), marco "Es una vacuna extra (no cuenta para el plan)": queda anotada y el plan me sigue avisando cuando toque.
  - Si la serie ya estaba vencida a la fecha de vacunación, el sistema me avisa; si guardo igual, queda marcada como "serie vencida" en el historial (RN-033).
  - Si cargo una 2.ª dosis antes de lo que pide el plan, el sistema me avisa y puedo guardarla igual (RN-032).
  - Puedo indicar **además, cuántos animales sin identificar** se vacunaron (por ejemplo, los terneros al pie). No pueden ser más de los que hay. Quedan en la jornada y en la cobertura como una línea aparte, sin ficha, y no se les heredan al darlos de alta (RN-023, RN-034).

### HU-17 — Registrar tratamientos y desparasitaciones
**Como** productor, **quiero** registrar el tratamiento de cada animal enfermo con su período de retiro, y desparasitar al rodeo por categoría, **para** saber qué animales no se pueden vender todavía.
- RF-017 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - El tratamiento es **individual** y pertenece a un animal enfermo (HU-38, RN-030): lo cargo junto con el caso o después, en Sanidad, con el botón "Tratar", con producto, dosis, duración y fecha de inicio. Puedo agregar más de uno.
  - Al guardar puedo pedir que me avise para revisarlo en una cantidad de días (HU-44).
  - La desparasitación es **masiva**: elijo una, varias o todas las categorías, con la fecha de la jornada; si alguna fue otro día, va en otra jornada (RN-023). Los que no pasaron por la manga los cargo igual que en la vacunación: por una o varias caravanas, o por categoría con pelaje, observación y cantidad si no me acuerdo de cuáles son. Todos me quedan con aviso hasta que los resuelvo (RN-027, HU-47).
  - El período de retiro se completa desde el producto y puede modificarse.
  - El animal queda marcado como "no apto para venta o faena" hasta que termina el retiro, y veo cuántos días le quedan; vale también para las desparasitaciones y las vacunas con retiro (RN-009). Si no está identificado, el sistema me avisa que no puede controlarlo.
  - En una desparasitación indico contra qué es (internos, mosca, piojo, sarna) y el producto con su forma de aplicación (inyectable, pour-on, baño).
  - En la desparasitación interna veo qué droga usé la vez anterior, para rotarla.
  - En cada categoría veo cómo está respecto del plan: pendiente, cuántas aplicaciones van ("Mosca: 1 de 3", RN-022) o, en los internos, la última vez que la desparasité.
  - Como en la vacunación, puedo indicar cuántos **animales sin identificar** se desparasitaron (RN-023).
  - En la desparasitación cargo el producto, la **serie** (de las guardadas, HU-51, o una nueva; puede ser más de una) y el **vencimiento**, obligatorios como en la vacunación, para controlar el vencimiento y rastrear un problema con el medicamento (pregunta 61). Si la serie estaba vencida, el sistema me avisa como en la vacunación (RN-033).

### HU-18 — Definir el plan sanitario anual
**Como** productor, **quiero** cargar mi calendario de vacunación por categoría, **para** que el sistema me avise lo que falta.
- RF-018 · Prioridad **M** · 8 pts
- Sube a Must: las fechas del plan sanitario son lo que más le cuesta encontrar hoy al productor (entrevista, pregunta 11).
- **Criterios de aceptación:**
  - Para cada vacuna, desparasitación o análisis indico la dosis, la ventana de meses (puede cruzar el año, por ejemplo diciembre – enero) y una o más categorías.
  - Puedo agregar condiciones opcionales: edad mínima y máxima en meses, sexo y "solo preñadas".
  - Una segunda dosis se pide solo a los animales que recibieron la primera (RN-015). Para la 2.ª indico entre cuántos días después de la 1.ª se da (por ejemplo, entre 21 y 45), y el plazo se cuenta desde la fecha en que cada animal recibió la 1.ª (RN-032).
  - Puedo dejar un ítem inactivo (por ejemplo, neumonía o la aftosa estratégica de junio) para que no genere alertas, y activarlo cuando hace falta.
  - Puedo indicar la frecuencia en años (por ejemplo, el sangrado año por medio) y una ventana de todo el año.
  - Puedo indicar cuántas aplicaciones mínimas lleva en la ventana (por ejemplo, 3 contra la mosca en verano); el pendiente muestra cuántas van (RN-022).
  - El sistema viene con el [plan sanitario de Los Álamos](../relevamiento/plan-sanitario-establecimiento.md) precargado.
  - El plan se puede copiar de un año al siguiente.

### HU-19 — Recibir alertas sanitarias
**Como** productor, **quiero** ver qué vacunas están por vencer o atrasadas, **para** no olvidarme ninguna.
- RF-019 · Prioridad **M** · 5 pts
- **Criterios de aceptación:**
  - Las alertas aparecen en el tablero de inicio, agrupadas por tipo y con la cantidad de animales.
  - Cada vencimiento tiene un solo aviso que sube de nivel: "vence en 2 meses" (60 días antes), "vence en 1 mes" (30), "última semana" (7) y "vencido" desde el día que vence hasta que lo resuelvo. Se cuenta hasta el cierre de la ventana del plan o el plazo máximo de la 2.ª dosis; si la ventana no abrió, me dice cuándo abre (RN-010).
  - Muestran: próximas dosis, dosis atrasadas, productos guardados por vencer o vencidos (HU-51), fin de retiro y los animales que no se vacunaron o desparasitaron (RN-027), con un botón para resolverlos.
  - Si el animal está identificado, el aviso muestra su caravana ("Piojo: AB123 B081 sin desparasitar"). Si no, muestra lo que anoté ("Carbunclo: 1 vaca colorada, sin identificar · la que estaba renga").
  - Un mismo animal no aparece dos veces: si tiene este aviso, no se suma a los que faltan del plan.
  - Lo que ya apliqué, aunque haya sido antes o después de la ventana, no me aparece como pendiente (RN-031).
  - La 2.ª dosis me aparece según la fecha en que cada animal recibió la 1.ª, no por los meses del plan (RN-032).
  - Las vacunas y análisis obligatorios (aftosa, carbunclo, brucelosis, raspaje de toros) se destacan.
  - Desde una alerta puedo iniciar directamente la jornada de vacunación con esos animales ya seleccionados.

### HU-20 — Consultar el historial sanitario
**Como** productor, **quiero** ver todos los eventos sanitarios de un animal o de una jornada, **para** controlar lo que se hizo.
- RF-020 · Prioridad **M** · 2 pts
- **Criterios de aceptación:**
  - En la ficha del animal veo su historial sanitario.
  - En el listado de jornadas veo cada jornada con fecha, tipo, producto y cantidad de animales, y puedo abrir el detalle.
  - Puedo buscar qué animales recibieron un producto, una marca o una serie (por ejemplo, si se enfermaron igual o si un ente regulador lo pide) y exportar el listado.

### HU-38 — Registrar animales enfermos
**Como** productor, **quiero** anotar cada vez que un animal se enferma, de qué y por qué, **para** saber cuántos terneros se me enferman de diarrea o neumonía.
- RF-038 · Prioridad **M** · 3 pts
- Lo pidió el productor: la diarrea es importante y la neumonía muy importante (entrevista, pregunta 34).
- **Criterios de aceptación:**
  - En una sola carga registro la enfermedad (diarrea, neumonía u otra del catálogo), la fecha, la causa probable y, si quiero, el tratamiento (HU-17). No tengo que cargar el animal dos veces.
  - Elijo cómo identificar a cada animal (RN-021):
    - **Por caravana:** el caso queda en su ficha y en el historial de enfermedades.
    - **Sin identificar** (por ejemplo, un ternero al pie): cargo categoría y, si quiero, pelaje y observación. No queda en ninguna ficha ni se puede identificar después, pero figura en el historial con sus tratamientos ("aplicado a 1 animal sin identificar"); por ejemplo, "ternero colorado, estaba rengo", con su fecha.
  - Puedo cargar varios animales enfermos de una vez, como jornada: cada uno va en su fila y agrego otra cuando la necesito. Si hay más de una fila, puedo quitar la que no corresponda.
  - Registro la evolución: en curso, recuperado o muerto. Si muere, se da de baja con la enfermedad como causa. Si no estaba identificado, cuenta en la mortalidad y los animales sin identificar bajan en 1 (RN-028).
  - En Sanidad veo a todos los animales enfermos en una sola grilla, con o sin tratamiento, y puedo filtrarla por identificación, tratamiento y evolución.
  - Si queda en curso, el animal figura en Pendientes como "en tratamiento". Lo finalizo en Sanidad, con la fecha y si se recuperó o murió, y el aviso de Pendientes se actualiza solo (RN-029).

### HU-40 — Registrar análisis sanitarios
**Como** productor, **quiero** registrar el raspaje de los toros y los sangrados con su resultado, **para** detectar a tiempo enfermedades venéreas y brucelosis.
- RF-040 · Prioridad **M** · 3 pts
- Sube a Must: el raspaje de los toros es obligatorio.
- **Criterios de aceptación:**
  - Registro el análisis (raspaje, sangrado u otro), la fecha, la enfermedad buscada y el resultado de cada animal (negativo, positivo o sospechoso), individual o por jornada.
  - Un resultado positivo aparece como alerta en el tablero y en la ficha del animal.
  - El plan sanitario puede incluir análisis con su ventana y frecuencia (el raspaje cada año antes del servicio; el sangrado cada año o año por medio).

### HU-44 — Recibir un aviso para revisar un animal
**Como** productor, **quiero** que el sistema me avise cuándo tengo que revisar un animal que traté, **para** no olvidarme del seguimiento.
- RF-044 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - Al cargar un tratamiento o un caso de enfermedad puedo marcar "Avisarme para revisarlo en N días" (por ejemplo, 3) y un motivo, también si el animal no está identificado: el aviso muestra sus datos.
  - También puedo crear un recordatorio suelto desde la ficha de cualquier animal.
  - El día indicado el aviso aparece en el tablero y en Pendientes, y sigue ahí hasta que lo marco como hecho (RN-024). Al marcarlo puedo crear otro.

### HU-47 — Resolver los animales que no se vacunaron o desparasitaron
**Como** productor, **quiero** identificar más adelante al animal que faltó y resolver su aviso, **para** que ninguno quede sin vacunar o desparasitar por olvido.
- RF-047 · Prioridad **M** · 5 pts
- **Criterios de aceptación:**
  - Desde el aviso o desde el detalle de la jornada veo qué anoté de ese animal: categoría, pelaje, observación y fecha de la jornada.
  - Para **identificarlo**, el sistema me muestra primero los animales de esa categoría y pelaje (por ejemplo, las vacas coloradas), y también puedo buscar cualquier caravana. Solo se puede identificar con un animal que tenga caravana (RN-027).
  - Al identificarlo, su registro de esa jornada queda como **no aplicado** y el aviso sigue, ahora con su caravana y también en su ficha: el animal todavía no se vacunó.
  - Marco **ya lo vacuné** (o desparasité) con la fecha: si está identificado, se le registra el evento; si no, solo se cierra el aviso con esa fecha.
  - Marco **no se va a vacunar** con un motivo (por ejemplo, se vendió o se murió) y el aviso se cierra.
  - Mientras siga sin identificar, puedo agregar o corregir el pelaje y la observación.
  - Cada acción queda en la auditoría (RN-027).

### HU-51 — Controlar los productos guardados y su vencimiento
**Como** productor, **quiero** que el sistema recuerde la serie y el vencimiento del producto que me sobró al vacunar o desparasitar, **para** que me avise antes de que se venza y no vacunar con un producto vencido.
- RF-051 · Prioridad **M** · 3 pts
- Pedido del productor el 2026-12-02.
- **Criterios de aceptación:**
  - La serie y su vencimiento (mes y año) los cargo en la vacunación o la desparasitación; no hay una carga aparte.
  - Al guardar la jornada, por cada serie me pregunta **¿te quedó producto?** Si digo que sí, queda guardada; si digo que no, queda terminada y no me avisa.
  - Me avisa 2 meses, 1 mes y 1 semana antes de que venza, y el día que vence; desde ese día queda como **vencido** hasta que lo marco (RN-010).
  - En Sanidad, pestaña **Productos guardados**, veo las series guardadas con su aviso. Marco **Se terminó** o **Lo descarté** y el aviso desaparece. Con un filtro veo también las terminadas y descartadas, con la fecha.
  - En el detalle de la jornada veo las series que usé, si me quedó producto de cada una y cómo está hoy (guardada, terminada o descartada).
  - La próxima vez que vacuno o desparasito con ese producto, elijo la serie entre las guardadas y el laboratorio y el vencimiento se completan solos.

## M4 — Reproducción

### HU-21 — Registrar celos
**Como** productor, **quiero** anotar un celo cuando lo veo, **para** tenerlo en el historial de la vaca.
- RF-021 · Prioridad **C** · 1 pt
- El productor no registra los celos de forma sistemática: solo si ve alguno (entrevista, pregunta 31).
- **Criterios de aceptación:**
  - Solo puedo registrar celos en hembras (RN-003).
  - Queda registrado con fecha y observaciones en el historial reproductivo.

### HU-22 — Registrar la temporada de servicio
**Como** productor, **quiero** registrar cuándo puse y saqué los toros y cuáles puse, **para** calcular los índices y saber cuándo van a parir.
- RF-022 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - Registro un solo servicio por temporada (por año), con la fecha de entrada y de salida de los toros, sus toros y una observación. El sistema no me deja cargar un segundo servicio en el mismo año.
  - Si durante la temporada cambio los toros (por ejemplo, del 1/9 al 31/10 con dos toros y del 1/11 al 31/12 con otros dos), cargo los cuatro y lo anoto en la observación.
  - No cargo las vacas en el servicio: se asocian al servicio cuando cargo el tacto (HU-23).
  - No se registra qué toro sirvió a cada vaca (RN-004).
  - Como excepción, puedo registrar un servicio individual de una vaca con un toro conocido (por ejemplo, "Don Pancho") y su fecha; el sistema calcula la fecha probable de parto.
  - La temporada se puede copiar del año anterior con las fechas actualizadas.

### HU-23 — Registrar el tacto
**Como** productor, **quiero** registrar el resultado del tacto, **para** saber qué vacas están preñadas y cuáles vacías.
- RF-023 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - En la jornada de tacto cargo solo las vacías; las demás vacas y vaquillonas quedan preñadas. Si alguna no pasó por el tacto, puedo cargar su caravana (opcional, una o varias) y queda registrado que no se tactó; no cuenta como preñada.
  - El tacto se asocia solo al servicio de la temporada (no tengo que elegirlo); para las preñadas, el sistema muestra el período de parición esperado según ese servicio (RN-008).
  - Agrego las caravanas de a una (la de número o el chip; con Enter paso a la siguiente). El sistema me dice qué animal es y me avisa si no existe, si está repetido o si no es una vaca o vaquillona, y me muestra la cuenta: vacas y vaquillonas − no pasaron − vacías = preñadas.
  - En el tacto de una vaca desde su ficha marco preñada o vacía; los meses de gestación son opcionales.

### HU-24 — Registrar pariciones
**Como** productor, **quiero** registrar el parto con el sexo y el pelaje de cada cría, **para** tener el conteo de la parición y saber cuántos animales sin identificar tengo.
- RF-024 · Prioridad **M** · 5 pts
- **Criterios de aceptación:**
  - Registro fecha, tipo de parto (normal, asistido, cesárea) y si fueron **mellizos** o **trillizos**. Por cada cría: sexo, pelaje y estado (viva o muerta).
  - El parto queda en la ficha de la madre. La cría **no se da de alta**: cada cría viva suma 1 a los animales sin identificar y veo cuántos quedan (RN-005, RN-034). Cuando la caravaneo, la doy de alta (HU-05).
  - Si la cría nace muerta, queda registrada y cuenta en la mortalidad de terneros (RN-016).
  - Si la vaca murió en el parto, lo marco y se da de baja por muerte con causa parto; queda en el reporte de pariciones.
  - Llego al parto desde Nueva jornada → Parto, escribiendo la caravana (o el chip) de la vaca, o desde su ficha, con la opción **Parto** de Registrar evento, que solo aparece en vacas y vaquillonas preñadas o paridas (estimadas). Si la caravana es de un macho, de una vaca vacía o no existe, el sistema me avisa y no sigue (RN-003).
  - Puedo cargar el parto antes o después de la fecha estimada; si la vaca ya figuraba como parida (estimada), el parto cargado la reemplaza (RN-039).
  - Si la madre era vaquillona, se sugiere pasarla a vaca.

### HU-55 — Parición estimada
**Como** productor, **quiero** que las vacas preñadas pasen solas a paridas cuando termina su gestación, **para** no tener que cargar todos los partos.
- RF-055 · Prioridad **M** · 3 pts
- Decisión del alumno (2026-12-15). ⚠️ Supuesto — a validar con el productor.
- **Criterios de aceptación:**
  - El día en que termina la gestación (salida de los toros del servicio del tacto + 283 días), las preñadas sin parto ni aborto cargado pasan a **parida (estimada)** (RN-039).
  - Las estimadas se ven aparte de las cargadas en la ficha, en Reproducción y en los reportes.
  - El parto estimado no suma crías a los animales sin identificar. Al terminar la parición, el sistema me avisa cuántos partos estimados no tienen crías cargadas para que cargue el conteo de cabezas (HU-52).
  - Si veo que una estimada parió mellizos, que la cría nació muerta o que la vaca murió, cargo su parto y reemplaza al estimado (HU-24).

### HU-25 — Registrar abortos
**Como** productor, **quiero** registrar abortos, **para** que los índices y el estado de la vaca sean correctos.
- RF-025 · Prioridad **S** · 1 pt
- **Criterios de aceptación:**
  - Lo registro en la misma pantalla del parto (Nueva jornada → Parto, o Registrar evento → Parto o aborto en la ficha): en "¿Qué pasó?" elijo **Abortó** y cargo la fecha y, si quiero, una observación con la causa probable.
  - La hembra vuelve a estado "vacía", no pasa a parida (estimada) (RN-039) y se cuenta en los índices de la temporada.
  - Si el ternero llegó a término y nació muerto no es un aborto: elijo **Parió** y marco la cría como muerta (HU-24).

### HU-27 — Recibir alertas reproductivas
**Como** productor, **quiero** saber qué vacas están por parir y cuáles quedaron vacías, **para** organizar el trabajo.
- RF-027 · Prioridad **S** · 3 pts
- **Criterios de aceptación:**
  - El tablero muestra cuándo empieza la temporada de parición, las vacas preñadas que no parieron al terminar esa temporada y las vacas vacías del último tacto.
  - Desde cada alerta veo el listado de animales y puedo exportarlo.

## M5 — Reportes

### HU-28 — Ver el stock
**Como** productor, **quiero** ver cuántos animales tengo por categoría, **para** conocer mi existencia real.
- RF-028 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - Veo una tabla por categoría (con totales por sexo) y una línea aparte con los **animales sin identificar**, que suman al total (RN-034).
  - Puedo elegir una fecha pasada y ver el stock a esa fecha.

### HU-29 — Ver los índices reproductivos
**Como** productor, **quiero** ver el % de preñez y de parición de cada temporada, **para** evaluar cómo anduvo el rodeo.
- RF-029 · Prioridad **M** · 5 pts
- **Criterios de aceptación:**
  - Elijo la temporada de servicio y veo los índices calculados según el [glosario](../00-glosario.md#índices-productivos) (RN-012).
  - Veo el conteo de la parición: terneros nacidos por pelaje y sexo (por ejemplo, "46 terneros: 19 colorados y 27 negros"), vacas paridas (cargadas y estimadas), abortos, mellizos, vacas que faltan parir y malas pariciones (terneros que nacieron muertos y vacas que murieron en el parto, RN-016).
  - Veo la comparación con temporadas anteriores (tabla y gráfico).
  - Cada índice muestra numerador y denominador, para poder controlarlo.

### HU-30 — Ver mortandad y bajas
**Como** productor, **quiero** ver cuántos animales murieron o se vendieron y por qué, **para** detectar problemas.
- RF-030 · Prioridad **M** · 2 pts
- **Criterios de aceptación:**
  - Filtro por período y veo las bajas por motivo y causa de muerte, por categoría.
  - Veo el % de mortandad del período.
  - Veo la mortalidad de terneros por temporada de parición, incluidos los que nacen muertos (RN-016).

### HU-31 — Ver la cobertura sanitaria
**Como** productor, **quiero** ver qué porcentaje del rodeo tiene cada vacuna del plan, **para** saber si cumplí.
- RF-031 · Prioridad **S** · 3 pts
- **Criterios de aceptación:**
  - Por cada producto del plan, veo los animales vacunados y pendientes de cada categoría, con el porcentaje. Los que faltaron no cuentan como vacunados, estén identificados o no ("49 de 50 · 1 sin identificar", RN-027), y cada animal cuenta una sola vez. Los animales sin identificar que se vacunaron se muestran en una línea aparte ("además, 40 sin identificar").
  - Puedo abrir el listado de pendientes.

### HU-32 — Filtrar reportes
**Como** productor, **quiero** filtrar los reportes por período y categoría, **para** analizar lo que me interesa.
- RF-032 · Prioridad **S** · 2 pts
- **Criterios de aceptación:**
  - Todos los reportes tienen los filtros disponibles para su tipo.
  - Los filtros se pueden combinar y se ve un resumen de los filtros activos.

### HU-33 — Exportar a PDF y Excel
**Como** productor, **quiero** exportar listados y reportes, **para** imprimirlos o mandarlos al contador o al veterinario.
- RF-033 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - Cada listado y reporte tiene los botones "PDF" y "Excel".
  - El PDF incluye nombre del establecimiento, fecha de emisión y filtros aplicados.
  - El PDF sale listo para imprimir en hoja A4 (el productor tiene impresora).
  - El Excel respeta los filtros y abre sin errores en Excel y LibreOffice.

### HU-34 — Tablero de inicio
**Como** productor, **quiero** ver al entrar un resumen de mi rodeo y lo que tengo pendiente, **para** saber qué hacer sin buscar.
- RF-034 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - Muestra el total de animales, el stock por categoría, los animales sin identificar y las alertas sanitarias y reproductivas.
  - Tiene botones grandes para las tareas frecuentes: nueva jornada, registrar animal y registrar parto.

### HU-48 — Ver todos los pendientes en un solo lugar
**Como** productor, **quiero** ver en una pantalla todo lo que tengo pendiente, ordenado por urgencia, **para** saber qué hacer primero.
- RF-048 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - Veo los pendientes agrupados: vencidos, última semana, este mes y próximos 2 meses (RN-010), con la cantidad de cada grupo.
  - Incluye sanidad (plan, animales que faltaron, animales en tratamiento y recordatorios), reproducción, cobros de ventas, animales apartados y reservas.
  - Puedo filtrar por tipo: sanidad, reproducción o cobros.
  - Cada pendiente tiene el botón para resolverlo: vacunar, resolver, ir a Sanidad, marcar como hecho o ver la venta.
  - Un pendiente desaparece solo cuando se carga lo que faltaba o se cierra.
  - El menú y la campana muestran cuántos pendientes hay.

### HU-39 — Ver mortalidad y enfermedades de terneros
**Como** productor, **quiero** ver qué porcentaje de terneros se murió o se enfermó de diarrea o neumonía cada temporada y por qué causas, **para** saber si el problema crece y qué lo provoca.
- RF-039 · Prioridad **M** · 5 pts
- **Criterios de aceptación:**
  - Elijo la temporada de parición y veo: terneros nacidos (de los partos), % de muertos (incluidos los que nacen muertos, RN-016), % con diarrea, % con neumonía y % con otras enfermedades (RN-017). Los terneros sin identificar cuentan por sus casos.
  - Veo las causas probables más frecuentes de cada enfermedad.
  - Veo la comparación con temporadas anteriores.
  - Cada porcentaje muestra numerador y denominador.

## M6 — Configuración

### HU-35 — Gestionar catálogos
**Como** administrador, **quiero** cargar mis razas, categorías, productos, toros y enfermedades, **para** usarlos en las cargas sin escribir lo mismo cada vez.
- RF-035 · Prioridad **M** · 3 pts
- **Criterios de aceptación:**
  - El sistema viene con valores iniciales que puedo editar: categorías y razas habituales, y los productos sanitarios del plan del establecimiento (vacunas, antiparasitarios y análisis).
  - Si al vacunar o desparasitar el producto no está en la lista, lo agrego ahí mismo con **+ Nuevo producto** (nombre, tipo, forma de aplicación, retiro y, en los antiparasitarios, la droga) y queda elegido en la jornada. El resto lo completo después en Catálogos.
  - No puedo eliminar un ítem en uso, pero sí desactivarlo.
  - Los productos sanitarios tienen tipo, forma de aplicación y días de retiro. El laboratorio no es del producto: lo cargo con cada serie al vacunar o desparasitar.

### HU-36 — Configurar el establecimiento
**Como** administrador, **quiero** cargar los datos de mi campo, **para** que aparezcan en los reportes.
- RF-036 · Prioridad **S** · 1 pt
- **Criterios de aceptación:**
  - Cargo nombre, RENSPA, localidad, logo (opcional) y el código de caravana del establecimiento (AB123).
  - Configuro los días de aviso de los vencimientos (60, 30 y 7 por defecto, RN-010).

### HU-37 — Descargar un respaldo de mis datos
**Como** administrador, **quiero** descargar toda mi información, **para** tener una copia propia por si pasa algo.
- RF-037 · Prioridad **S** · 2 pts
- **Criterios de aceptación:**
  - Descargo un archivo Excel con una hoja por entidad (animales, eventos, catálogos).
  - La descarga queda registrada en la auditoría.

---

## Resumen

| Prioridad | Cantidad | Puntos |
|---|---|---|
| Must | 35 | 122 |
| Should | 15 | 38 |
| Could | 2 | 4 |
| **Total v1.0** | **52** | **164** |
| Excluida (HU-11) | 1 | 2 |

## Historial de versiones

| Versión | Fecha | Autor | Cambios |
|---|---|---|---|
| 0.1 | 2026-10-10 | Francisco Garcia Martinez | Versión inicial |
| 0.2 | 2026-10-10 | Francisco Garcia Martinez | Rol Encargado pasa a Peón; HU-11 baja a Could; raza preseleccionada en HU-05 (entrevista, bloque A) |
| 0.3 | 2026-10-10 | Francisco Garcia Martinez | Potreros fuera de la v1.0 (HU-11 excluida); motivo de baja por traslado; PDF imprimible en HU-33 |
| 0.4 | 2026-10-10 | Francisco Garcia Martinez | Caravana SENASA y terneros sin caravana; jornada de venta (HU-15 a 8 pts); HU-18 sube a Must con plan con condiciones (8 pts); peso de venta, genealogía y causa de muerte opcionales |
| 0.5 | 2026-10-10 | Francisco Garcia Martinez | Temporada de servicio con toros en grupo (HU-22); tacto sin meses (HU-23); celos a Could; nuevas HU-38 (animales enfermos) y HU-39 (mortalidad y enfermedades de terneros) |
| 0.6 | 2026-10-10 | Francisco Garcia Martinez | Nuevas HU-40 (análisis), HU-41 (datos de venta y cobro) y HU-42 (reingreso); destete y venta por sexo y pelaje con peso promedio; caravana electrónica; plan con frecuencia e ítems estratégicos |
| 0.7 | 2026-10-10 | Francisco Garcia Martinez | HU-40 sube a Must (raspaje obligatorio); avisos con 30 días; lote visible en la vacunación |
| 0.8 | 2026-10-10 | Francisco Garcia Martinez | Nueva HU-43 (compra); desparasitación con objetivo y rotación; aplicaciones mínimas en el plan; código del establecimiento al caravanear; seña de los terneros |
| 0.9 | 2026-10-10 | Francisco Garcia Martinez | HU-16: vacunación masiva por categoría, con fecha por categoría y serie, sin dosis |
| 0.10 | 2026-10-10 | Francisco Garcia Martinez | Tratamiento individual y desparasitación por categoría (HU-17); marca, serie y vencimiento (HU-16); búsqueda por serie (HU-20); nueva HU-44 (aviso de revisión) |
| 0.11 | 2026-11-03 | Francisco Garcia Martinez | Cuaderno del productor: corregir madre (HU-13), castración (HU-15), servicio individual (HU-22), mellizos (HU-24), conteo de partos (HU-29), desbaste, comisión y cuotas (HU-41), compra con ternero (HU-43); nuevas HU-45 (apartados) y HU-46 (alimentación) |
| 0.12 | 2026-11-03 | Francisco Garcia Martinez | Datos del productor reemplazados por datos ficticios (nombre, establecimiento, ubicación, códigos SENASA y montos) para publicar el repositorio |
| 0.13 | 2026-11-04 | Francisco Garcia Martinez | Animales que faltaron vacunar o desparasitar sin identificar (RN-027) en HU-16, HU-17, HU-19 y HU-31 |
| 0.14 | 2026-11-06 | Francisco Garcia Martinez | Faltantes con pelaje, observación y cantidad, y aviso para todo animal no vacunado o no desparasitado (HU-09, HU-16, HU-17, HU-19 y HU-31); nuevas HU-47 (resolver faltantes), HU-48 (Pendientes), HU-49 (anular registros) y HU-50 (permisos por rol) |
| 0.15 | 2026-11-06 | Francisco Garcia Martinez | HU-16 y HU-47: la observación es solo para los animales sin identificar |
| 0.16 | 2026-11-06 | Francisco Garcia Martinez | Se quita el rol Veterinario: HU-03 y las historias de sanidad y tacto pasan a ser del productor (HU-16, HU-17, HU-20, HU-23, HU-40, HU-44 y HU-47) |
| 0.17 | 2026-11-06 | Francisco Garcia Martinez | HU-16 y HU-17: varias caravanas de animales que no pasaron por la manga |
| 0.18 | 2026-11-06 | Francisco Garcia Martinez | HU-38: cada animal enfermo se carga con caravana, categoría, pelaje y observación |
| 0.19 | 2026-11-07 | Francisco Garcia Martinez | HU-17, HU-38 y HU-44: animal por caravana, por la madre o sin identificar; muerte sin identificar |
| 0.20 | 2026-11-07 | Francisco Garcia Martinez | HU-38 y HU-48: animales en tratamiento en Pendientes (RN-029) |
| 0.21 | 2026-11-07 | Francisco Garcia Martinez | HU-15, HU-17 y HU-38: una sola carga del animal enfermo con su tratamiento (RN-030) |
| 0.22 | 2026-11-07 | Francisco Garcia Martinez | HU-17, HU-38 y HU-48: tratar y finalizar en Sanidad; Pendientes solo avisa |
| 0.23 | 2026-11-07 | Francisco Garcia Martinez | HU-38: una sola grilla de animales enfermos, con filtros |
| 0.24 | 2026-11-28 | Francisco Garcia Martinez | HU-16, HU-18 y HU-19: dosis asignada por el sistema, aplicaciones fuera de la ventana (RN-031) y plazo de la 2.ª dosis (RN-032) |
| 0.25 | 2026-11-28 | Francisco Garcia Martinez | HU-16 y HU-17: fecha general de la jornada; HU-16: categorías vacunadas a medias |
| 0.26 | 2026-11-28 | Francisco Garcia Martinez | HU-16: serie vencida (RN-033); HU-18: el plan incluye desparasitaciones y análisis |
| 0.27 | 2026-11-28 | Francisco Garcia Martinez | HU-17: la desparasitación no lleva serie ni vencimiento (pregunta 61) |
| 0.28 | 2026-11-28 | Francisco Garcia Martinez | HU-17: serie y vencimiento opcionales en la desparasitación (pregunta 61) |
| 0.29 | 2026-11-28 | Francisco Garcia Martinez | HU-17: estado del plan por categoría en la desparasitación |
| 0.30 | 2026-11-28 | Francisco Garcia Martinez | HU-16 y HU-17: una sola fecha por jornada; otro día es otra jornada |
| 0.31 | 2026-11-29 | Francisco Garcia Martinez | HU-41: aviso de retiro en la venta; HU-17: días de retiro también en desparasitaciones y vacunas (RN-009) |
| 0.32 | 2026-12-02 | Francisco Garcia Martinez | HU-19 y HU-48: avisos a 2 meses, 1 mes y 1 semana y el día del vencimiento (RN-010); nueva HU-51 (productos guardados); HU-16, HU-17 y HU-36 |
| 0.33 | 2026-12-02 | Francisco Garcia Martinez | HU-16, HU-17 y HU-51: una o más series por jornada; serie y vencimiento obligatorios en la desparasitación; las series se cargan en la jornada y se pregunta si quedó producto |
| 0.34 | 2026-12-02 | Francisco Garcia Martinez | HU-05: animal nacido por inseminación, con observación del toro de la cabaña |
| 0.34 | 2026-12-02 | Francisco Garcia Martinez | HU-51: series terminadas y descartadas, y series usadas en el detalle de la jornada |
| 0.35 | 2026-12-02 | Francisco Garcia Martinez | HU-35: productos precargados con los del plan y alta de un producto desde la jornada |
| 0.36 | 2026-12-02 | Francisco Garcia Martinez | HU-16, HU-35 y HU-51: el laboratorio va con cada serie, no con el producto |
| 0.37 | 2026-12-08 | Francisco Garcia Martinez | Animales sin identificar como un único número: nueva HU-52; HU-05 (caravana obligatoria y alta de varios), HU-15, HU-16, HU-17, HU-24 (la parición no da de alta a la cría), HU-26, HU-27, HU-28, HU-31, HU-34, HU-38, HU-39, HU-43 y HU-47 (decisión del alumno) |
| 0.38 | 2026-12-08 | Francisco Garcia Martinez | HU-05: un solo campo de caravana que reconoce si es de número o electrónica, y "+ Agregar la otra caravana"; HU-43: caravana electrónica en columna aparte; nueva HU-53 (agregar caravanas electrónicas a varios animales) |
| 0.39 | 2026-12-08 | Francisco Garcia Martinez | HU-05: elijo qué caravana tiene (de número, electrónica o las dos); en la de número escribo solo el número del animal; cambiar el código del establecimiento no modifica las caravanas cargadas |
| 0.40 | 2026-12-08 | Francisco Garcia Martinez | Se quita el alta de varios animales a la vez de HU-05 y la HU-53; HU-06: corregir la caravana o agregarle la electrónica desde la ficha; HU-26 actualizada (decisión del alumno) |
| 0.41 | 2026-12-08 | Francisco Garcia Martinez | HU-07: baja "Perdió la caravana", que pasa el animal a los sin identificar sin sacarlo del stock (decisión del alumno) |
| 0.42 | 2026-12-08 | Francisco Garcia Martinez | HU-34: los accesos rápidos son nueva jornada, registrar animal y registrar parto (sin "buscar animal") |
| 0.43 | 2026-12-08 | Francisco Garcia Martinez | HU-16: texto más claro de la vacuna extra ("por ejemplo por un brote") |
| 0.44 | 2026-12-08 | Francisco Garcia Martinez | HU-05: el sexo se elige solo en los terneros y se quita "castrado" (sale de la categoría); HU-15: los castrados se dan de alta como novillitos |
| 0.45 | 2026-12-08 | Francisco Garcia Martinez | HU-05: una sola categoría Ternero; el sexo dice si es ternero o ternera |
| 0.46 | 2026-12-08 | Francisco Garcia Martinez | HU-05: la edad se carga por fecha, edad aproximada o dientes (RN-035) |
| 0.47 | 2026-12-08 | Francisco Garcia Martinez | HU-05: la edad y el estado de la boca avanzan solos (RN-035) |
| 0.48 | 2026-12-08 | Francisco Garcia Martinez | HU-05: nacimiento por monta o por inseminación (toro y cabaña) |
| 0.49 | 2026-12-08 | Francisco Garcia Martinez | HU-05: edad coherente con la categoría (RN-036); HU-10: el novillito pasa solo a novillo a los 24 meses |
| 0.50 | 2026-12-09 | Francisco Garcia Martinez | HU-05: toro y establecimiento de la inseminación opcionales; HU-06: cambiar la caravana por error de carga o por recaravaneo |
| 0.51 | 2026-12-09 | Francisco Garcia Martinez | HU-05: torito entero; HU-10: el torito pasa solo a toro a los 24 meses |
| 0.52 | 2026-12-09 | Francisco Garcia Martinez | HU-10: ternero → vaquillona o torito automático a los 12 meses |
| 0.53 | 2026-12-09 | Francisco Garcia Martinez | HU-06: pantalla Editar animal (qué se edita y qué no); HU-14 y HU-43: edad de tres formas y control de RN-036 |
| 0.54 | 2026-12-09 | Francisco Garcia Martinez | HU-06: la caravana electrónica solo se corrige; el cambio por recaravaneo es solo para la de número |
| 0.55 | 2026-12-09 | Francisco Garcia Martinez | HU-49: anular el alta de un animal y deshacer una baja; HU-06 lo referencia (RN-037) |
| 0.56 | 2026-12-09 | Francisco Garcia Martinez | HU-05: edad, raza, pelaje y cómo nació obligatorios; "servicio natural"; HU-14: la planilla explica cada columna y sus errores |
| 0.57 | 2026-12-09 | Francisco Garcia Martinez | HU-06: la ficha es solo de lectura; caravana, chip y madre se modifican en Editar |
| 0.58 | 2026-12-10 | Francisco Garcia Martinez | HU-49: anular el alta desde Dar de baja, con el motivo "Se cargó por error" |
| 0.59 | 2026-12-10 | Francisco Garcia Martinez | HU-49: anular el alta anula también los eventos del animal |
| 0.60 | 2026-12-10 | Francisco Garcia Martinez | HU-16: el animal que faltó se suma a la jornada ya cargada; sin vacunas sueltas desde la ficha |
| 0.61 | 2026-12-10 | Francisco Garcia Martinez | HU-08: búsqueda por caravana de número o electrónica |
| 0.62 | 2026-12-10 | Francisco Garcia Martinez | HU-52: cargar el conteo del total de cabezas en vez de escribir los sin identificar; pestaña en Animales |
| 0.63 | 2026-12-11 | Francisco Garcia Martinez | HU-52: aviso y observación obligatoria si cuento menos que lo esperado; los eventos con fecha anterior al último conteo no cambian el número |
| 0.64 | 2026-12-11 | Francisco Garcia Martinez | HU-52: aviso de qué registrar antes del conteo y de cuándo cargarlo |
| 0.65 | 2026-12-11 | Francisco Garcia Martinez | HU-52: los números de cabezas, con caravana, sin identificar y último conteo, arriba del listado de Animales |
| 0.66 | 2026-12-11 | Francisco Garcia Martinez | HU-08: filtro por pelaje |
| 0.67 | 2026-12-11 | Francisco Garcia Martinez | HU-26: el destete es una cantidad de terneros, sin elegir animales; HU-15: solo la venta elige animales con caravana |
| 0.68 | 2026-12-11 | Francisco Garcia Martinez | HU-15: la castración admite terneros con caravana, que pasan a novillito con el registro en su ficha |
| 0.69 | 2026-12-11 | Francisco Garcia Martinez | HU-15: la castración se carga en pasos: total de terneros, después los que tienen caravana |
| 0.70 | 2026-12-12 | Francisco Garcia Martinez | HU-08: columna de observaciones en el listado |
| 0.71 | 2026-12-12 | Francisco Garcia Martinez | HU-06 y HU-07: "Perdió la caravana" es una marca del animal, no una baja |
| 0.72 | 2026-12-12 | Francisco Garcia Martinez | HU-08: búsqueda por señas |
| 0.73 | 2026-12-12 | Francisco Garcia Martinez | HU-08: búsqueda y filtros sobre todos los animales, combinados y paginados |
| 0.74 | 2026-12-12 | Francisco Garcia Martinez | HU-15: la castración pasa a llamarse yerra y registra la cantidad de vaquillonas |
| 0.75 | 2026-12-12 | Francisco Garcia Martinez | HU-15: al corregir la yerra se agregan o se sacan terneros con caravana |
| 0.76 | 2026-12-12 | Francisco Garcia Martinez | HU-05, HU-10 y HU-15: nueva categoría ternero capado (castrado en la yerra), que pasa sola a novillito a los 12 meses |
| 0.77 | 2026-12-12 | Francisco Garcia Martinez | HU-13: la madre por caravana o chip, tiene que existir y ser hembra |
| 0.78 | 2026-12-12 | Francisco Garcia Martinez | HU-42: reingreso también desde la ficha, buscando el animal en el listado |
| 0.79 | 2026-12-12 | Francisco Garcia Martinez | HU-23: el tacto se carga agregando caravanas de a una, como la vacunación y la yerra |
| 0.80 | 2026-12-12 | Francisco Garcia Martinez | Se quita HU-26 (destete); HU-15, HU-27, HU-29 y HU-36 sin destete, % de destete, alerta de crías en edad de destete ni edad de destete |
| 0.81 | 2026-12-14 | Francisco Garcia Martinez | Nueva HU-54 (carga rápida de terneros por rango); HU-15: en la venta los terneros se eligen por rango; HU-05 la menciona |
| 0.82 | 2026-12-14 | Francisco Garcia Martinez | HU-15: en la venta, los animales fuera de los rangos se agregan sueltos |
| 0.83 | 2026-12-14 | Francisco Garcia Martinez | HU-15: dos tipos de venta (de terneros y general) con su registro al guardar |
| 0.84 | 2026-12-14 | Francisco Garcia Martinez | HU-15: una sola jornada de venta con el tipo a elegir |
| 0.85 | 2026-12-14 | Francisco Garcia Martinez | HU-15 y HU-54: los terneros que se venden llevan solo la caravana electrónica; carga rápida y venta por rango de chips (decisión del productor) |
| 0.86 | 2026-12-14 | Francisco Garcia Martinez | HU-41: precio por kilo en pesos y dólar del día, con los totales en pesos y en dólares; sin desbaste |
| 0.87 | 2026-12-14 | Francisco Garcia Martinez | HU-54: raza por rango en la carga rápida de terneros |
| 0.88 | 2026-12-14 | Francisco Garcia Martinez | HU-41: el dólar del día es opcional |
| 0.89 | 2026-12-14 | Francisco Garcia Martinez | HU-54: el hasta con los últimos 3 números y el chip completo a la vista |
| 0.90 | 2026-12-15 | Francisco Garcia Martinez | HU-22: un solo servicio por año, con toros y observación (el cambio de toros va en la observación), sin vacas; HU-23: el tacto se asocia al servicio de la temporada; HU-23: el tacto carga solo las vacías y, opcionalmente, las que no pasaron; nueva HU-55 (parición estimada); HU-24 con la vaca muerta en el parto y el reemplazo del parto estimado; HU-24: el parto desde Nueva jornada → Parto o desde la ficha; HU-24 admite trillizos; HU-25: el aborto se carga en la pantalla del parto; HU-29 con los abortos; HU-29: las malas pariciones en el conteo de la parición |
