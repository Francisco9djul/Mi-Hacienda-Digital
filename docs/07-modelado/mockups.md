# Mockups de la Interfaz

> Anexo 1, punto 4 de la guía de la cátedra. Entrega incremental. Son **wireframes de baja fidelidad** para validar con el productor la estructura y el flujo de las pantallas antes del diseño visual.

## Mockups navegables en HTML

Los mockups de alta fidelidad están en [`mockups/`](mockups/index.html): son pantallas HTML estáticas, navegables entre sí y con datos de ejemplo. Para verlas, abrí [`mockups/index.html`](mockups/index.html) en el navegador (doble clic en el archivo). No necesitan servidor ni conexión a internet.

El recorrido de todas las pantallas está descripto en `flujos-mockups.pdf`, que se guarda fuera del repositorio porque contiene datos reales del productor: 24 flujos (más las 10 variantes de la Nueva jornada), con sus puntos de entrada, pasos, resultado y roles, y un anexo con una captura de cada pantalla.

| Código | Pantalla | Archivo | RF |
|---|---|---|---|
| P01 | Inicio de sesión | [login.html](mockups/login.html) | RF-001 |
| P01b | Recuperar contraseña | [recuperar.html](mockups/recuperar.html) | RF-002 |
| P02 | Tablero de inicio (con los animales sin identificar) | [inicio.html](mockups/inicio.html) | RF-034, RF-019, RF-027, RF-052 |
| P03 | Listado de animales (con la pestaña Sin identificar: total de cabezas, conteo e historial) | [animales.html](mockups/animales.html) | RF-008, RF-033, RF-052 |
| P04 | Ficha del animal (datos solo de lectura; modales de baja (con el motivo "Se cargó por error", que anula el alta), anulación, pesada, enfermedad y categoría) | [animal-ficha.html](mockups/animal-ficha.html) | RF-007, RF-009, RF-010, RF-012, RF-013, RF-038, RF-049 |
| P05 | Nuevo animal (se elige caravana de número, electrónica o las dos; en la de número solo el número del animal; de a uno, resta de los sin identificar, aviso de reingreso) | [animal-nuevo.html](mockups/animal-nuevo.html) | RF-005, RF-006, RF-042, RN-013, RN-034 |
| P05b | Editar animal (único lugar donde se modifican los datos: corrige lo mal cargado, cambia la caravana, agrega o corrige el chip y corrige la madre; el origen no se edita) | [animal-editar.html](mockups/animal-editar.html) | RF-006 |
| P06 | Nueva jornada (asistente de 3 pasos, 11 tipos: vacunar, enfermos, desparasitar, análisis, tacto, servicio, yerra, venta, compra, pesar, alimentación) | [jornada-nueva.html](mockups/jornada-nueva.html) | RF-015, RF-016, RF-017, RF-022, RF-023, RF-038, RF-040, RF-041, RF-043, RF-046, RN-014, RN-018, RN-020, RN-021, RN-023, RN-026, RN-034 |
| P07 | Registrar parto (una o dos crías, que suman a los sin identificar) | [paricion.html](mockups/paricion.html) | RF-024, RN-005, RN-016, RN-034 |
| P08 | Reportes: stock, índices y conteo de parición, terneros (mortalidad y enfermedades), ventas, compras y cobros en cuotas, bajas, cobertura | [reportes.html](mockups/reportes.html) | RF-028 a RF-033, RF-039, RF-041, RF-043 |
| P09 | Importar planilla | [importar.html](mockups/importar.html) | RF-014 |
| P10 | Jornadas | [jornadas.html](mockups/jornadas.html) | RF-015, RF-020 |
| P11 | Detalle de jornada (con "Sumar un animal que faltó") | [jornada-detalle.html](mockups/jornada-detalle.html) | RF-020, RF-047, RF-049 |
| P12 | Pendientes (alertas) | [alertas.html](mockups/alertas.html) | RF-019, RF-027, RF-038, RF-047, RF-048 |
| P13 | Sanidad (con animales enfermos y análisis) | [sanidad.html](mockups/sanidad.html) | RF-016, RF-017, RF-019, RF-020, RF-038, RF-040 |
| P14 | Plan sanitario anual | [plan-sanitario.html](mockups/plan-sanitario.html) | RF-018 |
| P15 | Reproducción | [reproduccion.html](mockups/reproduccion.html) | RF-021 a RF-027 |
| P16 | Catálogos | [catalogos.html](mockups/catalogos.html) | RF-035 |
| P17 | Usuarios y auditoría | [usuarios.html](mockups/usuarios.html) | RF-003, RF-004, RF-050 |
| P18 | Establecimiento y respaldo | [configuracion.html](mockups/configuracion.html) | RF-036, RF-037 |
| P19 | Alimentación y reservas | [alimentacion.html](mockups/alimentacion.html) | RF-046 |

El menú lateral y la barra superior se arman desde [`mockups/assets/app.js`](mockups/assets/app.js) y los estilos comunes están en [`mockups/assets/estilos.css`](mockups/assets/estilos.css). Los wireframes de abajo se conservan como referencia de la primera versión.

> ✅ **Actualizados con la entrevista** (preguntas 1 a 60). Rodeo de ejemplo de 189 cabezas Aberdeen Angus (92 vacas y 87 terneros de la parición, números del cuaderno del productor): 174 con caravanas SENASA y 15 sin identificar (un solo número, desde el 2026-12-08; antes "Cría de …"); sin potreros ni inseminación; temporada de servicio con los 4 toros en grupo; tacto sin meses y período de parición; jornadas de **enfermos**, **análisis** y **venta** (animales con caravana, peso del lote, comprador, precio y cobro); caravana electrónica; reingreso; jornada de **compra**; desparasitaciones con contra qué parásito y rotación de drogas; código del establecimiento (AB123) que se completa solo; plan sanitario real; reporte de **mortalidad y enfermedades de terneros**. Los wireframes de abajo son de la primera versión y no se actualizaron. Por el cuaderno (2026-11-03): mellizos, castración, servicio individual, venta con desbaste/comisión/cuotas, compra con ternero, apartados, corregir madre y alimentación.

## Principios de diseño (RNF-003)

- **Pensado para PC primero:** menú lateral fijo, tablas anchas, formularios en dos columnas.
- **Letra grande:** base de 16 px como mínimo, 18 px en botones y títulos. Alto contraste.
- **Lenguaje de campo:** "Nuevo animal", "Vacunar", "Tacto", "Animal enfermo", "Venta", nunca "Crear entidad" o "Registro".
- **Pocas decisiones por pantalla:** un botón principal destacado por pantalla.
- **Buscador de caravana siempre visible** en la barra superior.
- **Confirmación clara:** mensaje verde "Guardado" después de cada carga y advertencias en lenguaje simple.
- **Responsive:** en celular el menú lateral pasa a un menú desplegable y las tablas a tarjetas.

