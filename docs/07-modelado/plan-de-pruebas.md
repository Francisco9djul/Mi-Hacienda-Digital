# Plan de Pruebas

> Anexo 1, punto 5 de la guía de la cátedra.

## 1. Objetivo

Verificar que Mi Hacienda Digital cumple los requisitos funcionales y no funcionales y las reglas de negocio, y que el productor puede usarlo de forma autónoma antes de la puesta en producción.

## 2. Alcance

- **Incluye:** todos los RF (RF-001 a RF-037), los RNF verificables (RNF-001 a RNF-010, RNF-014 y RNF-015) y todas las reglas de negocio (RN-001 a RN-012).
- **Excluye:** pruebas de carga masiva (más allá de 5.000 animales), pruebas de penetración profesionales y funcionalidades de la v2.0.

## 3. Niveles y tipos de prueba

| Nivel | Qué se prueba | Cuándo | Herramienta |
|---|---|---|---|
| **Unitarias** | Reglas de negocio y cálculos: categoría sugerida, período de parición esperado, fin de retiro, próxima dosis, índices | En cada HU, antes del merge a `develop` | Vitest |
| **Integración** | API + base de datos: endpoints, permisos por rol, transacciones de jornada y parición | En cada HU | Vitest + base de datos de prueba |
| **Sistema / funcionales** | Casos de prueba CP-001 a CP-037 de punta a punta en el navegador | Al cierre de cada iteración | Manual con checklist (y Playwright para los flujos críticos si el tiempo alcanza) |
| **No funcionales** | Compatibilidad, responsive, rendimiento, seguridad, respaldo | Etapa 7 | DevTools del navegador, Lighthouse, scripts de carga de datos |
| **Aceptación (UAT)** | El productor usa el sistema con sus datos reales en escenarios de su trabajo | Demo de cada iteración y etapa 7 | Guion de escenarios + acta |

**Prioridad de automatización:** RN-005 (parición), RN-008 (período de parición), RN-009 (retiro), RN-006 (categoría), el cálculo de índices (RF-029) y los permisos (RNF-007). Son la lógica más delicada y la que más se rompe con los cambios.

## 4. Entornos

| Entorno | Uso | Datos |
|---|---|---|
| Local | Desarrollo y pruebas unitarias y de integración | Datos sintéticos |
| Pruebas (staging) | Demos al productor y pruebas de sistema | Copia anonimizada o datos de ejemplo + importación de prueba del rodeo real |
| Producción | Uso real | Datos reales del productor |

## 5. Datos de prueba

- **Rodeo sintético:** script que genera 500 animales (y otro de 5.000 para RNF-009) con categorías, eventos sanitarios y 3 temporadas reproductivas con índices conocidos.
- **Planilla del productor:** el archivo real (o una muestra) para probar la importación (CP-014).
- **Cálculo manual de control:** para una temporada, los índices se calculan a mano en una planilla y se comparan con el sistema (CP-029).

## 6. Casos de prueba funcionales

