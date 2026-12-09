# Acta de Lanzamiento de Cierre y Postmortem N.° 05: Validación Final y Aprobación de la Entrega 3
## Subgrupo B05 · Proyecto: Catálogo Virtual con Metodología TSP
### Tutora: Diana Angélica Cruz Ortega

---

### 1. Datos Generales de la Sesión
- **Fecha:** Lunes 07 de diciembre de 2026
- **Hora de inicio:** 19:00
- **Hora de finalización:** 20:00 (60 minutos)
- **Modalidad y enlace:** Virtual sincrónica mediante Microsoft Teams / Coordinación activa por WhatsApp
- **Moderó:** GLORIA LUCIA OSSA GARCIA (Líder de Equipo)
- **Secretario / Registro del Acta:** HAIDER MAURICIO BOTIA GÓMEZ (Gerente de Calidad y Proceso)
- **Propósito:** Sesión oficial de cierre y evaluación Postmortem TSP del proyecto Catálogo Virtual TechStore: verificación de la integración completa en `main`, revisión de los 21 casos de prueba end-to-end (21/21 OK), cierre del Registro de Defectos, consolidación de la bitácora detallada de tiempos (S1-S7), reportes semanales planeado vs. real, línea de tiempo, reflexión grupal, redacción de 8 conclusiones y aprobación definitiva de `TSP_E3_SG05.pdf`.

---

### 2. Control de Asistencia (100 % de Participación)
| Nombre del Integrante | Estado | Rol Oficial Asignado | Responsabilidad en la Sesión |
| :--- | :---: | :--- | :--- |
| **GLORIA LUCIA OSSA GARCIA** | **Asistió** | **Líder de Equipo (Team Leader)** | Dirección del postmortem, integración final y radicación de `TSP_E3_SG05.pdf`. |
| **HAIDER MAURICIO BOTIA GÓMEZ** | **Asistió** | **Gerente de Calidad y Proceso** | Validación final de calidad, cierre de defectos D01-D07 y checklist de entrega. |
| **KAROL TATIANA ESPINOSA MANTILLA** | **Asistió** | **Gerente de Planeación** | Presentación de resultados T21 (21/21 OK), métricas finales planeado vs. real y línea de tiempo. |
| **DIEGO RAMOS PEÑA** | **Asistió** | **Gerente de Desarrollo** | Aprobación visual de la interfaz responsiva y verificación de componentes frontend. |
| **JOAN SEBASTIAN MORALES PÉREZ** | **Asistió** | **Gerente de Soporte** | Verificación del repositorio consolidado en `main` y respaldo de documentación oficial. |

**Ausentes y motivo:** Ninguno. Asistencia completa del 100 % del Subgrupo B05.

---

### 3. Orden del Día y Temas Tratados
1. **Verificación de integración de ramas y prototipo final en `main`:**
   - Se aprobaron y fusionaron a `main` todas las ramas colaborativas: `feature/mejoras-calidad-catalogo`, `docs/bitacora-haider`, `docs/plan-v2-1-karol`, `fix-login-registro` y `docs-casos-prueba`, corrigiendo además un error tipográfico menor en `index.html` (`id="close-modal-auth"`).
   - Se comprobó el funcionamiento completo de los 7 módulos (R01 a R07) y se tomaron capturas de pantalla reales para incrustar en el entregable oficial.
2. **Resultados de Pruebas End-to-End (T21) y Registro de Defectos:**
   - Se presentaron los resultados de los **21 casos de prueba (`CP-01` a `CP-21`)**, con **21 aprobados y 0 fallas**.
   - Se revisó el **Registro Formal de Defectos (D01 a D07)**, confirmando el 100 % de defectos resueltos y verificados.
3. **Evaluación Postmortem y Conclusiones del Equipo:**
   - El equipo respondió colectivamente las 4 preguntas de reflexión TSP (qué ocurrió durante el proyecto, resolución de dificultades, manejo de roles y reflejo del compromiso en los reportes) y aprobó **8 conclusiones** y la **Línea de Tiempo** de las semanas 1 a 8.
4. **Decisión sobre formato de presentación final:**
   - El equipo acordó consolidar la presentación del prototipo (con capturas en vivo y fragmentos de código), la línea de tiempo visual y toda la documentación del proceso dentro del documento oficial `TSP_E3_SG05.pdf`.

---

### 4. Decisiones Tomadas
| Decisión | Justificación Metodológica TSP |
| :--- | :--- |
| **Aprobar el cierre técnico del Prototipo TechStore v3.0 en `main`** | Los 7 requisitos funcionales (R01-R07) y los 21 casos de prueba end-to-end resultaron 100 % satisfactorios sin defectos abiertos. |
| **Aprobar las 8 conclusiones, la reflexión Postmortem y la Línea de Tiempo** | Cumple con todos los lineamientos de la Entrega 3 del módulo y sintetiza el aprendizaje real aplicando TSPi. |
| **Autorizar a Gloria Lucia Ossa Garcia para subir `TSP_E3_SG05.pdf`** | Cumple la norma A.1 y A.2 de entrega única antes del 08 de diciembre de 2026 a las 23:55 en el Campus Virtual. |

---

### 5. Dificultades Identificadas y Acciones Acordadas
- **Dificultad:** Sincronización de cambios simultáneos en `app.js` entre la rama de mejoras de carrito/IVA y la rama de corrección de login/sesión, además de un espacio accidental en el ID del modal de autenticación en `index.html`.
- **Acción acordada:** Se realizó fusión controlada verificando la sintaxis con `node --check`, restaurando `id="close-modal-auth"` y validando visualmente todos los flujos en navegador real.

---

### 6. Compromisos de Cierre
| Compromiso / Tarea | Responsable | Fecha Límite | Tarea Relacionada (ID) |
| :--- | :--- | :---: | :---: |
| Integrar ramas en `main` y capturar pantallas reales del prototipo | GLORIA OSSA / JOAN MORALES | 08/12/2026 | T22 / T24 |
| Verificar checklist final de calidad y cero defectos abiertos | HAIDER MAURICIO BOTIA | 08/12/2026 | T23 / T32 |
| Generar y subir `TSP_E3_SG05.pdf` al Campus Virtual y GitHub | GLORIA LUCIA OSSA GARCIA | 08/12/2026 23:55 | T24 / T30 |
| Validar línea de tiempo y 8 conclusiones finales | KAROL TATIANA ESPINOSA | 08/12/2026 | T31 |

---

### 7. Cierre del Proyecto
- **Estado del proyecto:** Cerrado satisfactoriamente (100 % de las 32 tareas del WBS completadas).
- **Repositorio oficial:** `https://github.com/Glosssaga/catalogo-virtual-tsp-b05`
