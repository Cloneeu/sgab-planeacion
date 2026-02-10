# Definición del Alcance

Este documento define los límites del SGAB para evitar ambigüedad durante el desarrollo y reducir el riesgo de **scope creep**.

## Funcionalidades incluidas (In-Scope)

### Gestión de alumnos
- Alta, edición, baja lógica y consulta de alumnos
- Campos típicos: matrícula (única), nombre, apellidos, estatus (activo/inactivo)
- Búsqueda por matrícula o nombre

### Gestión de materias
- Alta, edición, baja lógica (o desactivación) y consulta de materias
- Campos típicos: clave (única), nombre, créditos (opcional)

### Gestión de calificaciones
- Registrar y actualizar calificaciones por alumno y materia
- Validación de rango de calificación (según la escala definida)
- Consulta de calificaciones por alumno y/o por materia

### Gestión de usuarios y roles
- Alta/edición/baja de usuarios
- Autenticación (inicio de sesión)
- Autorización por roles (Administrador y Control Escolar)

### Reportes/consultas básicas
- Listados con paginación (alumnos y materias)
- Consulta simple (kardex básico por alumno o lista de calificaciones por materia)

## Funcionalidades excluidas (Out-of-Scope)

- Pagos, facturación, becas o contabilidad
- Inscripciones complejas (cargas académicas con horarios, choques, cupos)
- Gestión avanzada de grupos, horarios y salones (si se requiere, se manejaría en una fase posterior)
- Integración con plataformas externas (correo institucional, LMS, APIs gubernamentales)
- Firma electrónica, validación legal de documentos
- Analítica avanzada (dashboards, predicción de reprobación, etc.)

## Suposiciones del alcance

- La institución cuenta con un proceso base para definir alumnos, materias y cómo se asignan calificaciones.
- La identificación única del alumno (matrícula) y de la materia (clave) se mantiene estable.
- El objetivo del proyecto es **administración académica básica**; cualquier funcionalidad “extra” se trata como cambio de alcance.

## Ejemplos de cambios de alcance y su impacto

| Cambio propuesto | Tipo | Impacto esperado | Notas |
|---|---|---|---|
| Agregar “Grupos” (grupo por materia con lista de alumnos) | Ampliación | Medio–Alto | Introduce nuevas relaciones, UI adicional y reglas de negocio |
| Permitir importación masiva desde Excel/CSV | Ampliación | Medio | Reduce captura manual, pero requiere validación robusta y manejo de errores |
| Historial/auditoría de cambios de calificaciones | Ampliación | Medio | Afecta BD, lógica y pantallas de consulta |
| Soportar múltiples periodos/semestres con cierre de actas | Ampliación | Alto | Reglas de negocio y reportes se vuelven más complejos |
| Cambiar escala de calificación (0–100 a A/B/C) | Cambio | Medio | Afecta validaciones, almacenamiento y reportes |

## Ejemplo de scope creep 

**Escenario:**
1. Se solicita “capturar calificaciones”.
2. Después se pide “por maestro”, “por grupo”, “por semestre”, “con actas”, “con firma”, “con historial”, “con notificaciones”.
3. El proyecto pasa de un CRUD básico a un sistema académico completo.

**Esquema simple:**

```
Alcance inicial (controlado)
	-> Alumnos + Materias + Calificaciones + Usuarios

Solicitudes incrementales (riesgo de creep)
	-> Grupos/Horarios
	-> Periodos/Semestres
	-> Actas y cierres
	-> Notificaciones
	-> Integraciones externas

Si no se gestiona el cambio:
	- Aumenta esfuerzo y costo
	- Aumenta riesgo de retrasos
	- Baja la calidad por presión de tiempo
```

Para controlar el scope creep, cualquier solicitud fuera del scope debe registrarse como un cambio, estimarse y aprobarse.