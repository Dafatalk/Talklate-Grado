# Estado de las fases (SoftVerse) - TalkLate

**Fecha:** 19/11/2026

| Fase | Estado | Evidencia |
| --- | --- | --- |
| F0 Linea base y convenciones | Completada | `convenciones/` |
| F1 Contexto | Completada | `contexto.md` |
| F2 Requerimientos | Completada | `requerimientos/`; falta la validacion final del mapa de impacto con el mentor |
| F3 Arquitectura y base de datos | Completada | `arquitectura/` (20 ADR, 8 drivers, modelo de datos) |
| F4 Diagramas C4 | Completada | `arquitectura/c4.md`, `arquitectura/componentes.md`, `arquitectura/diagramas/` |
| F5 Especificacion de vistas y UI | Completada | `componentes/especificacion_vistas_ui.md` |
| F6 Scaffolding | Completada | prueba de concepto del 14/10/2026 |
| F7 Backend y base de datos | Completada | `backend/` (API v1 con 22 rutas, 78 pruebas unitarias y 29 de integracion, 96.5 % de cobertura) |
| F8 Frontend movil | Completada, con una salvedad | `frontend/`; falta probarla en un celular fisico |
| F9 Integracion y verificacion | En curso | piramide de pruebas, CI, Trivy y OWASP hechos (`calidad/`); pendientes la medicion con el motor de produccion y las pruebas con usuarios |
| F10 Despliegue y produccion | Pendiente | el MVP corre en local y en el CI; no hay despliegue |
