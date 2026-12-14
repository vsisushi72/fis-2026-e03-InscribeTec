# InscribeTec

**Asignatura:** Fundamentos de Ingeniería de Software (SCC-1007)  
**Estado:** Propuesta de software documentada (análisis y diseño); aplicación no implementada.  
**Última actualización:** 14 de diciembre de 2026.

## 1. Contexto del proyecto

- **Problema:** Los estudiantes del Instituto Tecnológico Superior de San Pedro de las Colonias enfrentan un proceso de reinscripción semestral lento y fragmentado para validar su estatus de pago y armar su horario, lo que genera retrasos administrativos, filas y posibles traslapes de materias.
- **Objetivo:** Documentar y modelar una propuesta de sistema digital (InscribeTec) que permita a los estudiantes validar su acceso mediante número de control y CURP, verificar su registro de pago, seleccionar asignaturas sin cruces de horario y confirmar su carga académica en línea.
- **Alcance:** Incluye el levantamiento de procesos (AS-IS / TO-BE), la especificación de requisitos funcionales y no funcionales, el prototipado de interfaz, los modelos de análisis y diseño UML (casos de uso, dominio, clases y secuencia) y el diseño de pruebas y criterios de calidad. Queda fuera la programación, el despliegue y la implementación en producción.
- **Logros del proyecto (puntos fuertes):** Se consolidó la trazabilidad desde el prototipo de pantallas de reinscripción ([`docs/U3/prototipos`](docs/U3/prototipos)) hasta los modelos UML de clases y secuencia ([`docs/U4/modelos`](docs/U4/modelos)), además del diseño de pruebas y el cierre de calidad en el [informe U5](docs/U5/U5-E01_InscribeTec_CalidadYCierre.pdf).

## 2. Integrantes y roles por unidad

| Nombre y apellido | U1 | U2 | U3 | U4 | U5 |
|---|---|---|---|---|---|
| Luis Fernando Villalobos Hernández | Coordinación | Calidad y Documentación | Desarrollo | Análisis | Desarrollo |
| Drusila Betsabe Flores Chávez | Calidad y Documentación | Desarrollo | Análisis | Coordinación y Documentación | QA |
| Britany Gisell Olivares Méndez | Análisis | Coordinación | Calidad y Documentación | Desarrollo | Análisis |
| Isaí Esparza Zavala | No pertenecía al equipo (proyecto RocketLauncher: Desarrollador) | No pertenecía al equipo (proyecto RocketLauncher: Calidad y Documentación) | No pertenecía al equipo (proyecto RocketLauncher: Coordinación) | QA | Coordinación y Documentación |
| Juan Antonio Monsivais Fuantos | Desarrollo | Análisis | Coordinación | Baja del equipo | Baja del equipo |

**Cambios de integrantes o proyecto:** Juan Antonio Monsivais Fuantos participó en U1 a U3 y se dio de baja antes de U4. Isaí Esparza Zavala trabajó en el proyecto RocketLauncher durante U1 a U3 y se integró a InscribeTec en U4. En U5 los roles internos rotaron. Se conservan las autorías y evidencias históricas de cada unidad sin duplicarlas.

## 3. Evidencias finales en `main`

| Unidad | Qué se trabajó y qué se logró | Enlace real |
|---|---|---|
| U1 | Problema, propuesta y organización: definición de la problemática de reinscripción, alcance, metodología y análisis individual de casos. | [Evidencias U1](docs/U1) |
| U2 | Procesos AS-IS y TO-BE: modelo de negocio del proceso actual de reinscripción y propuesta del proceso digital. | [Evidencias U2](docs/U2) |
| U3 | Requisitos y prototipo: catálogo de requisitos (RF-01 a RF-07 y RNF-01) y prototipo de las pantallas de inicio de sesión, armado y confirmación de horario. | [Evidencias U3](docs/U3) |
| U4 | Modelos de análisis y diseño: casos de uso, dominio, clases de diseño, escenarios y diagramas de secuencia acotados. | [Informe U4](docs/U4/U4-E01_InscribeTec_ModeloAnalisis.pdf) |
| U5 | Calidad y cierre: cadenas de calidad con pruebas diseñadas, seguridad y mantenimiento, revisión cruzada y pendientes de continuidad. | [Informe U5](docs/U5/U5-E01_InscribeTec_CalidadYCierre.pdf) |

## 4. Originales y editables

| Trabajo | Enlace al original o carpeta |
|---|---|
| U2: procesos AS-IS y TO-BE | [Abrir editables](docs/U2/U2-E01_InscribeTec_ModeloNegocio.md) |
| U3: prototipo o wireframes | [Abrir diseño](https://www.figma.com/design/5rvYS8nPekkjX8vKgHIj1Q/Untitled) · [Imágenes del prototipo](docs/U3/prototipos) |
| U4: casos de uso, dominio, clases y secuencia del proyecto | [Abrir editables](docs/U4/modelos) |

**Pruebas:** diseñadas, no ejecutadas; consultar el apartado B del informe U5.

## 5. Seguimiento y colaboración

- **Trello:** [Tablero del proyecto](https://trello.com/b/HIAEtngr/inscribetec).
- **Actividad principal de U5:** [[ACT-150][U5-E01] Subir archivo E01 terminado](https://trello.com/c/tANxglCX). — Informe de calidad y cierre integrado en `main`.
- **PR individuales U5:** [Isaí Esparza](https://github.com/vsisushi72/fis-2026-e03-InscribeTec/pull/37), [Drusila Flores](https://github.com/vsisushi72/fis-2026-e03-InscribeTec/pull/33), [Luis Villalobos](https://github.com/vsisushi72/fis-2026-e03-InscribeTec/pull/35), [Britany Olivares](https://github.com/vsisushi72/fis-2026-e03-InscribeTec/pull/34).
- **Rama de integración U5:** [U5-Rama-de-integracion](https://github.com/vsisushi72/fis-2026-e03-InscribeTec/tree/U5-Rama-de-integracion).
- **PR general hacia main:** [PR #39](https://github.com/vsisushi72/fis-2026-e03-InscribeTec/pull/39).

## 6. Revisión cruzada y continuidad

- **Proyecto que revisamos:** ReBiblioteca.
- **Proyecto que nos revisó:** XALTIL.
- **Observaciones y decisiones:** consultar el apartado E del [informe U5](docs/U5/U5-E01_InscribeTec_CalidadYCierre.pdf).
- **Pendientes de continuidad:** consultar el apartado F del mismo informe.
- **Siguiente paso prioritario:** atender primero F2, trazar RF-06 (bloqueo por pago pendiente, prioridad P1) en la matriz de U4, porque XALTIL marcó la trazabilidad como parcial y RF-06 es la regla central del proceso.
