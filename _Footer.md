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
## Interfaz de usuario


