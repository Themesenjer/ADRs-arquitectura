# ADR 001: Adopción del Estilo Arquitectónico Monolítico Modular

## 1. Estado
Aprobado

## 2. Contexto
El proyecto "Ecuas en Acción" debe entregar un Producto Mínimo Viable (MVP) funcional en un plazo limitado (trimestre académico). La solución combina dos módulos (Servicios y Formación) con una alta necesidad de compartición de datos. Se necesita priorizar la velocidad de desarrollo y minimizar la complejidad de despliegue inicial.

## 3. Decisión
Adoptar el estilo **Monolítico Modular**. La aplicación será una única unidad de despliegue (un solo servidor Node.js), pero el código se estructurará internamente en módulos lógicos (Módulo Citas, Módulo Académico, Módulo Usuarios) para garantizar baja dependencia entre ellos.

## 4. Consecuencias
* **Positiva:** Máxima velocidad de desarrollo y gestión simplificada del código (un solo repositorio). El tiempo de configuración de la infraestructura es mínimo.
* **Negativa:** La escalabilidad a futuro requerirá escalar toda la aplicación (verticalmente al inicio) y un fallo crítico en un módulo podría afectar a todo el sistema. Esta limitación es aceptable para el MVP.

## 5. Alternativas Consideradas
* **Arquitectura de Microservicios:** Descartada por la complejidad de configuración (orquestación, comunicación inter-servicios) y el tiempo excesivo que consumiría para el alcance de la carrera.