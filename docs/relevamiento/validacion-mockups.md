# Validación de los mockups con el productor

> Lista de todos los flujos de la aplicación, para mostrárselos al productor uno por uno (preguntas 41 a 44 de la [guía de entrevista](guia-entrevista-productor.md)). Cuando da el visto bueno, se tilda el casillero (`- [ ]` → `- [x]`) y se anota la fecha. Si pide cambios, se anotan en **Observaciones** y el flujo queda sin tildar hasta volver a mostrarlo.

**Cómo abrir los mockups:** `start docs\07-modelado\mockups\index.html` (o hacer clic en cada enlace). Los datos son de ejemplo y los botones "Guardar" no guardan nada.

**En cada flujo preguntarle:** ¿se entiende? ¿Es así como lo hace? ¿Le falta o le sobra algo? ¿Usaría otras palabras? *(pregunta 44: anotar los nombres que use él)*

**Alcance:** cada flujo está marcado como `MVP` (flujo principal), `Adicional` (suma valor, pero no es parte del alcance inicial) o `Mixto`. Son 32 de MVP, 12 adicionales y 1 mixto. Es una propuesta del alumno (2026-11-29), pendiente de acordar con el productor; el [alcance](../03-alcance-y-requisitos.md) y la [matriz](../04-matriz-trazabilidad.md) todavía no la reflejan.

## Avance

| Módulo | Flujos | Aprobados |
|---|---|---|
| 1. Entrada y tablero | 3 | 1 |
| 2. Animales | 7 | 0 |
| 3. Jornadas | 14 | 0 |
| 4. Sanidad | 7 | 0 |
| 5. Reproducción | 5 | 0 |
| 6. Reportes | 6 | 0 |
| 7. Alimentación | 1 | 0 |
| 8. Configuración | 3 | 0 |
| **Total** | **46** | **1** |

---

## 1. Entrada y tablero

- [x] **F01 — Iniciar sesión y recuperar la contraseña** · [login](../07-modelado/mockups/login.html) · [recuperar](../07-modelado/mockups/recuperar.html) — `MVP` (adicional: recuperar la contraseña)
  - Mostrar: entrar con email y contraseña; qué pasa si se la olvida.
  - Fecha OK: 2026-11-29 · Observaciones:
- [ ] **F02 — Tablero de inicio** · [inicio](../07-modelado/mockups/inicio.html) *(pregunta 41)* — `MVP`
  - Mostrar: accesos rápidos, rodeo por categoría con la línea de **animales sin identificar** (y cómo corregirla), pendientes del día, preñez, enfermos y mortalidad de terneros, últimas jornadas.
  - Preguntar: ¿qué agregaría o sacaría?
  - Fecha OK: ____ · Observaciones:
- [ ] **F03 — Pendientes** · [pendientes](../07-modelado/mockups/alertas.html) — `Adicional` (las alertas en sí son MVP; lo adicional es la pantalla única)
  - Mostrar: vacunas obligatorias, ventana del plan abierta, animales en tratamiento (llevan a Sanidad y se actualizan solos), revisiones de animales tratados, vacas que faltan parir, terneros sin castrar, cuotas por cobrar, apartados, rollos.
  - Mostrar: los avisos agrupados por nivel (vencidos, última semana, este mes, próximos 2 meses), con los productos guardados por vencer.
  - Preguntar: ¿los avisos a 2 meses, 1 mes y 1 semana se entienden así? (los pidió el 2026-12-02)
  - Fecha OK: ____ · Observaciones:

## 2. Animales

- [ ] **F04 — Listado de animales** · [animales](../07-modelado/mockups/animales.html) — `MVP` (adicional: exportar a PDF y Excel)
  - Mostrar: buscar por caravana, filtros, solo animales con caravana (los terneros al pie suman a "sin identificar"), exportar a PDF y Excel.
  - Fecha OK: ____ · Observaciones:
- [ ] **F05 — Ficha del animal** · [ficha](../07-modelado/mockups/animal-ficha.html) *(pregunta 42)* — `MVP` (adicional: pesadas, genealogía, cambios de categoría, servicio individual y celo)
  - Mostrar: datos, resumen, pestañas de reproducción, sanidad, pesadas, categorías, crías y genealogía; corregir la madre; servicio individual con toro conocido.
  - Preguntar: ¿es la información que busca de una vaca?
  - Fecha OK: ____ · Observaciones:
