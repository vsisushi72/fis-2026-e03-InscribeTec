# InscribeTec

**Asignatura:** Fundamentos de Ingeniería de Software (SCC-1007)  
**Estado:** Propuesta de software documentada (análisis y diseño); aplicación no implementada.  
**Última actualización:** 10 de diciembre de 2026.

## 1. Contexto del proyecto

- **Problema:** Los estudiantes del Instituto Tecnológico Superior de San Pedro de las Colonias enfrentan un proceso de reinscripción semestral lento y fragmentado para validar su estatus de pago y armar su horario, lo que genera retrasos administrativos, filas y posibles traslapes de materias.
- **Objetivo:** Documentar y modelar una propuesta de sistema digital (InscribeTec) que permita a los estudiantes validar su acceso mediante Matrícula y CURP, verificar su registro de pago, seleccionar asignaturas sin cruces de horario y confirmar su carga académica en línea.
- **Alcance:** Incluye el levantamiento de procesos (AS-IS / TO-BE), especificación de requisitos funcionales y no funcionales, prototipado de interfaz de usuario, modelos de análisis y diseño UML (casos de uso, dominio, clases y secuencia) y diseño de casos de prueba y criterios de calidad. Queda fuera la programación, despliegue e implementación en producción del sistema.
- **Logros del proyecto (puntos fuertes):** Se consolidó la trazabilidad completa desde el prototipo de pantallas de reinscripción (`docs/U3/`) hasta los modelos UML de clases y secuencia en Draw.io (`docs/U4/`), además del diseño formal de pruebas de validación y cierre de calidad en `docs/U5/`.

## 2. Integrantes y roles por unidad

| Nombre y apellido | U1 | U2 | U3 | U4 | U5 |
|---|---|---|---|---|---|
| Luis Fernando Villalobos | Coordinación | Calidad y Documentación | Desarrollo | Análisis | Desarrollo |
| Drusila Bestabe Flores Chavez | Calidad y Documentación | Desarrollo | Análisis | Coordinación y Documentación | QA |
| Isaí Esparza Zavala | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo | QA | Coordinación y Documentación |
| Britany Gisell Olivares Mendez | Análisis | Coordinación | Calidad y Documentación | Desarrollo | Análisis |

**Cambios de integrantes o proyecto:** Se dio de baja a Juan Antonio Monsiváis en la unidad 3. En la Unidad 4, Isaí Esparza Zavala se integró al equipo (proyecto InscribeTec) tras dejar su proyecto anterior en las unidades U1–U3, conservándose las autorías históricas de cada unidad sin duplicar evidencias.
En la Unidad 5, Gisel se incorporó al equipo en el rol de Análisis en sustitución de Britani, y se rotaron los roles internos del equipo conservando las autorías históricas de cada unidad.

## 3. Evidencias finales en `main`

| Unidad | Qué se trabajó y qué se logró | Enlace real |
|---|---|---|
| U1 | Problema, propuesta y organización: definición de la problemática de reinscripción, objetivos, alcance y plan de trabajo inicial. | https://github.com/vsisushi72/fis-2026-e03-InscribeTec/tree/main/docs/U1|
| U2 | Procesos AS-IS y TO-BE: modelado del flujo actual de reinscripción y propuesta optimizada del proceso digital en línea. | https://github.com/vsisushi72/fis-2026-e03-InscribeTec/tree/main/docs/U2 |
| U3 | Requisitos y prototipo: catálogo de requisitos (RF-01 a RF-05) y prototipo navegable de las pantallas de inicio de sesión, armado y confirmación de horario. | https://github.com/vsisushi72/fis-2026-e03-InscribeTec/tree/main/docs/U3 |
| U4 | Modelos de análisis y diseño: diagrama de casos de uso, modelo de dominio, diagrama de clases de diseño, escenarios y diagramas de secuencia acotados. | https://github.com/vsisushi72/fis-2026-e03-InscribeTec/tree/main/docs/U4 |
| U5 | Calidad y cierre: plan de pruebas diseñadas, lista de verificación de calidad, revisión cruzada y matriz de continuidad del proyecto. | https://github.com/vsisushi72/fis-2026-e03-InscribeTec/tree/main/docs/U5 |

## 4. Originales y editables

| Trabajo | Enlace al original o carpeta |
|---|---|
| U2: procesos AS-IS y TO-BE | https://github.com/vsisushi72/fis-2026-e03-InscribeTec/tree/main/docs/U2 |
| U3: prototipo o wireframes | https://github.com/vsisushi72/fis-2026-e03-InscribeTec/tree/main/docs/U3/prototipos |
| U4: casos de uso, dominio, clases y secuencia del proyecto | https://github.com/vsisushi72/fis-2026-e03-InscribeTec/tree/main/docs/U4/modelos/individuales |

**Pruebas:** diseñadas, no ejecutadas; consultar el apartado B del informe U5.

## 5. Seguimiento y colaboración

- **Trello:** https://trello.com/b/HIAEtngr/inscribetec.
- **Actividad principal de U5:** [[ACT-150][U5-E01] Subir archivo E01 terminado](https://trello.com/c/tANxglCX/159-act-150u5-e01-subir-archivo-e01-terminado). – Integración de evidencias de calidad, revisión cruzada y cierre documental del repositorio.
- **PR individuales U5:** [Isaí Esparza Zavala](https://github.com/vsisushi72/fis-2026-e03-InscribeTec/pull/37), [Drusila](https://github.com/vsisushi72/fis-2026-e03-InscribeTec/pull/33), [Fernando](https://github.com/vsisushi72/fis-2026-e03-InscribeTec/pull/35), [Gisel](https://github.com/vsisushi72/fis-2026-e03-InscribeTec/pull/34).
- **Rama de integración U5:** [U5-Rama-integracion](https://github.com/vsisushi72/fis-2026-e03-InscribeTec/tree/U5-Rama-de-integracion/docs).
- **PR general hacia main:** [Consultar PR del repositorio](https://github.com/vsisushi72/fis-2026-e03-InscribeTec/pulls).

## 6. Revisión cruzada y continuidad

- **Proyecto que revisamos:** [Re-Biblioteca].
- **Proyecto que nos revisó:** [XALTIL].
- **Observaciones y decisiones:** consultar el apartado E del [informe U5](docs/U5/U5-E01_InscribeTec_CalidadYCierre.pdf).
- **Pendientes de continuidad:** consultar el apartado F del mismo informe.
- **Siguiente paso prioritario:** [Elegir un pendiente del apartado F del informe U5 (ej. validación automática de traslapes de horario y persistencia en base de datos) y explicar en una línea por qué conviene atenderlo primero].
