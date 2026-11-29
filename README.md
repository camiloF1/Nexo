Nexo

Proyecto de título (Capstone) de Ingeniería en Informática, Duoc UC. Autor: Camilo Flores Lagos.

Nexo es un dashboard que desarrollé para DEGASA Holding SpA, la empresa donde trabajo en el área de Soporte Nivel 3. DEGASA opera más de 100 locales de KFC, Wendy's, China Wok y Heladerías KFC, y muchas incidencias de esos locales (descuadres de caja, boletas sin folio, bases de datos llenas) se descubrían tarde y terminaban en una llamada a la mesa de ayuda.

La idea de Nexo es detectarlas antes. Un proceso revisa periódicamente los locales, guarda lo que encuentra en una base central y, cuando algo supera un umbral, crea el ticket en InvGate de forma automática. El sistema está en producción y lo usa el equipo de Nivel 3.

El proyecto se desarrolló con metodología en cascada.

Qué muestra el dashboard
Locales sin conexión (ping a cada local).
Tamaño de la base de datos de cada local. Si supera 3,5 GB, se crea un ticket de mantenimiento.
Boletas encoladas en RabbitMQ.
Locales con descuadre, a partir de SIR. Cada descuadre genera un ticket, uno por local y fecha.
Boletas sin folio.

Todo se puede filtrar por marca.

Cómo funciona

El dashboard no consulta los locales directamente. Un worker en Python (sync_job.py) se ejecuta cada 15 a 30 minutos, lee las bases de los locales, Azure SQL y RabbitMQ, y deja los resultados en la base Nexo (SQL Server). La aplicación web, hecha con Flask y Chart.js, lee solo desde esa base.

Cuando el worker detecta una incidencia que requiere ticket, se lo pide a invgate-api, un microservicio en NestJS que se comunica con InvGate. Para no duplicar tickets en cada ciclo, la base tiene restricciones únicas, y la emisión de tickets se puede pausar desde la tabla Dash_Config sin detener el monitoreo.

Tecnologías

Python (Flask, Waitress, pyodbc), JavaScript con Chart.js, TypeScript con NestJS, SQL Server, Azure SQL, RabbitMQ e InvGate.

Estructura del repositorio
Fase 1/: definición del proyecto.
Fase 2/: desarrollo, guías de la fase y presentación de avance.
Evidencias de documentación/: documentación técnica del sistema.
Fase 3/: cierre y presentación final.
Documentación técnica

En Fase 2/Evidencias de documentación/:

Especificación de requisitos (SRS)
Arquitectura
Modelo de datos
Diagramas UML
Requisitos no funcionales
Plan de pruebas
Manual técnico
Innovación