## P01 — Inicio de sesión (RF-001, RF-002)

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│                    🐄  MI HACIENDA DIGITAL               │
│                    Establecimiento Los Álamos            │
│                                                          │
│            Email                                         │
│            ┌──────────────────────────────────┐          │
│            │                                  │          │
│            └──────────────────────────────────┘          │
│            Contraseña                                    │
│            ┌──────────────────────────────────┐          │
│            │                                  │  👁       │
│            └──────────────────────────────────┘          │
│                                                          │
│            ┌──────────────────────────────────┐          │
│            │            INGRESAR              │          │
│            └──────────────────────────────────┘          │
│                  ¿Te olvidaste la contraseña?            │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

## P02 — Tablero de inicio (RF-034, RF-019, RF-027)

```
┌────────────┬─────────────────────────────────────────────────────────────┐
│ 🐄 MI      │  🔍 Buscar caravana...                       Juan ▾  Salir │
│  HACIENDA  ├─────────────────────────────────────────────────────────────┤
│  DIGITAL   │  Buen día, Juan                         Sábado 10/10/2026 │
│ ▣ Inicio   │                                                             │
│ ▢ Animales │  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐      │
│ ▢ Jornadas │  │ + NUEVO       │ │ + NUEVA       │ │ 🔍 BUSCAR      │      │
│ ▢ Sanidad  │  │   ANIMAL      │ │   JORNADA     │ │   ANIMAL      │      │
│ ▢ Reprod.  │  └───────────────┘ └───────────────┘ └───────────────┘      │
│ ▢ Reportes │                                                             │
│ ▢ Config.  │  RODEO: 412 animales                                        │
│            │  ┌─────────────┬──────┐  ┌──────────────────────────────┐   │
│            │  │ Vacas       │  180 │  │ ⚠ PENDIENTES                  │   │
│            │  │ Vaquillonas │   62 │  │                              │   │
│            │  │ Terneros    │   78 │  │ 🔴 Aftosa atrasada: 12 anim.  │   │
│            │  │ Terneras    │   74 │  │    [Vacunar ahora]           │   │
│            │  │ Novillos    │   10 │  │ 🟡 Refuerzo brucelosis en     │   │
│            │  │ Toros       │    8 │  │    8 días: 40 terneras       │   │
│            │  │─────────────┼──────│  │ 🟡 Partos próximos 30 días: 23│   │
│            │  │ TOTAL       │  412 │  │ 🔵 Para destetar: 65 terneros │   │
│            │  └─────────────┴──────┘  │ 🔵 Vacas vacías último tacto:9│   │
│            │                          │    [Ver todas]               │   │
│            │                          └──────────────────────────────┘   │
└────────────┴─────────────────────────────────────────────────────────────┘
```

## P03 — Listado de animales (RF-008, RF-033)

```
┌────────────┬─────────────────────────────────────────────────────────────┐
│  (menú)    │  ANIMALES                                  [+ NUEVO ANIMAL] │
│            │                                                             │
│            │  Categoría [Todas ▾]  Potrero [Todos ▾]  Sexo [Todos ▾]     │
│            │  Estado [Activos ▾]   Caravana [________]   [Limpiar]       │
│            │                                                             │
│            │  412 animales                         [PDF] [Excel]         │
│            │  ┌──┬──────────┬────────────┬──────┬──────────┬──────────┐  │
│            │  │☐ │ Caravana │ Categoría  │ Edad │ Potrero  │ Estado   │  │
│            │  ├──┼──────────┼────────────┼──────┼──────────┼──────────┤  │
│            │  │☐ │ 0231     │ Vaca       │ 5a   │ Bajo 3   │ Preñada  │  │
│            │  │☐ │ 0232     │ Vaca       │ 4a   │ Bajo 3   │ Vacía ⚠  │  │
│            │  │☐ │ 0418     │ Vaquillona │ 1a8m │ Monte    │ Servida  │  │
│            │  │☐ │ 0502     │ Ternero    │ 5m   │ Bajo 3   │ 💊 Retiro │  │
│            │  │  │ ...      │            │      │          │          │  │
│            │  └──┴──────────┴────────────┴──────┴──────────┴──────────┘  │
│            │  Seleccionados: 0   [Cargar jornada con seleccionados]      │
│            │                                     ◀ 1 2 3 ... 17 ▶        │
└────────────┴─────────────────────────────────────────────────────────────┘
```

## P04 — Ficha del animal (RF-009)

```
┌────────────┬─────────────────────────────────────────────────────────────┐
│  (menú)    │  ◀ Volver                                                   │
│            │  VACA 0231                        [Editar] [Dar de baja]    │
│            │  ┌───────────────────────────┬──────────────────────────┐   │
│            │  │ Caravana oficial: 0231-XX │ Estado: 🟢 ACTIVA          │   │
│            │  │ Raza: Aberdeen Angus      │ Reproductivo: PREÑADA    │   │
│            │  │ Nacimiento: 12/09/2021    │ Parto probable: 18/11/26 │   │
│            │  │ Edad: 5 años              │ Potrero: Bajo 3          │   │
│            │  │ Madre: 0102  Padre: T-04  │ Último peso: 452 kg      │   │
│            │  └───────────────────────────┴──────────────────────────┘   │
│            │                                                             │
│            │  [Sanidad] [Reproducción] [Pesadas] [Movimientos] [Crías]   │
│            │  ───────────────────────────────────────────────────────    │
│            │  REPRODUCCIÓN                        [+ Registrar evento ▾] │
│            │  ┌────────────┬───────────┬──────────────────────────────┐  │
│            │  │ Fecha      │ Evento    │ Detalle                      │  │
│            │  ├────────────┼───────────┼──────────────────────────────┤  │
│            │  │ 15/04/2026 │ Tacto     │ Preñada — 2 meses (veterin.) │  │
│            │  │ 08/02/2026 │ Servicio  │ Natural — Toro T-04          │  │
│            │  │ 20/09/2025 │ Destete   │ Cría 0390 — 180 kg           │  │
│            │  │ 28/09/2024 │ Parición  │ Normal — Ternera 0390        │  │
│            │  └────────────┴───────────┴──────────────────────────────┘  │
└────────────┴─────────────────────────────────────────────────────────────┘
```

## P05 — Nuevo animal (RF-005)

```
┌────────────┬─────────────────────────────────────────────────────────────┐
│  (menú)    │  NUEVO ANIMAL                                               │
│            │                                                             │
│            │  Caravana *              Caravana oficial                   │
│            │  ┌────────────────┐      ┌────────────────┐                 │
│            │  └────────────────┘      └────────────────┘                 │
│            │  Sexo *                  Categoría *                        │
│            │  (●) Hembra ( ) Macho    [Vaquillona ▾]  ← sugerida         │
│            │  Fecha de nacimiento     o Edad aproximada                  │
│            │  [__/__/____] 📅          [__] años [__] meses               │
│            │  Raza                    Pelaje                             │
│            │  [Aberdeen Angus ▾]      [Negro ▾]                          │
│            │  Origen                  Potrero                            │
│            │  (●) Nacido acá ( ) Comprado   [Bajo 3 ▾]                   │
│            │  Madre (caravana)        Padre                              │
│            │  [________] 🔍            [Toro / Pajuela ▾]                 │
│            │  Observaciones                                              │
│            │  ┌──────────────────────────────────────────┐               │
│            │  └──────────────────────────────────────────┘               │
│            │                          [Cancelar]  [ GUARDAR ]            │
└────────────┴─────────────────────────────────────────────────────────────┘
```

