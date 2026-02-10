# Calidad del Software

La calidad del SGAB se definirá con base en atributos típicos de un sistema web administrativo. Para evitar que “calidad” se quede en algo subjetivo, cada atributo incluye una intención, prácticas y criterios verificables.

## Atributos de calidad (con criterios)

### 1) Usabilidad (facilidad de uso)
**Intención:** que Control Escolar pueda capturar y consultar sin fricción y con baja tasa de error.

**Estrategias:**
- Formularios con validaciones claras (requeridos, rangos de calificación, formatos)
- Mensajes de error accionables (“La matrícula ya existe”, “La calificación debe estar entre X y Y”)
- Navegación consistente (listado → detalle → edición)

**Criterios/medición:**
- Tareas clave (alta de alumno, alta de materia, captura de calificación) completables en ≤ 2–3 minutos por usuario con entrenamiento básico.
- Validaciones evitan registros incompletos: no se permite guardar con campos obligatorios vacíos.

### 2) Confiabilidad (disponibilidad e integridad)
**Intención:** que la información académica no se corrompa y el sistema sea estable en operación normal.

**Estrategias:**
- Reglas de integridad (IDs únicos: matrícula, clave de materia)
- Manejo de errores (respuestas controladas ante fallas de validación o BD)
- Respaldo y restauración (definición operativa, aunque sea manual)

**Criterios/medición:**
- No se permiten duplicados en campos clave (métrica: 0 registros con clave duplicada).
- Operaciones CRUD mantienen consistencia: no se puede registrar una calificación para un alumno inexistente.

### 3) Seguridad (autenticación, autorización y auditoría)
**Intención:** que solo usuarios autorizados accedan/modifiquen datos y que exista trazabilidad.

**Estrategias:**
- Autenticación por usuario/contraseña
- Autorización basada en roles (Admin, Control Escolar, Docente, Consulta)
- Registro de eventos importantes: altas, bajas, cambios de calificaciones

**Criterios/medición:**
- Acciones sensibles (p. ej., borrar alumno, modificar calificación) requieren rol permitido.
- Intentos de acceso no autorizado regresan error/denegación sin filtrar información.

### 4) Mantenibilidad (facilidad de cambio)
**Intención:** que sea sencillo corregir defectos y extender funcionalidades sin romper lo existente.

**Estrategias:**
- Estructura modular por dominios (alumnos, materias, calificaciones, usuarios)
- Separación de capas (UI, lógica, persistencia)
- Convenciones de código y documentación de endpoints

**Criterios/medición:**
- Cambios comunes (agregar un campo al alumno) no deben requerir modificaciones dispersas sin control.
- Documentación  del alcance y reglas ([docs/05_alcance.md](docs/05_alcance.md)).

### 5) Rendimiento (tiempo de respuesta)
**Intención:** que listas y consultas sean ágiles para uso diario.

**Estrategias:**
- Paginación en listados (alumnos, materias)
- Consultas optimizadas en BD (índices sobre matrícula y clave de materia)

**Criterios/medición:**
- Consultas típicas (listar alumnos, buscar por matrícula) responden en ≤ 2 segundos en condiciones normales.

### 6) Compatibilidad (entorno web)
**Intención:** que funcione de forma consistente en navegadores comunes.

**Estrategias:**
- UI responsiva básica
- Pruebas mínimas en navegadores modernos

**Criterios/medición:**
- Funciona correctamente en los navegadores modernos más usados (Chrome/Edge/Firefox).
