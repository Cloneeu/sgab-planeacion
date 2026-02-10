# Descripción del Proyecto
## Objetivo del sistema

El **Sistema de Gestión Académica Básico (SGAB)** es un sistema web cuyo objetivo es **centralizar y simplificar** la administración académica básica de una institución (o un departamento) mediante el registro y consulta de:

- Alumnos
- Materias
- Calificaciones
- Usuarios y roles

El sistema busca reducir errores por manejo manual (hojas de cálculo, capturas duplicadas), mejorar la trazabilidad de cambios y facilitar consultas rápidas para toma de decisiones.

## Usuarios principales

- **Administrador del sistema**: gestiona usuarios, roles, catálogos generales y configuraciones.
- **Control escolar / Capturista**: registra alumnos, materias, grupos (si aplica) y captura/actualiza calificaciones.
- **Docente** (opcional según alcance): consulta listas y registra calificaciones de sus materias.
- **Consulta** (opcional): lectura de información (p. ej., reportes) sin permisos de edición.

## Problema que resuelve 

En escenarios pequeños o medianos, es común que la información académica se mantenga en diferentes archivos o plataformas no integradas. Esto genera:

- Duplicidad de datos (un alumno aparece con varios nombres/matrículas)
- Inconsistencias entre listas, materias y calificaciones
- Errores de captura por falta de validaciones
- Dificultad para checar cambios (quién cambió una calificación y cuándo)

SGAB propone un punto único de registro, actualización y consulta, con control de acceso por roles.

## Suposiciones iniciales 

- El sistema es **web** y será usado en una red institucional o acceso controlado.
- Existe un identificador único para alumnos (**matrícula**) y para materias (**clave**).
- Las calificaciones se manejan en una escala definida (p. ej., 0–100 o 0–10). La escala exacta puede configurarse o fijarse por la institución.
- Los usuarios acceden mediante autenticación (usuario/contraseña) y roles.
- El alcance inicial prioriza CRUD + consultas, dejando integraciones como el correo y plataformas externas fuera salvo que se solicite.

## Diagrama de contexto (esquema ASCII)

```
		+-------------------+
		|   Administrador   |
		| (usuarios/roles)  |
		+---------+---------+
			  |
			  |
+-----------------+       v       +---------------------+
| Control Escolar |-------------->|                     |
| (captura/gest.) |               |  SGAB (Sistema Web) |
+-----------------+               |                     |
	 ^                        +----------+----------+
	 |                                   |
	 |                                   |
	 |                                   v
 +-------+--------+                 +-------------------+
 |     Docente    |                 |   Base de Datos   |
 | (calificaciones|                 | (alumnos/materias |
 |  /consulta)    |                 |  /calificaciones) |
 +----------------+                 +-------------------+

Notas:
- Los actores interactúan vía navegador.
- SGAB consulta información en la base de datos.
```