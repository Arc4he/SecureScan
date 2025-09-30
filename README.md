Contenido

Fundamentos de redes y HTTP

Linux y servicios

Python web stack (práctico)

Bases de datos y ORM

Autenticación y autorización

Criptografía básica y TLS

Seguridad de APIs (OWASP)

Herramientas y testing (laboratorio)

Defensa — secure coding & hardening

Automatización de seguridad

Proyecto final

Roadmap (secuencial — comienza ya)
1. Fundamentos de redes y HTTP

Temas: TCP/IP, puertos, modelos OSI/TCP, HTTP/HTTPS, headers, cookies, CORS.

Objetivo: leer peticiones/respuestas y entender el flujo cliente → servidor.

2. Linux y servicios

Temas: administración básica, systemd, logs, permisos, usuarios, procesos, ficheros de configuración.

Objetivo: saber cómo se despliega y configura un servidor.

3. Python web stack (práctico)

Temas: FastAPI (endpoints, Pydantic), ASGI/Starlette, ejecución con Uvicorn/Gunicorn, configuración de workers, reverse proxy con nginx.

Objetivo: comprender modelos de request handling y despliegue.

4. Bases de datos y ORM

Temas: SQL (SELECT/INSERT/UPDATE), transacciones, teoría de inyección SQL, uso de ORM (SQLAlchemy / async).

Objetivo: entender cuándo y por qué ocurren fallos relacionados con persistencia.

5. Autenticación y autorización

Temas: sesiones, JWT, OAuth2 (flows básicos), control de permisos por rol.

Objetivo: diseñar y revisar mecanismos de acceso seguros.

6. Criptografía básica y TLS

Temas: HTTPS/TLS, certificados, HSTS, cifrado en reposo.

Objetivo: asegurar transporte y almacenamiento de datos sensibles.

7. Seguridad de APIs

Estudiar OWASP Top 10 y OWASP API Top 10 (riesgos comunes en apps y APIs).

Objetivo: conocer la taxonomía de fallos más habituales en APIs modernas.

8. Herramientas y testing (lab)

Herramientas: Burp Suite (proxy/intercept), OWASP ZAP.

Plataformas legales para practicar: PortSwigger Web Security Academy, OWASP Juice Shop, WebGoat, DVWA, TryHackMe, HackTheBox.

Objetivo: practicar auditorías en entornos controlados.

9. Defensa — secure coding & hardening

Prácticas: validación/saneamiento de entradas, consultas parametrizadas, manejo seguro de errores, logging sin leaks, configuración mínima, principio de least privilege.

Objetivo: aplicar y verificar mitigaciones efectivas.

10. Automatización de seguridad

Herramientas: tests unitarios/integración, SAST (Bandit, SonarQube), DAST, análisis de dependencias (safety, pip-audit, Snyk), integración en CI/CD con checks de seguridad.

Objetivo: integrar seguridad en el ciclo de desarrollo.

11. Proyecto final (entregables)

Construir un servicio en FastAPI que incluya: autenticación, base de datos, endpoints, tests, Docker + nginx para despliegue.

Pasos:

Crear threat model.

Implementar una versión intencionalmente vulnerable (solo en laboratorio).

Auditar con Burp/OWASP labs y documentar hallazgos.

Aplicar mitigaciones y volver a auditar hasta alcanzar la versión hardening.

Resultado: servicio desplegable, checklist OWASP completado e informe con pruebas y mitigaciones.