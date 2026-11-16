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

## Sprint 4: automatización de pruebas

### Estrategia de automatización

Se automatizó siguiendo la pirámide de pruebas, con más pruebas rápidas en la base y menos pruebas lentas arriba:

| Capa | Herramienta | Qué verifica | Ubicación |
|------|-------------|--------------|-----------|
| Unitarias | JUnit y Mockito (reporte de cobertura con JaCoCo) | Lógica de los servicios del backend | COMPLETAR |
| API | Postman y Newman | Endpoints del backend (CRUD y casos negativos) | test/postman/ |
| E2E (interfaz) | Playwright con Page Object Model | Flujos reales en el navegador: login, panel de admin y noticias | test/playwright/ |

En la capa E2E se usa el patrón Page Object Model: cada página tiene una clase en `pages/` que guarda sus selectores y acciones, y los tests en `tests/` solo usan esas clases. Así, si cambia la interfaz, se corrige en un solo lugar.

### Cómo ejecutar las pruebas

**Requisitos:** Node.js, la aplicación web en ejecución, y COMPLETAR (Java, Maven y Newman para el backend).

**Aplicación web:** levantarla con `npm run dev` (queda en http://localhost:5173).

**Playwright** (desde la carpeta test/playwright):

    npm install
    npx playwright install chromium
    set ADMIN_PASSWORD=<contraseña del usuario admin>
    npx playwright test --project=chromium
    npx playwright show-report

La contraseña del administrador no está en el repositorio: se pasa por la variable de entorno `ADMIN_PASSWORD` (se le pide al equipo).

**Newman:** COMPLETAR (comando y variable baseUrl).

**JUnit / JaCoCo:** COMPLETAR (comando).

### Resultados

| Suite | Cantidad de pruebas | Resultado | Reporte |
|-------|---------------------|-----------|---------|
| Playwright (Chromium) | 8 | 8 aprobadas | [Resultado](https://github.com/SantiagoBruna95/club-sportivo-9-de-julio/tree/main/test/reports/playwright) |
| Postman / Newman | COMPLETAR | COMPLETAR | COMPLETAR |
| JUnit / Mockito | COMPLETAR | COMPLETAR | COMPLETAR |

### Accesibilidad

Se evaluaron 3 páginas con Lighthouse 13.5.0 (categoría Accessibility, modo Desktop):

| Página | Puntaje |
|--------|---------|
| Inicio | 93 |
| Noticias | 93 |
| Login | 94 |

Problemas principales: contraste insuficiente en el footer y en el login, y encabezados fuera de orden (h4 sin h3 previo) en el footer. Como el footer se repite en todas las páginas, con una sola corrección se mejoran todas.

- [Informe de Accesibilidad](https://github.com/SantiagoBruna95/club-sportivo-9-de-julio/blob/main/test/reports/accesibilidad/Informe-Accesibilidad.md)
- Issue: #59
