# Diagrama de Clases

> Anexo 1, punto 3 de la guía de la cátedra. Entrega incremental. Modelo de dominio independiente del lenguaje: los tipos y la sintaxis definitivos se escriben en TypeScript, el lenguaje del stack elegido.

## Modelo de dominio

```mermaid
classDiagram
    direction LR

    class Usuario {
        +string id
        +string nombre
        +string email
        -string passwordHash
        +Rol rol
        +bool activo
        +verificarPassword(pwd) bool
        +puede(permiso) bool
    }
    class Rol {
        <<enumeration>>
        ADMINISTRADOR
        PEON
        CONSULTA
    }
    Usuario --> Rol

    class Establecimiento {
        +string nombre
        +string renspa
        +string cuig
        +string localidad
        +List~int~ diasAvisos
        +int sinIdentificar
        +sumarSinIdentificar(cantidad, motivo, origen)
        +restarSinIdentificar(cantidad, motivo, origen) bool
        +cargarConteo(fecha, cabezasContadas, observacion, usuario)
    }
    class MovimientoSinIdentificar {
        +Date fecha
        +int cambio
        +int cantidadResultante
        +MotivoSinIdentificar motivo
        +int cabezasContadas
        +string observacion
        +Usuario usuario
        +bool anulado
    }
    class MotivoSinIdentificar {
        <<enumeration>>
        PARICION
        COMPRA
        ALTA
        MUERTE
        CONTEO
    }
    Establecimiento "1" *-- "*" MovimientoSinIdentificar : historial
    MovimientoSinIdentificar --> MotivoSinIdentificar

    class Animal {
        +string id
        +List~Caravana~ caravanas
        +TipoNacimiento tipoNacimiento
        +string toroInseminacion
        +string establecimientoInseminacion
        +string observacionInseminacion
        +Sexo sexo
        +Date fechaNacimiento
        +TipoEdad tipoEdad
        +Denticion denticion
        +EstadoAnimal estado
        +FormaAlta formaAlta
        +Date caravanaPerdidaDesde
        +Raza raza
        +Categoria categoria
        +Animal madre
        +Animal padre
        +edadEnMeses() int
        +denticionActual() Denticion
        +categoriaCoincide() bool
        +caravanaVigente(tipo) Caravana
        +identificacion() string
        +agregarCaravana(tipo, numero, fecha)
        +corregirCaravana(tipo, numero)
        +marcarCaravanaPerdida(fecha, observacion)
        +caravanaEncontrada()
        +categoriaSugerida() Categoria
        +estadoReproductivo() EstadoReproductivo
        +enRetiro() bool
        +darDeBaja(fecha, motivo, causa)
        +reingresar(fecha)
        +apartar(destino, motivo)
        +corregirMadre(madre, motivo)
        +cambiarCategoria(categoria, fecha)
        +anularAlta(motivo)
        +deshacerBaja(motivo)
    }
    class Sexo {
        <<enumeration>>
        MACHO
        HEMBRA
    }
    class TipoNacimiento {
        <<enumeration>>
        SERVICIO_NATURAL
        INSEMINACION
    }
    class TipoEdad {
        <<enumeration>>
        FECHA
        APROXIMADA
        DIENTES
    }
    class Denticion {
        <<enumeration>>
        LECHE_TERNERO
        LECHE
        DOS_DIENTES
        CUATRO_DIENTES
        SEIS_DIENTES
        BOCA_LLENA
        RASAMIENTO_PINZAS
        RASAMIENTO_1_MEDIANOS
        RASAMIENTO_2_MEDIANOS
        RASAMIENTO_EXTREMOS
        SIN_DIENTES
        +edadInicialEnMeses() int
        +desdeEdad(meses)$ Denticion
    }
    class FormaAlta {
        <<enumeration>>
        INDIVIDUAL
        CARGA_RAPIDA
        IMPORTACION
    }
    class EstadoAnimal {
        <<enumeration>>
        ACTIVO
        BAJA
        ANULADO
    }
    class EstadoReproductivo {
        <<enumeration>>
        NO_APLICA
        VACIA
        SERVIDA
        PRENADA
    }
    Animal --> Sexo
    Animal --> TipoEdad
    Animal --> TipoNacimiento
    Animal --> Denticion
    Animal --> EstadoAnimal
    Animal --> FormaAlta

    class Caravana {
        +TipoCaravana tipo
        +string numero
        +Date desde
        +Date hasta
        +vigente() bool
        +validarFormato() bool
    }
    class TipoCaravana {
        <<enumeration>>
        VISUAL
        ELECTRONICA
    }
    Animal "1" *-- "1..*" Caravana : caravanas
    Caravana --> TipoCaravana
    Animal ..> EstadoReproductivo

    class Raza {
        +string nombre
    }
    class Categoria {
        +string nombre
        +Sexo sexo
        +int edadMinMeses
        +int edadMaxMeses
        +admiteEdad(meses) bool
        +admiteDenticion(denticion) bool
    }
    Animal "*" --> "1" Raza
    Animal "*" --> "1" Categoria
    Animal "*" --> "0..1" Animal : madre / padre

    class Evento {
        <<abstract>>
        +string id
        +Date fecha
        +Animal animal
        +Jornada jornada
        +bool anulado
        +anular(usuario, motivo)
        +validar()
    }
    class Pesada {
        +decimal pesoKg
        +gananciaDiariaDesde(anterior) decimal
    }
    class CambioCategoria {
        +Categoria anterior
        +Categoria nueva
        +bool automatico
    }
    class EventoSanitario {
        +TipoSanitario tipo
        +ProductoSanitario producto
        +string dosis
        +List~Serie~ series
        +Categoria categoria
        +EventoSanitario caso
        +Enfermedad enfermedad
        +string causaProbable
        +Evolucion evolucion
        +Date fechaFinEvolucion
        +string pelaje
        +string observacion
        +ResultadoAnalisis resultadoAnalisis
        +Objetivo objetivo
        +Date finRetiro
        +Date proximaDosis
        +bool aplicado
        +bool cuentaParaPlan
        +finalizar(evolucion, fecha)
        +calcularFinRetiro()
        +calcularProximaDosis()
    }
    class EventoReproductivo {
        <<abstract>>
        +TemporadaServicio temporada
    }
    class Celo
    class Servicio {
        +Date fechaHasta
    }
    class Tacto {
        +bool prenada
        +int mesesGestacion
        +Date fechaProbableParto
        +periodoParicionEsperado() Periodo
    }
    class Paricion {
        +TipoParto tipoParto
        +List~Cria~ crias
        +bool mellizos
        +bool estimada
        +bool murioMadre
        +criasVivas() int
        +estimarPariciones(fecha)$ List~Paricion~
    }
    class Cria {
        +Sexo sexo
        +string pelaje
        +bool viva
    }
    Paricion "1" *-- "1..2" Cria
    class Aborto

    Evento <|-- Pesada
    Evento <|-- CambioCategoria
    Evento <|-- EventoSanitario
    Evento <|-- EventoReproductivo
    EventoReproductivo <|-- Celo
    EventoReproductivo <|-- Servicio
    EventoReproductivo <|-- Tacto
    EventoReproductivo <|-- Paricion
    EventoReproductivo <|-- Aborto
    Animal "1" o-- "*" Evento : historial

    class ProductoSanitario {
        <<abstract>>
        +string nombre
        +ViaAplicacion via
        +int diasRetiro
        +bool activo
    }
    class Vacuna {
        +int intervaloRefuerzoDias
        +bool obligatoria
    }
    class Antiparasitario {
        +string droga
    }
    class Medicamento {
        +TipoMedicamento tipo
    }
    class Analisis {
        +bool obligatorio
    }
    ProductoSanitario <|-- Vacuna
    ProductoSanitario <|-- Antiparasitario
    ProductoSanitario <|-- Medicamento
    ProductoSanitario <|-- Analisis
    class Serie {
        +ProductoSanitario producto
        +string marca
        +string numero
        +Date vencimiento
        +string cantidad
        +EstadoSerie estado
        +vencidaAl(fecha) bool
        +diasParaVencer(fecha) int
        +terminar()
        +descartar()
    }
    Serie --> ProductoSanitario
    EventoSanitario "*" --> "1..*" Serie : usa
    class PlanSanitarioItem {
        +int anio
        +ProductoSanitario producto
        +int dosisNumero
        +List~Categoria~ categorias
        +int mesDesde
        +int mesHasta
        +Sexo sexo
        +int edadMinMeses
        +int edadMaxMeses
        +bool soloPrenadas
        +int cadaAnios
        +int aplicacionesMinimas
        +int diasMinDosisAnterior
        +int diasMaxDosisAnterior
        +bool activo
        +aplicaA(animal, fecha) bool
    }
    EventoSanitario --> ProductoSanitario
    class Recordatorio {
        +Animal animal
        +EventoSanitario origen
        +Date fecha
        +string motivo
        +bool hecho
        +marcarHecho(fecha)
    }
    Recordatorio --> EventoSanitario
    EventoSanitario "1" o-- "*" EventoSanitario : tratamientos
    class Enfermedad {
        +string nombre
    }
    EventoSanitario --> Enfermedad
    PlanSanitarioItem --> ProductoSanitario
    PlanSanitarioItem "*" --> "1..*" Categoria

    class TemporadaServicio {
        +int anio
        +Date entrada
        +Date salida
        +List~Animal~ toros
        +string observacion
        +periodoParicion() Periodo
    }
    EventoReproductivo --> TemporadaServicio

    class Jornada {
        +string id
        +Date fecha
        +TipoJornada tipo
        +string descripcion
        +int sinIdentificar
        +int vaquillonas
        +Usuario usuario
        +List~Evento~ eventos
        +aplicarA(animales, datos)
    }
    Jornada "0..1" o-- "*" Evento
    class FaltanteJornada {
        +Jornada jornada
        +Categoria categoria
        +Animal animal
        +string pelaje
        +string observacion
        +string estado
        +pendiente() bool
        +actualizarDetalle(pelaje, observacion, usuario)
        +identificar(animal, usuario)
        +marcarAplicado(fecha, usuario)
        +cerrar(motivo, usuario)
    }
    Jornada "1" *-- "*" FaltanteJornada : animales que faltaron
    FaltanteJornada "*" --> "1" Categoria
    FaltanteJornada "*" --> "0..1" Animal : identificado
    class Venta {
        +string comprador
        +int cantidad
        +decimal kilosTotales
        +decimal precioKg
        +decimal tipoCambio
        +decimal comisionPct
        +decimal gastos
        +List~CobroCuota~ cuotas
        +total() decimal
        +neto() decimal
        +pesoPromedio() decimal
        +precioKgUsd() decimal
        +totalUsd() decimal
        +cobrada() bool
    }
    class CobroCuota {
        +int numero
        +Date fechaPrevista
        +decimal monto
        +bool cobrada
    }
    Venta "1" *-- "1..*" CobroCuota
    Jornada "1" --> "0..1" Venta
    class Compra {
        +string vendedor
        +int cantidad
        +decimal kilosTotales
        +decimal precioKg
        +decimal precioCabeza
        +string formaPago
        +Date fechaPago
        +int ternerosAlPie
        +total() decimal
    }
    Jornada "1" --> "0..1" Compra
    class Suplementacion {
        +Date fecha
        +TipoAlimento tipo
        +decimal cantidad
        +string destino
    }
    class Reserva {
        +TipoAlimento tipo
        +decimal stock
        +descontar(cantidad)
    }
    Suplementacion --> Reserva
    Jornada --> Usuario
```

