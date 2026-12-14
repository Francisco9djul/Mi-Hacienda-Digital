# 06 — Cronograma del Proyecto

> Equivalente a la plantilla 066 de la cátedra. Basado en las 7 etapas de la propuesta de PS, replanificado el 2026-12-11 con los plazos reales: beta el 22/12/2026 y v1.0 del MVP en local el 01/02/2027.

## 1. Supuestos de planificación

| Supuesto | Valor |
|---|---|
| Dedicación | **2 a 4 horas por día** (se planifica con 3 hs promedio), con **reserva de 6 a 8 hs por día** si hace falta recuperar atraso. Hasta el 11/12/2026 fueron 10 hs por semana |
| Alcance | **Solo el MVP**: los flujos marcados `MVP` en la [validación de mockups](relevamiento/validacion-mockups.md) y los [mockups del MVP](07-modelado/mockups-mvp/index.html). Lo adicional queda para después de la v1.0 |
| Beta funcional | **22/12/2026**, con el módulo Animales |
| v1.0 | **01/02/2027**, funcionando **en local** (PC del alumno o del productor). El despliegue en Render y Neon no es parte de este plazo |
| Receso | Navidad (24 y 25/12) y Año Nuevo (31/12 y 01/01) |
| Stack | Ya elegido: React + Vite + TypeScript, NestJS y PostgreSQL ([plan del proyecto](02-plan-del-proyecto.md)) |
| Dependencias | Las etapas son secuenciales. Cada módulo se apoya en el anterior (sanidad y reproducción necesitan animales y jornadas; los reportes necesitan todos los datos). |

> Las horas disponibles van de 96 (a 2 hs por día) a 192 (a 4 hs por día) entre el 12/12/2026 y el 01/02/2027. Las de la tabla siguiente están calculadas a 3 hs por día. Si hay atraso, primero se sube la dedicación a 6 a 8 hs por día; si no alcanza, se recorta lo que no es Must (ver [R-03 y R-13](09-riesgos.md)).

## 2. Etapas

| Etapa | Descripción | Horas | Inicio | Fin | Estado |
|---|---|---|---|---|---|
| 1 | Relevamiento y análisis de requerimientos con el productor | 30 | 19/10/2026 | 08/11/2026 | Hecha. Las preguntas 63 a 65 se validan en la demo de la beta |
| 2 | Diseño: base de datos, mockups del MVP y proyecto base en local | 41 | 09/11/2026 | 13/12/2026 | En curso. Los mockups se congelan: los ajustes que falten se hacen en el código |
| 3 | Desarrollo de usuarios, configuración y animales (**beta**) | 27 | 14/12/2026 | 22/12/2026 | Pendiente |
| 4 | Desarrollo de jornadas y sanidad | 48 | 26/12/2026 | 12/01/2027 | Pendiente |
| 5 | Desarrollo de reproducción y pariciones | 30 | 13/01/2027 | 22/01/2027 | Pendiente |
| 6 | Desarrollo del tablero y los reportes | 18 | 23/01/2027 | 28/01/2027 | Pendiente |
| 7 | Pruebas, ajustes y documentación final | 12 | 29/01/2027 | 01/02/2027 | Pendiente |
| | **TOTAL** | **206** | | | |

## 3. Diagrama de Gantt

```mermaid
gantt
    title Mi Hacienda Digital — Cronograma del MVP (3 hs por día)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section 1. Relevamiento
    Entrevistas, requisitos e HU       :done, e1, 2026-10-19, 2026-11-08
    H1 Requisitos                      :milestone, h1, 2026-11-08, 0d

    section 2. Diseño
    DER, clases y mockups              :done, e21, 2026-11-09, 2026-12-11
    Proyecto base en local             :active, e22, 2026-12-12, 2d
    H2 Diseño cerrado                  :milestone, h2, 2026-12-13, 0d

    section 3. Animales (beta)
    Login, usuarios y configuración    :e31, 2026-12-14, 2d
    ABM, listado, ficha e importación  :e32, after e31, 5d
    Sin identificar, conteo y demo     :e33, after e32, 2d
    H3 Beta                            :milestone, h3, 2026-12-22, 0d

    section Receso
    Navidad                            :crit, r1, 2026-12-24, 2d
    Año Nuevo                          :crit, r2, 2026-12-31, 2d

    section 4. Jornadas y Sanidad
    Jornadas (vacunar, desparasitar, castrar, venta) :e41, 2026-12-26, 5d
    Enfermos, plan sanitario y productos             :e42, 2027-01-02, 7d
    Alertas sanitarias y retiro                      :e43, after e42, 4d
    H4 Sanidad                         :milestone, h4, 2027-01-12, 0d

    section 5. Reproducción
    Servicio, tacto, parto y aborto    :e51, 2027-01-13, 7d
    Alertas reproductivas              :e52, after e51, 3d
    H5 Reproducción                    :milestone, h5, 2027-01-22, 0d

    section 6. Reportes
    Tablero, stock, índices y bajas    :e61, 2027-01-23, 6d
    H6 Reportes                        :milestone, h6, 2027-01-28, 0d

    section 7. Cierre
    Pruebas, ajustes y documentación   :e71, 2027-01-29, 4d
    H7 v1.0 en local                   :milestone, h7, 2027-02-01, 0d
```

