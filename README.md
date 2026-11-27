# Documentación del Organizador

Documentación compartida entre el frontend y el backend del Organizador, un organizador
personal de uso local para gestionar información, recursos, compromisos temporales y
conocimiento técnico.

Este directorio será un repositorio Git independiente. Es la fuente oficial de las reglas
generales del proyecto: lo que se defina aquí prevalece sobre las notas locales de cada
repositorio.

## Estructura

| Directorio        | Contenido                                                                 |
| ----------------- | ------------------------------------------------------------------------- |
| `product/`        | Visión del producto, alcance funcional y roadmap.                         |
| `architecture/`   | Arquitectura general del sistema, del frontend, del backend y seguridad. |
| `api-contracts/`  | Contratos oficiales (OpenAPI) de la comunicación entre frontend y backend. |
| `features/`       | Especificaciones funcionales y criterios de aceptación de cada funcionalidad. |
| `decisions/`      | Registros de decisiones arquitectónicas (ADR).                            |
| `development/`    | Convenciones, metodología y flujo de desarrollo.                          |

## Cómo se usa

- El desarrollo avanza por **vertical slices**: cada funcionalidad se especifica en
  `features/`, se acuerda su contrato en `api-contracts/` y después se implementa en el
  backend y el frontend.
- Ninguna funcionalidad se implementa sin su especificación. Ningún endpoint se implementa
  ni se consume sin su contrato.
- Las decisiones relevantes se registran en `decisions/` como ADR numerados
  (`NNNN-titulo-breve.md`) con contexto, decisión y consecuencias.

## Estado

Estructura inicial. Todavía no hay especificaciones funcionales, contratos de API ni roadmap
definidos. Las carpetas vacías se conservan con `.gitkeep`.

## Repositorios relacionados

- Frontend: `../FrontOrganizador` (React + TypeScript + Vite)
- Backend: `../BackOrganizador` (Java + Spring Boot + MySQL; pendiente de inicializar)
