## Frameworks para pruebas

- **Backend (FastAPI, Python):**  
  Se utilizará **Pytest** con soporte de `pytest-asyncio` y `httpx.TestClient` para pruebas unitarias e integración. Pytest ofrece un ecosistema maduro, fixtures reutilizables, ejecución rápida y compatibilidad con el enfoque asíncrono de FastAPI.

- **Frontend Web (Angular 17):**  
  Se empleará **Jest** junto con **Angular Testing Library**. Esto permite realizar pruebas unitarias de componentes y servicios con un enfoque en accesibilidad y usabilidad, reduciendo la dependencia de navegadores reales.

- **Pruebas End-to-End (Web):**  
  Se opta por **Playwright**, que permite pruebas robustas de extremo a extremo en múltiples navegadores, con generación automática de trazas y capturas en caso de fallo, ideal para pipelines de CI/CD.

- **Aplicación Móvil (Android, Kotlin):**  
  Se usará **Espresso**, framework oficial para pruebas de UI en Android. Permite validar flujos básicos en la aplicación móvil y asegura consistencia en la interacción de usuario.