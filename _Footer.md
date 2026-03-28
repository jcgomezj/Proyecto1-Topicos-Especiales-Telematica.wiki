# 🧩 Versión Actual - Monolito

## 📌 Descripción

Actualmente, el sistema se encuentra implementado como un monolito, en el cual todos los módulos funcionales están integrados en una única aplicación.

Esto incluye:

- Autenticación (Auth)
- Gestión de usuarios
- (Próximamente) grupos y mensajería

---

## 🎯 Objetivo del monolito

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