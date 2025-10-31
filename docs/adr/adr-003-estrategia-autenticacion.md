# ADR 003: Estrategia de Autenticación Basada en JWT

## 1. Estado
Aprobado

## 2. Contexto
El sistema "Ecuas en Acción" requiere gestionar múltiples roles de usuario (Administrador, Cliente, Aprendiz) y necesita un mecanismo de autenticación **sin estado (stateless)** y escalable para proteger las rutas del API REST. El mecanismo debe ser eficiente y no requerir el almacenamiento de sesiones en el servidor.

## 3. Decisión
Implementar la autenticación y autorización mediante **JSON Web Tokens (JWT)**. Al iniciar sesión, el servidor emitirá un token que será enviado en cada solicitud HTTP subsiguiente para validar la identidad y los permisos del usuario.

## 4. Consecuencias
* **Positiva:** El servidor permanece sin estado (stateless), lo que facilita la escalabilidad horizontal del backend (se pueden añadir más servidores fácilmente). La gestión de roles (Administrador vs. Cliente) es simple, incrustando los permisos directamente en el token.
* **Negativa:** La seguridad depende de la correcta implementación de la expiración del token y la protección del token en el lado del cliente (almacenamiento seguro en el Frontend). Revocar un token antes de su expiración requiere implementar una lista negra (blacklist) en el servidor, añadiendo una ligera complejidad.

## 5. Alternativas Consideradas
* **Autenticación Basada en Sesiones:** Descartada. Requeriría que el servidor (Node.js/Express) mantenga y gestione el estado de la sesión, consumiendo recursos de memoria y dificultando la escalabilidad a múltiples instancias del servidor.