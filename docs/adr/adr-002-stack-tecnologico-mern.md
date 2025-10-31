# ADR 002: Selección del Stack Tecnológico MERN

## 1. Estado
Aprobado

## 2. Contexto
El equipo necesita un stack tecnológico que permita el desarrollo rápido de un MVP full-stack, maximizando el uso de JavaScript (para unificar el lenguaje en frontend y backend) y proporcionando una base de datos flexible para la evolución constante del esquema de datos.

## 3. Decisión
Utilizar el **MERN Stack**: **M**ongoDB, **E**xpress.js, **R**eact.js y **N**ode.js.

## 4. Consecuencias
* **Positiva:** Alto rendimiento en operaciones de Entrada/Salida (I/O) críticas para la agenda (Node.js). La base de datos NoSQL (MongoDB) ofrece la flexibilidad necesaria para modificar el esquema (ej. añadir campos a Clientes) sin migraciones complejas.
* **Negativa:** La gestión de la integridad transaccional (ACID) debe ser gestionada manualmente en la capa de lógica de negocio (Express), ya que MongoDB no la garantiza automáticamente como una base de datos SQL.

## 5. Alternativas Consideradas
* **Stack (Java/Spring Boot + PostgreSQL):** Descartado por la curva de aprendizaje más larga y la mayor rigidez del esquema relacional (PostgreSQL) para un proyecto en su fase inicial y rápida evolución.