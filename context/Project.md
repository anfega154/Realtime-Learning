Proyecto propuesto
Plataforma de Gestión de Cursos y Eventos en Tiempo Real

Nombre del sistema:

Realtime Learning

Es una plataforma donde:

instructores crean cursos o eventos

usuarios se registran

el sistema procesa inscripciones

envía notificaciones en tiempo real

gestiona colas de espera

detecta fraude o spam en registros

cachea consultas frecuentes

procesa eventos de forma reactiva

Este proyecto te permite cubrir:

Protocolos
Framework
SQL
NoSQL
Concurrencia
Cloud
DevOps
Cache
Testing

Tecnologías del proyecto

Backend

Spring Boot

Spring WebFlux

Spring Security

JWT

Protocolos

REST

WebSocket (protocolo adicional)

Base de datos

PostgreSQL

DynamoDB

Cache

Redis

Mensajería

SQS

Cloud

LocalStack

Contenedores

Docker

Docker Compose

Orquestación (conceptual)

Kubernetes

Testing

JUnit

Mockito

TDD

Arquitectura del sistema

Flujo principal:

Cliente
↓
API Gateway (WebFlux)
↓
Course Service
↓
PostgreSQL

Cuando ocurre un evento:

Course Service
↓
Evento a SQS
↓
Lambda procesa
↓
Notification Service
↓
WebSocket notifica usuario

Datos analíticos:

Eventos
↓
DynamoDB

Cache:

Redis para cursos populares.

Módulos del sistema

1 API Gateway
2 Course Service
3 Enrollment Service
4 Notification Service
5 Fraud Detection Lambda

Historias de Usuario

Voy a dártelas como normalmente se documentan en proyectos ágiles.

HU1 Crear curso

ID: HU-001
Nombre: Crear curso

Como instructor
Quiero crear un curso o evento
Para permitir que los usuarios puedan registrarse.

Descripción

El instructor podrá registrar un curso con información básica que luego será consultada por los estudiantes.

Datos del curso

título

descripción

fecha

cupos

instructor

Criterios de aceptación

El sistema debe permitir registrar un curso.

El curso debe guardarse en PostgreSQL.

El sistema debe generar un evento COURSE_CREATED.

El evento debe enviarse a una cola SQS.

El evento debe guardarse también en DynamoDB para auditoría.

Validaciones

título obligatorio

cupos mayor a 0

fecha válida

HU2 Consultar cursos

ID: HU-002
Nombre: Consultar catálogo de cursos

Como usuario
Quiero consultar cursos disponibles
Para decidir a cuál registrarme.

Criterios de aceptación

El sistema debe devolver lista de cursos.

La información debe ser cacheada en Redis.

El TTL del cache debe ser de 5 minutos.

Si el dato existe en cache no se consulta PostgreSQL.

Patrón usado

Cache Aside Pattern.

HU3 Registrarse en un curso

ID: HU-003
Nombre: Registro a curso

Como usuario
Quiero registrarme a un curso
Para participar en el evento.

Flujo

Usuario envía solicitud
↓
Enrollment Service valida cupos
↓
Se ejecuta transacción en PostgreSQL
↓
Se genera evento USER_ENROLLED

Criterios de aceptación

El registro debe ejecutarse en una transacción ACID.

Si ocurre un error debe hacerse rollback.

Debe enviarse evento a SQS.

Debe notificarse al usuario.

Concepto evaluado

ACID

Atomicity
Consistency
Isolation
Durability

HU4 Notificación en tiempo real

ID: HU-004
Nombre: Notificación de inscripción

Como usuario
Quiero recibir notificación en tiempo real
Para confirmar que quedé inscrito.

Implementación

WebSocket.

Flujo

Evento inscripción
↓
Notification Service
↓
WebSocket
↓
Usuario recibe mensaje.

Mensaje
{
"event": "ENROLLMENT_CONFIRMED",
"courseId": "123"
}
HU5 Gestión de lista de espera

ID: HU-005
Nombre: Lista de espera

Como usuario
Quiero entrar en lista de espera
Si un curso está lleno.

Criterios

Si no hay cupos el usuario entra a lista de espera.

Cuando un cupo se libera se notifica automáticamente.

Se envía evento WAITLIST_PROMOTION.

HU6 Detección de fraude o spam

ID: HU-006
Nombre: Detección de registros sospechosos

Como sistema
Quiero analizar registros
Para detectar comportamiento sospechoso.

Implementación

Lambda que procesa eventos.

Evento
USER_ENROLLED
Reglas ejemplo

más de 5 registros en 1 minuto

múltiples cursos simultáneos

Si ocurre

Evento:

SUSPICIOUS_ACTIVITY
HU7 Autenticación de usuarios

ID: HU-007
Nombre: Autenticación

Como usuario
Quiero autenticarme
Para usar la plataforma.

Implementación

Spring Security + JWT.

Flujo

Login
↓
Generar JWT
↓
Consumir API

HU8 Auditoría de eventos

ID: HU-008
Nombre: Registro de eventos

Como sistema
Quiero guardar eventos
Para auditoría.

Implementación

DynamoDB.

Datos

eventId

type

timestamp

payload

Cómo este proyecto cubre TODA tu evaluación

Protocolos

REST + WebSocket

Framework

Spring Boot
Spring Security
JWT

SQL

PostgreSQL
Transacciones
ACID

Concurrencia

WebFlux
Event Loop
Mono / Flux

NoSQL

DynamoDB
CAP
BASE

Cloud

LocalStack
SQS
Lambda

DevOps

Docker
Kubernetes conceptos

Cache

Redis

Testing

TDD