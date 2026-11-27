# 0001 — Frontend organizado por funcionalidades

- **Estado:** Aceptada
- **Fecha:** 2026-11-26

## Contexto

El frontend (React + TypeScript + Vite) se desarrollará de forma incremental mediante
vertical slices. Una organización por tipo técnico (todos los componentes juntos, todos
los hooks juntos, etc.) dispersa cada funcionalidad por todo el árbol y dificulta añadir,
revisar o retirar una funcionalidad completa.

## Decisión

El código del frontend se organiza en:

- `src/app/`: composición y configuración global de la aplicación.
- `src/layout/`: estructura visual permanente (layout, header, sidebar).
- `src/features/<feature>/`: cada funcionalidad agrupa sus componentes, hooks, tipos,
  estilos, pruebas y operaciones HTTP.
- `src/shared/`: solo elementos transversales reutilizados por varias features
  (`api/`, `components/`, `hooks/`, `utils/`, `styles/`).

Las operaciones HTTP específicas de una funcionalidad permanecen en su feature.
`shared/api/` contiene únicamente la configuración común (URL base mediante
`VITE_API_BASE_URL`). El cliente HTTP genérico se diseñará con el primer vertical slice que
se integre con el backend, sin dependencias adicionales salvo autorización.

## Consecuencias

- Cada vertical slice se concentra en una carpeta de `features/`.
- `shared/` requiere disciplina: un elemento usado por una sola feature vive en esa feature.
- Las features no importan archivos internos de otras features.
