# Acta de Relanzamiento N.° 04: Ciclo Final, Retroalimentación Entrega 2 e Integración de Calidad
## Subgrupo B05 · Proyecto: Catálogo Virtual con Metodología TSP
### Tutora: Diana Angélica Cruz Ortega

---

### 1. Datos Generales de la Sesión
- **Fecha:** Miércoles 02 de diciembre de 2026
- **Hora de inicio:** 19:00
- **Hora de finalización:** 20:00 (60 minutos)
- **Modalidad y enlace:** Virtual sincrónica mediante Microsoft Teams / Coordinación activa por WhatsApp
- **Moderó:** GLORIA LUCIA OSSA GARCIA (Líder de Equipo)
- **Secretario / Registro del Acta:** HAIDER MAURICIO BOTIA GÓMEZ (Gerente de Calidad y Proceso)
- **Propósito:** Relanzamiento del ciclo final del proyecto (Semanas 6 y 7) a partir de la retroalimentación oficial de la tutora sobre la Entrega 2 (112/150 del 30 de noviembre), incorporando el Registro Formal de Defectos TSP, el Reporte de Avance Semanal (planeado vs. real), la bitácora detallada con fechas por integrante, las pruebas end-to-end (T21) y las evidencias visuales del prototipo.

---

### 2. Control de Asistencia (100 % de Participación)
| Nombre del Integrante | Estado | Rol Oficial Asignado | Responsabilidad en la Sesión |
| :--- | :---: | :--- | :--- |
| **GLORIA LUCIA OSSA GARCIA** | **Asistió** | **Líder de Equipo (Team Leader)** | Dirección del relanzamiento, análisis de rúbrica E2 y plan de cierre. |
| **HAIDER MAURICIO BOTIA GÓMEZ** | **Asistió** | **Gerente de Calidad y Proceso** | Presentación de mejoras de calidad/IVA/stock y diseño del Registro de Defectos TSP. |
| **KAROL TATIANA ESPINOSA MANTILLA** | **Asistió** | **Gerente de Planeación** | Revisión del Plan v2.1 (32 tareas), reportes semanales planeado vs. real y matriz T21. |
| **DIEGO RAMOS PEÑA** | **Asistió** | **Gerente de Desarrollo** | Revisión de estabilidad de interfaz responsiva, modal de producto y soporte visual. |
| **JOAN SEBASTIAN MORALES PÉREZ** | **Asistió** | **Gerente de Soporte** | Coordinación de ramas GitHub (`feature/mejoras-calidad-catalogo`, `fix-login-registro`) y persistencia. |

**Ausentes y motivo:** Ninguno. Asistencia completa del 100 % del Subgrupo B05.

---

### 3. Orden del Día y Temas Tratados
1. **Análisis de la retroalimentación de la Entrega 2 (30/11/2026 — 112/150):**
   - Se destacaron los puntajes máximos en Evolución del Plan (30/30) y Claridad/Organización (7/7).
   - Se definieron planes de remediación inmediatos para las 5 observaciones: (a) titular todas las actas como Lanzamiento/Relanzamiento; (b) incluir en el PDF la bitácora personal completa con fechas, actividad, fase y duración; (c) crear el Registro Formal de Defectos TSP (Lectura 8, sección 1); (d) comparar horas reales vs. planeadas y tareas planeadas vs. terminadas en el reporte semanal; (e) adjuntar capturas reales del prototipo y fragmentos de código.
2. **Revisión de defectos técnicos y mejoras en GitHub:**
   - Se revisó la rama `feature/mejoras-calidad-catalogo` de Haider (validación de stock, filtro de disponibilidad, botones `+/-` y desglose de IVA 19 % en carrito).
   - Se detectó que el módulo de autenticación (`formLogin` / `formRegister`) requería validación real de usuarios registrados, control de correos duplicados, longitud mínima de contraseña (6 caracteres) y persistencia en `localStorage` al recargar la página.
3. **Planificación de pruebas integrales End-to-End (T21):**
   - Se acordó ejecutar una matriz formal de 21 casos de prueba (`CP-01` a `CP-21`) cubriendo búsqueda, filtros, detalle/stock, carrito, registro/login y confirmación de pedido.

---

### 4. Decisiones Tomadas
| Decisión | Justificación Metodológica TSP |
| :--- | :--- |
| **Aprobar el Relanzamiento del Ciclo Final (Plan v3.0)** | Integra todas las observaciones de la tutora de la Entrega 2 y garantiza el cierre total de las 32 tareas del WBS. |
| **Implementar el Registro Formal de Defectos TSP** | Cumple con la Lectura Fundamental 8 (sección 1), documentando origen, detección, corrección y trazabilidad tanto en planes como en código. |
| **Corregir validación y persistencia del módulo de Login/Registro** | Garantiza el cumplimiento estricto del requisito R01 (registro obligatorio para realizar pedidos y persistencia real en `localStorage`). |

---

### 5. Dificultades Identificadas y Acciones Acordadas
- **Dificultad:** El login inicial aceptaba cualquier credencial sin validar registro previo ni persistir sesión, y existían ramas separadas en GitHub pendientes de integración.
- **Acción acordada:** Karol implementará el ajuste en rama `fix-login-registro` y ejecutará los 21 casos de prueba (T21); posteriormente se integrarán todas las ramas a `main` validando que no existan regresiones.

---

### 6. Compromisos Asumidos (Hacia la Entrega 3)
| Compromiso / Tarea | Responsable | Fecha Límite | Tarea Relacionada (ID) |
| :--- | :--- | :---: | :---: |
| Corregir validación y persistencia en login/registro (`fix-login-registro`) | KAROL TATIANA ESPINOSA | 08/12/2026 | T19 / T21 |
| Ejecutar y documentar 21 casos de prueba end-to-end (`CP-01` a `CP-21`) | KAROL TATIANA ESPINOSA | 08/12/2026 | T21 |
| Documentar Registro Formal de Defectos e inspección final del sistema | HAIDER MAURICIO BOTIA | 07/12/2026 | T20 / T23 |
| Validar diseño responsivo, accesibilidad y captura de evidencias visuales | DIEGO RAMOS / GLORIA OSSA | 08/12/2026 | T22 |
| Consolidar ramas en `main`, postmortem, conclusiones y PDF `TSP_E3_SG05.pdf` | GLORIA OSSA / JOAN MORALES | 08/12/2026 | T24 / T30-T32 |

---

### 7. Convocatoria a la Próxima Reunión
- **Fecha y hora:** Lunes 07 de diciembre de 2026 a las 19:00
- **Duración máxima:** 60 minutos
- **Modalidad:** Virtual sincrónica vía Microsoft Teams
- **Propósito:** Sesión de Cierre Postmortem, validación de pruebas finales, aprobación de conclusiones y liberación de la Entrega 3 (`TSP_E3_SG05.pdf`).
