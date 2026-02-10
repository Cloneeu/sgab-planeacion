# Estimación del Proyecto

Esta estimación es una aproximación inicial para construir un SGAB web con funcionalidades básicas (CRUD + autenticación + roles + calificaciones).

## Suposiciones de la estimación

- Equipo: 1 desarrollador (análisis/diseño/desarrollo/pruebas).
- Alcance: el definido en [docs/05_alcance.md](docs/05_alcance.md).
- No se consideran integraciones externas, pagos ni módulos avanzados (horarios, actas, etc.).
- Persistencia: base de datos relacional (o equivalente) con tablas para alumnos, materias, calificaciones y usuarios.
- Entregable: prototipo funcional con interfaz web básica y validaciones.

## Descomposición funcional (módulos / WBS)

1. Levantamiento y reglas de negocio (alcance, supuestos, casos de uso)
2. Diseño de datos (modelo entidad-relación y reglas de integridad)
3. Autenticación y autorización (roles)
4. Módulo de alumnos (CRUD + búsqueda + validaciones)
5. Módulo de materias (CRUD + búsqueda + validaciones)
6. Módulo de calificaciones (captura/edición + consultas + reglas)
7. Consultas/reportes básicos
8. Pruebas (funcionales, validaciones, seguridad básica)
9. Documentación mínima (uso y alcance)

## Estimación de esfuerzo (horas-persona)

| Módulo | Actividades principales | Esfuerzo (h) |
|---|---|---:|
| 1) Requerimientos | definición de casos de uso, reglas, criterios | 10 |
| 2) Diseño de datos | entidades, llaves, relaciones, validaciones | 8 |
| 3) Auth + Roles | login, sesión, permisos por rol | 12 |
| 4) Alumnos | CRUD, búsqueda, validación matrícula única | 14 |
| 5) Materias | CRUD, búsqueda, validación clave única | 12 |
| 6) Calificaciones | registrar/editar, rango, relaciones alumno-materia | 16 |
| 7) Reportes básicos | listados, filtros simples, paginación | 10 |
| 8) Pruebas | pruebas por rol, datos inválidos, regresión | 12 |
| 9) Documentación | instrucciones de uso y decisiones | 6 |
| **Total** |  | **100** |

### Interpretación

- **100 horas-persona** equivale aproximadamente a 2.5 semanas a 40 h/semana.
- Si el equipo es de 2 personas, el calendario podría acortarse, pero hay coordinación y trabajo no paralelizable.

## Nivel de incertidumbre

**Incertidumbre estimada:** Media.

Motivos principales:
- Falta de detalle sobre reglas (escala de calificación, periodos, restricciones institucionales)
- Posible crecimiento del alcance (scope creep) hacia grupos/semestres/reportes avanzados

### Rango sugerido

- Optimista: 80 h (reglas simples, pocas pantallas y cambios mínimos)
- Base: 100 h
- Pesimista: 140 h (retrabajo por cambios de alcance, validaciones extra, reportes adicionales)

## Riesgos que pueden afectar la estimación

- Requerir importación masiva o auditoría completa (no considerado en el total base)
- Ver [docs/04_riesgos.md](docs/04_riesgos.md)