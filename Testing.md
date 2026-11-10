# Módulo de Verificación y Validación (Testing)

Bienvenido al espacio de documentación de pruebas del sistema del **Club Sportivo 9 de Julio**. A continuación se encuentran los accesos directos a los documentos del proyecto:

## 📋 [Plan de Pruebas](https://docs.google.com/document/d/1aNFo2creRJtlZUKMhGJs4AJJFo348qxwxGPmrYecnE4/edit?tab=t.0#heading=h.uhqr1gmfs8mi)
* Acceso directo al documento completo que contiene la planificación, estrategia y los casos de prueba generales del sistema.

## 📁 [Plantillas](https://docs.google.com/spreadsheets/d/1qOfSu-OfyUCCTg4YBv-H5qQxTgVgYQQX/edit?usp=drive_link&ouid=106138470430531333956&rtpof=true&sd=true)
* Repositorio de plantillas base utilizadas para el diseño de la matriz y el registro de incidencias.

## 🐛 Reporte de Bugs / Defectos
| ID | Descripción | Caso | Severidad | Estado | Issue |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Bug-login-01 | El token JWT sigue siendo válido después de cerrar sesión | TEST-L-005 | Alta | Abierto | #53 |
| Bug-login-02 | El backend responde 403 en lugar de 401 ante un token inválido | TEST-L-010 | Baja | Abierto | #54 |
| Bug-db-01 | El backend responde 404 en lugar de 400 ante datos inválidos | TEST-DB-001 | Baja | Abierto | #55 |
| Bug-db-02 | El backend acepta cantidad 0 al agregar una entrada al carrito | TEST-DB-007 | Media | Abierto | #56 |
| Bug-noticias-01 | La noticia tarda 5,6 s en mostrarse (LCP), supera el límite de 3 s | TEST-G-007 | Media | Abierto | #57 |
