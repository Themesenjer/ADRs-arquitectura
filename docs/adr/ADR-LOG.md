# Registro de Decisiones Arquitectónicas (ADR Log)
## Proyecto: Ecuas en Acción - Plataforma de Barbería y Formación

Este documento sirve como el índice central de todas las decisiones arquitectónicas significativas tomadas por el equipo [Su Nombre y Alejandro Maldonado].

---

| ID | Decisión Arquitectónica | Descripción y Comentario |
| :--- | :--- | :--- |
| **ADR 001** | [Adopción del Estilo Monolítico Modular](adr-001-estilo-monolitico.md) | **Define la estructura de alto nivel.** Justifica la elección del patrón Monolítico Modular para el MVP, priorizando la velocidad de desarrollo sobre la escalabilidad avanzada. |
| **ADR 002** | [Selección del Stack Tecnológico MERN](adr-002-stack-tecnologico-mern.md) | **Define la pila tecnológica.** Justifica el uso de Node.js, React y MongoDB (MERN Stack) por su agilidad, rendimiento en E/S y flexibilidad de esquema. |
| **ADR 003** | [Estrategia de Autenticación Basada en JWT](adr-003-estrategia-autenticacion.md) | **Define la seguridad de acceso.** Justifica el uso de JSON Web Tokens (JWT) como mecanismo sin estado (stateless) para la autenticación de usuarios y la autorización de roles. |
| **ADR 004** | [Uso de Arquitectura Limpia (Clean Architecture) en el Backend](adr-004-arquitectura-limpia.md) | **Define la estructura interna.** Justifica la separación del código en capas (Controladores, Servicios de Negocio, Repositorios) para garantizar una alta mantenibilidad y facilitar las pruebas unitarias. |
| **ADR 005** | [Gestión de Tiempos Críticos con Zonas Horarias (UTC)](adr-005-gestion-de-zonas-horarias.md) | **Define la gestión de la hora.** Establece la regla de manejar todas las citas y horarios en el servidor usando UTC, delegando la conversión a la zona horaria del usuario al Frontend. |

---

### Paso 4: Subir a GitHub

Una vez que tengan los archivos creados en su carpeta local, simplemente súbanlos al repositorio del proyecto.

1.  Abran la terminal en la carpeta raíz del proyecto.
2.  Ejecuten: `git add docs/adr/`
3.  Ejecuten: `git commit -m "feat: Registro formal de decisiones arquitectonicas (ADRs)"`
4.  Ejecuten: `git push origin [su-rama]`

Al hacer clic en el archivo `ADR-LOG.md` en GitHub, el profesor verá la tabla con los hipervínculos funcionando, cumpliendo al pie de la letra con su instrucción. **¡Esto es la documentación profesional que él esperaba!**