| CP | RF | Escenario | Resultado esperado |
|---|---|---|---|
| CP-001 | RF-001 | Ingresar con credenciales válidas, inválidas y con usuario deshabilitado; 5 intentos fallidos | Ingreso correcto / mensaje genérico / rechazo / bloqueo de 15 min |
| CP-002 | RF-002 | Pedir la recuperación con email existente e inexistente; usar el enlace vencido | Mismo mensaje en ambos casos; el enlace vencido se rechaza |
| CP-003 | RF-003 | Crear un usuario con email repetido; deshabilitar al único administrador | Ambas operaciones rechazadas con mensaje claro |
| CP-004 | RF-004 | Dar de baja un animal y anular un evento | Ambas operaciones aparecen en la auditoría con usuario, fecha y motivo |
| CP-005 | RF-005 | Dar de alta un animal con una caravana usada por un animal activo y por uno dado de baja | Rechazo en el primer caso, alta permitida en el segundo (RN-001) |
| CP-005c | RF-005 | Dar de alta un animal marcando que nació por inseminación y anotando el toro de la cabaña; dar de alta otro sin marcarlo | El primero muestra y guarda la observación; el segundo no muestra el campo ni guarda observación |
| CP-005d | RF-005, RF-052 | Con 10 animales sin identificar, dar de alta, de a uno, 3 terneros del campo con las caravanas C051, C052 y C053; dar de alta una vaca comprada; intentar dar de alta un animal sin caravana | Se crean los 3 terneros y los sin identificar bajan a 7; la vaca comprada no los cambia; sin caravana no deja guardar (RN-001, RN-034) |
| CP-005e | RF-005, RF-052 | Con 2 animales sin identificar, dar de alta 3 animales del campo | Avisa que no quedan animales sin identificar, deja guardar y el número queda en 0 (RN-034) |
| CP-005b | RF-005 | Alta con caravana "ab123 b081" y con "AB12 B081" | La primera se guarda como AB123B081 y se muestra AB123 B081; la segunda se rechaza por formato (RN-013) |
| CP-005f | RF-005, RF-036 | Con el código AB123 en la configuración, dar de alta: (a) uno eligiendo "Electrónica" con "032000012345678"; (b) uno eligiendo "Las dos" con "B081" y "032000012345679"; (c) uno de número con "B12"; (d) uno de otro campo con "JK567" y "A118"; (e) uno con el chip de (a); (f) buscar (b) por "345679"; (g) cambiar el código a XY999 y dar de alta "B200" | (a) queda con una caravana electrónica; (b) queda con AB123 B081 y el chip; (c) se rechaza con un ejemplo; (d) queda como JK567 A118; (e) se rechaza por chip en uso; (f) se lo encuentra por la electrónica; (g) el nuevo queda XY999 B200 y los anteriores siguen con AB123 (RN-001, RN-013) |
| CP-006 | RF-006 | Modificar la raza y la caravana de un animal | Cambios guardados; unicidad validada |
| CP-006b | RF-006 | Desde la ficha de AB123 B081 (sin chip), agregarle la electrónica 032000012345681 con fecha 08/12/2026; después agregarle otra, 032000012345690; intentar ponerle a otro animal activo el chip 032000012345690 | Primero queda con las dos caravanas vigentes; después el chip nuevo reemplaza al anterior, que queda en el historial con hasta 08/12/2026 y se lo sigue encontrando; el tercer caso se rechaza (RN-001, RN-013) |
| CP-007 | RF-007 | Dar de baja por muerte con causa; luego intentar cargarle una vacuna | Sale del stock; la vacuna se rechaza (RN-002); la ficha sigue visible |
| CP-007b | RF-007, RF-052 | Con 10 animales sin identificar y 174 con caravana, dar de baja a AB123 B081 con el motivo "Perdió la caravana"; buscar AB123 B081; dar de alta la misma vaca recaravaneada como AB123 B300; en otro caso, corregir la baja | Quedan 173 con caravana y 11 sin identificar (el total no cambia); la caravana queda cerrada y la ficha visible en los dados de baja; el alta de B300 deja 174 y 10 y no hereda el historial; al corregir la baja, el animal vuelve a activo con su caravana y los sin identificar bajan 1 (RN-021, RN-034) |
| CP-008 | RF-008 | Buscar la caravana parcial "023" y filtrar Vacas + Activas | Resultados correctos con su cantidad |
| CP-009 | RF-009 | Abrir la ficha de una vaca con historial completo | Muestra todas las pestañas con los eventos en orden y el estado reproductivo correcto |
| CP-010 | RF-010 | Vaquillona con parición registrada | Aparece en los cambios sugeridos como Vaca (RN-006); al aplicarlo queda en el historial |
| CP-011 | RF-011 | *Excluido de la v1.0* (potreros fuera del alcance) | — |
| CP-012 | RF-012 | Cargar dos pesadas con 30 días de diferencia (200 y 230 kg) | La ficha muestra una ganancia diaria de 1,0 kg/día |
| CP-013 | RF-013 | Asignar madre (macho → error) y padre toro | Rechaza un macho como madre; acepta el toro |
| CP-014 | RF-014 | Importar una planilla con 100 filas, 3 con caravana repetida y 2 con fecha inválida | Vista previa con 95 válidas y 5 errores identificados por fila; importa solo las 95 |
| CP-015 | RF-015 | Pegar 50 caravanas, 2 inexistentes, y confirmar un servicio | Informa las 2 inexistentes; crea 48 eventos vinculados a una jornada |
| CP-016 | RF-016 | Vacunar carbunclo a Vacas (08/10) y Toros (08/10), excluyendo 1 vaca por caravana; intentar con una fecha futura | 49 vacunaciones con la fecha de la jornada y la serie; la vaca excluida queda con aviso en Pendientes y en su ficha; la fecha futura se rechaza (RN-007, RN-023) |
| CP-016b | RF-016 | Vacunar carbunclo a las 46 Vacas cargando un faltante "vaca, colorada, la que estaba renga"; luego intentar cargar 47 faltantes | Se registran 46 vacunaciones y un faltante; aparece en Pendientes "Carbunclo: 1 vaca colorada, sin identificar · la que estaba renga"; la cobertura de vacas muestra 45 de 46 · 1 sin identificar y no repite esa vaca en los avisos del plan; 47 faltantes se rechaza (RN-027) |
| CP-016c | RF-016, RF-047 | Cargar una fila "3 vacas" sin más datos; identificar una como AB123 B081, marcar otra como "ya la vacuné" el 15/10 sin identificarla y cerrar la tercera con motivo "se vendió" | La fila genera 3 avisos; AB123 B081 queda con la vacuna de la jornada *no aplicada* y su aviso sigue, ahora con la caravana y también en su ficha; los otros dos desaparecen de Pendientes; las tres acciones figuran en la auditoría (RN-027) |
| CP-017 | RF-017 | Cargar una vaca enferma (por caravana) con un tratamiento de 21 días de retiro; desparasitar todas las categorías | La vaca figura "no apta para venta" hasta fecha + 21 (RN-009); la desparasitación queda para todo el rodeo con la fecha de cada categoría |
| CP-017c | RF-017 | Cargar un caso sin identificar (Ternero, colorado, "estaba rengo") con oxitetraciclina (28 días de retiro) | Avisa que no se puede controlar el retiro; el caso y su tratamiento figuran en el historial como "aplicado a 1 animal sin identificar", en ninguna ficha, y ningún animal queda no apto para venta (RN-021) |
| CP-016e | RF-016 | Carbunclo ya aplicado a 89 de las 92 vacas; vacunar el 10/10 marcando Vacas y, al guardar, cargar otra jornada con los mismos datos para los Toros el 12/10 | Vacas muestra "3 pendientes de 92" y se registran solo esas 3 el 10/10; la segunda jornada trae la vacuna y la serie, y registra los 4 toros el 12/10; quedan dos jornadas en el historial (RN-023) |
| CP-016f | RF-016, RF-020 | Vacunar el 10/10/2026 con una serie que vence en 09/2026; guardar igual; luego con una que vence en 10/2026 | Con 09/2026 avisa antes de guardar y la vacunación queda "serie vencida" en el historial y en la búsqueda por serie; con 10/2026 no avisa (RN-033) |
| CP-016g | RF-016, RF-020 | Vacunar carbunclo con la serie 4405 de Laboratorio Sur y la 4410 de Laboratorio Norte en la misma jornada; buscar por cada laboratorio | Los animales cumplen el ítem de carbunclo del plan; la búsqueda por cada marca devuelve los animales de la jornada |
| CP-017d | RF-017, RF-020 | Desparasitar el 10/10/2026 sin serie; luego con la serie 7781 que vence en 09/2026 y buscar esa serie | Sin serie no deja guardar; con la vencida avisa antes de guardar, queda "serie vencida" y la búsqueda por serie devuelve esos animales (RN-033) |
| CP-017e | RF-017, RF-018 | Plan con mosca (dic – mar, 3 aplicaciones); en enero, con una aplicación hecha a las vacas, abrir Desparasitar contra la mosca; repetir contra internos | Con mosca, Vacas muestra "Mosca: 1 de 3" y las demás categorías "Pendiente"; con internos, cada categoría muestra la fecha de la última (RN-022) |
| CP-016d | RF-016, RF-017 | Vacunar carbunclo a Vacas y Toros cargando en campos separados AB123 B081, AB123 B094, otra vez AB123 B094 y AB123 B990 (no existe); agregar una caravana de otra categoría y quitarla; repetir en una desparasitación | Cada campo avisa al cargarlo: repetida, inexistente o de otra categoría; con un solo campo no se ofrece "Quitar"; una caravana quitada no cuenta; al corregirlas quedan 2 animales sin el evento, cada uno con su aviso en Pendientes y en su ficha (RN-027) |
| CP-017b | RF-017, RF-047 | Desparasitar contra piojo a todas las categorías excluyendo una vaca por caravana y cargando una fila "2 vaquillonas"; identificar después una por su caravana | Tres avisos en Pendientes: la vaca con su caravana y las 2 vaquillonas sin identificar; al identificar una, su desparasitación queda *no aplicada* y su aviso sigue con la caravana (RN-027) |
| CP-016h | RF-016, RF-031 | Con 45 animales sin identificar, vacunar a los Terneros con caravana indicando "además, 40 sin identificar"; intentar con 50 | Se registran los eventos de los terneros con caravana y la jornada guarda 40 sin identificar, sin fichas; la cobertura los muestra en una línea aparte; con 50 avisa que hay solo 45; al dar de alta después a uno de ellos, no tiene esa vacuna en su ficha (RN-023, RN-034) |
| CP-018 | RF-018 | Crear el plan del año y copiarlo al siguiente | El plan copiado tiene los mismos ítems con el año nuevo |
| CP-018b | RF-018, RF-019 | Plan con brucelosis (terneras de 3 a 8 meses, diciembre – enero) y Rotatec 2.ª dosis | La alerta de brucelosis incluye solo terneras en ese rango de edad; la de 2.ª dosis, solo las vacas con 1.ª dosis (RN-015) |
| CP-019 | RF-019 | Cuatro vacunas del plan cuya ventana cierra en 50, 25 y 5 días, y otra que cerró ayer sin aplicarse (avisos 60, 30 y 7) | Un solo aviso por vacuna, con el nivel "vence en 2 meses", "vence en 1 mes", "última semana" y "vencido"; el botón abre la jornada con los animales cargados |
| CP-020 | RF-020 | Consultar el historial de un animal y el detalle de una jornada; buscar los animales vacunados con la serie 4410 | Datos completos; el listado por serie muestra los 50 animales vacunados con esa serie |
| CP-021 | RF-021 | Registrar celo en un macho | Rechazado (RN-003) |
| CP-022 | RF-022 | Temporada del 27/8 al 11/1 con 97 hembras y los 4 toros; luego un servicio individual con el toro "Don Pancho" el 28/8 | Las 97 hembras quedan servidas sin toro por vaca (RN-004); la vaca del servicio individual tiene fecha probable de parto 7/6 y padre conocido |
| CP-023 | RF-023 | Tacto positivo sin meses de gestación en esa temporada | Período de parición esperado del 6/6 al 21/10 (RN-008) |
| CP-024 | RF-024 | Con 10 animales sin identificar, registrar la parición de una vaquillona con una cría viva hembra colorada | El parto queda en la ficha de la madre con sexo y pelaje de la cría; no se crea ningún animal; los sin identificar suben a 11; se sugiere pasar la madre a Vaca (RN-005, RN-034) |
| CP-025 | RF-025 | Registrar aborto en una vaca preñada | La vaca pasa a "vacía" y el aborto cuenta en los índices |
| CP-026 | RF-026 | Destete por jornada de 30 terneros con caravana, con peso; intentar destetar sin caravanas | Eventos creados; cambio de categoría sugerido; sin caravanas no hay a quién destetar (RN-018) |
| CP-026b | RF-026, RF-015 | Dar de alta 20 terneros del campo con sus caravanas y cargar una jornada de venta con esas 20 caravanas y 3.400 kg totales; intentar incluir una caravana que no existe | Los sin identificar bajan 20 con el alta; en la venta cada ternero queda con destete, peso promedio de 170 kg y baja por venta; la caravana inexistente se informa y no se puede vender (RN-014, RN-018, RN-020) |
| CP-027 | RF-027 | Temporada de parición próxima; vaca preñada sin parto al terminar la temporada; partos de la temporada con crías que superan la edad de destete y siguen sin identificar | Aparecen en las alertas reproductivas; la de destete muestra cuántas crías siguen sin identificar (RN-034) |
| CP-028 | RF-028 | Stock actual y a una fecha anterior a 5 bajas y a 3 partos | El stock pasado incluye los 5 animales dados de baja después; la línea de sin identificar tiene 3 menos; el total suma las categorías y los sin identificar (RN-034) |
| CP-029 | RF-029 | Temporada con índices calculados a mano | Los valores del sistema coinciden con el cálculo manual, con numerador y denominador visibles |
| CP-030 | RF-030 | Bajas de 3 motivos en un período | Totales correctos por motivo y % de mortandad correcto |
| CP-031 | RF-031 | Plan con aftosa para vacas; 80% vacunadas | Cobertura 80% y listado de pendientes correcto |
| CP-032 | RF-032 | Combinar período + categoría | El reporte respeta los dos filtros y los muestra |
| CP-033 | RF-033 | Exportar el listado filtrado a PDF y Excel | Los archivos abren correctamente con los mismos datos y filtros |
| CP-034 | RF-034 | Ingresar como Administrador y como Consulta | El tablero muestra stock y alertas; Consulta no ve los botones de carga |
| CP-035 | RF-035 | Intentar eliminar una raza en uso; desactivarla | La eliminación se rechaza; desactivada, no aparece en las altas nuevas |
| CP-035b | RF-035 | Abrir el catálogo en un sistema recién instalado; en una vacunación a medio cargar, agregar una vacuna nueva con "+ Nuevo producto"; repetir como Peón | Están los productos del plan; la vacuna nueva queda en el catálogo y elegida, sin perder las categorías ni la serie cargadas; el Peón no ve el botón |
| CP-036 | RF-036 | Cambiar el nombre y los días de aviso (de 60, 30 y 7 a 45, 15 y 3) | Se reflejan en los PDF y en el cálculo de alertas |
| CP-037 | RF-037 | Descargar el respaldo | Excel con una hoja por entidad; queda en la auditoría |
| CP-038 | RF-038 | Registrar diarrea en un ternero con caravana, con causa probable; luego evolución "muerto" | El caso queda en la ficha del ternero y en el historial; el ternero se da de baja por muerte con la diarrea como causa |
| CP-039 | RF-039 | Temporada con 50 terneros nacidos: 2 muertos al nacer, 1 muerto por diarrea, 8 con diarrea (uno con dos casos) y 5 con neumonía | Mortalidad 6%, diarrea 16%, neumonía 10%, con numerador y denominador (RN-016, RN-017) |
| CP-040 | RF-040 | Raspaje de 4 toros: 3 negativos y 1 positivo | Los resultados quedan en cada ficha; el positivo aparece como alerta |
| CP-041 | RF-041 | Venta de 50 terneros, 11.300 kg, 3 % de desbaste, $ 4.000/kg, 4 % de comisión | Kilos netos 10.961, promedio 219 kg, bruto $ 43.844.000, neto $ 42.090.240 (RN-020) |
| CP-042 | RF-042 | Reingresar un animal dado de baja por traslado; intentar con uno vendido | El trasladado vuelve a estar activo con su historia y el reingreso registrado; el vendido se rechaza (RN-019) |
| CP-043 | RF-043 | Compra de 2 vacas a $ 1.812.500 por cabeza con caravanas de otro establecimiento | Se crean 2 vacas con origen "Comprado" y sus caravanas; la compra figura con total $ 3.625.000 |
| CP-044 | RF-044 | Cargar una vaca enferma con tratamiento y pedir aviso a los 3 días; marcarlo como hecho | El aviso aparece en Pendientes el tercer día y desaparece al marcarlo (RN-024) |
| CP-041b | RF-041 | La venta anterior en 2 cuotas (30 y 60 días); cobrar solo la primera | La venta sigue pendiente y la 2.ª cuota aparece en Pendientes al vencer (RN-026) |
| CP-024b | RF-024 | Parto de mellizos (1 macho vivo, 1 hembra muerta) | No se crea ningún animal; los sin identificar suben 1; cuentan 2 nacidos, 1 muerto y 1 parto (RN-005, RN-016) |
| CP-015b | RF-015 | Jornada de castración de 38 terneros machos sin identificar | La jornada queda con la fecha y "38 sin identificar"; no cambia ninguna ficha ni el número de sin identificar (RN-034) |
| CP-029b | RF-029 | Temporada con 46 nacidos (19 colorados, 27 negros) y 3 vacas sin parir | El conteo muestra los nacidos por pelaje y sexo, las vacas paridas y "faltan parir 3" |
| CP-013b | RF-013 | Corregir la madre de un animal que la tenía cargada ("era otra vaca") | La madre cambia, queda en la auditoría con motivo y los índices se recalculan (RN-025) |
| CP-043b | RF-043 | Compra de 4 vacas con 4 terneros al pie, pagada con cheque | Se crean 4 vacas con su caravana; los sin identificar suben 4; la compra guarda la forma de pago (RN-034) |
| CP-052 | RF-052 | Como administrador, corregir los sin identificar de 7 a 10 con el motivo "conteo en la manga"; intentarlo sin motivo y como Peón; ver el historial | Queda en 10 y en la auditoría; sin motivo no deja guardar; el Peón no ve la opción; el historial muestra partos, altas, compras, muertes y la corrección con fecha, cambio y usuario (RN-034) |
| CP-041c | RF-041 | Desparasitar la vaca AB123 B140 con un producto de 35 días de retiro el 30/01/2027 y cargarla en la venta del 21/02/2027 | La venta avisa que la B140 está en retiro hasta el 06/03/2027 (13 días) y deja confirmarla; la vaca queda dada de baja por venta (RN-009) |
| CP-045 | RF-045 | Apartar 7 vacas vacías para vender y cargar la venta desde la lista | Las 7 figuran como apartadas y la jornada de venta las trae elegidas |
| CP-046 | RF-046 | Stock de 20 rollos; dar 1 rollo al rodeo durante 11 días | El stock queda en 9 rollos y cada entrega queda registrada |
| CP-047 | RF-047 | Faltante "vaca, colorada, la que estaba renga" en un rodeo con 3 vacas coloradas: abrir Resolver, corregir la observación e identificar una de ellas; repetir buscando una vaca negra | Se ve lo anotado; las 3 coloradas aparecen primero y se puede elegir otra caravana; la observación corregida queda guardada; al identificar, el aviso sigue con la caravana hasta marcarla como vacunada; todo queda en la auditoría (RN-027) |
| CP-048 | RF-048 | Rodeo con una vacuna obligatoria pendiente, un recordatorio, un cobro y un faltante; filtrar por Cobros; cargar la vacuna que faltaba | Los pendientes aparecen agrupados por urgencia con su cantidad; el filtro deja solo el cobro; la vacuna cargada desaparece de la lista y baja el contador del menú |
| CP-049 | RF-049 | Como Administrador, anular un registro de una jornada sin motivo y con motivo; anular toda la jornada | Sin motivo se rechaza; con motivo el registro queda tachado en el historial y deja de contar en reportes; la jornada muestra cuántos animales afecta antes de confirmar; todo queda en la auditoría (RN-011) |
| CP-051 | RF-051 | Vacunar con dos series (4410, que se terminó, y 4471, que sobró); 5 días antes de que venza la 4471, abrir el tablero; vacunar de nuevo eligiendo la 4471; marcar "Lo descarté" | Al guardar pregunta por cada serie si quedó producto; solo la 4471 queda guardada y avisa "última semana"; la segunda jornada completa el vencimiento sola; al descartarla, el aviso desaparece y la serie aparece en "Terminadas y descartadas" con la fecha; el detalle de la primera jornada muestra la 4410 como terminada y la 4471 como descartada |
| CP-051b | RF-016, RF-020 | Buscar la serie 4410 y la 4471 de la jornada anterior | Las dos búsquedas devuelven los animales de esa jornada |
| CP-050 | RF-050 | Entrar como Consulta y como Peón; intentar anular una jornada desde la pantalla y llamando directo a la API | Consulta no ve botones de carga; Peón carga pero no ve Anular; la API rechaza la operación con un error de permisos (RNF-007) |
| CP-038b | RF-038 | Registrar un caso "sin identificar": Ternero, colorado, "estaba rengo"; repetir sin pelaje ni observación; intentar sin categoría | El caso figura en el historial de enfermedades con fecha y datos, en ninguna ficha, y no se ofrece identificarlo; cuenta como un ternero distinto. Sin categoría no se puede guardar (RN-021) |
| CP-038c | RF-038 | Jornada de enfermos: cargar AB123 B102 por caravana, otra fila con AB123 B102, otra con AB123 B990 (no existe) y otra sin identificar sin categoría; quitar filas hasta dejar una | Cada fila muestra solo los campos de su opción; con AB123 B102 se ven su categoría y pelaje; avisa la repetida y la inexistente; la fila sin categoría no cuenta; con una sola fila no se ofrece "Quitar" (RN-021) |
| CP-038d | RF-038, RF-030 | Con 30 animales sin identificar, marcar "muerto" un caso sin identificar (Ternero, colorado); anularlo; repetir con 0 sin identificar | Cuenta 1 en la mortalidad; los sin identificar bajan a 29 sin que ningún animal figure con ese caso; al anular vuelven a 30; con 0, avisa y quedan en 0 (RN-028, RN-034) |
| CP-038e | RF-038, RF-048 | Cargar en curso un ternero por caravana y uno sin identificar; desde Pendientes ir a Sanidad; finalizar el primero como "se recuperó" y el segundo como "murió"; repetir como Peón; cargar otro caso en curso y dar de baja al animal por venta | Cada uno figura en Pendientes con su dato y sin botón para finalizarlo; al finalizarlo en Sanidad, el aviso desaparece de Pendientes y baja el contador sin hacer nada más; los casos siguen en el historial con su fecha; el segundo aplica la RN-028; el Peón solo puede indicar "se recuperó"; con la venta, el caso deja de figurar (RN-029) |
| CP-038f | RF-017, RF-038 | Cargar una vaca enferma sin tratamiento y filtrar la grilla por "sin tratamiento" y "en curso"; en Sanidad, agregar uno con 14 días de retiro y otro con 28 | El animal se carga una sola vez, figura en la misma grilla con y sin tratamiento, los filtros lo muestran según corresponda y sigue "en tratamiento"; el caso muestra los dos tratamientos; queda no apto hasta que termine el retiro más largo; no hay otra forma de cargar un tratamiento suelto (RN-030, RN-009) |
| CP-018c | RF-018, RF-019 | Plan con mosca (dic – mar, 3 aplicaciones) y una sola aplicación hecha | El pendiente sigue y muestra "1 de 3" (RN-022) |
| CP-018d | RF-016, RF-018 | Plan con carbunclo (sep – nov); vacunar las vacas el 15/08/2026 y consultar los pendientes en septiembre | Las vacas no figuran como pendientes en 2026; la vacuna queda "adelantada"; en septiembre de 2027 vuelven a figurar (RN-031) |
| CP-018e | RF-016, RF-019 | Plan con carbunclo (sep – nov) sin vacunar a los toros; en diciembre vacunarlos el 10/12/2026 | En diciembre figuran atrasados; después de cargarla dejan de figurar y la vacuna queda "fuera de término" (RN-031) |
| CP-018f | RF-016, RF-018 | Carbunclo ya aplicado a las vacas en octubre; aplicarles otra en enero marcando "No cuenta para el plan", y otra en febrero sin marcarla | Las dos quedan en el historial; ninguna cambia la campaña 2026 ni cumple la de 2027 (RN-031) |
| CP-018g | RF-018, RF-019 | Rotatec con 2.ª dosis entre 21 y 45 días; 1.ª a 40 vacas el 10/03 y a 5 vacas el 20/04; cargar la 2.ª a una a los 10 días, a otra a los 60 días, y vacunar una vaca comprada sin 1.ª | El sistema asigna 1.ª o 2.ª sin elegirla; la 2.ª de cada vaca vence según su 1.ª; a los 10 días avisa antes de guardar; a los 60 días cuenta como 2.ª fuera de término; la comprada recibe la 1.ª y se le pide la 2.ª (RN-015, RN-032) |

