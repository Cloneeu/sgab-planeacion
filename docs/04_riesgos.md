# Análisis de Riesgos

Este análisis identifica riesgos relevantes del proyecto SGAB y proponen acciones para mitigarlos.

- **Probabilidad:** Baja / Media / Alta
- **Impacto:** Bajo / Medio / Alto

## Matriz de riesgos

| ID | Riesgo | Tipo | Probabilidad | Impacto | Mitigación / Respuesta |
|---:|---|---|---|---|---|
| R1 | Cambios de alcance (scope creep) agregando grupos/semestres/actas | Gestión | Alta | Alto | Definir alcance ([docs/05_alcance.md](docs/05_alcance.md)), registrar solicitudes como cambios, estimar impacto y aprobar antes de implementar |
| R2 | Reglas de negocio incompletas (escala de calificación, restricciones) | Requerimientos | Media | Alto | Taller rápido de reglas, criterios de aceptación por caso de uso, prototipo temprano para validación |
| R3 | Inconsistencias/duplicidad de datos (matrículas o claves repetidas) | Datos | Media | Alto | Restricciones de unicidad, validaciones en formularios, pruebas con datos reales/simulados |
| R4 | Accesos no autorizados o permisos mal configurados | Seguridad | Media | Alto | Roles mínimos claros, pruebas negativas por rol, revisión de rutas/acciones sensibles y auditoría de cambios |
| R5 | Retrasos por subestimar pruebas y correcciones | Planificación | Media | Medio | Reservar esfuerzo explícito para pruebas ([docs/03_estimacion.md](docs/03_estimacion.md)), checklist de validaciones y regresión |

## Prioridad

- **Críticos:** R1, R2, R3, R4
- **Importantes:** R5
