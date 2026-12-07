# Estado de las fases (SoftVerse) - TalkLate

**Fecha:** 07/12/2026 (la version anterior es del 19/11/2026)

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
| F8 Frontend movil | Completada | `frontend/`; la probamos en el celular con Expo Go durante todo el desarrollo |
| F9 Integracion y verificacion | En curso | piramide de pruebas, CI, Trivy y OWASP hechos (`calidad/`); hicimos pruebas con estudiantes de idiomas de la universidad y mediciones de tiempo a mano; falta registrar formalmente esas mediciones |
| F10 Despliegue y produccion | Pendiente | el MVP corre en local y en el CI; el despliegue sera en Google Cloud (GCP) |
