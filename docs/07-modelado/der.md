# Diagrama Entidad-Relación (DER)

> Anexo 1, punto 2 de la guía de la cátedra. Entrega incremental: esta versión cubre los módulos M1 a M6 de la v1.0.

## Decisiones de diseño

- **Eventos separados por dominio:** los eventos sanitarios y reproductivos tienen atributos muy distintos, así que van en tablas separadas (`EVENTO_SANITARIO`, `EVENTO_REPRODUCTIVO`). Las pesadas y los cambios de categoría también tienen tabla propia.
- **Jornada:** agrupa eventos cargados en una misma operación sobre varios animales (RF-015). Cada evento puede pertenecer, opcionalmente, a una jornada.
- **Sin borrado físico (RNF-014):** los animales tienen `estado` y datos de baja. Los eventos tienen `anulado`, `motivo_anulacion` y `anulado_por`.
- **Toros:** un toro es un `ANIMAL` macho del establecimiento. Como los toros están en grupo con las vacas, se registran **por temporada** (`TEMPORADA_TORO`) y no por vaca: cada temporada tiene un solo servicio (uno por año), con sus fechas, sus toros y una observación. Si el productor cambia los toros durante la temporada, se cargan todos y el cambio se anota en la observación; no se registra qué toro sirvió a cada vaca. La genealogía apunta a `ANIMAL` (madre y, si se conoce, padre). No hay inseminación artificial en la v1.0.
- **Enfermedades:** los casos de enfermedad son eventos sanitarios de tipo `ENFERMEDAD`, con la enfermedad del catálogo, la causa probable y la evolución. Sus tratamientos son eventos de tipo `TRATAMIENTO` vinculados por `caso_id`, con producto y retiro (RN-030). Un caso sin identificar tiene `animal_id` nulo para siempre y guarda categoría, pelaje y observación: figura en el historial de enfermedades, pero en ninguna ficha (RN-021).
- **Alertas:** se **calculan** a partir de los eventos y del plan sanitario, sin guardarse en una tabla. Así se evita mantener datos desincronizados. Si hiciera falta por rendimiento, se agregaría una tabla de caché.
- **Cuaderno del productor (2026-11-03):** se agregaron mellizos (datos de la segunda cría en la parición), servicio individual (`toro_id`), animales apartados, cuotas de cobro (`COBRO_CUOTA`) y alimentación con stock de reservas (`SUPLEMENTACION`, `RESERVA`).
- **Recordatorios:** los avisos de seguimiento (por ejemplo, revisar un animal tratado a los 3 días) se guardan en `RECORDATORIO`. A diferencia de las alertas del plan, no se calculan: los crea el usuario.
- **Animales que faltaron (RN-027):** en una vacunación o desparasitación por categoría, cada animal que no se vacunó o desparasitó es una fila de `FALTANTE_JORNADA`, con `animal_id` si está identificado y, si no, con categoría y pelaje y observación opcionales. Una carga de "3 vacas" crea 3 filas. El excluido por caravana no recibe evento; el resto de la categoría sí. Al identificar un faltante se completa `animal_id` y su evento de esa jornada pasa a `aplicado = false`. El aviso sigue mientras `estado = PENDIENTE`, y los cambios quedan en `AUDITORIA`.
- **Compras:** igual que las ventas, una jornada de compra da de alta varios animales y guarda los datos comerciales en `COMPRA`.
- **Ventas:** cada jornada de venta tiene una fila en `VENTA` con los datos comerciales (comprador, kilos, precio, cobro). Los animales vendidos quedan con una `PESADA` marcada como promedio (RN-020). El resto de la gestión económica no se modela.
- **Reingresos:** un animal trasladado que vuelve se reactiva (mismo registro) y el reingreso queda en `REINGRESO` (RN-019).
- **Plan sanitario con condiciones:** cada ítem tiene ventana de meses, una o más categorías (`PLAN_ITEM_CATEGORIA`) y condiciones opcionales de sexo, edad y preñez, para representar el [plan real de Los Álamos](../relevamiento/plan-sanitario-establecimiento.md).
- **Caravanas (2026-12-08):** el productor usa solo las oficiales de SENASA, así que no hay caravana interna. Con la llegada de la caravana electrónica, un animal puede tener dos: la de número (`VISUAL`) y la electrónica (`ELECTRONICA`, el chip), y con el tiempo recaravanear la de número (el chip es único del animal y no se reemplaza). Por eso van en una tabla aparte, `CARAVANA`, con tipo y vigencia (`desde`, `hasta`), en lugar de dos columnas de `ANIMAL`. Todo animal tiene al menos una caravana vigente y como mucho una de cada tipo (RN-001). Recaravanear cierra la caravana de número vigente; las cerradas quedan para el historial y la búsqueda.
- **Animales sin identificar (RN-034, 2026-12-08):** los animales sin caravana (sobre todo los terneros al pie) no son filas de `ANIMAL`. Son un único número, `ESTABLECIMIENTO.sin_identificar`, y cada cambio queda en `MOVIMIENTO_SIN_IDENTIFICAR` con su motivo y el registro que lo originó (parición, alta, compra, muerte sin identificar o conteo del total de cabezas). La parición guarda sexo, pelaje y estado de cada cría en el evento de la madre, sin crear animales. Las jornadas que incluyen animales sin identificar (vacunación, desparasitación, castración) guardan la cantidad en `JORNADA.sin_identificar`, sin eventos por animal.
- **Preparado para offline (RNF-015):** las claves son UUID, así el cliente puede generarlas. Las tablas de datos que carga el usuario tienen además `creado_en` (fecha de carga), distinta de la fecha del hecho; no se repite en el diagrama.
- **Productos y series (2026-12-02):** el catálogo `PRODUCTO_SANITARIO` guarda vacunas, antiparasitarios, medicamentos y análisis en una sola tabla, distinguidos por `tipo` (en el [diagrama de clases](diagrama-de-clases.md) son subclases). El producto dice *qué es* (carbunclo, retiro, refuerzo, si es obligatorio) y es lo que usan el plan y los avisos. El laboratorio y el vencimiento no son del producto sino de cada **serie** (el frasco concreto), así que van en `SERIE_PRODUCTO`: una fila por serie guardada en el campo, con su vencimiento y estado. Una vacunación o desparasitación puede usar más de una serie (se terminó un frasco y se abrió otro), así que la relación es de muchos a muchos (`EVENTO_SERIE`): cada evento de la jornada queda con todas las series usadas, porque no se sabe a qué animal le tocó cada una. Las series se crean al cargar la jornada; las que quedan con producto siguen `EN_USO` y generan avisos. Los avisos de vencimiento se calculan (RN-010).
- **Un establecimiento:** la tabla `ESTABLECIMIENTO` existe para guardar datos y configuración. Las demás tablas no llevan clave de establecimiento, porque el sistema no es multi-empresa en la v1.0.

