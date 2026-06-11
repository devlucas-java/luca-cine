# 🎬 Luca Cine

Sistema backend para gestión de eventos cinematográficos y reserva de asientos en tiempo real.

Luca Cine es una plataforma desarrollada con Java 26 y Spring Boot que permite a administradores crear eventos cinematográficos, gestionar salas y configurar la cantidad de asientos disponibles. Los usuarios pueden consultar funciones, seleccionar asientos y realizar reservas con actualización en tiempo real.

El objetivo principal del proyecto es estudiar sistemas concurrentes, comunicación en tiempo real, gestión de reservas y arquitecturas backend escalables.

## 🚀 Características

### Administración

* Crear películas.
* Crear eventos y funciones.
* Configurar salas y cantidad de asientos.
* Gestionar horarios y fechas.
* Visualizar reservas realizadas.
* Administrar disponibilidad de funciones.

### Usuarios

* Consultar películas disponibles.
* Buscar películas por título o descripción.
* Visualizar funciones disponibles.
* Seleccionar asientos.
* Reservar entradas.
* Recibir actualizaciones en tiempo real.

---

## ⚡ Reserva de Asientos en Tiempo Real

El sistema utiliza WebSocket para sincronizar el estado de los asientos entre todos los usuarios conectados.

Cuando un usuario selecciona un asiento:

* El asiento queda bloqueado temporalmente.
* Los demás usuarios visualizan inmediatamente el cambio.
* Se evita la doble reserva.
* El estado se sincroniza en tiempo real mediante WebSocket.

Redis se utiliza para almacenar bloqueos temporales con expiración automática.

Ejemplo:

```text
seat:event:15:A12
TTL: 5 minutos
```

Si el usuario no completa la compra dentro del tiempo establecido, el asiento vuelve a estar disponible automáticamente.

---

## 🔍 Búsqueda de Películas

La búsqueda se implementa utilizando PostgreSQL Full Text Search.

Se indexan campos como:

* Título
* Descripción
* Género

Esto permite realizar búsquedas rápidas sin necesidad de introducir motores externos como Elasticsearch, reduciendo la complejidad de la infraestructura y manteniendo un rendimiento adecuado para el volumen esperado de datos.

Ejemplos:

```text
Batman
Acción
Ciencia ficción
```

---

## 🏗️ Arquitectura

El proyecto sigue principios de Arquitectura Hexagonal para mantener una separación clara entre dominio, aplicación e infraestructura.

```text
Controller
    ↓
Application
    ↓
Domain
    ↓
Infrastructure
```

### Estructura

```text
src
├── application
├── domain
├── infrastructure
│   ├── persistence
│   ├── security
│   ├── websocket
│   ├── cache
│   └── config
└── shared
```

---

## 🛠️ Tecnologías

### Backend

* Java 26
* Spring Boot 3
* Spring Security
* Spring Data JPA
* WebSocket
* STOMP

### Base de Datos

* PostgreSQL
* PostgreSQL Full Text Search

### Cache y Tiempo Real

* Redis
* WebSocket

### Seguridad

* JWT Authentication
* Argon2 Password Hashing
* Role-Based Access Control (RBAC)

### Testing

* JUnit 5
* Mockito

### DevOps

* Docker
* Docker Compose
* Nginx

---

## 👥 Roles

### ADMIN

* Crear películas.
* Crear eventos.
* Configurar salas.
* Gestionar asientos.
* Consultar reservas.

### USER

* Consultar películas.
* Buscar funciones.
* Seleccionar asientos.
* Reservar entradas.

---

## 📡 Eventos WebSocket

### Asiento Bloqueado

```json
{
  "eventId": 15,
  "seatNumber": "A12",
  "status": "LOCKED"
}
```

### Reserva Confirmada

```json
{
  "eventId": 15,
  "seatNumber": "A12",
  "status": "RESERVED"
}
```

### Asiento Liberado

```json
{
  "eventId": 15,
  "seatNumber": "A12",
  "status": "AVAILABLE"
}
```

---

## 🔒 Prevención de Doble Reserva

Para evitar que dos usuarios compren el mismo asiento simultáneamente:

1. El usuario selecciona un asiento.
2. Redis crea un bloqueo temporal.
3. WebSocket notifica a todos los clientes.
4. Si la compra se confirma, la reserva se almacena en PostgreSQL.
5. Si el tiempo expira, Redis elimina automáticamente el bloqueo.

---

## 📚 Objetivos del Proyecto

* Sistemas en tiempo real.
* Programación concurrente.
* Arquitectura Hexagonal.
* Gestión de reservas.
* Bloqueos distribuidos con Redis.
* PostgreSQL Full Text Search.
* Comunicación mediante WebSocket.
* Seguridad con JWT y Argon2.
* Testing automatizado.

---

## 📄 Licencia

Proyecto desarrollado con fines educativos y de demostración de conocimientos en desarrollo backend utilizando Java, Spring Boot y tecnologías de sistemas en tiempo real.