## 7. Casos de prueba no funcionales

| CP | RNF | Verificación | Criterio de aprobación |
|---|---|---|---|
| CP-N01 | RNF-001 | Recorrer los flujos principales en Chrome (navegador del productor), Edge y Firefox (Windows) | Sin errores visuales ni funcionales |
| CP-N02 | RNF-002 | Ver todas las pantallas a 360, 768 y 1366 px | Sin scroll horizontal; todo accesible |
| CP-N03 | RNF-003 | Checklist de usabilidad + Lighthouse Accesibilidad | Letra ≥ 16 px; puntaje ≥ 90; cargas frecuentes en ≤ 3 clics |
| CP-N04 | RNF-004 | Después de la capacitación, el productor da de alta un animal sin ayuda (cronometrado) | < 2 minutos |
| CP-N05 | RNF-005 | Inspeccionar la base de datos | Las contraseñas solo están como hash bcrypt o Argon2 |
| CP-N06 | RNF-006 | Acceder por HTTP | Redirige a HTTPS; certificado válido |
| CP-N07 | RNF-007 | Llamar a la API con un token de Consulta a endpoints de alta y baja | Respuesta 403 |
| CP-N08 | RNF-008 | Restaurar un respaldo en el entorno de pruebas | Datos completos restaurados |
| CP-N09 | RNF-009 | Listado con 5.000 animales, red limitada a 2 Mbps (DevTools) | Carga en < 3 s |
| CP-N10 | RNF-010 | Revisar fechas y números en pantallas y exportaciones | dd/mm/aaaa y separadores argentinos |
| CP-N14 | RNF-014 | Dar de baja y anular, luego revisar la base | Los registros siguen existiendo con su estado |
| CP-N15 | RNF-015 | Enviar dos veces a la API la misma alta con un UUID generado por el cliente, con fecha del hecho anterior a hoy | Queda un solo registro, con la fecha del hecho y la fecha de carga |