## Diagrama

```mermaid
erDiagram
    USUARIO ||--o{ AUDITORIA : genera
    USUARIO ||--o{ JORNADA : registra

    RAZA ||--o{ ANIMAL : "es de"
    CATEGORIA ||--o{ ANIMAL : "pertenece a"
    ANIMAL |o--o{ ANIMAL : "madre de"
    ANIMAL |o--o{ ANIMAL : "padre de"

    ANIMAL ||--|{ CARAVANA : tiene
    ANIMAL ||--o{ PESADA : tiene
    ANIMAL ||--o{ CAMBIO_CATEGORIA : tiene
    JORNADA |o--o{ CAMBIO_CATEGORIA : "yerra"
    CATEGORIA ||--o{ CAMBIO_CATEGORIA : "anterior / nueva"

    ANIMAL |o--o{ EVENTO_SANITARIO : recibe
    PRODUCTO_SANITARIO |o--o{ EVENTO_SANITARIO : "se aplica en"
    ENFERMEDAD |o--o{ EVENTO_SANITARIO : "diagnosticada en"
    PRODUCTO_SANITARIO ||--o{ PLAN_SANITARIO_ITEM : "se planifica en"
    PRODUCTO_SANITARIO ||--o{ SERIE_PRODUCTO : "tiene series"
    SERIE_PRODUCTO ||--o{ EVENTO_SERIE : "se usa en"
    EVENTO_SANITARIO ||--o{ EVENTO_SERIE : "usa"
    PLAN_SANITARIO_ITEM ||--|{ PLAN_ITEM_CATEGORIA : "aplica a"
    CATEGORIA ||--o{ PLAN_ITEM_CATEGORIA : "incluida en"

    ANIMAL ||--o{ EVENTO_REPRODUCTIVO : "tiene (hembra)"
    ANIMAL |o--o{ EVENTO_REPRODUCTIVO : "toro del servicio individual"
    TEMPORADA_SERVICIO ||--o{ EVENTO_REPRODUCTIVO : agrupa
    TEMPORADA_SERVICIO ||--|{ TEMPORADA_TORO : tiene
    ANIMAL ||--o{ TEMPORADA_TORO : "toro en"
    JORNADA ||--o| TEMPORADA_SERVICIO : "datos del servicio"

    JORNADA |o--o{ EVENTO_SANITARIO : agrupa
    JORNADA |o--o{ EVENTO_REPRODUCTIVO : agrupa
    JORNADA |o--o{ PESADA : agrupa
    JORNADA ||--o| VENTA : "datos comerciales"
    JORNADA ||--o| COMPRA : "datos comerciales"
    VENTA ||--|{ COBRO_CUOTA : "se cobra en"
    RESERVA ||--o{ SUPLEMENTACION : "se descuenta en"
    ANIMAL ||--o{ REINGRESO : tiene
    ANIMAL |o--o{ RECORDATORIO : tiene
    EVENTO_SANITARIO |o--o{ RECORDATORIO : genera
    EVENTO_SANITARIO |o--o{ EVENTO_SANITARIO : "caso con sus tratamientos"
    JORNADA ||--o{ FALTANTE_JORNADA : "animales que faltaron"
    CATEGORIA ||--o{ FALTANTE_JORNADA : "de la categoría"
    ANIMAL |o--o{ FALTANTE_JORNADA : "identificado en"
    USUARIO |o--o{ FALTANTE_JORNADA : resuelve
    ESTABLECIMIENTO ||--o{ MOVIMIENTO_SIN_IDENTIFICAR : "historial de sin identificar"
    EVENTO_REPRODUCTIVO |o--o{ MOVIMIENTO_SIN_IDENTIFICAR : "parición suma"
    ANIMAL |o--o{ MOVIMIENTO_SIN_IDENTIFICAR : "alta resta"
    EVENTO_SANITARIO |o--o{ MOVIMIENTO_SIN_IDENTIFICAR : "muerte resta"
    JORNADA |o--o{ MOVIMIENTO_SIN_IDENTIFICAR : "compra suma"
    USUARIO ||--o{ MOVIMIENTO_SIN_IDENTIFICAR : registra

    ESTABLECIMIENTO {
        uuid id PK
        string nombre
        string renspa
        string cuig
        string localidad
        string dias_avisos
        int sin_identificar
    }
    USUARIO {
        uuid id PK
        string nombre
        string email UK
        string password_hash
        string rol
        bool activo
        datetime ultimo_acceso
    }
    AUDITORIA {
        uuid id PK
        uuid usuario_id FK
        datetime fecha_hora
        string accion
        string entidad
        uuid entidad_id
        string detalle
    }
    RAZA {
        uuid id PK
        string nombre UK
        bool activo
    }
    CATEGORIA {
        uuid id PK
        string nombre UK
        string sexo
        int edad_min_meses
        int edad_max_meses
        int orden
        bool activo
    }
    ANIMAL {
        uuid id PK
        string sexo
        date fecha_nacimiento
        string tipo_edad
        string denticion
        uuid raza_id FK
        uuid categoria_id FK
        string pelaje
        string origen
        string forma_alta
        string tipo_nacimiento
        string toro_inseminacion
        string establecimiento_inseminacion
        string observacion_inseminacion
        uuid madre_id FK
        string apartado
        date fecha_apartado
        uuid padre_id FK
        string estado
        date fecha_baja
        string motivo_baja
        date caravana_perdida_desde
        string causa_muerte
        string observaciones
    }
    CARAVANA {
        uuid id PK
        uuid animal_id FK
        string tipo
        string numero
        date desde
        date hasta
    }
    PESADA {
        uuid id PK
        uuid animal_id FK
        date fecha
        decimal peso_kg
        uuid jornada_id FK
    }
    CAMBIO_CATEGORIA {
        uuid id PK
        uuid animal_id FK
        uuid categoria_anterior_id FK
        uuid categoria_nueva_id FK
        date fecha
        bool automatico
        uuid jornada_id FK
    }
    PRODUCTO_SANITARIO {
        uuid id PK
        string nombre
        string tipo
        string via_aplicacion
        int dias_retiro
        int intervalo_refuerzo_dias
        string droga
        bool obligatorio
        bool activo
    }
    EVENTO_SERIE {
        uuid evento_id FK
        uuid serie_id FK
    }
    SERIE_PRODUCTO {
        uuid id PK
        uuid producto_id FK
        string marca
        string numero
        date vencimiento
        string cantidad
        string estado
        date fecha_alta
        datetime creado_en
    }
    PLAN_SANITARIO_ITEM {
        uuid id PK
        int anio
        uuid producto_id FK
        int dosis_numero
        int mes_desde
        int mes_hasta
        string sexo
        int edad_min_meses
        int edad_max_meses
        bool solo_prenadas
        int cada_anios
        int aplicaciones_minimas
        int dias_min_dosis_anterior
        int dias_max_dosis_anterior
        bool activo
    }
    PLAN_ITEM_CATEGORIA {
        uuid plan_item_id FK
        uuid categoria_id FK
    }
    ENFERMEDAD {
        uuid id PK
        string nombre UK
        bool activo
    }
    EVENTO_SANITARIO {
        uuid id PK
        uuid animal_id FK
        uuid producto_id FK
        uuid jornada_id FK
        string tipo
        date fecha
        string dosis
        uuid categoria_id FK
        uuid caso_id FK
        uuid enfermedad_id FK
        string causa_probable
        string evolucion
        date fecha_fin_evolucion
        string pelaje
        string observacion
        string resultado_analisis
        string objetivo
        int duracion_dias
        date fin_retiro
        date proxima_dosis
        string responsable
        bool aplicado
        bool cuenta_para_plan
        bool anulado
        string motivo_anulacion
    }
    TEMPORADA_SERVICIO {
        uuid id PK
        int anio UK
        uuid jornada_id FK
        date fecha_inicio
        date fecha_fin
        string observacion
    }
    TEMPORADA_TORO {
        uuid temporada_id FK
        uuid toro_id FK
    }
    EVENTO_REPRODUCTIVO {
        uuid id PK
        uuid hembra_id FK
        uuid temporada_id FK
        uuid toro_id FK
        uuid jornada_id FK
        string tipo
        date fecha
        date fecha_hasta
        string resultado_tacto
        bool estimada
        int meses_gestacion
        date fecha_probable_parto
        string tipo_parto
        string sexo_cria
        string pelaje_cria
        string estado_cria
        string sexo_cria2
        string pelaje_cria2
        string estado_cria2
        string sexo_cria3
        string pelaje_cria3
        string estado_cria3
        string observaciones
        bool anulado
        string motivo_anulacion
    }
    VENTA {
        uuid id PK
        uuid jornada_id FK
        string comprador
        int cantidad
        decimal kilos_totales
        decimal precio_kg
        decimal tipo_cambio
        decimal comision_pct
        decimal gastos
        decimal total
        decimal neto
    }
    COBRO_CUOTA {
        uuid id PK
        uuid venta_id FK
        int numero
        date fecha_prevista
        decimal monto
        bool cobrada
        date fecha_cobro
    }
    SUPLEMENTACION {
        uuid id PK
        date fecha
        string tipo
        decimal cantidad
        string destino
        string observaciones
    }
    RESERVA {
        uuid id PK
        string tipo
        decimal stock
        string unidad
    }
    COMPRA {
        uuid id PK
        uuid jornada_id FK
        string vendedor
        int cantidad
        decimal kilos_totales
        decimal precio_kg
        decimal precio_cabeza
        decimal total
        string forma_pago
        date fecha_pago
        int terneros_al_pie
    }
    MOVIMIENTO_SIN_IDENTIFICAR {
        uuid id PK
        date fecha
        int cambio
        int cantidad_resultante
        string motivo
        uuid evento_reproductivo_id FK
        uuid animal_id FK
        uuid evento_sanitario_id FK
        uuid jornada_id FK
        int cabezas_contadas
        string observacion
        uuid usuario_id FK
        bool anulado
    }
    RECORDATORIO {
        uuid id PK
        uuid animal_id FK
        uuid evento_sanitario_id FK
        date fecha
        string motivo
        bool hecho
        date fecha_hecho
    }
    REINGRESO {
        uuid id PK
        uuid animal_id FK
        date fecha
        date fecha_baja_anterior
        string observaciones
    }
    JORNADA {
        uuid id PK
        date fecha
        string tipo
        string descripcion
        int sin_identificar
        int vaquillonas
        uuid usuario_id FK
        datetime creada
    }
    FALTANTE_JORNADA {
        uuid id PK
        uuid jornada_id FK
        uuid categoria_id FK
        uuid animal_id FK
        string pelaje
        string observacion
        string estado
        date fecha_resolucion
        string motivo
        uuid usuario_id FK
    }
```