## Servicios de aplicación

Clases que concentran la lógica que cruza varias entidades.

```mermaid
classDiagram
    class ServicioAnimales {
        +alta(datos) Animal
        +cargarConteo(fecha, cabezasContadas, observacion) MovimientoSinIdentificar
        +importar(planilla) ResultadoImportacion
        +buscar(filtros) List~Animal~
        +sugerirCambiosCategoria() List~CambioSugerido~
    }
    class ServicioJornadas {
        +crear(tipo, fecha, animales, datos) Jornada
        +resolverCaravanas(lista) ResultadoResolucion
    }
    class ServicioAlertas {
        +alertasSanitarias(fecha) List~Alerta~
        +alertasReproductivas(fecha) List~Alerta~
        +alertasDeAnimal(animal) List~Alerta~
    }
    class ServicioReportes {
        +stock(fecha, filtros) ReporteStock
        +indicesReproductivos(temporada) ReporteIndices
        +mortandad(desde, hasta, filtros) ReporteBajas
        +coberturaSanitaria(anio) ReporteCobertura
        +terneros(temporada) ReporteTerneros
        +exportar(reporte, formato) Archivo
    }
    class ServicioAuditoria {
        +registrar(usuario, accion, entidad, id, detalle)
        +consultar(filtros) List~RegistroAuditoria~
    }
    class Alerta {
        +TipoAlerta tipo
        +NivelAviso nivel
        +string descripcion
        +Date fechaVencimiento
        +List~Animal~ animales
    }
    ServicioAlertas ..> Alerta
    ServicioAlertas ..> FaltanteJornada : avisos pendientes
    ServicioAlertas ..> EventoSanitario : casos en curso
    ServicioAlertas ..> Serie : series por vencer
    ServicioJornadas ..> ServicioAuditoria
    ServicioAnimales ..> ServicioAuditoria
```