## P06 — Nueva jornada (RF-015, RF-016, RF-023)

Paso 1: tipo y datos comunes. Paso 2: animales. Paso 3: confirmar.

```
┌────────────┬─────────────────────────────────────────────────────────────┐
│  (menú)    │  NUEVA JORNADA            ① Tipo ─── ② Animales ─── ③ Listo │
│            │                                                             │
│            │  ¿Qué hiciste?                                              │
│            │  ┌──────────┐┌──────────┐┌──────────┐┌──────────┐           │
│            │  │💉 Vacunar ││🩺 Tacto   ││⚖ Pesar   ││🚚 Mover   │           │
│            │  └──────────┘└──────────┘└──────────┘└──────────┘           │
│            │  ┌──────────┐┌──────────┐┌──────────┐                       │
│            │  │💊 Tratar  ││🐂 Servicio││🍼 Destete │                       │
│            │  └──────────┘└──────────┘└──────────┘                       │
│            │                                                             │
│            │  Fecha: [10/10/2026]   Vacuna: [Aftosa ▾]   Dosis: [2 ml]   │
│            │                                                             │
│            │  ② ¿A qué animales?                                         │
│            │  ( ) Por filtro: Categoría [Vacas ▾] Potrero [Bajo 3 ▾]     │
│            │  (●) Escribir o pegar caravanas (una por línea o con comas):│
│            │  ┌──────────────────────────────────────────┐               │
│            │  │ 0231, 0232, 0233, 0240, 0241, 0299       │               │
│            │  └──────────────────────────────────────────┘               │
│            │  ✔ 5 encontradas   ✖ 1 no existe: 0299  [Ver]               │
│            │                                                             │
│            │                       [Volver]  [ CONFIRMAR 5 ANIMALES ]    │
└────────────┴─────────────────────────────────────────────────────────────┘
```

Variante **tacto por lote**: el paso 2 muestra una tabla para cargar el resultado de cada animal.

```
│  ┌──────────┬───────────┬────────────┬──────────────────────┐  │
│  │ Caravana │ Resultado │ Meses      │ Parto probable       │  │
│  ├──────────┼───────────┼────────────┼──────────────────────┤  │
│  │ 0231     │ [P] V     │ [3]        │ 18/01/2027 (auto)    │  │
│  │ 0232     │  P [V]    │ —          │ —                    │  │
│  │ 0233     │ [P] V     │ [2]        │ 15/02/2027 (auto)    │  │
│  └──────────┴───────────┴────────────┴──────────────────────┘  │
│  Atajo: tecla P = preñada, V = vacía, Enter = siguiente        │
```

## P07 — Registrar parición (RF-024)

```
┌────────────┬─────────────────────────────────────────────────────────────┐
│  (menú)    │  REGISTRAR PARICIÓN — Vaca 0231                             │
│            │                                                             │
│            │  Fecha del parto *        Tipo de parto                     │
│            │  [10/10/2026] 📅           (●) Normal ( ) Asistido ( ) Cesárea│
│            │                                                             │
│            │  LA CRÍA                                                    │
│            │  Estado *    (●) Viva   ( ) Muerta                          │
│            │  Sexo *      ( ) Macho  (●) Hembra                          │
│            │  Caravana    [________]  (se puede cargar después)          │
│            │  Padre       Toro T-04 (del último servicio)  [Cambiar]     │
│            │                                                             │
│            │  ℹ Se va a crear la TERNERA en el sistema, hija de 0231.    │
│            │                                                             │
│            │                          [Cancelar]  [ GUARDAR ]            │
└────────────┴─────────────────────────────────────────────────────────────┘
```

## P08 — Reportes: índices reproductivos (RF-029, RF-033)

```
┌────────────┬─────────────────────────────────────────────────────────────┐
│  (menú)    │  REPORTES  [Stock] [Índices] [Bajas] [Sanidad]              │
│            │                                                             │
│            │  Temporada de servicio: [2025-2026 ▾]       [PDF] [Excel]   │
│            │                                                             │
│            │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐         │
│            │  │  PREÑEZ      │ │  PARICIÓN    │ │  DESTETE     │         │
│            │  │    88 %      │ │    84 %      │ │    80 %      │         │
│            │  │  211 / 240   │ │  202 / 240   │ │  192 / 240   │         │
│            │  └──────────────┘ └──────────────┘ └──────────────┘         │
│            │                                                             │
│            │  Comparación con temporadas anteriores                      │
│            │  100 ┤                                                      │
│            │   90 ┤      ■         ■                                     │
│            │   80 ┤ ■    ■ ▲  ■    ■ ▲  ●    ■ preñez                    │
│            │   70 ┤ ■ ▲  ■ ▲  ■ ▲  ■ ▲  ●    ▲ parición                  │
│            │      └──────────────────────────  ● destete                 │
│            │       22-23   23-24   24-25   25-26                         │
└────────────┴─────────────────────────────────────────────────────────────┘
```

## Historial de versiones