- [ ] **F06 — Nuevo animal y reingreso** · [nuevo animal](../07-modelado/mockups/animal-nuevo.html) — `MVP` (el reingreso entra simple: desde Nuevo animal, al escribir la caravana de un animal trasladado, o desde su ficha, buscándolo en Animales con el estado "Dados de baja")
  - Mostrar: elegir qué caravana tiene (de número, electrónica o las dos) y escribir solo el número del animal, con el código del establecimiento de la configuración, raza preseleccionada, carga de a un animal (también los terneros caravaneados para venderlos), aviso de que cada animal del campo resta 1 a los sin identificar, aviso de reingreso de un animal que vuelve de otro campo.
  - Fecha OK: ____ · Observaciones:
- [ ] **F46 — Carga rápida de terneros** · [carga rápida](../07-modelado/mockups-mvp/terneros-rapido.html) — `MVP`
  - Mostrar: rangos de chips por sexo y raza (machos 032000000001010 a 034 salteando el 021, hembras 032000000001035 a 060), el hasta escrito solo con los últimos números, el desde sugerido y un ternero suelto con otro chip; después, la [venta](../07-modelado/mockups-mvp/jornada-nueva.html?tipo=venta) eligiendo 10 machos y 10 hembras por rango de chips, y los rangos que quedan para la próxima tanda. También la [venta general](../07-modelado/mockups-mvp/jornada-nueva.html?tipo=venta-general) de vacas viejas de a una caravana y el [registro](../07-modelado/mockups-mvp/jornada-venta.html) de cada venta.
  - [ ] ¿Separa siempre un tramo de chips para machos y otro para hembras? ¿Cambian siempre solo los últimos 3 o 4 números? ¿Le alcanza con chip y sexo, o quiere anotar algo más de esos terneros (pelaje, peso)?
  - Fecha OK: ____ · Observaciones:
- [ ] **F07 — Dar de baja** · [ficha → Dar de baja](../07-modelado/mockups/animal-ficha.html) — `MVP`
  - Mostrar: venta, muerte (causa si la sabe), traslado a otro campo propio.
  - Fecha OK: ____ · Observaciones:
- [ ] **F08 — Apartar para vender o descartar** · [animales](../07-modelado/mockups/animales.html) · [ficha → Apartar](../07-modelado/mockups/animal-ficha.html) — `Adicional`
  - Mostrar: marcar animales apartados, verlos en el listado y cargarlos en la venta.
  - Fecha OK: ____ · Observaciones:
- [ ] **F09 — Importar el rodeo desde una planilla** · [importar](../07-modelado/mockups/importar.html) — `MVP`
  - Mostrar: planilla modelo, revisión de errores fila por fila.
  - Preguntar: ¿prefiere cargar el rodeo inicial a mano o con una planilla?
  - Fecha OK: ____ · Observaciones:

## 3. Jornadas (cargar muchos animales de una vez) *(pregunta 43)*

- [ ] **F10 — Vacunar** (por categoría, con marca, serie y vencimiento) · [abrir](../07-modelado/mockups/jornada-nueva.html?tipo=vacunar) — `MVP` (adicional: resolver los que faltaron)
  - Mostrar: una sola fecha por jornada (lo hecho otro día va en otra jornada, con los mismos datos); las vacas vacunadas a medias ("3 pendientes de 92"); el aviso de serie vencida (poner un vencimiento anterior); agregar una segunda serie si se terminó el frasco, aunque sea de otro laboratorio; al confirmar, la pregunta "¿te quedó producto?" de cada serie.
  - Mostrar: si faltaron animales, carga una o varias caravanas o, si no se acuerda, por categoría con pelaje y observación ("vaca colorada, la que estaba renga"). Queda con aviso en [Pendientes](../07-modelado/mockups/alertas.html) y con **Resolver** elige la caravana entre las vacas coloradas, marca que ya la vacunó o que no se va a vacunar.
  - Fecha OK: ____ · Observaciones:
