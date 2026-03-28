#  Versión Actual - Monolito

##  Descripción

Actualmente, el sistema se encuentra implementado como un monolito, en el cual todos los módulos funcionales están integrados en una única aplicación.

Esto incluye:

- Autenticación (Auth)
- Gestión de usuarios
- (Próximamente) grupos y mensajería

---

##  Objetivo del monolito

El objetivo de esta fase es:

- Validar la lógica del negocio
- Implementar funcionalidades base
- Reducir complejidad inicial
- Preparar el sistema para futura descomposición

---

## Estructura

El sistema está organizado por módulos:

- auth
- user
- (futuro) group
- (futuro) messaging

---

##  Limitaciones

- No escalable horizontalmente
- Alto acoplamiento
- Dependencia de una sola base de datos

---

#  Arquitectura Objetivo - Microservicios

El sistema evolucionará hacia una arquitectura distribuida basada en microservicios.

---

##  Servicios definidos

- Auth Service
- User Service
- Group Service
- Messaging Service
- File Service

---

##  Comunicación

- REST → Cliente
- gRPC → interna
- Kafka/RabbitMQ → eventos

---

##  Beneficios

- Escalabilidad
- Desacoplamiento
- Tolerancia a fallos

---

#  Plan de Migración

##  Estrategia

Se adoptará una migración progresiva desde el monolito hacia microservicios.

---

##  Fases

### Fase 1
- Monolito funcional

### Fase 2
- Separación lógica de módulos

### Fase 3
- Extracción de servicios:
  - auth-service
  - user-service

### Fase 4
- Implementación de mensajería y gRPC

---

##  Técnica

- Strangler Pattern
- Separación por dominios

## Diagrama C4
<img width="1434" height="438" alt="image" src="https://github.com/user-attachments/assets/ce3faf52-83b6-4d3f-99bf-bfea2b120645" />
---


##  Interfaz de Usuario

<img width="900" height="900" alt="image" src="https://github.com/user-attachments/assets/92e0efe0-b4f5-4675-87a6-242db8f5ee15" />


##  Descripción General

La interfaz de usuario de GroupsApp permite la interacción en tiempo real entre usuarios dentro de grupos de conversación, siguiendo un modelo similar a aplicaciones modernas de mensajería como Whatsapp.

---

##  Estructura de la Interfaz

La interfaz está compuesta por tres secciones principales:

###  Panel lateral izquierdo (Grupos)

- Lista de grupos disponibles
- Botón para crear nuevos grupos
- Selección activa del grupo actual

Esto permite al usuario navegar entre diferentes conversaciones de manera rápida.

---

###  Área central (Chat)

- Visualización de mensajes del grupo seleccionado
- Diferenciación entre mensajes enviados y recibidos
- Información del remitente (nombre del usuario)
- Timestamp de cada mensaje
- Soporte para contenido multimedia (imágenes)

---

###  Panel inferior (Entrada de mensaje)

- Campo de texto para escribir mensajes
- Botón de envío
- Opción de adjuntar archivos

---

###  Panel lateral inferior (Miembros)

- Lista de usuarios conectados
- Indicador de estado (online/offline)

---

##  Funcionalidades Evidenciadas

A partir de la interfaz se puede evidenciar que el sistema soporta:

- Comunicación en tiempo real
- Manejo de múltiples usuarios en un grupo
- Persistencia de mensajes
- Envío de archivos multimedia
- Identificación del estado de entrega (doble check)

---

##  Relación con la Arquitectura

Esta interfaz actúa como cliente del sistema, consumiendo los endpoints del backend (monolito) mediante API REST.

En futuras versiones, esta misma interfaz podrá interactuar con múltiples microservicios sin necesidad de cambios significativos, gracias al desacoplamiento del backend.


