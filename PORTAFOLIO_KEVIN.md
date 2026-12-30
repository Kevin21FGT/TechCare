# TechCare Solutions — Portafolio de Kevin Fuentes

Sistema para controlar el servicio técnico de equipos de cómputo: clientes, equipos, órdenes de servicio, diagnóstico, reparación, repuestos, inventario, compras, facturación, pagos y entrega.

Proyecto final de **Base de Datos I** (Ingeniería en Sistemas, Universidad Mariano Gálvez de Guatemala, 2026). **Proyecto en equipo de 5 integrantes.** Este es un fork del repositorio del grupo, con mi rama de trabajo `rama_kevin`. El README original del equipo está en [`README.md`](README.md).

## Tecnologías

| Capa | Tecnología |
|---|---|
| Base de datos | SQL Server 2022 (Docker en local, SmarterASP.NET en la nube), T-SQL |
| Backend | ASP.NET Core 8 Web API, C#, Dapper, JWT, Swagger |
| Frontend | Vue 3, Vite, TypeScript |

## La base de datos en cifras

**29 tablas · 45 llaves foráneas · 16 índices · 20 vistas · 4 funciones · 50 procedimientos almacenados · 17 triggers.** Modelo entidad-relación normalizado hasta 3FN.

## Mi parte en el proyecto

Estos puntos salen de mis commits en `rama_kevin`:

**Base de datos**
- Modelo relacional y normalización a 3FN, junto con un compañero.
- Scripts SQL oficiales del equipo (carpeta `database/`), incluido el script maestro que crea todo desde cero.
- Cuentas de cliente con rol `CLIENTE` (script 13) y correo único por cliente.
- Catálogo de proveedores: una compra solo acepta repuestos que el proveedor vende (script 17).
- Quitar actividades y devolver repuestos a la bodega con un movimiento de inventario y su motivo; triggers que impiden borrar información transaccional (script 18, regla R14).

**Backend y frontend**
- Inicio de sesión, registro y recuperación de contraseña, con límite de intentos y de peticiones por minuto.
- Varios roles por usuario, con permisos por rol.
- Caja: pagos parciales (abonos), pago con tarjeta y comprobante en PDF enviado por correo.
- Pantalla de Órdenes, portal «Mis órdenes» del cliente y resumen del proceso de cada orden.
- Reportes con gráficas, filtros de fechas y exportación a PDF y CSV.
- Validaciones en todas las pantallas.

**Documentación**
- Manual de usuario (8 flujos con capturas), plan de pruebas T01–T14 con evidencia y documento de normalización.

## Cómo correr el proyecto

Las instrucciones completas están en [`README.md`](README.md): base de datos (Docker o nube), backend y frontend. Los secretos (cadena de conexión, clave JWT y clave de aplicación de Gmail) **no están en el repositorio**: se guardan con `dotnet user-secrets`.

## Nota

Los datos de ejemplo son de prueba. El repositorio no contiene contraseñas ni datos reales de clientes.