- [ ] **F11 — Desparasitar** (por categoría, contra qué, serie y vencimiento obligatorios, estado del plan por categoría, aviso para rotar la droga) · [abrir](../07-modelado/mockups/jornada-nueva.html?tipo=desparasitar) — `MVP` (adicional: resolver los que faltaron)
  - Mostrar: los que faltaron, igual que en la vacunación; un animal identificado también queda con aviso y figura en su [ficha](../07-modelado/mockups/animal-ficha.html).
  - Fecha OK: ____ · Observaciones:
- [ ] **F12 — Enfermos** (cada animal por caravana o sin identificar) · [abrir](../07-modelado/mockups/jornada-nueva.html?tipo=enfermos) — `MVP`
  - Fecha OK: ____ · Observaciones:
- [ ] **F13 — Análisis** (raspaje de toros, sangrado, resultado por animal) · [abrir](../07-modelado/mockups/jornada-nueva.html?tipo=analisis) — `Adicional`
  - Fecha OK: ____ · Observaciones:
- [ ] **F14 — Tacto** (preñada o vacía, parición esperada) · [abrir](../07-modelado/mockups/jornada-nueva.html?tipo=tacto) — `MVP`
  - Mostrar en el [MVP](../07-modelado/mockups-mvp/jornada-nueva.html?tipo=tacto): el tacto se asocia al servicio de la temporada (no se elige: hay uno por año) y la parición esperada sale de ese servicio. Se cargan solo las vacías (B133, A140) y, opcionalmente, las que no pasaron (C015); el resto queda preñada (97 − 1 − 2 = 94).
  - [ ] ¿Le sirve cargar solo las vacías? ¿Siempre pasan todas las vacas y vaquillonas, o a veces queda alguna sin tactar?
  - Fecha OK: ____ · Observaciones:
