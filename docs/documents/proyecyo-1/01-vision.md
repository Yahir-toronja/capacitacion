# Vision: RestoCloud


> **Versión:** 1
> **Fecha:** 2026-07-06


## El problema

Algunos restaurantes  medianos y pequeños que gestionan sus pedidos, reservas y
comunicación con clientes siguen usando herramientas separadas y manuales. Los errores
pueden ser frecuentemente como de reservas duplivada, reservas mal hechas o no
registradas. Esto hace que las reservaciones o pedidos sean erroneos.

## La solución

Un sistema SaaS de gestion de pedidos y reservaciones.

Funciona como una plataforma web basada en Next.js y convex que permite:

- **Gestion de menu:** Carta digital con categoria y productos actualibles en tiempo real.
- **Gestion de reservas:** Poder seleccionar disponibilidad por sucursal, configuración de
 mesas y horarios.  Reserva autogestionada por el cliente con confirmación y recordatorios automáticos.
- **Comunicación con el cliente-restuarante:**  chat directo con el cliente y el local
 para consultado, peticiones especiales o avisos. Notificacion de aviso con el cliente 
 (“tu mesa está lista” o "reservacion cancelada").
- **Dashboard del restaurante:** Mostrar un Dashboard por surculas o una Global en vivo.

## Qué NO es

- No es un sistema de punto de venta físico.
- No es un software de contabilidad ni nóminas.
- No es un creador de páginas web genérico; la interfaz pública del restaurante
  se genera a partir de la configuración del menú y sucursales, no es un CMS
  abierto.
- No reemplaza a un call center, pero elimina la necesidad de uno para tareas
  rutinarias de reserva y consultas simples.

## Usuarios

- **Administrador:** Define menús, precios y
  horarios. Monitorea en tiempo real por sucursal o local asignado (pedidos activos,
  reservas del día, ocupación). 
- **Encargado de local:** Responsable de la operación diaria del local
  asignado. Confirma o rechaza reservas, gestiona la disponibilidad de mesas,
  supervisa la cola de pedidos hacia cocina y atiende el chat con clientes
  cuando el staff escala una consulta.
- **Staff:** Toma pedidos en mesa usando la app (el cliente
  también puede escanear QR y pedir directamente). Marca ítems como preparados
  o entregados según su función en el local. Resuelve dudas rápidas por chat 
  si el cliente escribe.
- **Cliente:** Explora el menú digital, hace pedidos para consumo en
  local o recogida, reserva mesa y chatea con el restaurante.
  Espera inmediatez y claridad (confirmación de su reserva, estado de su
  pedido).

## Principios de diseño

1. **Sincronización en tiempo real:** todo cambio (pedido entrante,
   mensaje, reserva) se refleja instantáneamente.
2. **Una fuente de verdad por cadena:** los precios, fotos y disponibilidad se
   gestionan centralizadamente y cada sucursal los hereda, con capacidad de
   sobrescribir. Esto evita discrepancias entre el menú online y el real.
3. **Acceso basado en roles:** La interfaz y funcionalidades se
   adaptan estrictamente al perfil del usuario (administrador, gerente, staff,
   cliente), mostrando solo la información y acciones necesarias
   para su tarea.
4. **Automatización de comunicaciones:** Las notificaciones transaccionales
   (confirmación de reserva, recordatorio, aviso de plato listo) se disparan
   automáticamente a partir de eventos del sistema, sin intervención manual
   del personal.   

## Métricas de éxito

- **Tiempo de ciclo de pedido:** Tiempo promedio (en minutos) transcurrido
  entre la creación de un pedido y su entrega final, medido por sucursal y
  período.
- **Cobertura de reservas digitales:** Cantidad de reservas creadas en la 
  plataforma por día y sucursal.
- **Mensajes intercambiados:** Total de mensajes enviados en los chats entre 
  clientes y staff por día.
- **Disponibilidad del servicio:** Porcentaje de tiempo activo (uptime) 
  medido mensualmente.

## Stack / Constraints técnicos

- Next.js (App Router) + React  + TypeScript
- Convex (backend serverless: base de datos en tiempo real y 
adjuntos, scheduled functions para recordatorios)
- Clerk (autenticación, multi‑tenancy por organización, roles por sucursal)
- Shadcn/ui + Tailwind CSS (UI responsiva y temática)
- Resend (emails transaccionales: confirmación de reserva, invitaciones,
  recordatorios)
- Vercel (deploy y preview environments)
