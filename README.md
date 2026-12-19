# Parrilla el Refugio

**English** · [Español](#español)

## English

Website for Parrilla el Refugio, a grill restaurant in Cañada de Gómez (Santa Fe, Argentina). It was built as a demo to show the owner how his own website could work, with a digital menu and online bookings.

Customers see the menu from a QR code on the table and can book from their phone, while the restaurant does not have to learn any new tool: the booking arrives as a WhatsApp message.

**Main features**
- Home page with specialties, Google reviews, menu preview, photo gallery with lightbox and contact with map.
- Digital menu (`/menu`) with 19 products in 6 categories, search and sticky category bar.
- Four-step booking form (date, guests, time, details) validated with Zod in the browser and on the server.

**Status:** working demo; bookings are not stored in a database yet.

**Tech stack:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Motion, React Hook Form, Zod, Radix UI.

> The complete documentation (setup, architecture and details) is in Spanish below.

---

## Español

Sitio web para Parrilla el Refugio, una parrilla de Cañada de Gómez, Santa Fe (Av. Santa Fe 1901). Lo armé como demo para mostrarle al dueño cómo podría funcionar una web propia, con menú digital y reservas online, en lugar de depender solo de la ficha de Google Maps y de WhatsApp.

La idea es que el cliente vea la carta desde un QR en la mesa y pueda reservar desde el celular, y que el restaurante no tenga que aprender ninguna herramienta nueva: la reserva le llega como un mensaje de WhatsApp ya armado, al mismo número que figura en Google Maps.

> **Estado:** demo funcional. Las reservas todavía no se guardan en una base de datos (ver [Estado actual](#estado-actual-y-próximos-pasos)).

## Funcionalidades

### Home (`/`)

Hero a pantalla completa, especialidades de la casa, reseñas de Google, un adelanto del menú, galería de 12 fotos con lightbox (se navega con las flechas del teclado) y contacto con horarios y mapa embebido.

### Menú digital (`/menu`)

Pensado para abrirse desde el QR de cada mesa. Tiene 19 productos en 6 categorías, un buscador que filtra por nombre y descripción, y una barra de categorías fija que marca la sección visible mientras scrolleás (con `IntersectionObserver`).

### Reservas (`/reservas`)

Formulario en 4 pasos con indicador de progreso:

| Paso | Qué se elige | Detalle |
|---|---|---|
| 1. Fecha | Día de la reserva | Próximos 30 días |
| 2. Personas | Cantidad de comensales | De 1 a 8 |
| 3. Horario | Turno | 6 franjas entre las 20:00 y las 22:30, marcadas como disponible, últimos lugares o completo |
| 4. Datos | Nombre, apellido y WhatsApp; email y comentarios opcionales | Validados con Zod en el navegador y en el servidor |

Al confirmar se muestra un resumen con dos acciones: abrir WhatsApp con el mensaje de la reserva ya escrito y agregar el evento a Google Calendar (dura 2 horas y usa la dirección del local como ubicación).

### En todo el sitio

- Botón flotante de WhatsApp en todas las páginas.
- Navbar que pasa de transparente a fondo con blur al scrollear, y menú mobile a pantalla completa.
- `sitemap.xml` y `robots.txt` generados por Next, e ícono e imagen de Open Graph dibujados con `next/og`.
- Diálogos accesibles con Radix (foco atrapado, cierre con Escape), y las transiciones y animaciones CSS se anulan con `prefers-reduced-motion`.

## Stack

| Área | Tecnología |
|---|---|
| Framework | Next.js 16 (App Router) y React 19 |
| Lenguaje | TypeScript |
| Estilos | Tailwind CSS v4, con los tokens de diseño en `app/globals.css` |
| Animaciones | Motion |
| Formularios | React Hook Form + Zod |
| Componentes accesibles | Radix UI (`Dialog`, `Slot`) |
| Variantes de componentes | class-variance-authority, tailwind-merge y clsx |
| Íconos | Lucide React |
| Tipografías | Fraunces y Manrope, cargadas con `next/font` |

No hay base de datos ni servicios externos con credenciales. Las únicas integraciones son links: `wa.me` para WhatsApp, Google Calendar y el mapa embebido de Google Maps.

## Arquitectura

Las tres páginas se generan de forma estática en el build. Los componentes son Server Components por defecto y solo llevan `"use client"` los que necesitan estado o eventos del navegador: el wizard de reservas, el buscador del menú, la galería, la navbar y las animaciones.

Todo el contenido vive en `data/` (info del local, horarios, menú, galería y configuración de reservas), así que cambiar un precio o un horario no implica tocar componentes. La lógica que no es de UI está en `lib/`: el armado de links de WhatsApp y Google Calendar, el cálculo de fechas y el esquema de validación.

El flujo de una reserva es este:

```mermaid
sequenceDiagram
    actor Cliente
    participant Wizard as Wizard (cliente)
    participant Action as crearReservaAction (servidor)
    participant WA as WhatsApp

    Cliente->>Wizard: Elige fecha, personas y horario
    Cliente->>Wizard: Completa sus datos
    Wizard->>Wizard: Valida con datosClienteSchema
    Wizard->>Action: Envía la reserva (Server Action)
    Action->>Action: Valida de nuevo con reservaSchema
    Action-->>Wizard: { ok: true, reservaId }
    Wizard-->>Cliente: Resumen + botones de WhatsApp y Calendar
    Cliente->>WA: Abre wa.me con el mensaje armado
```

La validación se repite en el servidor porque una Server Action es un endpoint público: cualquiera puede llamarla con un POST armado a mano, sin pasar por el formulario.

## Estructura del proyecto

```
app/
  page.tsx              home
  menu/page.tsx         menú digital
  reservas/page.tsx     reservas
  layout.tsx            fuentes, metadata, navbar, footer y botón de WhatsApp
  globals.css           tema de Tailwind y estilos globales
  sitemap.ts, robots.ts, icon.tsx, opengraph-image.tsx
components/
  ui/                   botón, inputs, títulos de sección, botones de WhatsApp
  reservas/             wizard, un componente por paso y confirmación
  menu/                 buscador, tarjetas y adelanto del menú
  navbar/ hero/ experience/ specialty/ galeria/ contacto/ footer/
data/
  restaurante.ts        nombre, dirección, teléfono, horarios, reseñas
  menu.ts               categorías, productos y precios
  galeria.ts            fotos de la galería
  reservas.ts           horarios, límites y disponibilidad de prueba
lib/
  reservas/             schema (Zod), Server Action, fechas y link de Calendar
  whatsapp.ts           mensajes y links de WhatsApp
  site.ts               URL del sitio
  motion.ts, utils.ts
types/                  tipos compartidos
```

## Requisitos

- Node.js 20.9 o superior (es el mínimo que pide Next.js 16).
- npm.

## Instalación y ejecución

```bash
git clone https://github.com/EnzoDalmasso/ParrillaElRefugio.git
cd ParrillaElRefugio
npm install
npm run dev
```

El sitio queda en http://localhost:3000.

| Comando | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Build de producción |
| `npm run start` | Sirve el build de producción |
| `npm run lint` | ESLint |

### Variables de entorno

Son opcionales: el proyecto corre sin ningún `.env`. Si querés definirlas, copiá `.env.example` a `.env.local`.

| Variable | Uso | Valor por defecto |
|---|---|---|
| `NEXT_PUBLIC_SITE_URL` | URL base para la metadata, el sitemap y robots | `http://localhost:3000` |

En `.env.example` también están comentadas las variables de Supabase para cuando se conecte la base de datos. Hoy no se usan.

## Seguridad

- **Validación en el servidor:** `crearReservaAction` vuelve a validar todos los campos con Zod (formato de fecha y horario, personas entre 1 y 8, largo de los textos) y rechaza lo que no cumple.
- **Headers HTTP** configurados en `next.config.ts`: `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Strict-Transport-Security`, `Referrer-Policy` y `Permissions-Policy`. Además está desactivado el header `X-Powered-By`.
- **Sin credenciales en el repo:** los archivos `.env*` están en el `.gitignore` (salvo `.env.example`, que no tiene valores reales). El número de WhatsApp es el teléfono público del local.
- No hay login porque todavía no existe un panel de administración.

## Estado actual y próximos pasos

Lo que hoy es de prueba:

- **Reservas:** `crearReservaAction` valida y responde, pero no guarda nada. La disponibilidad de horarios se calcula a partir de la fecha, para que el mismo día muestre siempre lo mismo, y no refleja mesas reales. La reserva se concreta cuando el cliente manda el WhatsApp.
- **Contenido:** dirección, teléfono, rating y reseñas salen de la ficha de Google Maps (septiembre de 2026). Los precios del menú, los horarios completos y las fotos (de Unsplash) son de ejemplo hasta tener los reales.

Si el proyecto avanza, lo siguiente sería:

1. Guardar las reservas en una base de datos (pensaba en Supabase/PostgreSQL) y calcular la disponibilidad real desde ahí.
2. Un panel `/admin` para que el dueño vea las reservas y edite menú y horarios sin tocar código.
3. Avisarle al restaurante cuando entra una reserva, sin depender de que el cliente mande el mensaje.
4. Fotos propias del local.

## Autor

**Enzo Dalmasso**
[GitHub](https://github.com/EnzoDalmasso) · [Portfolio](https://porfolio-enzo-dalmasso.vercel.app/)