## 8. Pruebas de aceptación con el productor

Escenarios con datos reales, en el orden de su trabajo:

1. "Cargá las 6 vacas nuevas que compraste la semana pasada."
2. "Pasá al sistema la vacunación de aftosa que hiciste hoy en la manga (tenés la lista en la libreta)."
3. "Cargá el tacto de las vaquillonas."
4. "Parió la vaca 0231: registralo. ¿Cuántos animales sin caravana tenés ahora?"
5. "¿Cuántas vacas tenés hoy? ¿Qué te falta vacunar este mes?"
6. "Sacá el % de preñez de la última temporada e imprimilo."

**Criterio de aceptación:** el productor completa los 6 escenarios sin ayuda (o con una sola consulta en total) y firma el acta de aceptación.

## 9. Gestión de defectos

| Severidad | Definición | Tratamiento |
|---|---|---|
| Crítica | Pérdida o corrupción de datos, o sistema inaccesible | Se corrige antes de cualquier otra tarea (hotfix) |
| Alta | Una funcionalidad Must no funciona | Se corrige en la iteración en curso |
| Media | Hay un camino alternativo para hacer la tarea, o el error es en una funcionalidad Should | Siguiente iteración |
| Baja | Estética, textos | Backlog |

Los defectos se registran como *issues* en GitHub con la etiqueta `bug` y su severidad.

