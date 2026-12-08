<h1 align="center">Saldo+</h1>
<p align="center"><b>Sistema de registro de chips y recargas de tiempo aire para una red de puntos de venta</b></p>
<p align="center">App Android para empleados · Panel web para administradores · Backend central</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=kotlin,androidstudio,angular,nestjs,ts,prisma,postgres,docker&theme=dark" alt="Stack"/>
</p>

> 🔒 **El código es privado** porque es un proyecto para un cliente. Este repositorio describe qué hace el sistema, cómo está construido y qué decisiones técnicas tomé.

---

## 📌 El problema

Una red de tiendas vende chips telefónicos, y cada chip debe registrarse y recibir **una sola recarga inicial**. Antes eso se controlaba a mano, y era fácil recargar dos veces el mismo chip o perder el rastro de quién hizo qué.

## ✅ La solución

Un sistema centralizado donde **el servidor es la única fuente de verdad**:

- El empleado captura el número en la app y el servidor lo valida contra el inventario (no existe, ya usado, bloqueado o disponible).
- El chip se **reserva** para que nadie más pueda tomarlo al mismo tiempo.
- La recarga se envía al proveedor con **llave de idempotencia**, así un reintento nunca cobra dos veces.
- Cuando la recarga sale bien, el chip queda **bloqueado de forma permanente**.
- Todo aparece en el dashboard y en reportes de Excel.

---

## 🧩 Arquitectura

```mermaid
flowchart LR
    A[📱 App Android<br/>Kotlin + Compose] -->|HTTPS + JWT| B[⚙️ API<br/>NestJS]
    C[🖥️ Panel web<br/>Angular] -->|HTTPS + JWT + MFA| B
    B --> D[(🗄️ PostgreSQL<br/>Prisma)]
    B --> E[🔁 Worker<br/>tareas y reintentos]
    E --> D
    B -->|idempotencia| F[💳 Proveedor de recargas]
```

| Parte | Tecnología |
|---|---|
| App de empleados | Kotlin · Jetpack Compose |
| Panel de administración | Angular |
| API y worker | NestJS · TypeScript · Prisma |
| Base de datos | PostgreSQL 16 |
| Infraestructura | Docker Compose · Caddy (HTTPS) · Sentry |

---

## ✨ Funciones principales

**App Android (empleados)**
- Inicio de sesión por punto de venta, con activación en el primer acceso
- Captura y validación del número en tiempo real
- Flujo guiado de registro y recarga
- Envío de evidencia con foto para revisión

**Panel web (administradores)**
- Dashboard de ventas, chips y recargas
- Inventario de chips con importación desde Excel
- Gestión de puntos de venta, empleados y administradores
- Cada administrador ve **solo las tiendas que tiene asignadas**
- Configuración de montos sin necesidad de actualizar la app
- Reportes en Excel y bitácora de auditoría

---

## 🔐 Seguridad y reglas de negocio

- **Toda regla se valida en el servidor.** La app es solo una interfaz y nunca se confía en montos, estados o permisos que mande el cliente.
- **Dinero en centavos como enteros.** Nunca se usan decimales de punto flotante.
- **MFA obligatorio** (TOTP) para administradores, contraseñas con Argon2 y tokens de refresco rotativos.
- **Roles y permisos** revisados de forma automática en cada ruta del panel.
- **Auditoría completa:** cada cambio de estado, acción administrativa y llamada al proveedor queda registrada.
- **Guardia de mocks:** el backend se niega a arrancar en producción si algún proveedor está simulado.
- **Rate limiting** en los endpoints sensibles.

---

## 🧪 Calidad

- Desarrollo **por etapas**, cada una con plan escrito, pruebas automáticas y pruebas manuales antes de aprobarse.
- Más de **800 pruebas automáticas** entre backend (unitarias y e2e), panel y app.
- Decisiones de arquitectura documentadas como **ADR**.
- CI con lint y pruebas en cada cambio.

---

## 🚦 Estado

Backend, panel y app terminados y probados. En fase de integración con el proveedor real y preparación del piloto en producción.

---

<p align="center">Hecho por <a href="https://github.com/AlejandroVillarreall">Alejandro Villarreal</a> · Culiacán, MX</p>
