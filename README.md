# Reservas para eventos · backend SOAP

![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![SOAP](https://img.shields.io/badge/servicio-SOAP%20%2B%20WSDL-0B5CAD)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Sequelize-4169E1?logo=postgresql&logoColor=white)

**Servicio web SOAP que administra eventos y reservas, con un contrato WSDL y los datos en PostgreSQL.**

[Frontend en Next.js](https://github.com/Jairo-Andres/Taller2_ArquisoftFront) · [Video de la demo](https://youtu.be/ykNY49uMCLs) · [Correrlo](#correrlo) · [Operaciones](#operaciones) · [English](#english)

![Pantalla de eventos del frontend, que consume este servicio](docs/img/eventos.webp)

## Cómo funciona

```mermaid
flowchart LR
    N[Frontend<br/>Next.js] -->|XML por HTTP| S[Servicio SOAP<br/>/wsdl]
    P[Postman o SoapUI] -->|XML por HTTP| S
    S --> Q[Sequelize]
    Q --> D[(PostgreSQL)]
```

## Correrlo

Necesitas Node.js 18 o superior y PostgreSQL.

```bash
git clone https://github.com/Jairo-Andres/Taller2_ArquisoftBack.git
cd Taller2_ArquisoftBack
npm install
createdb -U postgres gestion_eventos
node index.js
```

La conexión está en [`config/db.js`](config/db.js): base `gestion_eventos` en `localhost`, usuario `postgres`. Cambia ahí la contraseña por la tuya. Las tablas se crean solas al arrancar.

El servicio queda en `http://localhost:3001/wsdl` y su contrato en <http://localhost:3001/wsdl?wsdl>.

## Operaciones

| Operación | Qué hace | Datos |
|---|---|---|
| `createEvent` | Crea un evento | `title`, `date`, `location`, `availableSeats` |
| `getEvents` | Lista los eventos con cupo | — |
| `updateEvent` | Edita un evento | `eventId` y lo que cambie |
| `deleteEvent` | Elimina un evento | `eventId` |
| `makeReservation` | Reserva cupos y los descuenta del evento | `name`, `email`, `seats`, `eventId` |
| `getRegistrations` | Lista las reservas de un evento | `eventId` |
| `updateRegistration` | Edita una reserva | `id` y lo que cambie |
| `deleteRegistration` | Elimina una reserva | `id` |

```bash
curl http://localhost:3001/wsdl -H 'Content-Type: text/xml' -d '
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:tns="http://localhost:3001/wsdl">
  <soapenv:Body>
    <tns:createEvent>
      <title>Feria de ciencias</title>
      <date>2024-10-12</date>
      <location>Auditorio Central</location>
      <availableSeats>120</availableSeats>
    </tns:createEvent>
  </soapenv:Body>
</soapenv:Envelope>'
```

## Estructura

```
index.js             Arranque, CORS y conexión
config/db.js         Conexión a PostgreSQL
models/              Evento y reserva
soap/soapService.js  Operaciones y contrato WSDL
```

El documento de investigación (`.docx`) y la presentación (`.pdf`) explican las tecnologías asignadas e incluyen los diagramas C4.

## Autoría

Taller 2 de Arquitectura de Software, Pontificia Universidad Javeriana, 2024. Lo hicimos **Isabella Blanco** y **Jairo Andrés Sierra Combariza**.

## Límites conocidos

- Eliminar o editar una reserva no devuelve ni ajusta los cupos del evento.
- La reserva no usa una transacción: dos simultáneas podrían pasarse del cupo.
- No hay inicio de sesión ni pruebas automáticas, y la contraseña de la base está escrita en el código.
- Las dependencias son de 2024 y `npm audit` avisa de vulnerabilidades. Es un proyecto de estudio, no para producción.

## English

SOAP web service for events and bookings, with a WSDL contract and PostgreSQL storage. It powers a separate [Next.js frontend](https://github.com/Jairo-Andres/Taller2_ArquisoftFront).

- **Stack:** Node.js, Express, `soap`, Sequelize and PostgreSQL.
- **Team:** Isabella Blanco and Jairo Andrés Sierra Combariza. University workshop, 2024.