## 10. Criterios de entrada y salida

- **Entrada a la etapa 7:** todos los RF Must implementados con pruebas unitarias y de integración pasando.
- **Salida (aprobación para producción):** 100% de los CP de prioridad Must aprobados, ningún defecto crítico o alto abierto, UAT aprobada por el productor.

## Historial de versiones

| Versión | Fecha | Autor | Cambios |
|---|---|---|---|
| 0.1 | 2026-10-10 | Francisco Garcia Martinez | Versión inicial |
| 0.2 | 2026-10-10 | Francisco Garcia Martinez | CP-011 excluido (potreros); filtros sin potrero; Chrome como navegador del productor |
| 0.3 | 2026-10-10 | Francisco Garcia Martinez | Casos para formato de caravana, plan con condiciones y jornada de venta; cría sin caravana |
| 0.4 | 2026-10-10 | Francisco Garcia Martinez | CP-013, CP-022, CP-023 y CP-027 actualizados; nuevos CP-038 y CP-039 |
| 0.5 | 2026-10-10 | Francisco Garcia Martinez | CP-026b por grupo con peso promedio; nuevos CP-040 a CP-042 |
| 0.6 | 2026-10-10 | Francisco Garcia Martinez | CP-019 con 30 días de anticipación |
| 0.7 | 2026-10-10 | Francisco Garcia Martinez | Nuevos CP-043, CP-038b y CP-018c |
| 0.8 | 2026-10-10 | Francisco Garcia Martinez | CP-016 por categoría; CP-015 con tratamiento |
| 0.9 | 2026-10-10 | Francisco Garcia Martinez | CP-017 y CP-020 actualizados; nuevo CP-044 |
| 0.10 | 2026-11-03 | Francisco Garcia Martinez | CP-022, CP-023 y CP-041 actualizados; nuevos CP-041b, CP-024b, CP-015b, CP-029b, CP-013b, CP-043b, CP-045 y CP-046 |
| 0.11 | 2026-11-03 | Francisco Garcia Martinez | Nombre del proyecto: Mi Hacienda Digital (antes Mi Yerra Digital) |
| 0.12 | 2026-11-03 | Francisco Garcia Martinez | Datos del productor reemplazados por datos ficticios (nombre, establecimiento, ubicación, códigos SENASA y montos) para publicar el repositorio |
| 0.13 | 2026-11-04 | Francisco Garcia Martinez | CP-016b, CP-016c y CP-017b: animales que faltaron sin identificar (RN-027) |
| 0.14 | 2026-11-06 | Francisco Garcia Martinez | CP-016, CP-016b, CP-016c y CP-017b actualizados (pelaje, observación y aviso para todos, RN-027); nuevos CP-047 a CP-050 |
| 0.15 | 2026-11-06 | Francisco Garcia Martinez | Herramientas de prueba definidas por el stack elegido: Vitest y Playwright |
| 0.16 | 2026-11-06 | Francisco Garcia Martinez | CP-016: la exclusión por caravana no lleva observación |
| 0.17 | 2026-11-06 | Francisco Garcia Martinez | CP-016d: varias caravanas de animales que no se vacunaron o desparasitaron |
| 0.18 | 2026-11-06 | Francisco Garcia Martinez | CP-038 y CP-038b actualizados; nuevo CP-038c: filas de animales enfermos |
| 0.19 | 2026-11-07 | Francisco Garcia Martinez | CP-038, CP-038b y CP-038c actualizados; nuevos CP-017c y CP-038d: animales sin identificar |
| 0.20 | 2026-11-07 | Francisco Garcia Martinez | Nuevo CP-038e: finalizar animales en tratamiento |
| 0.21 | 2026-11-07 | Francisco Garcia Martinez | CP-015, CP-017, CP-017c y CP-044 actualizados; nuevo CP-038f: tratamientos dentro del caso |
| 0.22 | 2026-11-07 | Francisco Garcia Martinez | CP-038e y CP-038f: tratar y finalizar en Sanidad |
| 0.23 | 2026-11-07 | Francisco Garcia Martinez | CP-038f: una sola grilla de enfermos y filtros |
| 0.24 | 2026-11-28 | Francisco Garcia Martinez | CP-N15 (RNF-015) |
| 0.25 | 2026-11-28 | Francisco Garcia Martinez | CP-018d a CP-018g: aplicaciones fuera de la ventana y 2.ª dosis (RN-031, RN-032) |
| 0.26 | 2026-11-28 | Francisco Garcia Martinez | CP-016e: fecha general y categoría vacunada a medias (RN-023) |
| 0.27 | 2026-11-28 | Francisco Garcia Martinez | CP-016f: serie vencida (RN-033) |
| 0.28 | 2026-11-28 | Francisco Garcia Martinez | CP-017d: serie de la desparasitación (RN-033) |
| 0.29 | 2026-11-28 | Francisco Garcia Martinez | CP-017e: estado del plan en la desparasitación |
| 0.30 | 2026-11-28 | Francisco Garcia Martinez | CP-016 y CP-016e: una sola fecha por jornada |
| 0.31 | 2026-11-29 | Francisco Garcia Martinez | CP-041c: aviso de retiro en la venta (RN-009) |
| 0.32 | 2026-12-02 | Francisco Garcia Martinez | CP-019 y CP-036: avisos a 60, 30 y 7 días y el día del vencimiento (RN-010); nuevo CP-051 (productos guardados) |
| 0.33 | 2026-12-02 | Francisco Garcia Martinez | CP-017d: la serie es obligatoria en la desparasitación; CP-051 con dos series y la pregunta de si quedó producto; nuevo CP-051b |
| 0.34 | 2026-12-02 | Francisco Garcia Martinez | Nuevo CP-005c: animal nacido por inseminación |
| 0.34 | 2026-12-02 | Francisco Garcia Martinez | CP-051: series terminadas y descartadas, y detalle de la jornada |
| 0.35 | 2026-12-02 | Francisco Garcia Martinez | Nuevo CP-035b: productos precargados y alta desde la jornada |
| 0.36 | 2026-12-02 | Francisco Garcia Martinez | Nuevo CP-016g: dos laboratorios en la misma vacunación |
| 0.37 | 2026-12-08 | Francisco Garcia Martinez | Animales sin identificar (RN-034): nuevos CP-005d, CP-005e, CP-016h y CP-052; CP-015b, CP-017b, CP-017c, CP-024, CP-024b, CP-026, CP-026b, CP-027, CP-028, CP-038 a CP-038e y CP-043b reescritos (sin "cría de" ni "por la madre") |
| 0.38 | 2026-12-08 | Francisco Garcia Martinez | Caravanas de número y electrónicas: nuevos CP-005f y CP-053 |
| 0.39 | 2026-12-08 | Francisco Garcia Martinez | CP-005f: elegir el tipo de caravana, completar el código del establecimiento y cambiar el código sin modificar las caravanas cargadas |
| 0.40 | 2026-12-08 | Francisco Garcia Martinez | Se quita CP-053 y el alta de varios de CP-005d y CP-005f; nuevo CP-006b (agregar la caravana electrónica desde la ficha) |
| 0.41 | 2026-12-08 | Francisco Garcia Martinez | Nuevo CP-007b: baja por caravana perdida |