## Diccionario de datos (atributos con dominio restringido)

| Entidad.atributo | Dominio | Notas |
|---|---|---|
| `USUARIO.rol` | `ADMINISTRADOR`, `PEON`, `CONSULTA` | Ver [roles y permisos](roles-y-permisos.md) |
| `ANIMAL.sexo` | `M`, `H` | Se toma de `CATEGORIA.sexo`; solo se elige en el alta de un ternero (RN-006) |
| `ANIMAL.forma_alta` | `INDIVIDUAL`, `CARGA_RAPIDA`, `IMPORTACION` | Cómo se dio de alta. `CARGA_RAPIDA` (RF-054, RN-038): ternero o ternera del campo, solo con caravana `ELECTRONICA`, con la raza elegida para su rango (por defecto, la del establecimiento), `tipo_nacimiento` = `SERVICIO_NATURAL`, `tipo_edad` = `DIENTES` con `LECHE_TERNERO` y `pelaje` vacío hasta que se complete |
| `ANIMAL.origen` | `NACIDO`, `COMPRADO`, `OTRO` | `NACIDO` ("del campo") resta 1 a `ESTABLECIMIENTO.sin_identificar` al darlo de alta (RN-034); `COMPRADO` no |
| `ANIMAL.tipo_nacimiento` | `SERVICIO_NATURAL` (por defecto), `INSEMINACION`; obligatorio | Con `SERVICIO_NATURAL`, `padre_id` es opcional (un toro del campo, si se sabe). Con `INSEMINACION`, `toro_inseminacion`, `establecimiento_inseminacion` y `observacion_inseminacion` (texto) son opcionales y `padre_id` queda vacío. No hay entidades de inseminación ni de pajuelas |
| `ANIMAL.estado` | `ACTIVO`, `BAJA`, `ANULADO` | `ANULADO`: alta anulada por error (RN-037); no cuenta en stock ni reportes, sus caravanas se cierran y quedan libres. Deshacer una baja la vuelve a `ACTIVO`, limpia los datos de baja (quedan en `AUDITORIA`) y reabre las caravanas |
| `ANIMAL.motivo_baja` | `VENTA`, `MUERTE`, `TRASLADO`, `OTRO` | `causa_muerte` solo si es `MUERTE`. `TRASLADO` es el pase a otro campo del productor. Perder la caravana no es una baja (ver `caravana_perdida_desde`) |
| `ANIMAL.caravana_perdida_desde` | Fecha, opcional | Marca "Perdió la caravana". No es una baja: el animal sigue activo, cuenta entre los animales con caravana del conteo y no mueve `sin_identificar`. Se vuelve nulo al recaravanear (se cierra la `CARAVANA` de número vigente y se inserta la nueva) o con "La encontré". Queda en `AUDITORIA` (RN-021) |
| `CARAVANA.tipo` | `VISUAL`, `ELECTRONICA` | `VISUAL` es la caravana de número de SENASA y `ELECTRONICA`, el chip. El usuario elige qué caravana tiene el animal: de número, electrónica o las dos (RN-013) |
| `CARAVANA.numero` | Texto | `VISUAL`: formato `AA999A999`, en mayúsculas y sin espacios. Los 5 primeros caracteres son el código del establecimiento de origen. `ELECTRONICA`: 15 dígitos ⚠️ formato a validar. Único por tipo entre las caravanas vigentes (RN-001): índice único parcial sobre `(tipo, numero)` donde `hasta` es nulo. Se carga a mano (sin lector en la v1.0) |
| `CARAVANA.desde`, `CARAVANA.hasta` | Fechas | `hasta` nulo = vigente. Todo `ANIMAL` tiene al menos una vigente y como mucho una de cada tipo. Un animal sin caravana no se registra: cuenta en `ESTABLECIMIENTO.sin_identificar` (RN-034). Al recaravanear se cierra la caravana de número vigente con la fecha y se inserta la nueva. La `ELECTRONICA` no se reemplaza: es única del animal. Corregir una caravana mal escrita actualiza `numero` sin cerrar nada y queda en `AUDITORIA` (RN-013). La baja cierra las vigentes con la fecha de baja y el reingreso las vuelve a abrir. Si un animal pierde la caravana, su caravana sigue vigente hasta que se la cambia (RN-021) |
| `ESTABLECIMIENTO.cuig` | `AA999` | CUIG: código del establecimiento ante SENASA (AB123), primera parte de la caravana de número de los animales nacidos en el campo. Se completa solo al cargar una caravana de número de un animal del campo. `CARAVANA.numero` guarda el número completo, así que cambiar este código no modifica las caravanas ya cargadas |
| `PRODUCTO_SANITARIO.via_aplicacion` | `INYECTABLE`, `POUR_ON`, `BANO_ASPERSION`, `ORAL`, `OTRA` | |
| `EVENTO_SANITARIO.objetivo` | `INTERNOS`, `MOSCA`, `PIOJO`, `SARNA`, `OTRO` | Solo en `DESPARASITACION` |
| `PLAN_SANITARIO_ITEM.aplicaciones_minimas` | Entero ≥ 1 | Aplicaciones que hay que completar en la ventana (RN-022) |
| `ANIMAL.madre_id` | Opcional | Solo si el productor conoce la madre al dar de alta al animal (RF-013). Se puede corregir (RN-025) |
| `ESTABLECIMIENTO.sin_identificar` | Entero ≥ 0 | Animales sin caravana, sin categoría (RN-034). Sale del último conteo del administrador (cabezas contadas − animales con caravana activos, RF-052) y cambia solo con la parición, la compra, las altas del campo, las bajas por caravana perdida y las muertes sin identificar. Nunca negativo |
| `MOVIMIENTO_SIN_IDENTIFICAR.motivo` | `PARICION`, `COMPRA`, `ALTA`, `MUERTE`, `CONTEO` | `cambio` es +n o −n y `cantidad_resultante`, el número después del cambio (si quedaría negativo, se guarda 0). `CONTEO` guarda `cabezas_contadas` (no menor que los animales con caravana activos), su `cambio` es la diferencia con lo esperado y queda en `AUDITORIA`; si es menor que lo esperado, `observacion` es obligatoria. Un movimiento de `PARICION`, `COMPRA` o `MUERTE` con `fecha` igual o anterior al último `CONTEO` se guarda con `cambio` 0 (ese conteo ya lo incluía); un `ALTA` con esa fecha recalcula el `CONTEO` (cabezas contadas − con caravana a esa fecha). Con el historial se calcula el stock a una fecha. Al anular el registro de origen, el movimiento queda `anulado` y se revierte |
| `JORNADA.sin_identificar` | Entero ≥ 0, opcional | En `VACUNACION` y `DESPARASITACION`, animales sin identificar que además recibieron el producto (no más que `ESTABLECIMIENTO.sin_identificar`). En `YERRA` (castración), terneros castrados sin caravana; los que tienen caravana se registran como `CAMBIO_CATEGORIA` a ternero capado con `jornada_id`. No crean eventos por animal ni se heredan al dar de alta (RN-023, RN-034) |
| `JORNADA.vaquillonas` | Entero ≥ 0, solo en `YERRA` | Cantidad de vaquillonas que hay, como dato de la yerra. No crea animales ni mueve el stock. ⚠️ Supuesto — a validar con el productor: qué cuenta como vaquillonas en la yerra (decisión del alumno, 2026-12-12). |
| `COMPRA.terneros_al_pie` | Entero ≥ 0 | Terneros sin caravana que vinieron con las vacas: suman a `sin_identificar` (RF-043) |
| `PLAN_SANITARIO_ITEM.mes_desde`, `mes_hasta` | 1 a 12 | Ventana de aplicación. Si `mes_hasta` < `mes_desde`, cruza el año (por ejemplo, 12 a 1) |
| `PLAN_SANITARIO_ITEM.sexo` | `M`, `H` o vacío | Vacío significa ambos sexos |
| `ANIMAL.tipo_edad` | `FECHA`, `APROXIMADA`, `DIENTES`; obligatorio | Cómo se cargó la edad (RN-035). Con `APROXIMADA`, `fecha_nacimiento` = alta − edad cargada; con `DIENTES`, alta − la edad más alta del estado. En los dos casos es estimada y se muestra como tal. La edad no se guarda: se calcula desde `fecha_nacimiento` (obligatoria, real o estimada), así que avanza sola. `raza_id` y `pelaje` también son obligatorios |
| `ANIMAL.denticion` | `LECHE_TERNERO`, `LECHE`, `DOS_DIENTES`, `CUATRO_DIENTES`, `SEIS_DIENTES`, `BOCA_LLENA`, `RASAMIENTO_PINZAS`, `RASAMIENTO_1_MEDIANOS`, `RASAMIENTO_2_MEDIANOS`, `RASAMIENTO_EXTREMOS`, `SIN_DIENTES` | Solo con `tipo_edad = DIENTES`: el estado de la boca que se vio en el alta. No cambia; el estado actual no se guarda: se calcula con la edad de hoy (RN-035) |
| `CATEGORIA.edad_min_meses`, `edad_max_meses` | Enteros, opcionales (vacío = sin límite) | Rango de edad de la categoría (RN-036). Valores iniciales: Ternero 0–12, Ternero capado 0–12, Vaquillona 6–36, Vaca 24–, Novillito 12–24, Novillo 25–, Torito 12–24, Toro 24–. Los dientes que se ofrecen al cargar salen de este rango |
| `CAMBIO_CATEGORIA.automatico` | Booleano | `true` cuando lo hizo el sistema, como el paso de ternero a vaquillona o torito y de ternero capado a novillito a los 12 meses o de novillito a novillo y de torito a toro a los 24 (RN-036) |
| `CAMBIO_CATEGORIA.jornada_id` | FK, opcional | La jornada de yerra (castración) que pasó al ternero macho con caravana a ternero capado (RN-006). Al sacar ese animal de la yerra (al corregirla) o al anularla, el cambio se anula y vuelve a ternero; al agregar uno al corregirla, se crea su cambio a ternero capado. Queda en `AUDITORIA` |
| `CATEGORIA.sexo` | `M`, `H`, `AMBOS` | Valores iniciales: Ternero (`AMBOS`: el sexo del animal dice si es ternero o ternera), Ternero capado (`M`), Vaquillona, Vaca, Novillito, Novillo, Torito, Toro |
| `PRODUCTO_SANITARIO.tipo` | `VACUNA`, `ANTIPARASITARIO`, `ANTIBIOTICO`, `VITAMINA`, `ANALISIS`, `OTRO` | |
| `EVENTO_SANITARIO.tipo` | `VACUNACION`, `TRATAMIENTO`, `DESPARASITACION`, `ENFERMEDAD`, `ANALISIS` | `ANALISIS` usa `producto_id` (raspaje, sangrado) y `resultado_analisis`. `ENFERMEDAD` usa `enfermedad_id`, `causa_probable` y `evolucion`, sin producto. `TRATAMIENTO` usa `caso_id`, `producto_id`, `dosis`, `duracion_dias` y `fin_retiro` |
| `EVENTO_SANITARIO.resultado_analisis` | `NEGATIVO`, `POSITIVO`, `SOSPECHOSO` | Solo en `ANALISIS`. `POSITIVO` genera alerta |
| `PLAN_SANITARIO_ITEM.cada_anios` | 1 o 2 | 2 = año por medio (sangrado) |
| `VENTA.total` | Decimal | Bruto en pesos: `kilos_totales` × `precio_kg`. `neto` = total − comisión − `gastos`. Peso promedio = `kilos_totales` ÷ `cantidad`. En dólares (calculados, no se guardan): precio por kilo = `precio_kg` ÷ `tipo_cambio`, total = `total` ÷ `tipo_cambio` (RN-020) |
| `VENTA.tipo_cambio` | Decimal, opcional | Dólar del día: pesos por dólar que carga el productor en la venta si quiere. Sin él no hay importes en dólares (RN-020) |
| `COBRO_CUOTA.cobrada` | Booleano | La venta está cobrada cuando todas sus cuotas lo están (RN-026) |
| `ANIMAL.apartado` | `VENTA`, `DESCARTE` o vacío | Animales apartados (RF-045) |
| `SUPLEMENTACION.tipo` | `ROLLO`, `SILO`, `PARCELA`, `OTRO` | `ROLLO` y `SILO` descuentan de `RESERVA` (RF-046) |
| `EVENTO_SERIE` | PK (`evento_id`, `serie_id`) | Series usadas en una vacunación o desparasitación: al menos una, obligatoria. Si el `vencimiento` de alguna es anterior a la `fecha` del evento, se muestra como "serie vencida" (RN-033); no se guarda aparte |
| `SERIE_PRODUCTO.marca` | Texto | Marca o laboratorio del frasco. Va en la serie y no en el producto, porque la misma vacuna puede venir de laboratorios distintos y el plan se cumple con cualquiera |
| `SERIE_PRODUCTO.numero` | Texto | Serie del producto (lo que antes se llamaba lote). Única por producto y marca |
| `SERIE_PRODUCTO.vencimiento` | Fecha | Último día del mes de vencimiento impreso en el frasco. Genera los avisos de RN-010 mientras la serie esté `EN_USO` |
| `SERIE_PRODUCTO.estado` | `EN_USO`, `TERMINADO`, `DESCARTADO` | Al guardar la jornada se pregunta si quedó producto de cada serie: si quedó, `EN_USO`; si no, `TERMINADO` (RF-051) |
| `PRODUCTO_SANITARIO.droga` | Texto, opcional | Solo en `ANTIPARASITARIO`: droga o familia, para avisar si conviene rotarla |
| `ESTABLECIMIENTO.dias_avisos` | Lista de enteros | Días antes del vencimiento en que sube el nivel del aviso: `60,30,7` por defecto (RN-010) |
| `RECORDATORIO.hecho` | Booleano | El recordatorio se muestra en Pendientes desde `fecha` hasta que `hecho` es verdadero (RN-024) |
| `EVENTO_SANITARIO.categoria_id` | FK | Categoría por la que se vacunó al animal en una vacunación masiva (RN-023). La dosis no se usa en las vacunaciones |
| `EVENTO_SANITARIO.aplicado` | Booleano | `true` por defecto. Pasa a `false` cuando un animal sin identificar se identifica como faltante de la jornada (RN-027): sigue en el historial como "no aplicado" y no cuenta en la cobertura |
| `EVENTO_SANITARIO.cuenta_para_plan` | Booleano | `true` por defecto. En `false` (aplicación extra), el evento queda en el historial pero no cumple ningún ítem del plan (RN-031). La campaña a la que cuenta y el número de dosis no se guardan: se calculan, como las alertas (RN-015, RN-031) |
| `PLAN_SANITARIO_ITEM.dias_min_dosis_anterior`, `dias_max_dosis_anterior` | Enteros, solo si `dosis_numero` = 2 | Plazo de la 2.ª dosis contado desde la 1.ª de cada animal (RN-032). Se completan con `PRODUCTO_SANITARIO.intervalo_refuerzo_dias`. En ese ítem, `mes_desde` y `mes_hasta` son solo de referencia |
| `FALTANTE_JORNADA.animal_id` | Opcional | Nulo mientras esté sin identificar. Identificarlo no cierra el aviso. Las filas sin identificar de una categoría no pueden superar los animales de esa categoría en la jornada menos los excluidos por caravana (RN-027) |
| `FALTANTE_JORNADA.pelaje`, `observacion` | Opcionales | Datos para reconocer a un animal sin identificar ("colorado", "la que estaba renga"). Quedan vacíos si se carga directamente por caravana. Se pueden corregir mientras `animal_id` sea nulo |
| `FALTANTE_JORNADA.estado` | `PENDIENTE`, `VACUNADO_DESPUES`, `CERRADO` | El aviso sigue en Pendientes mientras sea `PENDIENTE`. `VACUNADO_DESPUES` (también para desparasitaciones) lleva `fecha_resolucion` y, si tiene `animal_id`, crea su evento individual. `CERRADO` requiere `motivo` |
| `EVENTO_SANITARIO.evolucion` | `EN_CURSO`, `RECUPERADO`, `MUERTO` | `EN_CURSO` figura en Pendientes (RN-029). `MUERTO` → baja por muerte con la enfermedad como causa |
| `EVENTO_SANITARIO.fecha_fin_evolucion` | Opcional | Fecha en que se finaliza el caso como `RECUPERADO` o `MUERTO` (RN-029) |
| `EVENTO_SANITARIO.pelaje`, `observacion` | Opcionales | Solo en `ENFERMEDAD` sin identificar. `animal_id` puede ser nulo únicamente en este tipo y en sus tratamientos, y entonces `categoria_id` es obligatoria en el caso. No se puede completar después (RN-021) |
| `EVENTO_SANITARIO.caso_id` | FK, solo en `TRATAMIENTO` | Obligatorio: el caso de enfermedad al que pertenece. El tratamiento toma de él el `animal_id` (RN-030) |
| `EVENTO_SANITARIO.evolucion` en un caso sin identificar | `MUERTO` | Resta 1 a `sin_identificar` con un `MOVIMIENTO_SIN_IDENTIFICAR` de motivo `MUERTE`; al anular el caso se revierte (RN-028) |
| `RECORDATORIO.animal_id` | Opcional | Nulo en un caso sin identificar; entonces `evento_sanitario_id` es obligatorio y el aviso muestra sus datos |
| `ENFERMEDAD.nombre` | Texto | Valores iniciales: Diarrea, Neumonía, Ombligo, Otra |
| `EVENTO_REPRODUCTIVO.tipo` | `CELO`, `SERVICIO`, `TACTO`, `PARICION`, `ABORTO` | Los atributos usados dependen del tipo (ver abajo) |
| `EVENTO_REPRODUCTIVO.resultado_tacto` | `PRENADA`, `VACIA`, `NO_TACTADA` | En la jornada de tacto se cargan las `VACIA` y, opcionalmente, las `NO_TACTADA`; el resto de las vacas y vaquillonas activas recibe `PRENADA` (RF-023) |
| `EVENTO_REPRODUCTIVO.tipo_parto` | `NORMAL`, `ASISTIDO`, `CESAREA` | |
| `EVENTO_REPRODUCTIVO.estado_cria`, `estado_cria2`, `estado_cria3` | `VIVA`, `MUERTA` | Solo en `PARICION`; los de la segunda cría, si son mellizos, y los de la tercera, si son trillizos. Cada `VIVA` suma 1 a `sin_identificar` (RN-005, RN-034); no se crea ningún animal. `MUERTA` cuenta en la mortalidad de terneros (RN-016). `sexo_cria` y `pelaje_cria` sirven para el conteo de la parición |
| `JORNADA.fecha` | Fecha | El día de trabajo. Todos los eventos de la jornada la toman; lo hecho otro día va en otra jornada (RN-023) |
| `JORNADA.tipo` | `VACUNACION`, `DESPARASITACION`, `TACTO`, `SERVICIO`, `PESADA`, `VENTA`, `VENTA_TERNEROS`, `ENFERMEDAD`, `ANALISIS`, `COMPRA`, `YERRA`, `ALIMENTACION` | |