## Notas

- `Animal.edadEnMeses()` y `Animal.denticionActual()` implementan la RN-035: la edad se calcula desde `fechaNacimiento` (real o estimada con `Denticion.edadInicialEnMeses()`) y la boca actual con `Denticion.desdeEdad()`, así que las dos avanzan solas.
- `Categoria.admiteEdad()`, `Categoria.admiteDenticion()` y `Animal.categoriaCoincide()` implementan la RN-036: el alta no se guarda si la edad no entra en el rango de la categoría, el ternero que supera los 12 meses pasa solo a vaquillona o torito (si no se lo castró), el ternero capado que los supera pasa solo a novillito, y el novillito y el torito que superan los 24 meses pasan solos a novillo y a toro.
- `Animal.categoriaSugerida()` implementa la RN-006 y `Tacto.calcularFechaProbableParto()` la RN-008.
- La `Paricion` implementa la RN-005: guarda sexo, pelaje y estado de cada `Cria` (un valor del evento, no un `Animal`) y suma `criasVivas()` a `Establecimiento.sinIdentificar`.
- `Caravana` implementa la RN-001 y la RN-013. Un animal tiene **al menos una** caravana vigente (`hasta` vacío) y **como mucho una de cada tipo**: la de número (`VISUAL`, por ejemplo AB123 B081) y la electrónica (`ELECTRONICA`, el chip). En el alta, el productor elige qué caravana tiene (de número, electrónica o las dos). `Animal.agregarCaravana()` cierra solo la vigente **del mismo tipo** (le pone `hasta`) y abre la nueva: así se agrega el chip a una vaca vieja sin perder su caravana de número, o se recaravanea la de número. El chip es único del animal y no se reemplaza: si se cargó mal, se usa `corregirCaravana()`. Las cerradas quedan en el historial y se pueden buscar. `identificacion()` muestra la de número vigente y, si no tiene, la electrónica. `ServicioJornadas.resolverCaravanas()` y `ServicioAnimales.buscar()` buscan en las vigentes de los dos tipos (la electrónica también por sus últimos dígitos). `Establecimiento.cuig` es el código del establecimiento (AB123): al cargar la caravana de número de un animal del campo, el productor escribe solo el número del animal y el servicio completa el código. `Caravana.numero` guarda el número completo, así que cambiar `cuig` no modifica las caravanas ya cargadas. `Animal.agregarCaravana()` también se usa al recaravanear (cierra la vigente del mismo tipo con la fecha) y `Animal.corregirCaravana()` corrige una mal escrita sin dejar caravana anterior (queda en la auditoría).
- `Establecimiento.sinIdentificar` implementa la RN-034: un único número de animales sin caravana, sin categoría. Cada cambio crea un `MovimientoSinIdentificar` (parición, compra con terneros al pie, alta de un animal del campo, muerte sin identificar o conteo del administrador). `cargarConteo()` calcula `sinIdentificar` como las cabezas contadas menos los animales con caravana activos y rechaza un conteo menor que estos; si es menor que lo esperado, exige la `observacion`. Un movimiento con fecha igual o anterior al último conteo no cambia `sinIdentificar` (queda con `cambio` 0), salvo un alta, que recalcula ese conteo. `Animal.marcarCaravanaPerdida()` no es una baja: solo guarda `caravanaPerdidaDesde`, sin tocar `sinIdentificar`; `agregarCaravana()` de número (recaravaneo) y `caravanaEncontrada()` la vuelven nula (RN-021). `restarSinIdentificar()` devuelve `false` si el número quedaría negativo: el servicio avisa y lo deja en 0. Los animales sin identificar de una vacunación, desparasitación o yerra solo se guardan como cantidad en `Jornada.sinIdentificar`. En la yerra (castración), cada ternero macho con caravana recibe además un `CambioCategoria` a ternero capado ligado a la jornada.
- `Evento.validar()` aplica la RN-002 (animal activo), la RN-003 (solo hembras en eventos reproductivos) y la RN-007 (fechas válidas).
- `Evento.anular()` implementa la RNF-014 y la RN-011 (solo el administrador, con auditoría).
- Un `EventoSanitario` de tratamiento pertenece a su `caso` de enfermedad y toma de él el animal; la evolución es del caso (RN-030). En un caso sin identificar, `animal` queda vacío (RN-021). Si muere, resta 1 a `Establecimiento.sinIdentificar` (RN-028).
- `EventoSanitario.finalizar()` implementa la RN-029: saca el caso en curso de Pendientes como recuperado o muerto.
- `ServicioAlertas` asigna cada aplicación del plan a la campaña cuya ventana está más cerca de su fecha (RN-031), numera las dosis de cada animal (RN-015) y cuenta el plazo de la 2.ª desde la 1.ª (RN-032). Ni la campaña ni el número de dosis se guardan en el evento.
- `ProductoSanitario` es abstracta: una vacuna, un antiparasitario, un medicamento (antibiótico, vitamina u otro) o un análisis tienen datos distintos. En la base es una sola tabla con `tipo` ([DER](der.md)).
- El `ProductoSanitario` dice qué es (lo que usan el plan y los avisos). El laboratorio y el vencimiento son de la `Serie` (el frasco concreto): de una misma vacuna puede haber series de laboratorios y vencimientos distintos, y todas cumplen el plan. Solo las vacunas y los antiparasitarios tienen series. Una vacunación o desparasitación usa una o más series (`EventoSanitario.series`), porque puede terminarse un frasco y abrirse otro; no se sabe a qué animal le tocó cada una. `Serie.vencidaAl(fecha)` implementa la RN-033. Las series se crean al cargar la jornada y quedan `EN_USO` solo si quedó producto (RF-051).
- `ServicioAlertas` calcula el `NivelAviso` de cada vencimiento (RN-010) con `Establecimiento.diasAvisos` (60, 30 y 7): `DOS_MESES`, `UN_MES`, `ULTIMA_SEMANA` o `VENCIDO`. Lo usa para el cierre de la ventana del plan, el plazo máximo de la 2.ª dosis y `Serie.diasParaVencer()` de las series en uso.
- `FaltanteJornada` implementa la RN-027: cada animal que no se vacunó o desparasitó, identificado o no. `identificar()` completa `animal` y marca `aplicado = false` en su `EventoSanitario` de la jornada (no es una anulación: lo puede hacer quien carga vacunas, con auditoría), pero no cierra el aviso. `marcarAplicado()` y `cerrar()` lo cierran. `pendiente()` alimenta el aviso de `ServicioAlertas` y la cobertura.

