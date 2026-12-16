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
| CP-005c | RF-005 | Dar de alta: (a) uno por servicio natural con padre GH234 A007; (b) uno por servicio natural sin padre; (c) uno por inseminación con toro y establecimiento y sin observación; (d) uno por inseminación sin toro ni establecimiento | (a) y (b) se guardan, con padre o "no se sabe"; (c) se guarda con toro y establecimiento y sin padre; (d) también se guarda: los datos de la inseminación son opcionales |
| CP-005d | RF-005, RF-052 | Con 10 animales sin identificar, dar de alta, de a uno, 3 terneros del campo con las caravanas C051, C052 y C053; dar de alta una vaca comprada; intentar dar de alta un animal sin caravana | Se crean los 3 terneros y los sin identificar bajan a 7; la vaca comprada no los cambia; sin caravana no deja guardar (RN-001, RN-034) |
| CP-005e | RF-005, RF-052 | Con 2 animales sin identificar, dar de alta 3 animales del campo | Avisa que no quedan animales sin identificar, deja guardar y el número queda en 0 (RN-034) |
| CP-005g | RF-005 | Dar de alta un animal eligiendo Vaca, después Novillito y después Ternero; guardar el ternero sin sexo y después como hembra | Con Vaca y Novillito no se pide sexo ni castrado (salen de la categoría); con Ternero aparece el sexo y es obligatorio; se guarda en la categoría Ternero con sexo hembra (RN-006) |
| CP-005h | RF-005 | El 08/12/2026, dar de alta tres vacas: una con fecha de nacimiento 14/08/2021, otra con edad aproximada de 4 años y otra por los dientes con "Boca llena" | La primera guarda la fecha; la segunda y la tercera guardan una fecha estimada (las dos ≈ 08/12/2022: 4 años, y en la tercera, la edad más alta de boca llena), se muestran como "estimada" y la tercera guarda "Boca llena" (RN-035) |
| CP-005i | RF-005 | Vaca cargada por los dientes con "Boca llena" el 08/12/2026 y otra con fecha de nacimiento 14/08/2021; ver sus fichas el 08/12/2027 y el 08/12/2029 | La primera arranca con 4 años; el 08/12/2027 muestra 5 años y "Rasamiento de pinzas (estimado)" y el 08/12/2029, 7 años y "Rasamiento de 1.os medianos"; siempre muestra "en el alta: boca llena". La segunda avanza de edad y no muestra boca (RN-035) |
| CP-005j | RF-005 | (a) Novillito con edad aproximada de 8 años; tocar "Cambiar a Novillo". (b) Novillito por los dientes. (c) Vaca con fecha de nacimiento de hace 1 año. (d) Ternero por los dientes | (a) Error "Con 8 años no puede ser novillito", guardar deshabilitado; al cambiar a Novillo se puede guardar. (b) Solo se ofrecen diente de leche (1 a 1,5 años) y 2 dientes. (c) Error y se ofrece Vaquillona. (d) Solo "Diente de leche (hasta 1 año)", con edad estimada de 1 año (RN-036) |
| CP-005k | RF-005 | Dar de alta un animal sin edad, otro con el pelaje en "Elegí…" y otro con todos los obligatorios pero sin madre ni observaciones | Los dos primeros no se guardan y marcan el campo que falta; el tercero se guarda con "servicio natural" como forma de nacimiento (RF-005, RN-035) |
| CP-005b | RF-005 | Alta con caravana "ab123 b081" y con "AB12 B081" | La primera se guarda como AB123B081 y se muestra AB123 B081; la segunda se rechaza por formato (RN-013) |
| CP-005f | RF-005, RF-036 | Con el código AB123 en la configuración, dar de alta: (a) uno eligiendo "Electrónica" con "032000012345678"; (b) uno eligiendo "Las dos" con "B081" y "032000012345679"; (c) uno de número con "B12"; (d) uno de otro campo con "JK567" y "A118"; (e) uno con el chip de (a); (f) buscar (b) por "345679"; (g) cambiar el código a XY999 y dar de alta "B200" | (a) queda con una caravana electrónica; (b) queda con AB123 B081 y el chip; (c) se rechaza con un ejemplo; (d) queda como JK567 A118; (e) se rechaza por chip en uso; (f) se lo encuentra por la electrónica; (g) el nuevo queda XY999 B200 y los anteriores siguen con AB123 (RN-001, RN-013) |
| CP-006 | RF-006 | Modificar la raza y la caravana de un animal | Cambios guardados; unicidad validada |
| CP-006b | RF-006 | Desde Editar de AB123 B081 (sin chip), agregarle la electrónica 032000012345681 con fecha 08/12/2026; después corregirla a 032000012345690 con **Corregir** (se cargó mal); intentar corregirla al chip de otro animal activo | Primero queda con las dos caravanas vigentes; la corrección cambia el número sin dejar chip anterior y queda en la auditoría (no se ofrece reemplazar el chip); el tercer caso se rechaza (RN-001, RN-013) |
| CP-006c | RF-006 | Desde Editar: (a) cambiar AB123 B081 a AB123 B018 con "Se cargó mal escrita"; (b) recaravanear la vaca comprada CD456 A120 con AB123 B200 el 09/12/2026, con "Le pusieron una caravana nueva"; (c) cambiar una caravana a la de otro animal activo | (a) Queda AB123 B018 sin caravana anterior y el cambio queda en la auditoría; (b) queda AB123 B200 desde 09/12/2026 y CD456 A120 en el historial hasta 09/12/2026, y buscándola se encuentra el animal; (c) se rechaza (RN-001, RN-013) |
| CP-006d | RF-006 | Editar AB123 B081: cambiar el pelaje a Colorado y la fecha de nacimiento a 14/09/2021; intentar escribir en la caravana y el origen; verificar que la ficha no tenga botones para modificar datos; cambiar la categoría a Novillito | Se guardan pelaje y fecha, con la auditoría; la caravana y el origen no se escriben (la caravana se cambia con su botón y el origen no se edita); la ficha solo muestra; con Novillito y 5 años da error y no deja guardar (RN-036) |
| CP-007 | RF-007 | Dar de baja por muerte con causa; luego intentar cargarle una vacuna | Sale del stock; la vacuna se rechaza (RN-002); la ficha sigue visible |
| CP-007b | RF-006, RF-052 | Con 10 animales sin identificar y 174 con caravana, marcar en la ficha de AB123 B081 "Perdió la caravana" el 12/12/2026; buscar AB123 B081 y cargarle un tacto; cambiarle la caravana en Editar a AB123 B300 ("Le pusieron una caravana nueva"); en otro animal marcado, usar "La encontré" | B081 sigue activa, con la marca en la ficha y en el listado (filtro "Perdieron la caravana"); siguen 174 y 10 (nada cambia en los sin identificar); se la encuentra por B081 y el tacto se guarda; con B300 vuelve a la normalidad, conserva toda su historia y B081 queda en su historial de caravanas, cerrada el día del cambio; "La encontré" quita la marca sin cambiar la caravana (RN-021) |
| CP-008 | RF-008 | Buscar la caravana parcial "023" y filtrar Vacas + Activas; filtrar pelaje Colorado y raza Aberdeen Angus; buscar el final del chip "3456789" | Resultados correctos con su cantidad; con Colorado aparece AB123 B102; con el chip aparece AB123 B094; la observación larga de AB123 B102 se ve cortada con "…" y completa al pasar el mouse, y C015, sin observación, muestra "—"; buscar por señas "blanca" muestra B094 y B102 con la palabra resaltada, "RENGUEA" muestra CD456 A033 y "xyz" avisa que ningún animal tiene esas señas; con 174 animales en varias páginas, buscar "blanca" encuentra también los que estaban en otras páginas, combinado con Vacas + Activos da solo esas, el contador muestra el total y al pasar de página se conservan la búsqueda y los filtros |
| CP-009 | RF-009 | Abrir la ficha de una vaca con historial completo | Muestra todas las pestañas con los eventos en orden y el estado reproductivo correcto |
| CP-010 | RF-010 | Vaquillona con parición registrada | Aparece en los cambios sugeridos como Vaca (RN-006); al aplicarlo queda en el historial |
| CP-010b | RF-010 | Novillito nacido el 08/12/2025; consultar su categoría el 08/12/2027 y el 09/12/2027 | El 08/12/2027 (24 meses) sigue novillito; el 09/12/2027 es novillo y el cambio queda en el historial como automático (RN-036) |
| CP-010c | RF-010 | Torito nacido el 08/12/2025; consultar su categoría el 09/12/2027. Aparte, dar de alta un torito con edad aproximada de 8 meses y un toro por los dientes | El 09/12/2027 es toro (cambio automático). El torito de 8 meses da error y ofrece Ternero; el torito solo ofrece diente de leche y el toro, de 2 dientes en adelante (RN-036) |
| CP-010d | RF-010 | Ternera y ternero macho sin castrar nacidos el 08/12/2025; consultar su categoría el 08/12/2026 y el 09/12/2026. Aparte, otro ternero macho de la misma fecha castrado en una yerra el 01/06/2026 | El 08/12/2026 (12 meses) siguen terneros; el 09/12/2026 la hembra es vaquillona y el macho, torito, con el cambio automático en el historial; el castrado (ternero capado desde la yerra) pasa a novillito (RN-006, RN-036) |
| CP-011 | RF-011 | *Excluido de la v1.0* (potreros fuera del alcance) | — |
| CP-012 | RF-012 | Cargar dos pesadas con 30 días de diferencia (200 y 230 kg) | La ficha muestra una ganancia diaria de 1,0 kg/día |
| CP-013 | RF-013 | Dar de alta un animal con madre: (a) "B081"; (b) el chip 032000000000094; (c) "B999", que no existe; (d) el chip 032000000000999, que no existe; (e) el novillito AB123 C022; (f) una vaca dada de baja; y padre toro | (a) y (b) reconocen a AB123 B081 y AB123 B094 y dejan guardar; (c) y (d) avisan que no hay ningún animal con esa caravana o chip y no dejan guardar; (e) rechaza un macho como madre; (f) la acepta y muestra que está dada de baja; acepta el toro como padre. Lo mismo al corregir la madre (RN-025) |
| CP-014 | RF-014 | Importar una planilla con 100 filas, 3 con caravana repetida y 2 con fecha inválida | Vista previa con 95 válidas y 5 errores identificados por fila; importa solo las 95 |
| CP-014b | RF-014 | Importar una planilla con: edades por fecha, por años (5), por años y meses (4a 6m) y por dientes (boca llena); una fila con nacio_por = inseminacion y otra vacía; una fila solo con chip; una con caravana "B081" de un animal del campo; y estos errores: una vaquillona de 6 años, un novillito con "boca llena", un ternero sin sexo, una vaca con sexo M y una fila sin pelaje | Se importan las edades de cada forma (aproximadas y por dientes, como estimadas), la inseminación, la fila vacía como servicio natural, la fila solo con chip y B081 como AB123 B081; cada error queda en su fila con el motivo y esas filas no se importan (RF-005, RN-035, RN-036) |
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
| CP-016i | RF-016, RF-017 | En la jornada de carbunclo del 08/10/2026, sumar AB123 B117 (anulada por "No pasó por la manga") con fecha 15/10/2026 y la serie 4410; intentar sumar AB123 B081, que ya está, y con fecha 07/10/2026; resolver el aviso de piojo de AB123 B081 con "Ya la desparasité" el 25/08/2026 | B117 figura en la jornada con fecha 15/10 y cuenta para el plan; B081 y la fecha anterior a la jornada se rechazan; la desparasitación de B081 queda dentro de la jornada del 20/08 y el aviso se cierra (RN-027) |
| CP-018 | RF-018 | Crear el plan del año y copiarlo al siguiente | El plan copiado tiene los mismos ítems con el año nuevo |
| CP-018b | RF-018, RF-019 | Plan con brucelosis (terneras de 3 a 8 meses, diciembre – enero) y Rotatec 2.ª dosis | La alerta de brucelosis incluye solo terneras en ese rango de edad; la de 2.ª dosis, solo las vacas con 1.ª dosis (RN-015) |
| CP-019 | RF-019 | Cuatro vacunas del plan cuya ventana cierra en 50, 25 y 5 días, y otra que cerró ayer sin aplicarse (avisos 60, 30 y 7) | Un solo aviso por vacuna, con el nivel "vence en 2 meses", "vence en 1 mes", "última semana" y "vencido"; el botón abre la jornada con los animales cargados |
| CP-020 | RF-020 | Consultar el historial de un animal y el detalle de una jornada; buscar los animales vacunados con la serie 4410 | Datos completos; el listado por serie muestra los 50 animales vacunados con esa serie |
| CP-021 | RF-021 | Registrar celo en un macho | Rechazado (RN-003) |
| CP-022 | RF-022 | Servicio del 27/8 al 11/1 con los 4 toros; luego un servicio individual con el toro "Don Pancho" el 28/8 | El servicio queda registrado con sus toros, sin toro por vaca (RN-004); la vaca del servicio individual tiene fecha probable de parto 7/6 y padre conocido |
| CP-023 | RF-023 | Jornada de tacto con 97 vacas y vaquillonas activas: cargar como vacías B133, A140, el chip de B094, C022 y B999; como que no pasó, C015 | Cada fila muestra el animal; C022 avisa que es un novillito y B999 que no está dada de alta. La cuenta da 97 − 1 no pasó − 3 vacías = 93 preñadas, con el período de parición esperado del servicio (RN-008); C015 queda registrada como no tactada. Si C015 se carga también como vacía, avisa que ya está cargada |
| CP-022b | RF-022 | Temporada 2027 (sin servicio): registrar el servicio del 1/9 al 31/10 con A007 y A011 y la observación "Desde el 1/10, A102 y A115"; después, uno sin toros, uno que sale antes de entrar y uno en la temporada 2026, que ya tiene servicio | Pasa de los datos a confirmar, sin paso de animales; el servicio queda con sus toros, la observación y parición esperada del 10/6 al 9/8/2028. El servicio sin toros pide elegir al menos uno, el que sale antes de entrar avisa y el de 2026 avisa que la temporada ya tiene su servicio; ninguno de los tres se puede confirmar (RN-004) |
| CP-023b | RF-023 | Tacto de la temporada 2025, con su servicio del 27/8/2025 al 11/1/2026: cargar las vacías | El tacto toma el servicio de la temporada sin elegirlo; las preñadas tienen parición del 6/6 al 21/10/2026 (RN-008). El resumen muestra el servicio |
| CP-024 | RF-024 | Con 10 animales sin identificar, registrar la parición de una vaquillona con una cría viva hembra colorada | El parto queda en la ficha de la madre con sexo y pelaje de la cría; no se crea ningún animal; los sin identificar suben a 11; se sugiere pasar la madre a Vaca (RN-005, RN-034) |
| CP-025 | RF-025 | En Registrar parto de una vaca preñada, elegir "Abortó" con fecha; después llega el fin de su gestación | Se ocultan los datos del parto y de las crías; la vaca pasa a "vacía", el aborto cuenta en los índices y no pasa a parida (estimada) (RN-039) |
| CP-026b | RF-015 | Venta de terneros: con terneros activos con chip 032000000001010 a 034 (machos, sin el 021) y 035 a 060 (hembras), cargar una venta con los rangos machos 032000000001010 a 019 y hembras 032000000001035 a 044 y 4.600 kg a $ 3.800 por kilo con el dólar a $ 1.450; después cambiar el rango de machos hasta el 025 y empezar el de hembras en el 034 | Los disponibles muestran, entre los lotes, machos …1010 a …1034 (24, sin el …1021) y hembras …1035 a …1060 (26); al elegir un lote se agrega como rango y sale de la lista, y al quitar el rango vuelve; con los rangos quedan 10 + 10 = 20, cada ternero con peso promedio de 230 kg y baja por venta; el precio por kilo es USD 2,62 y el total, $ 17.480.000 = USD 12.055,17 (si se borra el dólar, solo $ 17.480.000); y los disponibles pasan a machos …1020 a …1034 y hembras …1045 a …1060; el chip …1021 se informa como no dado de alta y el …1034 como de un ternero; al guardar se abre el registro con los rangos vendidos (RN-014, RN-018, RN-020, RN-038) |
| CP-026c | RF-015 | Venta general con las vacas B133, B102, A140 y A151 y 1.640 kg a $ 2.600 por kilo con el dólar a $ 1.450; agregar la B047 (murió) y la B990 (no existe); guardar | Cada vaca muestra categoría, edad y último tacto; la B047 se informa como dada de baja y la B990 como no dada de alta, y no se venden; quedan 4 vacas con peso promedio de 410 kg y baja por venta; el precio por kilo es USD 1,79 y el total, $ 4.264.000 = USD 2.940,69; al guardar se abre el registro de la venta con las 4 vacas y el enlace a su ficha (RN-018, RN-020) |
| CP-026d | RF-015 | Con 30 machos activos del chip 032000000001010 al 039, cargar una venta del …1010 al …1019; en otra venta, ver los disponibles; anular la primera. Aparte, con los …1015 a …1024 vendidos, ver los disponibles y cargar un rango del …1010 al …1019 | Después de la primera venta los disponibles son …1020 a …1039 (20); al anularla vuelven a …1010 a …1039 (30). Con los del medio vendidos, quedan dos tramos, …1010 a …1014 (5) y …1025 a …1039 (15), sin poner los vendidos en saltear; el rango …1010 a …1019 marca del …1015 al …1019 como ya dados de baja (RN-038) |
| CP-027 | RF-027 | Temporada de parición próxima; vaca preñada sin parto antes del fin de su gestación; partos estimados sin crías | Aparecen en las alertas reproductivas: la vaca que falta parir (con la fecha en que pasa a estimada) y los partos estimados con el aviso de cargar el conteo de cabezas |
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
| CP-041 | RF-041 | Venta de 50 terneros, 11.300 kg, $ 4.000/kg, dólar a $ 1.450, 4 % de comisión | Promedio 226 kg, precio por kilo USD 2,76, bruto $ 45.200.000 = USD 31.172,41, neto $ 43.392.000 = USD 29.925,52 (RN-020) |
| CP-042 | RF-042 | Reingresar un animal dado de baja por traslado (a) escribiendo su caravana en Nuevo animal y (b) buscándolo en Animales con el estado "Dados de baja" y registrando el reingreso desde su ficha; intentar con uno vendido | El trasladado vuelve a estar activo con su historia y el reingreso registrado; el vendido se rechaza (RN-019) |
| CP-043 | RF-043 | Compra de 2 vacas a $ 1.812.500 por cabeza con caravanas de otro establecimiento | Se crean 2 vacas con origen "Comprado" y sus caravanas; la compra figura con total $ 3.625.000 |
| CP-044 | RF-044 | Cargar una vaca enferma con tratamiento y pedir aviso a los 3 días; marcarlo como hecho | El aviso aparece en Pendientes el tercer día y desaparece al marcarlo (RN-024) |
| CP-041b | RF-041 | La venta anterior en 2 cuotas (30 y 60 días); cobrar solo la primera | La venta sigue pendiente y la 2.ª cuota aparece en Pendientes al vencer (RN-026) |
| CP-024b | RF-024 | Parto de mellizos (1 macho vivo, 1 hembra muerta) | No se crea ningún animal; los sin identificar suben 1; cuentan 2 nacidos, 1 muerto y 1 parto (RN-005, RN-016) |
| CP-024c | RF-024 | Parto de B081 con una cría viva, marcando que murió la vaca | B081 queda dada de baja por muerte con causa parto; la cría suma 1 a los sin identificar; el reporte de pariciones muestra 1 vaca muerta en el parto (RN-016) |
| CP-024d | RF-024 | En Nueva jornada → Parto escribir C022 (novillito), B133 (vacía en el último tacto), B999 y después B081; abrir la ficha de B081 y la de un ternero macho | C022, B133 y B999 avisan y no dejan seguir; con B081 se pasa a Registrar parto de B081. En la ficha de B081 (preñada), Registrar evento tiene la opción Parto y en la del ternero no (RN-003) |
| CP-024e | RF-024 | Con 15 sin identificar, parto de trillizos: 2 vivos y 1 muerto | Se cargan las 3 crías con su sexo y pelaje; los sin identificar suben a 17; cuentan 3 nacidos y 1 muerto en la mortalidad (RN-005, RN-016) |
| CP-015b | RF-015 | Yerra con 40 terneros castrados en total y 20 vaquillonas; en el paso 2, el ternero macho AB123 C061 por su caravana de número y C062 por su chip de 15 números; intentar incluir la vaquillona AB123 C015; anular después la castración de C062 | La jornada queda con la fecha, "38 sin caravana", las 20 vaquillonas y las 2 caravanas (40 en total); el número de sin identificar no cambia (RN-034); C061 y C062 pasan a ternero capado con el cambio en su ficha ligado a la jornada (RN-006); con la vaquillona avisa y no deja guardar; al anular C062 vuelve a ternero; al corregir la yerra, agregar C063 lo pasa a ternero capado y sacar C061 lo vuelve a ternero, y los sin caravana se recalculan con el total |
| CP-029b | RF-029 | Temporada con 46 nacidos (19 colorados, 27 negros) y 3 vacas sin parir | El conteo muestra los nacidos por pelaje y sexo, las vacas paridas y "faltan parir 3" |
| CP-029c | RF-029 | Temporada con 97 tactadas y 90 preñadas: 66 partos cargados, 20 estimados, 2 abortos y 2 que faltan parir | % de parición 89 % (86 / 97, con 20 estimadas) y % de abortos 2,2 % (2 / 90). Los abortos no cuentan como paridas ni en la mortalidad de terneros |
| CP-013b | RF-013 | Corregir la madre de un animal que la tenía cargada ("era otra vaca") | La madre cambia, queda en la auditoría con motivo y los índices se recalculan (RN-025) |
| CP-043b | RF-043 | Compra de 4 vacas con 4 terneros al pie, pagada con cheque | Se crean 4 vacas con su caravana; los sin identificar suben 4; la compra guarda la forma de pago (RN-034) |
| CP-043c | RF-043 | Compra de 3 animales: una vaca con 4 años aproximados, otra por los dientes con boca llena y una vaquillona con 6 años | La vaquillona queda en rojo con "Cambiar a Vaca" y no deja confirmar; al cambiarla, se crean los 3 con edad estimada (RN-035, RN-036) |
| CP-052 | RF-052 | Con 174 animales con caravana y 15 sin identificar, como administrador cargar un conteo de 191 cabezas; cargar otro de 170; intentarlo como Peón; ver el historial | Con 191 quedan 17 sin identificar y el historial muestra "Conteo" +2 (se esperaban 189), en la auditoría; con 170 no deja guardar y avisa que revise las bajas; el Peón no ve la opción; el historial muestra partos, altas, compras, muertes y conteos con fecha, cambio y usuario (RN-034) |
| CP-052b | RF-052 | Conteo del 10/12 de 191 cabezas con 174 con caravana (17 sin identificar). El 12/12 cargar: un parto del 05/12 con una cría viva, un parto del 11/12 con una cría viva y el alta de un ternero del campo con fecha 09/12; anular después el parto del 05/12 | El parto del 05/12 queda en el historial con cambio 0 ("ya incluido en el conteo del 10/12") y su anulación tampoco cambia el número; el del 11/12 suma 1; con el alta del 09/12 hay 175 con caravana a la fecha del conteo y los sin identificar de ese conteo pasan a 16, así que el total del 10/12 sigue en 191; quedan 17 sin identificar (RN-034) |
| CP-052c | RF-052 | Con 174 animales con caravana y 15 sin identificar (189 esperadas), cargar un conteo de 185 cabezas: elegir "Volver a contar"; repetir y confirmar "Sí, las conté bien" sin observación; escribir "Murieron 2 terneros sin cargar, faltan 2 vacas" | Avisa que faltan 4 de las 189 esperadas y pregunta si las contó bien; "Volver a contar" vuelve al conteo sin guardar; sin observación no deja guardar; con la observación guarda 11 sin identificar y el historial muestra "Conteo" −4 con la observación, en la auditoría (RN-034) |
| CP-054 | RF-054 | Con 15 sin identificar y el último chip de ternero 032000000001009, carga rápida con machos Aberdeen Angus 032000000001010 a 020 y machos Hereford 032000000001022 a 034 (sin el 021), hembras Aberdeen Angus 032000000001035 a 060 y un ternero suelto Cruza con el chip 032000000001090 | El desde sugerido es el …1010 y, en cada rango, el chip que sigue al hasta del anterior; el hasta se completa (032000000001034); se cargan 25 terneros y 26 terneras (51: 37 Aberdeen Angus, 13 Hereford y 1 Cruza), solo con chip, como Ternero o Ternera del campo con la raza de su rango; avisa que no quedan sin identificar y quedan en 0 (RN-034, RN-038) |
| CP-054b | RF-054 | En la carga rápida: un rango desde el chip 032000000001005 (ya cargado); un desde de 14 números; un ternero suelto con un chip que ya está en un rango; un ternero suelto sin el chip; un hasta menor que el desde; un hasta que no empieza igual que el desde | Cada caso se marca con su error y no deja guardar hasta corregirlo (RN-038) |
| CP-055 | RF-055 | Servicio del 27/8 al 31/10/2025; 50 preñadas en su tacto, 30 con el parto cargado y 20 sin cargar; 15 sin identificar. Llega el 10/8/2026. Después, cargar el parto de mellizos vivos de una de las estimadas | Las 20 pasan a parida (estimada) y los sin identificar siguen en 15; Reproducción muestra 30 cargadas y 20 estimadas y avisa que se cargue el conteo de cabezas. Al cargar el parto, esa vaca deja de ser estimada (19 estimadas) y los sin identificar suben a 17 (RN-039) |
| CP-041c | RF-041 | Desparasitar la vaca AB123 B140 con un producto de 35 días de retiro el 30/01/2027 y cargarla en la venta del 21/02/2027 | La venta avisa que la B140 está en retiro hasta el 06/03/2027 (13 días) y deja confirmarla; la vaca queda dada de baja por venta (RN-009) |
| CP-045 | RF-045 | Apartar 7 vacas vacías para vender y cargar la venta desde la lista | Las 7 figuran como apartadas y la jornada de venta las trae elegidas |
| CP-046 | RF-046 | Stock de 20 rollos; dar 1 rollo al rodeo durante 11 días | El stock queda en 9 rollos y cada entrega queda registrada |
| CP-047 | RF-047 | Faltante "vaca, colorada, la que estaba renga" en un rodeo con 3 vacas coloradas: abrir Resolver, corregir la observación e identificar una de ellas; repetir buscando una vaca negra | Se ve lo anotado; las 3 coloradas aparecen primero y se puede elegir otra caravana; la observación corregida queda guardada; al identificar, el aviso sigue con la caravana hasta marcarla como vacunada; todo queda en la auditoría (RN-027) |
| CP-048 | RF-048 | Rodeo con una vacuna obligatoria pendiente, un recordatorio, un cobro y un faltante; filtrar por Cobros; cargar la vacuna que faltaba | Los pendientes aparecen agrupados por urgencia con su cantidad; el filtro deja solo el cobro; la vacuna cargada desaparece de la lista y baja el contador del menú |
| CP-049 | RF-049 | Como Administrador, anular un registro de una jornada sin motivo y con motivo; anular toda la jornada | Sin motivo se rechaza; con motivo el registro queda tachado en el historial y deja de contar en reportes; la jornada muestra cuántos animales afecta antes de confirmar; todo queda en la auditoría (RN-011) |
| CP-049b | RF-049 | Con 15 sin identificar, dar de alta AB123 B029 (del campo, por error de tipeo, era B092) y anular su alta desde Dar de baja con el motivo "Se cargó por error"; anular el alta de AB123 B081, que tiene 14 eventos (uno en una jornada de vacunación de 96 vacas); como Peón, buscar la opción | B029 queda anulado: no cuenta en el stock ni aparece en las búsquedas, la caravana AB123 B029 se puede volver a cargar y los sin identificar vuelven a 15 y no aparece en los reportes de bajas; con B081 se anulan también sus 14 eventos con el mismo motivo y la jornada de vacunación queda con 95 vigentes; el Peón no ve la opción (RN-037) |
| CP-049c | RF-049 | Deshacer la baja por venta de AB123 C033 (25/04/2026, cargada en una jornada de venta); intentar deshacer una baja cuya caravana ya tiene otro animal activo | C033 vuelve a activo, con la baja anulada en su historial y su registro anulado en la jornada de venta; la segunda se rechaza (RN-037) |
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
| CP-018f | RF-016, RF-018 | Carbunclo ya aplicado a las vacas en octubre; aplicarles otra en enero marcando "Es una vacuna extra (no cuenta para el plan)", y otra en febrero sin marcarla | Las dos quedan en el historial; ninguna cambia la campaña 2026 ni cumple la de 2027 (RN-031) |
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
| 0.42 | 2026-12-08 | Francisco Garcia Martinez | CP-018f: nuevo texto de la casilla de vacuna extra |
| 0.43 | 2026-12-08 | Francisco Garcia Martinez | Nuevo CP-005g: el sexo se pide solo en los terneros y no hay "castrado" |
| 0.44 | 2026-12-08 | Francisco Garcia Martinez | CP-005g: categoría Ternero única, el sexo distingue |
| 0.45 | 2026-12-08 | Francisco Garcia Martinez | Nuevo CP-005h: edad por fecha, aproximada o dientes (RN-035) |
| 0.46 | 2026-12-08 | Francisco Garcia Martinez | CP-005h con la edad más alta del estado; nuevo CP-005i: la edad y la boca avanzan solas |
| 0.47 | 2026-12-08 | Francisco Garcia Martinez | CP-005c: nacimiento por monta o por inseminación |
| 0.48 | 2026-12-08 | Francisco Garcia Martinez | Nuevos CP-005j (edad coherente con la categoría) y CP-010b (novillito pasa solo a novillo) |
| 0.49 | 2026-12-09 | Francisco Garcia Martinez | CP-005c: toro y establecimiento de la inseminación opcionales; CP-005j: diente de leche de ternero; nuevo CP-006c: cambiar la caravana (error de carga o recaravaneo) |
| 0.50 | 2026-12-09 | Francisco Garcia Martinez | Nuevo CP-010c: torito y toro (RN-036) |
| 0.51 | 2026-12-09 | Francisco Garcia Martinez | CP-010c: torito solo con diente de leche y toro desde los 2 dientes |
| 0.52 | 2026-12-09 | Francisco Garcia Martinez | Nuevo CP-010d: ternero → vaquillona o torito automático a los 12 meses |
| 0.53 | 2026-12-09 | Francisco Garcia Martinez | Nuevos CP-006d (editar animal), CP-014b (importar con edad y RN-036) y CP-043c (compra con edad y RN-036) |
| 0.54 | 2026-12-09 | Francisco Garcia Martinez | CP-006b: el chip se corrige, no se reemplaza |
| 0.55 | 2026-12-09 | Francisco Garcia Martinez | Nuevos CP-049b (anular el alta) y CP-049c (deshacer una baja) |
| 0.56 | 2026-12-09 | Francisco Garcia Martinez | Nuevo CP-005k (obligatorios del alta); CP-005c: "servicio natural" |
| 0.57 | 2026-12-09 | Francisco Garcia Martinez | CP-014b: obligatorios, formatos de edad, caravana completada y errores por categoría en la importación |
| 0.58 | 2026-12-09 | Francisco Garcia Martinez | CP-006b, CP-006c y CP-006d: las modificaciones se hacen en Editar, la ficha es solo de lectura |
| 0.59 | 2026-12-10 | Francisco Garcia Martinez | CP-049b: anular el alta desde Dar de baja (motivo "Se cargó por error") |
| 0.60 | 2026-12-10 | Francisco Garcia Martinez | CP-049b: anular el alta con eventos los anula junto con el alta |
| 0.61 | 2026-12-10 | Francisco Garcia Martinez | Nuevo CP-016i: sumar a una jornada ya cargada un animal que faltó |
| 0.62 | 2026-12-10 | Francisco Garcia Martinez | CP-008: búsqueda por el final del chip |
| 0.63 | 2026-12-10 | Francisco Garcia Martinez | CP-052: conteo del total de cabezas |
| 0.64 | 2026-12-11 | Francisco Garcia Martinez | Nuevos CP-052b (eventos con fecha anterior al último conteo) y CP-052c (conteo menor que lo esperado) |
| 0.65 | 2026-12-11 | Francisco Garcia Martinez | CP-008: filtros por pelaje y raza |
| 0.66 | 2026-12-11 | Francisco Garcia Martinez | CP-026 y CP-026b: el destete es una cantidad de terneros |
| 0.67 | 2026-12-11 | Francisco Garcia Martinez | CP-015b: castración con terneros con caravana |
| 0.68 | 2026-12-11 | Francisco Garcia Martinez | CP-015b: la castración se carga con el total y después las caravanas |
| 0.69 | 2026-12-11 | Francisco Garcia Martinez | CP-015b: un ternero se carga por su chip |
| 0.70 | 2026-12-12 | Francisco Garcia Martinez | CP-008: columna de observaciones |
| 0.71 | 2026-12-12 | Francisco Garcia Martinez | CP-007b: "Perdió la caravana" como marca del animal; CP-049c sin ese caso |
| 0.72 | 2026-12-12 | Francisco Garcia Martinez | CP-008: búsqueda por señas |
| 0.73 | 2026-12-12 | Francisco Garcia Martinez | CP-008: búsqueda en todas las páginas, combinada con filtros |
| 0.74 | 2026-12-12 | Francisco Garcia Martinez | CP-015b: la jornada de castración es la yerra, con vaquillonas |
| 0.75 | 2026-12-12 | Francisco Garcia Martinez | CP-015b: corregir la yerra agregando y sacando terneros con caravana |
| 0.76 | 2026-12-12 | Francisco Garcia Martinez | CP-005j, CP-010d y CP-015b: la yerra pasa a ternero capado y este a novillito a los 12 meses |
| 0.77 | 2026-12-12 | Francisco Garcia Martinez | CP-013: la madre por caravana o chip, inexistente o macho rechazados |
| 0.78 | 2026-12-12 | Francisco Garcia Martinez | CP-042: reingreso desde el alta y desde la ficha |
| 0.79 | 2026-12-12 | Francisco Garcia Martinez | CP-023: tacto con caravanas agregadas de a una |
| 0.80 | 2026-12-12 | Francisco Garcia Martinez | Se quita CP-026 (destete); CP-026b y CP-027 sin el destete |
| 0.81 | 2026-12-14 | Francisco Garcia Martinez | Nuevos CP-054 y CP-054b (carga rápida de terneros); CP-026b: venta de terneros por rango |
| 0.82 | 2026-12-14 | Francisco Garcia Martinez | CP-026b: venta de terneros con su registro; nuevo CP-026c (venta general) |
| 0.83 | 2026-12-14 | Francisco Garcia Martinez | CP-054, CP-054b y CP-026b: carga rápida y venta de terneros por rango de chips |
| 0.84 | 2026-12-14 | Francisco Garcia Martinez | CP-026b, CP-026c y CP-041: precio por kilo en pesos y dólar del día, con los totales en pesos y en dólares; sin desbaste |
| 0.85 | 2026-12-14 | Francisco Garcia Martinez | CP-054: raza por rango en la carga rápida |
| 0.86 | 2026-12-14 | Francisco Garcia Martinez | CP-026b: sin el dólar del día, la venta queda solo en pesos |
| 0.87 | 2026-12-14 | Francisco Garcia Martinez | Nuevo CP-026d: disponibles de la venta de terneros por tandas, cortados en los chips ya vendidos |
| 0.88 | 2026-12-14 | Francisco Garcia Martinez | CP-026b: el lote elegido sale de la lista de disponibles y vuelve al quitar el rango |
| 0.89 | 2026-12-15 | Francisco Garcia Martinez | CP-022b (un solo servicio por año, con toros y observación, sin vacas) y CP-023b (el tacto se asocia al servicio de la temporada); CP-022 sin hembras en el servicio; CP-023: el tacto carga solo las vacías y las que no pasaron; CP-024c (vaca muerta en el parto), CP-055 (parición estimada) y CP-027 con las estimadas; CP-024d (cómo se llega al parto); CP-024e (trillizos); CP-025: aborto desde la pantalla del parto; CP-029c (% de abortos); las temporadas se nombran por el año en que empiezan (2025, no 2025-2026) |