- [ ] **F15 — Servicio** (entrada y salida de los 4 toros) · [abrir](../07-modelado/mockups/jornada-nueva.html?tipo=servicio) — `MVP`
  - Mostrar en el [MVP](../07-modelado/mockups-mvp/jornada-nueva.html?tipo=servicio): un solo servicio por año, con fechas, toros y observación (sin vacas); no deja cargar un segundo servicio en el mismo año. En [Reproducción](../07-modelado/mockups-mvp/reproduccion.html#temporada), el servicio 2025 con los 4 toros y el cambio de toros anotado en la observación (del 27/08 al 31/10 con A007 y A011, desde el 01/11 con A102 y A115).
  - [ ] Cuando cambia los toros a mitad de la temporada, ¿le alcanza con anotarlo como observación? ¿Tacta todas las vacas de la temporada juntas?
  - Fecha OK: ____ · Observaciones:
- [ ] **F16 — Yerra** (castración: terneros con y sin caravana, y cantidad de vaquillonas) · [abrir](../07-modelado/mockups-mvp/jornada-nueva.html?tipo=castrar) — `MVP`
  - [ ] ¿Qué cuenta como vaquillonas en la yerra: las terneras hembras o todas las vaquillonas del campo?
  - Fecha OK: ____ · Observaciones:
- [ ] **F18 — Venta** (kilos del lote, desbaste, precio, comisión, neto, cuotas de cobro, aviso de retiro) · [abrir](../07-modelado/mockups/jornada-nueva.html?tipo=venta) — `Adicional` (la baja por venta es MVP; lo adicional son los datos comerciales y el cobro)
  - Preguntar: ¿los datos de la venta son los que anota en el cuaderno?
  - Fecha OK: ____ · Observaciones:
- [ ] **F19 — Compra** (vacas con caravana y cuántos terneros al pie vinieron, forma de pago) · [abrir](../07-modelado/mockups/jornada-nueva.html?tipo=compra) — `Adicional`
  - Fecha OK: ____ · Observaciones:
- [ ] **F20 — Pesar** · [abrir](../07-modelado/mockups/jornada-nueva.html?tipo=pesar) — `Adicional`
  - Fecha OK: ____ · Observaciones:
- [ ] **F21 — Alimentación** (rollos, silo, parcela) · [abrir](../07-modelado/mockups/jornada-nueva.html?tipo=alimentar) — `Adicional`
  - Fecha OK: ____ · Observaciones:
- [ ] **F22 — Historial de jornadas** · [jornadas](../07-modelado/mockups/jornadas.html) — `MVP`
  - Fecha OK: ____ · Observaciones:
- [ ] **F23 — Detalle y anulación de una jornada** · [detalle](../07-modelado/mockups/jornada-detalle.html) — `MVP`
  - Fecha OK: ____ · Observaciones:

## 4. Sanidad

- [ ] **F24 — Vacunas pendientes según el plan** · [sanidad](../07-modelado/mockups/sanidad.html) — `MVP`
  - Fecha OK: ____ · Observaciones:
- [ ] **F25 — Tratamiento del animal enfermo y aviso para revisarlo** · [sanidad → Animal enfermo](../07-modelado/mockups/sanidad.html) · [sanidad → enfermos → Tratar](../07-modelado/mockups/sanidad.html#enfermos) — `MVP` (adicional: aviso para revisar)
  - Mostrar: el enfermo y su tratamiento en una sola carga, agregar otro después, retiro calculado, "avisarme en 3 días".
  - Preguntar: lo que no es una enfermedad (una herida, una vitamina), ¿lo cargaría con la enfermedad "Otra" o suma opciones al catálogo? ¿Algún tratamiento no tiene que quedar en seguimiento?
  - Fecha OK: ____ · Observaciones:
- [ ] **F26 — Animales enfermos** · [sanidad → enfermos](../07-modelado/mockups/sanidad.html#enfermos) — `MVP`
  - Mostrar: una sola grilla, con o sin tratamiento, y sus filtros; finalizar un animal (se recuperó o murió) y ver que el aviso desaparece de Pendientes; un caso sin identificar ("ternero colorado, estaba rengo") en el historial y sin ficha. Confirmar con el productor qué pasa si muere: cuenta en la mortalidad y el stock baja en 1 (RN-028).
  - Fecha OK: ____ · Observaciones:
- [ ] **F27 — Análisis y período de retiro** · [análisis](../07-modelado/mockups/sanidad.html#analisis) · [retiro](../07-modelado/mockups/sanidad.html#retiro) — `Mixto` (retiro: MVP; análisis: adicional)
  - Fecha OK: ____ · Observaciones:
- [ ] **F28 — Historial y búsqueda por serie de vacuna** · [historial](../07-modelado/mockups/sanidad.html#historial) — `MVP`
  - Fecha OK: ____ · Observaciones:
- [ ] **F29 — Plan sanitario anual** · [plan sanitario](../07-modelado/mockups/plan-sanitario.html) — `MVP`
  - Mostrar: vacunas, desparasitaciones y análisis con sus meses; ítems inactivos (neumonía, aftosa estratégica); plazo de la 2.ª dosis en días desde la 1.ª.
  - Preguntar: ¿está bien el plan? Confirmar que la mosca va de diciembre a marzo. Llevar también el [plan relevado](plan-sanitario-establecimiento.md).
  - Fecha OK: ____ · Observaciones:
- [ ] **F45 — Productos guardados y su vencimiento** · [sanidad → productos guardados](../07-modelado/mockups/sanidad.html#productos) — `MVP`
  - Mostrar: la serie que sobró de una vacunación queda guardada; el aviso a 2 meses, 1 mes, 1 semana y vencido; "Se terminó" y "Lo descarté", y el filtro para ver las terminadas y descartadas; en el [detalle de la jornada](../07-modelado/mockups/jornada-detalle.html), las series usadas y su estado; en la próxima vacunación, elegir la serie guardada.
  - Preguntar: ¿le sirve que le pregunte al final de cada jornada si le quedó producto? Como la serie del antiparasitario no la anotaba siempre (pregunta 61), confirmar que la puede cargar.
  - Fecha OK: ____ · Observaciones:

## 5. Reproducción

- [ ] **F30 — Avance de la parición** · [reproducción](../07-modelado/mockups/reproduccion.html#paricion) — `MVP`
  - Mostrar: paridas, nacidos por pelaje y sexo, mellizos, vacas que faltan parir.
  - Fecha OK: ____ · Observaciones:
- [ ] **F31 — Registrar un parto (y mellizos)** · [parto](../07-modelado/mockups/paricion.html) — `MVP`
  - Mostrar en el [MVP](../07-modelado/mockups-mvp/paricion.html): el parto con la vaca muerta (se da de baja) y, en [Reproducción](../07-modelado/mockups-mvp/reproduccion.html#t24-estimadas) (temporada 2024), las paridas estimadas que el sistema pasó solas al terminar la gestación, sin sumar crías, con el aviso de cargar el conteo de cabezas.
  - Mostrar también cómo se llega al parto: [Nueva jornada → Parto](../07-modelado/mockups-mvp/jornada-nueva.html?tipo=parto) escribiendo la caravana de la vaca, o la opción Parto o aborto de Registrar evento en la [ficha](../07-modelado/mockups-mvp/animal-ficha.html) (solo en vacas y vaquillonas preñadas). En la misma pantalla se registra el aborto ("¿Qué pasó?: Abortó").
  - [ ] ¿Le sirve que las preñadas pasen solas a paridas? ¿Cuándo cuenta las cabezas después de la parición?
  - Mostrar: la cría no se da de alta; suma 1 a los animales sin identificar.
  - Fecha OK: ____ · Observaciones:
- [ ] **F32 — Temporada de servicio y servicio individual** · [temporada](../07-modelado/mockups/reproduccion.html#temporada) — `MVP` (adicional: servicio individual)
  - Fecha OK: ____ · Observaciones:
- [ ] **F33 — Vacías** · [vacías](../07-modelado/mockups/reproduccion.html#vacias) — `MVP`
  - Fecha OK: ____ · Observaciones:
- [ ] **F34 — Animales sin identificar** (cuántos hay, su historial y el conteo de cabezas) · [Animales → sin identificar](../07-modelado/mockups/animales.html#sin-identificar) — `MVP`
  - Mostrar "Cargar un conteo": la cuenta (contadas − con caravana), el aviso si contó menos de lo esperado y la observación de por qué.
  - Preguntar: ¿le sirve un solo número de animales sin caravana? ¿Sabe siempre cuántas cabezas tiene para corregirlo? *(pregunta 63, RN-034)*
  - Preguntar: ¿cuántos terneros sin caravana tiene en la temporada (los caravanea al destete o antes)? ¿Cuenta el total de cabezas o solo los que no tienen caravana? *(pregunta 63)*
  - Preguntar: ¿vende o lleva a otro campo vacas con el ternero al pie? ¿En el campo hay hacienda ajena (pastaje o capitalización)? *(pregunta 63)*
  - Fecha OK: ____ · Observaciones:

## 6. Reportes

- [ ] **F35 — Stock y cómo varía en el año** · [stock](../07-modelado/mockups/reportes.html#stock) — `MVP`
  - Fecha OK: ____ · Observaciones:
- [ ] **F36 — Índices y conteo de la parición** · [índices](../07-modelado/mockups/reportes.html#indices) — `MVP`
  - Fecha OK: ____ · Observaciones:
- [ ] **F37 — Mortalidad y enfermedades de terneros** · [terneros](../07-modelado/mockups/reportes.html#terneros) — `Adicional` (la mortalidad de terneros también está en Bajas, que es MVP)
  - Fecha OK: ____ · Observaciones:
- [ ] **F38 — Ventas, compras y cobros** · [ventas](../07-modelado/mockups/reportes.html#ventas) — `Adicional`
  - Fecha OK: ____ · Observaciones:
- [ ] **F39 — Bajas** · [bajas](../07-modelado/mockups/reportes.html#bajas) — `MVP`
  - Fecha OK: ____ · Observaciones:
- [ ] **F40 — Cobertura sanitaria** · [cobertura](../07-modelado/mockups/reportes.html#cobertura) — `Adicional`
  - Fecha OK: ____ · Observaciones:

## 7. Alimentación

- [ ] **F41 — Alimentación y reservas** · [alimentación](../07-modelado/mockups/alimentacion.html) — `Adicional`
  - Mostrar: stock de rollos y silo, últimas entregas, entrada de rollos.
  - Fecha OK: ____ · Observaciones:

## 8. Configuración

- [ ] **F42 — Establecimiento y copia de seguridad** · [establecimiento](../07-modelado/mockups/configuracion.html) — `Adicional`
  - Mostrar: código AB123, días de aviso (60, 30 y 7), temporada habitual, copia de seguridad.
  - Fecha OK: ____ · Observaciones:
- [ ] **F43 — Catálogos** · [catálogos](../07-modelado/mockups/catalogos.html) — `MVP`
  - Mostrar: productos con su forma de aplicación, sin laboratorio (va con cada serie; vienen los del plan), enfermedades, toros, categorías, razas; en la vacunación, agregar un producto nuevo con "+ Nuevo producto".
  - Fecha OK: ____ · Observaciones:
- [ ] **F44 — Usuarios y auditoría** · [usuarios](../07-modelado/mockups/usuarios.html) — `MVP` (adicional: auditoría)
  - Mostrar: él como administrador, la familia como consulta, qué hace cada rol.
  - Fecha OK: ____ · Observaciones:

---

## Dudas para aprovechar el encuentro

- [ ] ¿Alguna vez usó la misma vacuna de dos laboratorios? ¿El retiro de un antiparasitario cambia según la marca, o alcanza con uno por producto?
- [ ] ¿Qué significa "(Azul)" al lado de algunas vacas en el cuaderno?
- [ ] Cuando vacuna o desparasita, ¿hace todo el mismo día o en varios días? (si es otro día, se carga como otra jornada)
- [ ] ¿De qué tamaño es la pantalla de su PC?
- [ ] Más adelante, ¿cargaría en el campo con un celular o llevando una notebook, o seguiría anotando en papel? ¿Hay señal donde está la manga? *(PWA, v2.0)*
- [ ] Cuando falta un animal y no se acuerda de la caravana, ¿le sirve anotar la categoría, el pelaje y una observación ("vaca colorada, la que estaba renga")? ¿Le sirve que todos los que no se vacunaron queden con aviso hasta resolverlos, y elegir la caravana después entre las vacas de ese pelaje? *(RN-027)*
- [ ] Si los terneros al pie no se registran uno por uno y quedan como un solo número de "sin identificar" hasta que los caravanea y da de alta, ¿le alcanza? ¿Le molesta no ver en la ficha del ternero las vacunas que recibió antes de tener caravana? *(RN-034, pregunta 63)*
- [ ] Si adelanta o atrasa una vacuna, ¿esa aplicación reemplaza a la del año, o hay casos en que tendría que volver a darla? *(RN-031)*
- [ ] Para Rotatec y mancha, ¿entre cuántos días después de la 1.ª da la 2.ª? Si pasa mucho tiempo, ¿la cuenta como 2.ª o vuelve a empezar? *(RN-032)*

## Nombres que usa el productor *(pregunta 44)*

| Dice | En la app dice | ¿Cambiar? |
|---|---|---|
| | | |

## Historial de versiones

| Versión | Fecha | Autor | Cambios |
|---|---|---|---|
| 0.1 | 2026-11-03 | Francisco Garcia Martinez | Versión inicial: 44 flujos para validar con el productor |
| 0.2 | 2026-11-03 | Francisco Garcia Martinez | Datos del productor reemplazados por datos ficticios (nombre, establecimiento, ubicación, códigos SENASA y montos) para publicar el repositorio |
| 0.3 | 2026-11-04 | Francisco Garcia Martinez | Faltantes sin identificar en F10 y F11, y duda para confirmar RN-027 con el productor |
| 0.4 | 2026-11-06 | Francisco Garcia Martinez | Faltantes con pelaje y observación, aviso para todos y duda de RN-027 ampliada |
| 0.5 | 2026-11-06 | Francisco Garcia Martinez | F10: se pueden cargar varias caravanas |
| 0.6 | 2026-11-06 | Francisco Garcia Martinez | F12: filas de animales enfermos |
| 0.7 | 2026-11-07 | Francisco Garcia Martinez | F12 y F26: animales sin identificar; RN-028 a confirmar con el productor |
| 0.8 | 2026-11-07 | Francisco Garcia Martinez | F03: animales en tratamiento |
| 0.9 | 2026-11-07 | Francisco Garcia Martinez | F25: tratamiento dentro del animal enfermo; consulta por lo que no es una enfermedad |
| 0.10 | 2026-11-07 | Francisco Garcia Martinez | F03, F25 y F26: tratar y finalizar en Sanidad |
| 0.11 | 2026-11-07 | Francisco Garcia Martinez | F26: grilla única de enfermos y filtros |
| 0.12 | 2026-11-28 | Francisco Garcia Martinez | Duda sobre la carga en el campo (v2.0) |
| 0.13 | 2026-11-28 | Francisco Garcia Martinez | Dudas sobre aplicaciones fuera de la ventana y 2.ª dosis (RN-031, RN-032); F29 |
| 0.14 | 2026-11-28 | Francisco Garcia Martinez | F10: fecha general y categoría vacunada a medias |
| 0.15 | 2026-11-28 | Francisco Garcia Martinez | F10: aviso de serie vencida |
| 0.16 | 2026-11-28 | Francisco Garcia Martinez | F11: serie y vencimiento |
| 0.17 | 2026-11-28 | Francisco Garcia Martinez | F11: estado del plan |
| 0.18 | 2026-11-28 | Francisco Garcia Martinez | F10 y duda de la fecha: una sola fecha por jornada |
| 0.19 | 2026-11-29 | Francisco Garcia Martinez | F18: aviso de retiro |
| 0.20 | 2026-11-29 | Francisco Garcia Martinez | F01 aprobado por el productor |
| 0.21 | 2026-11-29 | Francisco Garcia Martinez | Cada flujo marcado como MVP, adicional o mixto |
| 0.22 | 2026-12-02 | Francisco Garcia Martinez | F03 y F42: avisos a 2 meses, 1 mes y 1 semana (RN-010); nuevo F45 (productos guardados) |
| 0.23 | 2026-12-02 | Francisco Garcia Martinez | F10, F11 y F45: varias series por jornada, serie obligatoria en la desparasitación y pregunta de si quedó producto |
| 0.24 | 2026-12-02 | Francisco Garcia Martinez | F45: series terminadas y descartadas, y series usadas en el detalle de la jornada |
| 0.25 | 2026-12-02 | Francisco Garcia Martinez | F43: productos precargados y alta desde la jornada |
| 0.26 | 2026-12-02 | Francisco Garcia Martinez | F10 y F43: el laboratorio va con cada serie; duda sobre dos laboratorios y el retiro por marca |
| 0.27 | 2026-12-08 | Francisco Garcia Martinez | Animales sin identificar (RN-034): F02, F04, F06, F12, F16, F17, F19 y F31; F34 pasa a "Animales sin identificar"; nueva duda para el encuentro |
| 0.28 | 2026-12-08 | Francisco Garcia Martinez | P05: un solo campo de caravana que reconoce el tipo |
| 0.29 | 2026-12-08 | Francisco Garcia Martinez | P05: elegir el tipo de caravana y escribir solo el número del animal |
| 0.30 | 2026-12-08 | Francisco Garcia Martinez | P05: sin alta de varios animales a la vez |
| 0.31 | 2026-12-11 | Francisco Garcia Martinez | F34: el link pasa a la pestaña "Sin identificar" de Animales; se muestra el conteo de cabezas y se suman dudas para el encuentro (pregunta 63) |
| 0.32 | 2026-12-11 | Francisco Garcia Martinez | F06: el reingreso simple pasa al MVP (decisión del alumno) |
| 0.33 | 2026-12-11 | Francisco Garcia Martinez | F05 y F32: el celo y el servicio individual quedan fuera del MVP (decisión del alumno) |
| 0.34 | 2026-12-12 | Francisco Garcia Martinez | F16: la castración pasa a llamarse yerra y registra las vaquillonas; pregunta sobre qué se cuenta |
| 0.35 | 2026-12-12 | Francisco Garcia Martinez | F06: el reingreso también desde la ficha del animal |
| 0.36 | 2026-12-12 | Francisco Garcia Martinez | Se quita F17 (destete): el destete no se registra |
| 0.37 | 2026-12-14 | Francisco Garcia Martinez | Nueva F46: carga rápida de terneros y venta por rango |
| 0.38 | 2026-12-14 | Francisco Garcia Martinez | F46: venta general y registro de la venta |
| 0.39 | 2026-12-14 | Francisco Garcia Martinez | F46: los terneros que se venden llevan solo la caravana electrónica; carga rápida y venta por rango de chips |
| 0.40 | 2026-12-14 | Francisco Garcia Martinez | F46: raza por rango en la carga rápida |
| 0.41 | 2026-12-15 | Francisco Garcia Martinez | F14 y F15: un solo servicio por año en el MVP, con el cambio de toros como observación, y preguntas para el productor; F31: las estimadas se muestran en la temporada 2024; F14: el tacto carga solo las vacías y las que no pasaron; F31: vaca muerta en el parto y parición estimada; F31: cómo se llega al parto; F31: el aborto en la pantalla del parto |
