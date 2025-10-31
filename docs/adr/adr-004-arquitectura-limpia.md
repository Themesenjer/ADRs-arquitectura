# ADR 004: Uso de Arquitectura Limpia (Clean Architecture) en el Backend

## 1. Estado
Aprobado

## 2. Contexto
A pesar de haber elegido el estilo Monolítico Modular (ADR 001), se requiere una estructura interna que evite el acoplamiento directo entre la interfaz de usuario (Controladores) y la base de datos (MongoDB). La lógica de negocio (ej. la secuencia de un préstamo de curso) debe ser independiente de las herramientas externas.

## 3. Decisión
Adoptar un modelo de **Arquitectura en Capas / Arquitectura Limpia (Clean Architecture)** dentro de cada módulo del backend. La estructura se definirá en tres capas esenciales:
1.  **Controladores (Presentación):** Reciben peticiones HTTP y llaman a la capa de Servicios.
2.  **Servicios (Lógica de Negocio):** Contienen las reglas críticas del sistema (validación de fechas, lógica de roles).
3.  **Repositorios (Acceso a Datos):** Abstraen la interacción directa con MongoDB.

## 4. Consecuencias
* **Positiva:** Alta **mantenibilidad** y **testeabilidad**. Permite realizar pruebas unitarias a la Lógica de Negocio (Servicios) sin depender de la base de datos. Si se decide cambiar MongoDB a otra BD en el futuro, solo se modificaría la capa de Repositorios.
* **Negativa:** Requiere un mayor número de archivos y carpetas, lo que incrementa el tiempo de desarrollo inicial y requiere una mayor disciplina del equipo para seguir las reglas de dependencia de las capas.

## 5. Alternativas Consideradas
* **Modelo Vista Controlador (MVC) Básico:** Descartado. A menudo, el MVC simple conduce a que la lógica de negocio se mezcle con el acceso a datos dentro de los Controladores, creando un código inflexible y difícil de mantener a largo plazo.