## Historial de versiones

| Versión | Fecha | Autor | Cambios |
|---|---|---|---|
| 0.1 | 2026-10-10 | Francisco Garcia Martinez | Versión inicial |
| 0.2 | 2026-10-10 | Francisco Garcia Martinez | Rol `ENCARGADO` renombrado a `PEON` |
| 0.3 | 2026-10-10 | Francisco Garcia Martinez | Sin `Potrero` ni `Movimiento` (potreros fuera de la v1.0) |
| 0.4 | 2026-10-10 | Francisco Garcia Martinez | Sin `caravanaOficial`; `identificacion()` para terneros sin caravana; `PlanSanitarioItem` con ventana y condiciones |
| 0.5 | 2026-10-10 | Francisco Garcia Martinez | Sin `Pajuela`; toros por temporada; período de parición; `Enfermedad` y casos en `EventoSanitario`; reporte de terneros |
| 0.6 | 2026-10-10 | Francisco Garcia Martinez | `Venta`, reingreso, caravana electrónica, madre verificada, resultado de análisis y frecuencia del plan |
| 0.7 | 2026-10-10 | Francisco Garcia Martinez | `Compra`, código de caravana, vía de aplicación, objetivo de desparasitación y aplicaciones mínimas |
| 0.8 | 2026-10-10 | Francisco Garcia Martinez | `loteProducto` pasa a `serie`; categoría de la vacunación |
| 0.9 | 2026-10-10 | Francisco Garcia Martinez | `Recordatorio`; marca y vencimiento de la serie |
| 0.10 | 2026-11-03 | Francisco Garcia Martinez | Parición con 1 o 2 crías, `CobroCuota`, desbaste y comisión en `Venta`, forma de pago, `Suplementacion` y `Reserva`, apartar y corregir madre |
| 0.11 | 2026-11-04 | Francisco Garcia Martinez | `FaltanteJornada` y `EventoSanitario.aplicado` (RN-027: animales que faltaron vacunar o desparasitar sin identificar) |
| 0.12 | 2026-11-06 | Francisco Garcia Martinez | `FaltanteJornada` por animal, con pelaje, observación y estado; `actualizarDetalle()` y `marcarAplicado()` (RN-027) |
| 0.13 | 2026-11-06 | Francisco Garcia Martinez | Tipos y sintaxis definitivos en TypeScript, por el stack elegido |
| 0.14 | 2026-11-06 | Francisco Garcia Martinez | Se quita `VETERINARIO` del enumerado `Rol` |
| 0.15 | 2026-11-06 | Francisco Garcia Martinez | `EventoSanitario`: `pelaje` y `observacion` para casos de enfermedad (RN-021) |
| 0.16 | 2026-11-07 | Francisco Garcia Martinez | `EventoSanitario`: sin identificar y `animalBaja` (RN-021, RN-028) |
| 0.17 | 2026-11-07 | Francisco Garcia Martinez | `EventoSanitario.finalizar()` y `fechaFinEvolucion` (RN-029) |
| 0.18 | 2026-11-07 | Francisco Garcia Martinez | `EventoSanitario.caso`: tratamientos dentro del caso; sin `diagnostico` (RN-030) |
| 0.19 | 2026-11-28 | Francisco Garcia Martinez | Identificadores como UUID (RNF-015) |
| 0.20 | 2026-11-28 | Francisco Garcia Martinez | `cuentaParaPlan` y plazo de la 2.ª dosis (RN-031, RN-032) |
| 0.21 | 2026-12-02 | Francisco Garcia Martinez | `ProductoSanitario` abstracta con `Vacuna`, `Antiparasitario`, `Medicamento` y `Analisis`; nueva `Serie` con vencimiento (RF-051); `Alerta.nivel` (RN-010) |
| 0.22 | 2026-12-02 | Francisco Garcia Martinez | `EventoSanitario.series`: una o más series por aplicación |
| 0.23 | 2026-12-02 | Francisco Garcia Martinez | `Animal.inseminado` y `observacionInseminacion`, sin clases nuevas |
| 0.24 | 2026-12-02 | Francisco Garcia Martinez | `marca` pasa de `ProductoSanitario` a `Serie` |
| 0.25 | 2026-12-08 | Francisco Garcia Martinez | Animales sin identificar (RN-034): `Establecimiento.sinIdentificar`, `MovimientoSinIdentificar`, `Jornada.sinIdentificar`, `Compra.ternerosAlPie`; la `Paricion` guarda `Cria` (sexo, pelaje, estado) sin crear animales; se quitan `madreVerificada`, `identificacion()` y `animalBaja` |
| 0.26 | 2026-12-08 | Francisco Garcia Martinez | Caravanas como lista con tipo y vigencia: nueva clase `Caravana` y enumeración `TipoCaravana` (`VISUAL`, `ELECTRONICA`) en lugar de `Animal.caravana` y `Animal.caravanaElectronica`; `caravanaVigente()`, `identificacion()` y `agregarCaravana()`; `ServicioAnimales.agregarElectronicas()` (RF-053); `Establecimiento.codigoCaravana` pasa a `cuig` |
| 0.27 | 2026-12-08 | Francisco Garcia Martinez | Se quita `Caravana.detectarTipo()`: el productor elige el tipo; `cuig` solo completa las caravanas nuevas |
| 0.28 | 2026-12-08 | Francisco Garcia Martinez | Se quitan `ServicioAnimales.altaVarios()` y `agregarElectronicas()`: cada animal se da de alta de a uno |
| 0.29 | 2026-12-08 | Francisco Garcia Martinez | `CARAVANA_PERDIDA` en `MotivoSinIdentificar` y como motivo de `darDeBaja()` (RN-021) |
| 0.30 | 2026-12-08 | Francisco Garcia Martinez | Se quita `Animal.castrado`: sale de la categoría (RN-006) |
| 0.31 | 2026-12-08 | Francisco Garcia Martinez | `Animal.tipoEdad` y `Animal.denticion` con sus enumeraciones (RN-035) |
| 0.32 | 2026-12-08 | Francisco Garcia Martinez | `Animal.denticionActual()`, `Denticion.edadInicialEnMeses()` y `desdeEdad()`: la edad y la boca avanzan solas (RN-035) |
| 0.33 | 2026-12-08 | Francisco Garcia Martinez | `Animal.tipoNacimiento` (monta o inseminación) con toro y cabaña de la inseminación |
| 0.34 | 2026-12-08 | Francisco Garcia Martinez | `Categoria` con rango de edad, `admiteEdad()` y `admiteDenticion()`; `Animal.categoriaCoincide()` (RN-036) |
| 0.35 | 2026-12-09 | Francisco Garcia Martinez | `Animal.establecimientoInseminacion` (antes `cabanaInseminacion`); `Denticion.LECHE_TERNERO`; `Animal.corregirCaravana()` y recaravaneo con `agregarCaravana()` (RN-013) |
| 0.36 | 2026-12-09 | Francisco Garcia Martinez | RN-036: el torito pasa solo a toro |
| 0.37 | 2026-12-09 | Francisco Garcia Martinez | RN-036: ternero → vaquillona o torito automático |
| 0.38 | 2026-12-09 | Francisco Garcia Martinez | `Caravana`: el chip no se reemplaza, solo se corrige (RN-013) |
| 0.39 | 2026-12-09 | Francisco Garcia Martinez | `EstadoAnimal.ANULADO`, `Animal.anularAlta()` y `deshacerBaja()` (RN-037) |
| 0.40 | 2026-12-09 | Francisco Garcia Martinez | `TipoNacimiento.MONTA` pasa a `SERVICIO_NATURAL` |
| 0.41 | 2026-12-10 | Francisco Garcia Martinez | `Establecimiento.cargarConteo()` reemplaza a `corregirSinIdentificar()`; `MotivoSinIdentificar.CONTEO` (RN-034) |
| 0.42 | 2026-12-11 | Francisco Garcia Martinez | `cargarConteo()` recibe la observación, obligatoria si se contó menos que lo esperado; movimientos con fecha anterior al último conteo (RN-034) |
| 0.43 | 2026-12-11 | Francisco Garcia Martinez | Se quita la clase `Destete`: el destete es una `Jornada` con `cantidad` de terneros (RN-018) |
| 0.44 | 2026-12-11 | Francisco Garcia Martinez | La jornada de castración crea un `CambioCategoria` a novillito (con su `jornada`, heredada de `Evento`) por cada ternero con caravana (RN-006) |
| 0.45 | 2026-12-12 | Francisco Garcia Martinez | "Perdió la caravana" deja de ser un motivo de baja y de `MotivoSinIdentificar`: `Animal.caravanaPerdidaDesde`, `marcarCaravanaPerdida()` y `caravanaEncontrada()` (RN-021) |
| 0.46 | 2026-12-12 | Francisco Garcia Martinez | La castración pasa a ser la jornada de yerra, con `Jornada.vaquillonas` |
| 0.47 | 2026-12-12 | Francisco Garcia Martinez | La yerra pasa al ternero a ternero capado, que a los 12 meses pasa solo a novillito (RN-006, RN-036) |
| 0.48 | 2026-12-12 | Francisco Garcia Martinez | Se quitan `Jornada.cantidad` y `edadDesteteDias` (sin destete) |
| 0.49 | 2026-12-14 | Francisco Garcia Martinez | `Animal.formaAlta` y enum `FormaAlta` (carga rápida de terneros, RF-054) |
| 0.50 | 2026-12-14 | Francisco Garcia Martinez | `Venta`: sin `desbastePct`; `tipoCambio`, `precioKgUsd()` y `totalUsd()` (RN-020) |
| 0.51 | 2026-12-15 | Francisco Garcia Martinez | `TemporadaServicio` es el único servicio del año: entrada, salida, toros y observación, sin vacas ni toro por vaca; el tacto se asocia a la temporada (RF-022, RF-023, RN-004); `Paricion.estimada`, `murioMadre` y `estimarPariciones(fecha)` (RF-055, RN-039); TemporadaServicio.anio (año en que empieza) |