## 4. Hitos

En cada hito se prueba solo la parte MVP de los requisitos. El detalle de lo que queda afuera está en la [validación de mockups](relevamiento/validacion-mockups.md).

| Hito | Descripción | Fecha | Criterio de cumplimiento |
|---|---|---|---|
| **H1** | Requisitos | 08/11/2026 | Requisitos y HU escritos y revisados con el productor. Los supuestos ⚠️ que quedan se validan en la demo de la beta. |
| **H2** | Diseño cerrado | 13/12/2026 | DER y clases cerrados, mockups del MVP congelados y proyecto base (React + NestJS + PostgreSQL) corriendo en local. |
| **H3** | **Beta** | 22/12/2026 | RF-001, RF-003, RF-004, RF-005 a RF-010, RF-013, RF-014, RF-035, RF-036, RF-042, RF-050 y RF-052 funcionando en local. Demo al productor con el rodeo cargado, que sirve también para validar los mockups. |
| **H4** | Jornadas y Sanidad | 12/01/2027 | RF-015 a RF-020, RF-038, RF-049 y RF-051 probados. |
| **H5** | Reproducción | 22/01/2027 | RF-022 a RF-027 probados (RF-022 sin el servicio individual). El celo (RF-021) queda fuera del MVP. |
| **H6** | Reportes | 28/01/2027 | RF-028 a RF-032 y RF-034 probados. Los índices coinciden con un cálculo manual de control. |
| **H7** | v1.0 en local | 01/02/2027 | Plan de pruebas del MVP ejecutado, RF-037 (respaldo) probado y documentación final entregada. |

## 5. Iteraciones

| Iteración | Fechas | Contenido principal | Demo |
|---|---|---|---|
| — | 19/10 – 13/12/2026 | Relevamiento y diseño (etapas 1 y 2) | Mockups |
| I1 | 14 – 22/12/2026 | Login, usuarios, configuración, animales, sin identificar e importación | **Beta**: el rodeo cargado |
| I2 | 26/12/2026 – 12/01/2027 | Jornadas, enfermos, plan sanitario, productos y alertas sanitarias | Una vacunación real |
| I3 | 13 – 22/01/2027 | Servicio, tacto, parto, aborto y alertas reproductivas | Una parición real |
| I4 | 23/01 – 01/02/2027 | Tablero, reportes, pruebas y ajustes | Entrega de la v1.0 |

## 6. Seguimiento

- Las horas reales se registran semanalmente por paquete de la [EDT](05-edt.md).
- Si el desvío acumulado supera el 15%, se replanifica según la [gestión de cambios](02-plan-del-proyecto.md#4-gestión-de-cambios).
- Los informes de avance usan la técnica del valor ganado, como pide la cátedra (VP = valor planificado, VG = valor ganado, CR = costo real, en horas).

## Historial de versiones

| Versión | Fecha | Autor | Cambios |
|---|---|---|---|
| 0.1 | 2026-10-10 | Francisco Garcia Martinez | Versión inicial |
| 0.2 | 2026-10-10 | Francisco Garcia Martinez | Sin movimientos entre potreros (excluidos de la v1.0) |
| 0.3 | 2026-11-03 | Francisco Garcia Martinez | Nombre del proyecto: Mi Hacienda Digital (antes Mi Yerra Digital) |
| 0.4 | 2026-12-11 | Francisco Garcia Martinez | Replanificación: solo el MVP, 2 a 4 hs por día, beta el 22/12/2026 y v1.0 en local el 01/02/2027 (sin despliegue), receso de Navidad y Año Nuevo, reserva de 6 a 8 hs por día; hitos con los requisitos actuales |
| 0.5 | 2026-12-11 | Francisco Garcia Martinez | H5: sin el celo (RF-021) ni el servicio individual, que quedan fuera del MVP |
| 0.6 | 2026-12-12 | Francisco Garcia Martinez | Etapa 5 e I3 sin el destete |