### Atributos usados por cada tipo de evento reproductivo

| Tipo | Atributos |
|---|---|
| `CELO` | fecha, observaciones |
| `SERVICIO` | Solo para el servicio individual de una hembra con `toro_id` y fecha (RN-004). El servicio con toros en grupo no crea eventos por hembra: es la propia `TEMPORADA_SERVICIO` (una por año, `anio` único), con la entrada y la salida de los toros (`fecha_inicio`, `fecha_fin`), sus toros (`TEMPORADA_TORO`) y una `observacion` (por ejemplo, si cambió los toros a mitad de la temporada). Las vacas se asocian en el tacto |
| `TACTO` | fecha, resultado_tacto, meses_gestacion (opcional), temporada_id (el servicio de la temporada), fecha_probable_parto (solo si hay meses de gestación; si no, se usa el período de parición de la temporada, RN-008) |
| `PARICION` | fecha, tipo_parto, sexo_cria, pelaje_cria, estado_cria y, si son mellizos, sexo_cria2, pelaje_cria2, estado_cria2 (y si son trillizos, sexo_cria3, pelaje_cria3, estado_cria3). `estimada` (bool): el sistema crea la parición estimada, sin crías ni movimiento de sin identificar, cuando termina la gestación (RN-039); al cargar el parto se anula la estimada y se crea la cargada. Si la vaca murió en el parto, la baja (`ANIMAL.motivo_baja` = `MUERTE`, `causa_muerte` = `PARTO`) apunta a este evento |
| `ABORTO` | fecha, observaciones |

