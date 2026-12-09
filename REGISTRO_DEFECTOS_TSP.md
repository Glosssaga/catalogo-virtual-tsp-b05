# Registro Formal de Detección y Corrección de Errores (Defect Recording Log)
## Proyecto: Catálogo Virtual TechStore · Subgrupo B05
### Basado en Lectura Fundamental 8, sección 1 (Medición de Calidad en TSP)

| ID | Descripción del Error / Defecto | Artefacto / Módulo | Fase de Origen | Fase de Detección | Corrección Aplicada | Responsable | Estado |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- | :---: |
| **D01** | En el plan inicial (E1), las horas asignadas por integrante se igualaron a las disponibles (86=86) sin sumar las tareas reales, y la Semana 6 quedó sin tareas programadas. | Plan de Lanzamiento / WBS (Sección 3) | PLAN | REV | Recálculo exacto sumando tareas por integrante y semana; se incorporaron T19-T22 en S6 y T25-T32 en S1/S8 (Plan v2.0 y v2.1: 169 h / 289 h, margen +120 h). | Karol Espinosa / Gloria Ossa | **Cerrado** |
| **D02** | Contradicción documental de duración de reuniones: Tabla 10 (Acuerdos) establecía máximo 60 minutos, pero Acta N.° 01 indicaba 90 minutos (19:00-20:30) y Acta N.° 03 indicaba 75 minutos. | Actas N.° 01 y N.° 03 / Bitácora | PLAN | REV | Unificación estricta de todas las sesiones y actas (01 a 05) a 60 minutos (19:00-20:00) conforme al acuerdo oficial del equipo. | Gloria Ossa / Haider Botia | **Cerrado** |
| **D03** | Encabezados de Actas N.° 02 y N.° 03 omitían el término 'Lanzamiento' o 'Relanzamiento', y la bitácora detallada con fechas no fue embebida en el PDF de la Entrega 2. | Documento TSP_E2_SG05.pdf (Sección 4) | PLAN | REV | Renombrado formal de Actas 02-05 como Lanzamiento/Relanzamiento e inclusión íntegra de la bitácora personal fechada y reportes semanales en TSP_E3_SG05.pdf. | Gloria Ossa / Haider Botia | **Cerrado** |
| **D04** | El módulo de autenticación inicial aceptaba cualquier correo/clave sin validar usuarios registrados ni duplicados, y la sesión se perdía al recargar el navegador. | Módulo R01 (app.js: formLogin / formRegister) | CODE | TEST | Implementación de registro y validación contra localStorage, rechazo de contraseñas < 6 caracteres o correos duplicados y recuperación automática de sesión (commit c950a0f). | Karol Espinosa | **Cerrado** |
| **D05** | El carrito de compras no bloqueaba explícitamente cantidades negativas, carecía de botones +/- por ítem, no descontaba stock al confirmar pedido y no desglosaba IVA (19 %). | Módulos R05 y R06 (app.js, index.html, styles.css) | CODE | REV | Validación de enteros positivos y tope de stock, controles +/-, filtro 'Solo con stock disponible', escapeHTML() y desglose de Subtotal + IVA 19% + Total (commit 544a352). | Haider Botia | **Cerrado** |
| **D06** | Error tipográfico en atributo HTML id="close-modal -auth" (espacio en blanco accidental) que impedía cerrar el modal de autenticación al hacer clic en el fondo oscuro. | Interfaz Modal R01 (index.html, línea 123) | CODE | REV | Corrección del identificador a id="close-modal-auth" y validación funcional del cierre en navegador real durante la integración en main. | Gloria Ossa / Diego Ramos | **Cerrado** |
| **D07** | Visualización inconsistente de fotografías externas de productos dentro de las tarjetas y modal en resoluciones móviles y de escritorio. | Interfaz UI R04 (styles.css) | DES | TEST | Aplicación de propiedades CSS responsivas (object-fit: cover, grid adaptable y contenedor modal acotado) verificadas en 5 capturas HD. | Diego Ramos | **Cerrado** |

### Resumen de Calidad TSP
- **Total de defectos registrados:** 7 (3 en PLAN, 1 en DES, 3 en CODE).
- **Defectos corregidos y verificados:** 7 / 7 (100 %).
- **Defectos críticos abiertos al cierre:** 0.
- **Pruebas End-to-End (T21):** 21/21 casos aprobados (0 fallas).