| Versión | Fecha | Autor | Cambios |
|---|---|---|---|
| 0.1 | 2026-10-10 | Francisco Garcia Martinez | Wireframes de baja fidelidad iniciales |
| 0.2 | 2026-10-10 | Francisco Garcia Martinez | Mockups navegables en HTML de las 19 pantallas de la v1.0, incluidas las que estaban pendientes |
| 0.3 | 2026-10-10 | Francisco Garcia Martinez | Pantalla de usuarios: el rol Encargado pasa a llamarse Peón |
| 0.4 | 2026-10-10 | Francisco Garcia Martinez | Nota: mockups HTML pendientes de ajustar a la entrevista; principio de lenguaje sin potreros |
| 0.5 | 2026-10-10 | Francisco Garcia Martinez | Nota de pendientes ampliada (caravana SENASA, plan sanitario real, jornada de venta) |
| 0.6 | 2026-10-10 | Francisco Garcia Martinez | Mockups HTML actualizados con todo lo relevado en la entrevista |
| 0.7 | 2026-10-10 | Francisco Garcia Martinez | Análisis, datos comerciales de la venta, destete por sexo y pelaje, caravana electrónica, reingreso y sistema productivo |
| 0.8 | 2026-10-10 | Francisco Garcia Martinez | Avisos con 30 días de anticipación; raspaje obligatorio; lote cargado en la vacunación |
| 0.9 | 2026-10-10 | Francisco Garcia Martinez | Jornada de compra, desparasitaciones en el plan, seña de los terneros, código del establecimiento en las caravanas |
| 0.10 | 2026-10-10 | Francisco Garcia Martinez | Vacunación masiva por categoría (con fecha por categoría y serie, sin dosis); carbunclo con 50 vacunados |
| 0.11 | 2026-10-10 | Francisco Garcia Martinez | Tratamiento individual con aviso de revisión; desparasitación por categoría; marca, serie y vencimiento de la vacuna |
| 0.12 | 2026-11-03 | Francisco Garcia Martinez | Documento de flujos de los mockups en PDF (flujos-mockups.pdf) |
| 0.12 | 2026-11-03 | Francisco Garcia Martinez | Cambios del cuaderno del productor: dataset de 189 cabezas, fechas reales, mellizos, castración, servicio individual, venta con desbaste/comisión/cuotas, compra con ternero, apartados, corregir madre y nueva P19 Alimentación |
| 0.13 | 2026-11-03 | Francisco Garcia Martinez | Nombre del proyecto: Mi Hacienda Digital (antes Mi Yerra Digital) en wireframes ASCII, mockups HTML (logo "MH") y flujos-mockups.pdf (capturas nuevas) |
| 0.14 | 2026-11-03 | Francisco Garcia Martinez | Datos del productor reemplazados por datos ficticios (nombre, establecimiento, ubicación, códigos SENASA y montos) para publicar el repositorio; `flujos-mockups.pdf` pasa a guardarse fuera del repositorio |
| 0.15 | 2026-11-04 | Francisco Garcia Martinez | Animales que faltaron vacunar o desparasitar sin identificar (RN-027): cantidad por categoría en la Nueva jornada (P06), aviso con **Resolver** en Pendientes (P12) y tablero (P02), sección en el detalle de la jornada (P11) y cobertura de carbunclo actualizada en Sanidad y Reportes |
| 0.16 | 2026-11-06 | Francisco Garcia Martinez | Animales que faltaron con pelaje, observación y cantidad en la Nueva jornada (P06); avisos identificados y sin identificar en Pendientes (P12) y tablero (P02); modal **Resolver** con las vacas de ese pelaje primero (P11, P12); aviso en la ficha (P04); RF-047 a RF-050 en la trazabilidad de pantallas |
| 0.17 | 2026-11-06 | Francisco Garcia Martinez | Nueva jornada (P06) y Pendientes (P12): sin observación al cargar un animal por caravana |
| 0.18 | 2026-11-06 | Francisco Garcia Martinez | Usuarios (P17): se quita el rol Veterinario |
| 0.19 | 2026-11-06 | Francisco Garcia Martinez | Nueva jornada (P06): varias caravanas de animales que no pasaron por la manga, en vacunar y desparasitar |
| 0.20 | 2026-11-06 | Francisco Garcia Martinez | Enfermos en Nueva jornada (P06) y Sanidad (P13): cada animal con caravana, categoría, pelaje y observación |
| 0.21 | 2026-11-07 | Francisco Garcia Martinez | Enfermos en Nueva jornada (P06) y Sanidad (P13): identificar por caravana, por la madre o sin identificar; casos sin identificar en el historial |
| 0.22 | 2026-11-07 | Francisco Garcia Martinez | Pendientes (P12): animales en tratamiento y modal para finalizarlos |
| 0.23 | 2026-11-07 | Francisco Garcia Martinez | Se quita "Tratar un animal": el tratamiento se carga en "Animal enfermo" o con "Agregar tratamiento" en Pendientes (P04, P06, P12, P13) |
| 0.24 | 2026-11-07 | Francisco Garcia Martinez | Agregar tratamiento y finalizar pasan a Sanidad (P13); Pendientes (P12) solo avisa y se actualiza |
| 0.25 | 2026-11-07 | Francisco Garcia Martinez | Sanidad (P13): filtros de tratamiento y evolución en Animales enfermos |
| 0.26 | 2026-11-28 | Francisco Garcia Martinez | Nueva jornada (P06): dosis asignada por el sistema y "No cuenta para el plan"; Plan sanitario (P14): plazo de la 2.ª dosis en días (RN-031, RN-032) |
| 0.27 | 2026-11-28 | Francisco Garcia Martinez | Nueva jornada (P06): fecha general en vacunación y desparasitación; categoría vacunada a medias (RN-023) |
| 0.28 | 2026-11-28 | Francisco Garcia Martinez | Nueva jornada (P06): aviso de serie vencida (RN-033); Plan sanitario (P14): el formulario incluye desparasitaciones y análisis |
| 0.29 | 2026-11-28 | Francisco Garcia Martinez | Nueva jornada (P06): serie y vencimiento en la desparasitación, con aviso de serie vencida |
| 0.30 | 2026-11-28 | Francisco Garcia Martinez | Nueva jornada (P06): columna Plan en la desparasitación |
| 0.31 | 2026-11-28 | Francisco Garcia Martinez | Nueva jornada (P06): una sola fecha por jornada, sin columna Fecha; opción de cargar otra jornada con los mismos datos |
| 0.32 | 2026-11-29 | Francisco Garcia Martinez | Nueva jornada (P06): aviso de retiro en la venta, sin bloquearla (RN-009) |
| 0.33 | 2026-12-02 | Francisco Garcia Martinez | Nuevo animal (P05): ¿nació por inseminación? y observación del toro de la cabaña |
| 0.34 | 2026-12-08 | Francisco Garcia Martinez | Animales sin identificar (RN-034): P02, P05 (alta de varios), P06, P07 y P15; sin "Cría de" ni "por la madre" en los HTML |
| 0.35 | 2026-12-08 | Francisco Garcia Martinez | Ejemplo más realista: 15 sin identificar (la minoría) y 174 con caravana, con terneros y terneras caravaneados en el stock |
| 0.36 | 2026-12-08 | Francisco Garcia Martinez | Caravanas de número y electrónicas: P05 con un solo campo que reconoce el tipo y "+ Agregar la otra caravana"; P04 con agregar caravana electrónica; P03 con agregar caravanas electrónicas a varios (RF-053); compra (P06) con columna "Electrónica (si tiene)" |
| 0.37 | 2026-12-08 | Francisco Garcia Martinez | P05: elegir qué caravana tiene y escribir solo el número del animal (el código del establecimiento viene de Configuración); P18 (Configuración): cambiar el código no modifica las caravanas cargadas |
| 0.38 | 2026-12-08 | Francisco Garcia Martinez | P05 sin alta de varios animales; P03 sin agregar caravanas electrónicas a varios; textos de destete y venta (P06) actualizados |
| 0.39 | 2026-12-08 | Francisco Garcia Martinez | Ficha (P04): motivo de baja "Perdió la caravana" |
| 0.40 | 2026-12-08 | Francisco Garcia Martinez | Los sin identificar ya no se presentan como terneros al pie (no se sabe qué son): sin categoría en el stock; la mancha del plan cuenta solo los terneros con caravana (72) |
| 0.41 | 2026-12-08 | Francisco Garcia Martinez | P15: el historial de los sin identificar muestra las altas de a una (−1 cada una), sin altas en grupo; botón "Dar de alta un animal" |
| 0.42 | 2026-12-08 | Francisco Garcia Martinez | P02 (Inicio): el acceso rápido "Buscar animal" pasa a "Registrar animal" (Nuevo animal) y va antes de "Registrar parto" |
| 0.43 | 2026-12-08 | Francisco Garcia Martinez | P06 (vacunación): la casilla pasa a "Es una vacuna extra, por ejemplo por un brote (no cuenta para el plan)", con una ayuda más corta |
| 0.44 | 2026-12-08 | Francisco Garcia Martinez | P05: primero la categoría; el sexo aparece solo con "Ternero o ternera"; se quita "Castrado". P06: los castrados sin identificar se dan de alta como novillitos. P16: sexo solo en terneros |
| 0.45 | 2026-12-08 | Francisco Garcia Martinez | Una sola categoría Ternero (el sexo dice si es ternero o ternera): P02, P03, P04, P05, P06, P08, P13, P14 y P16 |
| 0.46 | 2026-12-08 | Francisco Garcia Martinez | P05: la categoría y el sexo van en su propia sección, "Categoría y sexo", separada de la identificación |
| 0.47 | 2026-12-08 | Francisco Garcia Martinez | P16: la ternera pasa a vaquillona según la edad, no al destete |
| 0.48 | 2026-12-08 | Francisco Garcia Martinez | P16: la ternera vuelve a pasar a vaquillona al destete |
| 0.49 | 2026-12-08 | Francisco Garcia Martinez | P05: "¿Cómo sabés la edad?" con fecha de nacimiento, edad aproximada o por los dientes (RN-035) |
| 0.50 | 2026-12-08 | Francisco Garcia Martinez | P05: por los dientes arranca con la edad más alta del estado y la edad y los dientes se actualizan solos; P03: ejemplo de edad estimada por los dientes |
| 0.51 | 2026-12-08 | Francisco Garcia Martinez | P05: la raza y el pelaje van en su propia sección, "Raza y pelaje", separada de "Edad" |
| 0.52 | 2026-12-08 | Francisco Garcia Martinez | P05: por los dientes, el selector muestra solo el estado y un campo "Edad estimada" de solo lectura muestra la edad más alta del estado (RN-035) |
| 0.53 | 2026-12-08 | Francisco Garcia Martinez | P05 (juego completo): debajo de la madre, "Nacimiento" por monta (padre opcional) o por inseminación (toro y cabaña obligatorios, observación opcional) |
| 0.54 | 2026-12-08 | Francisco Garcia Martinez | P05 del MVP: también tiene "Nacimiento" por monta o por inseminación |
| 0.55 | 2026-12-08 | Francisco Garcia Martinez | P05: las observaciones van en su propia sección, "Observaciones del animal" |
| 0.56 | 2026-12-08 | Francisco Garcia Martinez | P05: los dientes se filtran por la categoría y, si la edad no coincide con la categoría, error con "Cambiar a…" y no deja guardar (RN-036). P16: columnas Edad y Dientes en las categorías |
| 0.57 | 2026-12-09 | Francisco Garcia Martinez | P04 (Ficha): botón "Cambiar" en la caravana de número (se cargó mal escrita o recaravaneo, con fecha); P05: toro y establecimiento (antes "cabaña") de la inseminación opcionales y "Diente de leche (hasta 1 año)" para terneros; P16: dientes del ternero |
| 0.58 | 2026-12-09 | Francisco Garcia Martinez | P05: nueva categoría Torito (macho entero de 12 a 24 meses, leche o 2 dientes) y Toro desde los 24 meses con 4 dientes o más; P16: fila Torito; P03: filtro con Novillos y Toritos |
| 0.59 | 2026-12-09 | Francisco Garcia Martinez | P05 y P16: el torito solo con diente de leche; con 2 dientes ya es toro |
| 0.60 | 2026-12-09 | Francisco Garcia Martinez | P16: el aviso separa los cambios automáticos por edad (ternero → vaquillona o torito a los 12 meses; novillito → novillo y torito → toro a los 24) de los sugeridos; P04: el paso a vaquillona figura como automático a los 12 meses |
| 0.61 | 2026-12-09 | Francisco Garcia Martinez | Nueva P05b (Editar animal, RF-006); P04: edad con su forma de carga, cómo nació y caravanas anteriores, y Editar apunta a P05b; P06 (compra): edad aproximada, por dientes o fecha, todas las categorías y fila con error de RN-036; P09: columnas de edad, nacimiento e inseminación; Torito en los selectores de P06, P13 y P14; Toro desde los 24 meses en P05 y P16; se corrigen las filas 0.57 y 0.60 (la ficha es P04) |
| 0.62 | 2026-12-09 | Francisco Garcia Martinez | P04: la caravana electrónica es única del animal, solo se corrige (no se reemplaza); P05b: ayuda de la electrónica |
| 0.63 | 2026-12-09 | Francisco Garcia Martinez | P04: "Anular el alta" (solo si no tiene eventos vigentes, RN-037); P08 (bajas): "Deshacer" la baja con motivo (RN-037) |
| 0.64 | 2026-12-09 | Francisco Garcia Martinez | P05, P05b y P06 (compra): edad, raza, pelaje y cómo nació obligatorios, y "servicio natural" en vez de "monta"; P04: "Nació por: Servicio natural"; P09: la planilla explica cada columna (obligatoria u opcional, valores y reglas) y los errores de ejemplo incluyen edad que no coincide con la categoría y datos obligatorios faltantes |
| 0.65 | 2026-12-09 | Francisco Garcia Martinez | Estilos: el contenido de cada pantalla queda centrado; P09: la zona para subir el archivo y la explicación de las columnas van una debajo de la otra, a todo el ancho |
| 0.66 | 2026-12-09 | Francisco Garcia Martinez | P04: los datos de la ficha son solo de lectura (se quitan Cambiar caravana, Agregar caravana electrónica y Corregir madre); P05b: esas tres acciones y sus modales pasan a Editar |
| 0.67 | 2026-12-10 | Francisco Garcia Martinez | P04: sin botón "Anular el alta"; se anula desde Dar de baja con el motivo "Se cargó por error" (no cuenta como baja, RN-037) |
| 0.68 | 2026-12-10 | Francisco Garcia Martinez | P04, Dar de baja: aviso con lo que implica cada motivo; el peso aparece solo en Venta y la causa solo en Muerte; observaciones en todos |
| 0.69 | 2026-12-10 | Francisco Garcia Martinez | P04, Dar de baja: "Se cargó por error" anula también los eventos del animal (antes bloqueaba) |
| 0.70 | 2026-12-10 | Francisco Garcia Martinez | P04: encabezado con etiquetas (primero la categoría, después la caravana de número en amarillo y la electrónica en azul; sin caravana de número, solo la azul); Datos con todos los datos (caravanas incluidas, categoría antes que sexo) y las observaciones |
| 0.71 | 2026-12-10 | Francisco Garcia Martinez | P04: sin "Vacuna" en Registrar evento; P11: "Sumar un animal que faltó" (fecha propia, serie de la jornada u otra); P12: al resolver un faltante identificado se suma a la jornada (RN-027) |
| 0.72 | 2026-12-10 | Francisco Garcia Martinez | P03: el buscador dice "Caravana de número o electrónica" y la lista muestra el chip debajo de la caravana |
| 0.73 | 2026-12-10 | Francisco Garcia Martinez | P03: pestaña "Sin identificar" con total de cabezas, último conteo, historial y "Cargar un conteo" (calcula conteo − con caravana); sale de P15 (RN-034, RF-052) |
| 0.74 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): si el conteo es menor que lo esperado, una ventana pregunta si contó bien y pide por qué hay menos (RN-034) |
| 0.75 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): aviso en "Cargar un conteo" que explica cuándo contar (RN-034) |
| 0.76 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): "Cargar un conteo" más ancho, campos uno debajo del otro (cabezas, fecha con la de hoy y observación) y cálculo de los sin identificar como una cuenta |
| 0.77 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): la ventana "¿Las contaste bien?" muestra la misma cuenta de los sin identificar |
| 0.78 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): aviso rojo del conteo menor que los animales con caravana como cuenta, con qué revisar |
| 0.79 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): el conteo muestra en grande cuántos sin identificar suma o resta ("+2", "−3") |
| 0.80 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): el aviso del conteo pide registrar antes partos, caravaneos, ventas, compras, traslados y muertes (RN-034) |
| 0.81 | 2026-12-11 | Francisco Garcia Martinez | MVP (sin jornada de compra): P05 con origen "Comprado" pregunta si vino con un ternero al pie sin caravana, que suma 1 a los sin identificar; el aviso del conteo de P03 nombra los animales comprados (RN-034) |
| 0.82 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): las tarjetas de total de cabezas, con caravana, sin identificar y último conteo pasan a la pestaña "Con caravana", arriba del listado; en "Sin identificar" queda la parición y el historial (RF-052) |
| 0.83 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): se quita la tarjeta de parición de la pestaña "Sin identificar" (es de Reproducción) |
| 0.84 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): tarjetas de arriba del listado más chicas y sin descripción |
| 0.85 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): se quita del subtítulo la cantidad de animales con caravana y sin identificar (ya está en las tarjetas) |
| 0.86 | 2026-12-11 | Francisco Garcia Martinez | Mockups y MVP: títulos de los módulos con la tipografía Bitter, más grandes (2.1rem; 1.7rem en el celular) |
| 0.87 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): aviso de la pestaña "Sin identificar" más corto y simple |
| 0.88 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): las tarjetas de total de cabezas, con caravana, sin identificar y último conteo también en la pestaña "Sin identificar" |
| 0.89 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): el aviso de "Sin identificar" suma la compra con ternero al pie |
| 0.90 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): se quita la nota de debajo del historial de "Sin identificar" |
| 0.91 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): "Cargar un conteo" pasa al encabezado, al lado de "Nuevo animal"; se quitan "Castrar" y "Dar de alta un animal" de la pestaña "Sin identificar" |
| 0.92 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): botón "Cargar un conteo" en azul (nueva clase `btn-azul`) |
| 0.93 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): se quita del aviso del conteo la frase sobre lo que queda sin cargar |
| 0.94 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): filtros por raza y pelaje (RF-008) |
| 0.95 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): filtros de pelaje y estado más angostos y botón "Limpiar" en rojo (nueva clase `btn-rojo`) |
| 0.96 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): filtros del listado en una sola fila (caravana con etiqueta corta, sexo, pelaje y estado angostos) |
| 0.97 | 2026-12-11 | Francisco Garcia Martinez | Mockups y MVP: hover del botón rojo (`btn-rojo`) en rojo oscuro |
| 0.98 | 2026-12-11 | Francisco Garcia Martinez | P03 (mockups y MVP): los botones del encabezado cambian con la pestaña: "Importar planilla" y "Nuevo animal" en "Con caravana"; "Cargar un conteo" en "Sin identificar" (`data-solo-tab` en `app.js`) |
| 0.99 | 2026-12-11 | Francisco Garcia Martinez | MVP: P05 ofrece el reingreso al escribir la caravana de un animal dado de baja por traslado (A120), con fecha y observación; P04 explica cómo registrarlo (RF-042, RN-019) |
| 1.00 | 2026-12-11 | Francisco Garcia Martinez | MVP: se quitan el celo de la ficha (P04) y el servicio individual de Reproducción (P15) y de la jornada de servicio (P06); el texto de la castración dice que solo queda la cantidad |
| 1.01 | 2026-12-11 | Francisco Garcia Martinez | MVP: la castración (P06) se guarda en un solo paso, con fecha, cantidad de terneros y observación, y queda en el historial de jornadas (P10) |
| 1.02 | 2026-12-11 | Francisco Garcia Martinez | MVP: nuevo detalle de la jornada de castración (`jornada-castracion.html`, variante de P11): fecha, cantidad, total de la temporada, observación, corregir y anular; se abre desde el historial de jornadas |
| 1.03 | 2026-12-11 | Francisco Garcia Martinez | MVP: Jornadas (P10) con una pestaña "Todas" ordenada por fecha y una por tipo, cada una con sus columnas (vacuna y series, preñadas y vacías, terneros castrados, kilos y promedio de venta…); se quita el filtro "Tipo"; nueva clase `tabs compactas` |
| 1.04 | 2026-12-11 | Francisco Garcia Martinez | MVP: pestañas de Jornadas (P10) sin emoji ni cantidad; el total de jornadas va arriba de cada tabla |
| 1.05 | 2026-12-11 | Francisco Garcia Martinez | MVP: el detalle de la castración muestra solo los datos, con el formato de la ficha del animal (fecha, terneros, observación y quién la cargó); se quitan las tarjetas y las castraciones de la temporada |
| 1.06 | 2026-12-11 | Francisco Garcia Martinez | MVP: el detalle de la castración se titula solo "Castración", sin la línea de carga repetida y con los datos uno debajo del otro |
| 1.07 | 2026-12-11 | Francisco Garcia Martinez | Destete como cantidad (RN-018): en P06 (mockups y MVP) se guarda en un solo paso con fecha, terneros y observación, y la venta ya no lo registra por animal; en el MVP, pestaña Destete de P10 sin peso y nuevo detalle `jornada-destete.html` (variante de P11) |
| 1.08 | 2026-12-11 | Francisco Garcia Martinez | MVP: la castración (P06) suma las caravanas de los terneros con caravana, que pasan a novillito; el detalle y la pestaña Castración de P10 separan sin caravana y con caravana (RN-006) |
| 1.09 | 2026-12-11 | Francisco Garcia Martinez | MVP: la castración (P06) vuelve a los tres pasos: total de terneros castrados, después cuáles tienen caravana (pasan a novillito) y resumen; P10 y el detalle muestran total, con caravana y sin caravana |
| 1.10 | 2026-12-11 | Francisco Garcia Martinez | MVP: en el paso 2 de la castración (P06), una caravana por campo con "+ Agregar otra caravana", como en la vacunación; cada una avisa si es un ternero macho, otra categoría, repetida o inexistente, y la cuenta de con y sin caravana se actualiza sola |
| 1.11 | 2026-12-11 | Francisco Garcia Martinez | MVP, P06: los campos de caravana de las jornadas (castración, vacunación, desparasitación, enfermos y venta) aceptan la caravana de número, con o sin AB123, o el chip de 15 números; la castración y enfermos reconocen el chip y muestran a qué animal corresponde |
| 1.12 | 2026-12-12 | Francisco Garcia Martinez | P03 (mockups y MVP): columna Observaciones en el listado, cortada con "…" y completa al pasar el mouse |
| 1.13 | 2026-12-12 | Francisco Garcia Martinez | "Perdió la caravana" deja de ser una baja (mockups y MVP): botón y ventana en P04 con la marca en la ficha ("Ponerle caravana nueva" y "La encontré"); en P03, filtro "Perdieron la caravana" y la marca en AB123 B102; P05b (Editar) avisa que el recaravaneo quita la marca; en el MVP, P06 avisa en enfermos si el animal la perdió |
| 1.14 | 2026-12-12 | Francisco Garcia Martinez | P03 (mockups y MVP): buscador "Buscar por señas" que filtra el listado por cualquier parte de la observación, sin mayúsculas ni tildes, y resalta lo encontrado |
| 1.15 | 2026-12-12 | Francisco Garcia Martinez | P03: el buscador pasa a llamarse "Buscar por observaciones"; la etiqueta "Perdió la caravana" va en rojo en P03 y P04 |
| 1.16 | 2026-12-12 | Francisco Garcia Martinez | MVP: la castración pasa a llamarse **Yerra** en P06, P10, el inicio y el detalle (`jornada-castracion.html` pasa a `jornada-yerra.html`), y suma la cantidad de vaquillonas |
| 1.17 | 2026-12-12 | Francisco Garcia Martinez | MVP, detalle de la yerra: Corregir incluye las caravanas de los terneros castrados, con "+ Agregar otra caravana" y Quitar; avisa quién pasa a novillito y quién vuelve a ternero |
| 1.18 | 2026-12-12 | Francisco Garcia Martinez | MVP, P10: cada pestaña por tipo también muestra la columna Tipo en cada fila |
| 1.19 | 2026-12-12 | Francisco Garcia Martinez | MVP, P10: las pestañas por tipo van en orden alfabético, después de Todas |
| 1.20 | 2026-12-12 | Francisco Garcia Martinez | MVP: nueva categoría Ternero capado en el alta, la edición, el listado, el catálogo, la importación y la yerra (a los 12 meses pasa a novillito) |
| 1.21 | 2026-12-12 | Francisco Garcia Martinez | P05: el buscador por observaciones va debajo de los demás filtros |
| 1.22 | 2026-12-12 | Francisco Garcia Martinez | MVP, P03 y P04: la madre se busca por caravana o chip; si no existe o es macho, avisa y no deja guardar |
| 1.23 | 2026-12-12 | Francisco Garcia Martinez | MVP, P05 y P06: el reingreso también se registra desde la ficha del animal dado de baja (en el listado, con el estado Dados de baja); el filtro Estado filtra la tabla |
| 1.24 | 2026-12-12 | Francisco Garcia Martinez | MVP, P11: en el tacto las caravanas se agregan de a una, cada una con su P o V (sin la caja para pegar caravanas) |
| 1.25 | 2026-12-12 | Francisco Garcia Martinez | MVP: se quita el destete (tipo de jornada, pestaña de Jornadas, detalle `jornada-destete.html` y % de destete de los reportes) |
| 1.26 | 2026-12-14 | Francisco Garcia Martinez | MVP: nueva P05c, carga rápida de terneros (rangos de caravanas por sexo, caravanas a saltear, desde sugerido, chip opcional y terneros solo con chip), con acceso desde Animales, Inicio y Parición; P06, venta: los terneros se eligen por rango con los disponibles a la vista y los otros animales se agregan de a una caravana (RF-054, RN-038) |
| 1.27 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, venta: se quita la lista de caravanas para pegar; quedan los rangos y los "Animales sueltos" (un ternero con una caravana fuera de los rangos u otro animal) |
| 1.28 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, venta: se quita el aviso de período de retiro del paso 2 |
| 1.29 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06: dos tipos de venta, "Venta de terneros" (rangos y sueltos) y "Venta" general (de a una caravana, con categoría, edad y último tacto); nueva P11c, registro de la venta (de terneros por rango o general con enlace a cada ficha), con corregir y anular; Jornadas enlaza cada venta a su registro |
| 1.30 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06: un solo tipo de jornada "Venta", con un selector "Tipo de venta" (de terneros o general) en los datos |
| 1.31 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06 y P11c, venta: los kilos se muestran en dos filas, kilos del lote y kilos promedio por cabeza |
| 1.32 | 2026-12-14 | Francisco Garcia Martinez | MVP, P05c, P06 y P11c: los terneros que se venden llevan solo la caravana electrónica; la carga rápida y la venta de terneros van por rango de chips (el hasta y los que se saltean, con los últimos números), sin caravana de número ni chip opcional |
| 1.33 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06 y P11c, venta: precio por kilo en pesos y dólar del día, con el precio por kilo en dólares y el total en pesos y en dólares calculados; se quita el desbaste |
| 1.34 | 2026-12-14 | Francisco Garcia Martinez | MVP, P05c: columna Raza en cada rango (se aplica a todos los terneros del rango) y en los terneros sueltos; el resumen cuenta por raza |
| 1.35 | 2026-12-14 | Francisco Garcia Martinez | MVP, P05c: la pantalla usa el ancho completo para que entren la raza y el chip en los rangos |
| 1.36 | 2026-12-14 | Francisco Garcia Martinez | MVP, P05c: se quitan los textos de ayuda de los rangos y de los terneros sueltos, y la indicación para probar el error; más espacio alrededor de los subtítulos; sin la bajada del título; aviso inicial más corto; sexo en singular (Macho o Hembra) en los rangos de la carga rápida y de la venta; aclaración corta de qué es Saltear |
| 1.37 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, venta: se quita el aviso de los datos de la venta (baja por venta, solo animales con caravana, confirma el Administrador) y el recuadro con el precio en dólares y el total; esos importes se ven en el paso 2, al confirmar y en el registro |
| 1.38 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06 y P11c, venta: el dólar del día es opcional; sin él, los importes se muestran solo en pesos |
| 1.39 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, venta de terneros: se quitan la ayuda del hasta y de Saltear y la indicación para probar el error; el resultado de cada rango muestra solo la cantidad; en los animales sueltos se quitan el botón "+ Agregar otro animal" y su ayuda (se agrega otro con Enter) |
| 1.40 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, venta de terneros: al tocar un disponible se reemplaza la fila de su sexo (o una vacía) en lugar de agregar otra; se pueden quitar todas las filas y, sin ninguna, se agrega una |
| 1.41 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, venta de terneros: los disponibles se cortan en los chips de terneros ya vendidos o dados de baja (solo los que nunca se cargaron van a Saltear) y el rango avisa si un chip ya está dado de baja |
| 1.42 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, venta de terneros: los lotes disponibles se muestran como tarjetas en una fila que se desliza (con flechas ‹ ›); el lote elegido se agrega como rango nuevo (o en una fila vacía) y sale de la lista; más lotes de ejemplo |
| 1.43 | 2026-12-14 | Francisco Garcia Martinez | MVP, P05c y P06: el hasta acepta solo los últimos 3 números y muestra debajo el chip completo ("= 032…"); al elegir un lote en la venta, el hasta y Saltear se cargan con los últimos 3 números |
| 1.44 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, venta de terneros: el total al final se muestra en recuadros (machos + hembras + sueltos = total destacado) y dice "terneros/as" en vez de "animales" |
| 1.45 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, venta de terneros: vuelve el botón "+ Agregar otro animal suelto" |
| 1.46 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, venta de terneros, confirmación: una fila de terneros y otra de terneras con la cantidad y los rangos con los últimos 4 números (…1010 a …1019), sin los chips completos; el resumen y el botón se arman con lo elegido en el paso 2 |
| 1.47 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06 (confirmación) y P11c, venta: una fila por importe (precio por kilo en pesos y en dólares, dólar del día, total en pesos y en dólares); sin dólar, solo las filas en pesos |
| 1.48 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, venta: se quitan los avisos de baja por venta de la confirmación; en la venta, el título dice "Venta de terneros" o "Venta general" en lugar de "Nueva jornada" (el resto del encabezado y los pasos no cambian) |
| 1.49 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06: se quita la bajada del título ("Cargá de una vez…") y la confirmación queda centrada |
| 1.50 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06: los pasos (Qué hiciste, Animales, Confirmar) van debajo del título |
| 1.51 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, confirmación de la venta de terneros: la cantidad dice "10 cabezas" para no confundirla con los números de los chips |
| 1.52 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06, paso 1: los tipos de jornada sin emoji, con el nombre más grande y una breve descripción que aparece solo al pasar el mouse; mismo tamaño que antes y un brillo verde suave al pasar el mouse |
| 1.53 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06: dos títulos, "Nueva jornada:" y abajo el tipo elegido (Vacunación, Enfermos, Desparasitación, Tacto, Servicio, Yerra, Venta de terneros o Venta general) |
| 1.54 | 2026-12-14 | Francisco Garcia Martinez | MVP: se quitan los emojis de las jornadas (tipos, títulos, confirmación, listado de Jornadas, registro de la venta, detalle, últimas jornadas de Inicio y accesos de la ficha, Sanidad y Reproducción); quedan solo los íconos de los accesos de Inicio |
| 1.55 | 2026-12-14 | Francisco Garcia Martinez | MVP: cada tipo de jornada tiene su color (Vacunación azul, Desparasitación oliva, Enfermos rojo, Tacto violeta, Servicio verde azulado, Yerra naranja, Venta marrón) en las etiquetas de Jornadas e Inicio y en las pestañas de Jornadas; los botones de Nueva jornada siguen con el hover verde |
| 1.56 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06 y P11c, venta: observación opcional en los datos de la venta; se muestra en la confirmación si se cargó y en el registro (también se corrige) |
| 1.57 | 2026-12-14 | Francisco Garcia Martinez | MVP, P06: opciones del tipo de venta, "Terneros/as" y "General (vacas, toros, vaquillonas, etc.)" |
| 1.58 | 2026-12-14 | Francisco Garcia Martinez | MVP, P05 (Animales): tres terneros de la carga rápida y una vaca de ejemplo solo con caravana electrónica (se ve solo el chip de 15 números) |
| 1.59 | 2026-12-14 | Francisco Garcia Martinez | MVP, P05b (Nuevo animal): se quitan la bajada del título, la ayuda del reingreso del aviso y la indicación para probarlo |
| 1.60 | 2026-12-14 | Francisco Garcia Martinez | MVP, P05b (Nuevo animal): "Origen y padres" se separa en dos subtítulos, "Origen" y "Padres" |
| 1.61 | 2026-12-15 | Francisco Garcia Martinez | MVP, P06 (Nueva jornada): el servicio es un registro por cada grupo de toros (septiembre a octubre con 2 toros), solo con fechas y toros, sin paso de animales y con su propio resumen; el tacto elige el servicio en el paso 1 (la parición esperada sale de ese servicio) y en el paso 2 se cargan solo las vacías y, opcionalmente, las que no pasaron, con la cuenta vacas y vaquillonas − no pasaron − vacías = preñadas. P15 (Reproducción), ficha, parición, jornadas, inicio, reportes y catálogos con los servicios de la temporada; MVP, parición estimada (RN-039): P07 (Registrar parto) con la vaca muerta en el parto y el aviso al reemplazar una estimada; P15 (Reproducción) con las paridas cargadas y estimadas y la pestaña Paridas estimadas; Inicio, Reportes y ficha con las estimadas y el aviso de conteo; P06: tipo Parto (se escribe la vaca, se valida que sea vaca o vaquillona preñada o estimada y se pasa a P07); P07 toma la vaca de la URL; la ficha muestra la opción Parto o aborto de Registrar evento solo en hembras preñadas; P07: opción de trillizos y el aviso cuenta las crías vivas que suman a los sin identificar; P07 registra también el aborto ("¿Qué pasó?: parió o abortó"); se saca Aborto del menú de la ficha; P15 y Reportes muestran los abortos (embudo, últimos partos y abortos, % de abortos) y la parición pasa a 86 paridas; P15 sin las tarjetas de negros y colorados ni el desglose por pelaje en los últimos partos (el conteo por pelaje queda en Reportes); las temporadas se muestran con el año en que empiezan (2025, no 2025-2026); P15: los últimos partos y abortos pasan a su propia pestaña; P15: el gráfico de la temporada suma las malas pariciones (2 terneros nacidos muertos y 1 vaca muerta en el parto); P15 coherente con lo cargado: pestaña Servicios con los 2 servicios de la temporada 2025, vacías iguales al tacto (C009 sale; B133 y A140 para vender), "… y 4 más"; P06: el tacto de ejemplo carga las 7 vacías (97 − 7 = 90 preñadas); P15: la pestaña Vacías queda con caravana, edad y partos (sin destino ni si fue vacía el año anterior); P15: el select de temporada cambia los datos de ejemplo (2026 en curso con su servicio, 2025 con parición en curso, 2024 terminada con un solo servicio); P06 y Jornadas: tipos en el orden del ciclo (servicio, tacto, parto, yerra, vacunar, desparasitar, enfermos y venta al final); tacto (P06 y ficha): el servicio se elige como «2025 (entrada al salida de los toros)», sin los toros |
| 1.62 | 2026-12-15 | Francisco Garcia Martinez | MVP: un solo servicio por año (RN-004). P06: el servicio suma observación y avisa si la temporada ya tiene servicio; el tacto toma el servicio de la temporada sin elegirlo (también en la ficha). P15: pestaña Servicio con fechas, toros y observación (la temporada 2025 con los 4 toros y el cambio de toros anotado), botón Editar el servicio en la temporada en curso, sin "Registrar otro servicio"; la temporada 2025 va del 27/08/2025 al 11/01/2026 (parición del 06/06 al 21/10/2026), así que todavía no tiene paridas estimadas (faltan parir 22) y el ejemplo de estimadas queda en 2024. Jornadas, ficha, parición, reportes, catálogos e índice con el servicio único |