> **Alternativa a evaluar en la etapa 2:** dividir `EVENTO_REPRODUCTIVO` en una tabla por tipo (herencia tabla-por-tipo) si los campos nulos complican las validaciones. Se decide al implementar el esquema en Prisma, el ORM elegido.

## Historial de versiones

| Versión | Fecha | Autor | Cambios |
|---|---|---|---|
| 0.1 | 2026-10-10 | Francisco Garcia Martinez | Versión inicial |
| 0.2 | 2026-10-10 | Francisco Garcia Martinez | Rol `ENCARGADO` renombrado a `PEON` |
| 0.3 | 2026-10-10 | Francisco Garcia Martinez | Sin `POTRERO` ni `MOVIMIENTO` (potreros fuera de la v1.0); motivo de baja `TRASLADO` |
| 0.4 | 2026-10-10 | Francisco Garcia Martinez | Sin `caravana_oficial` (una sola caravana, opcional); plan sanitario con ventana de meses, condiciones y `PLAN_ITEM_CATEGORIA` |
| 0.5 | 2026-10-10 | Francisco Garcia Martinez | Sin `PAJUELA` ni toro por servicio: `TEMPORADA_TORO`; `ENFERMEDAD` y casos de enfermedad en `EVENTO_SANITARIO`; jornadas de venta y enfermedad |
| 0.6 | 2026-10-10 | Francisco Garcia Martinez | `VENTA` (datos comerciales y cobro), `REINGRESO`, caravana electrónica, madre verificada, análisis con resultado, frecuencia en años del plan |
| 0.7 | 2026-10-10 | Francisco Garcia Martinez | `COMPRA`, código de caravana del establecimiento, vía de aplicación, objetivo de la desparasitación y aplicaciones mínimas del plan |
| 0.8 | 2026-10-10 | Francisco Garcia Martinez | `lote_producto` pasa a `serie`; categoría de la vacunación masiva |
| 0.9 | 2026-10-10 | Francisco Garcia Martinez | `RECORDATORIO`; marca del producto y vencimiento de la serie |
| 0.10 | 2026-11-03 | Francisco Garcia Martinez | Mellizos, servicio individual, apartados, desbaste/comisión/neto, `COBRO_CUOTA`, forma de pago, `SUPLEMENTACION` y `RESERVA`, ombligo, jornadas de castración y alimentación |
| 0.11 | 2026-11-03 | Francisco Garcia Martinez | Datos del productor reemplazados por datos ficticios (nombre, establecimiento, ubicación, códigos SENASA y montos) para publicar el repositorio |
| 0.12 | 2026-11-04 | Francisco Garcia Martinez | Faltantes sin identificar en vacunaciones y desparasitaciones (RN-027): `FALTANTE_JORNADA`, `FALTANTE_RESOLUCION` y `EVENTO_SANITARIO.aplicado` |
| 0.13 | 2026-11-06 | Francisco Garcia Martinez | `FALTANTE_JORNADA` pasa a una fila por animal, con `animal_id`, `pelaje`, `observacion` y `estado`; se elimina `FALTANTE_RESOLUCION` (RN-027) |
| 0.14 | 2026-11-06 | Francisco Garcia Martinez | Alternativa de `EVENTO_REPRODUCTIVO` referida a Prisma, el ORM elegido |
| 0.15 | 2026-11-06 | Francisco Garcia Martinez | `FALTANTE_JORNADA.pelaje` y `observacion`: solo para animales sin identificar |
| 0.16 | 2026-11-06 | Francisco Garcia Martinez | Se quita `VETERINARIO` de `USUARIO.rol` |
| 0.17 | 2026-11-06 | Francisco Garcia Martinez | `EVENTO_SANITARIO`: `pelaje` y `observacion`; caso de enfermedad sin animal identificado (RN-021) |
| 0.18 | 2026-11-07 | Francisco Garcia Martinez | `EVENTO_SANITARIO`: casos y tratamientos sin identificar, `animal_baja_id` (RN-021, RN-028); `RECORDATORIO.animal_id` opcional |
| 0.19 | 2026-11-07 | Francisco Garcia Martinez | `EVENTO_SANITARIO.fecha_fin_evolucion`; casos en curso en Pendientes (RN-029) |
| 0.20 | 2026-11-07 | Francisco Garcia Martinez | `TRATAMIENTO` vinculado a su caso por `caso_id`; sin `diagnostico` (RN-030) |
| 0.21 | 2026-11-28 | Francisco Garcia Martinez | Claves UUID y `creado_en` para la futura carga offline (RNF-015) |
| 0.22 | 2026-11-28 | Francisco Garcia Martinez | `PLAN_SANITARIO_ITEM`: plazo de la 2.ª dosis (RN-032); `EVENTO_SANITARIO.cuenta_para_plan` (RN-031) |
| 0.23 | 2026-11-28 | Francisco Garcia Martinez | `vencimiento_serie`: serie vencida (RN-033) |
| 0.24 | 2026-11-28 | Francisco Garcia Martinez | Serie y vencimiento también en desparasitaciones |
| 0.25 | 2026-11-28 | Francisco Garcia Martinez | `JORNADA.fecha`: una sola fecha por jornada (RN-023); `DESPARASITACION` en `JORNADA.tipo` |
| 0.26 | 2026-12-02 | Francisco Garcia Martinez | `SERIE_PRODUCTO` con vencimiento y estado (RF-051); `EVENTO_SANITARIO.serie_id` reemplaza a `serie` y `vencimiento_serie`; `PRODUCTO_SANITARIO.droga`; `ESTABLECIMIENTO.dias_avisos` (RN-010) |
| 0.27 | 2026-12-02 | Francisco Garcia Martinez | `EVENTO_SERIE`: una o más series por vacunación o desparasitación (reemplaza `EVENTO_SANITARIO.serie_id`); estado de la serie según si quedó producto |
| 0.28 | 2026-12-02 | Francisco Garcia Martinez | `ANIMAL.inseminado` y `observacion_inseminacion` (pedido del productor) |
| 0.29 | 2026-12-02 | Francisco Garcia Martinez | `marca` pasa de `PRODUCTO_SANITARIO` a `SERIE_PRODUCTO` |
| 0.30 | 2026-12-08 | Francisco Garcia Martinez | Animales sin identificar (RN-034): `ESTABLECIMIENTO.sin_identificar`, `MOVIMIENTO_SIN_IDENTIFICAR`, `JORNADA.sin_identificar` y `COMPRA.terneros_al_pie`; la parición guarda sexo, pelaje y estado de cada cría sin crearla (se quita `cria2_id`); `ANIMAL.caravana` obligatoria; se quitan `ANIMAL.madre_verificada` y `EVENTO_SANITARIO.animal_baja_id` |
| 0.31 | 2026-12-08 | Francisco Garcia Martinez | Nueva tabla `CARAVANA` (tipo `VISUAL` o `ELECTRONICA`, número y vigencia) en lugar de `ANIMAL.caravana` y `ANIMAL.caravana_electronica`; `ESTABLECIMIENTO.codigo_caravana` pasa a `cuig` |
| 0.32 | 2026-12-08 | Francisco Garcia Martinez | `CARAVANA.tipo` lo elige el usuario; cambiar `ESTABLECIMIENTO.cuig` no modifica las caravanas ya cargadas |
| 0.33 | 2026-12-08 | Francisco Garcia Martinez | `CARAVANA_PERDIDA` en `ANIMAL.motivo_baja` y en `MOVIMIENTO_SIN_IDENTIFICAR.motivo` (RN-021) |
| 0.34 | 2026-12-08 | Francisco Garcia Martinez | Se quita `ANIMAL.castrado`: la castración sale de la categoría (novillito y novillo castrados, toro entero). `ANIMAL.sexo` se toma de la categoría salvo en los terneros |
| 0.35 | 2026-12-08 | Francisco Garcia Martinez | `CATEGORIA`: Ternero y Ternera pasan a una sola categoría, Ternero (ambos sexos) |
| 0.36 | 2026-12-08 | Francisco Garcia Martinez | `ANIMAL.fecha_estimada` pasa a `tipo_edad` (fecha, aproximada o dientes) y se agrega `denticion` (RN-035) |
| 0.37 | 2026-12-08 | Francisco Garcia Martinez | La edad y el estado actual de la boca se calculan (no se guardan); `fecha_nacimiento` por dientes = alta − la edad más alta del estado (RN-035) |
| 0.38 | 2026-12-08 | Francisco Garcia Martinez | `ANIMAL.inseminado` pasa a `tipo_nacimiento` (monta o inseminación) con `toro_inseminacion` y `cabana_inseminacion` |
| 0.39 | 2026-12-08 | Francisco Garcia Martinez | `CATEGORIA.edad_min_meses` y `edad_max_meses` (RN-036); `CAMBIO_CATEGORIA.automatico` para el paso de novillito a novillo |
| 0.40 | 2026-12-09 | Francisco Garcia Martinez | `cabana_inseminacion` pasa a `establecimiento_inseminacion` y los datos de la inseminación son opcionales; `LECHE_TERNERO` en `ANIMAL.denticion`; `CARAVANA`: corregir o recaravanear (RN-013) |
| 0.41 | 2026-12-09 | Francisco Garcia Martinez | Categoría Torito en los valores iniciales de `CATEGORIA`; Toro desde los 25 meses; cambio automático de torito a toro |
| 0.42 | 2026-12-09 | Francisco Garcia Martinez | `CAMBIO_CATEGORIA.automatico`: también ternero → vaquillona o torito a los 12 meses |
| 0.43 | 2026-12-09 | Francisco Garcia Martinez | Valores iniciales: Toro desde los 24 meses |
| 0.44 | 2026-12-09 | Francisco Garcia Martinez | `CARAVANA`: la electrónica no se reemplaza, solo se corrige (RN-013) |
| 0.45 | 2026-12-09 | Francisco Garcia Martinez | `ANIMAL.estado` con `ANULADO` (anular el alta) y deshacer una baja (RN-037) |
| 0.46 | 2026-12-09 | Francisco Garcia Martinez | `fecha_nacimiento`, `tipo_edad`, `raza_id`, `pelaje` y `tipo_nacimiento` obligatorios; `MONTA` pasa a `SERVICIO_NATURAL` |
| 0.47 | 2026-12-10 | Francisco Garcia Martinez | `MOVIMIENTO_SIN_IDENTIFICAR`: `CORRECCION` pasa a `CONTEO`, con `cabezas_contadas` (RN-034) |
| 0.48 | 2026-12-11 | Francisco Garcia Martinez | `MOVIMIENTO_SIN_IDENTIFICAR`: cambio 0 para eventos con fecha igual o anterior al último conteo; `observacion` obligatoria en un `CONTEO` menor que lo esperado (RN-034) |
| 0.49 | 2026-12-11 | Francisco Garcia Martinez | El destete deja de ser un evento por animal: se quitan `DESTETE` de `EVENTO_REPRODUCTIVO`, `cria_id` y `peso_destete`; nuevo `JORNADA.cantidad` (terneros destetados, RN-018) |
| 0.50 | 2026-12-11 | Francisco Garcia Martinez | `CAMBIO_CATEGORIA.jornada_id`: la castración de terneros con caravana los pasa a novillito ligado a la jornada (RN-006) |
| 0.51 | 2026-12-12 | Francisco Garcia Martinez | Nuevo `ANIMAL.caravana_perdida_desde`; se quita `CARAVANA_PERDIDA` de `motivo_baja` y de `MOVIMIENTO_SIN_IDENTIFICAR.motivo` (RN-021) |
| 0.52 | 2026-12-12 | Francisco Garcia Martinez | `JORNADA.tipo`: `CASTRACION` pasa a `YERRA`; nuevo `JORNADA.vaquillonas` |
| 0.53 | 2026-12-12 | Francisco Garcia Martinez | `CAMBIO_CATEGORIA.jornada_id`: al corregir la yerra se agregan o se sacan terneros con caravana |
| 0.54 | 2026-12-12 | Francisco Garcia Martinez | Nueva categoría Ternero capado (0–12 meses, `M`); Novillito de 12 a 24; la yerra crea el `CAMBIO_CATEGORIA` a ternero capado |
| 0.55 | 2026-12-12 | Francisco Garcia Martinez | Se quita el destete: sin `DESTETE` en `JORNADA.tipo`, sin `JORNADA.cantidad` ni `edad_destete_dias` |
| 0.56 | 2026-12-14 | Francisco Garcia Martinez | `ANIMAL.forma_alta` (individual, carga rápida o importación): la carga rápida de terneros deja el pelaje vacío (RF-054, RN-038) |
| 0.57 | 2026-12-14 | Francisco Garcia Martinez | `JORNADA.tipo`: `VENTA_TERNEROS` (venta por rango, RN-038); `VENTA` queda para la venta general |
| 0.58 | 2026-12-14 | Francisco Garcia Martinez | `ANIMAL.forma_alta`: la carga rápida de terneros da de alta solo la caravana electrónica (RN-038) |
| 0.59 | 2026-12-14 | Francisco Garcia Martinez | `VENTA`: sin `desbaste_pct`; nuevo `tipo_cambio` (dólar del día) y los importes en dólares calculados (RN-020) |
| 0.60 | 2026-12-14 | Francisco Garcia Martinez | `ANIMAL.forma_alta`: en la carga rápida, la raza se elige por rango (RN-038) |
| 0.61 | 2026-12-14 | Francisco Garcia Martinez | `VENTA.tipo_cambio` opcional (RN-020) |
| 0.62 | 2026-12-15 | Francisco Garcia Martinez | Un solo servicio por temporada (`TEMPORADA_SERVICIO.anio` único), con fechas, toros (`TEMPORADA_TORO`), `observacion` y `jornada_id`, sin eventos por hembra ni toro por vaca; el tacto se asocia a la temporada (RF-022, RF-023, RN-004, RN-008); `resultado_tacto` suma `NO_TACTADA` (la vaca no pasó por el tacto); `EVENTO_REPRODUCTIVO.estimada` para la parición estimada (RN-039) y vaca muerta en el parto con `causa_muerte` = `PARTO`; tercera cría en la parición (trillizos); TEMPORADA_SERVICIO.anio (año en que empieza) en lugar de nombre |
