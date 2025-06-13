
# 🧾 Protocolo de Canje de Promociones por Visitas - ChopLocal

Este documento describe el proceso para aplicar promociones automáticas basadas en el número de visitas acumuladas por un usuario en un restaurante afiliado.

---

## 🎯 Objetivo

Aplicar recompensas personalizadas (como puntos o productos) cuando un usuario alcanza cierto numero de visitas en un restaurante específico.

---

## ✅ Condiciones para que una visita cuente

- El usuario debe **identificarse** al llegar (por QR, código, email, etc.).
- Debe realizar un consumo y pagar su cuenta.
- Solo se puede registrar **una visita por cuenta**.
- En este caso **solo puede haber una visita por día**. Pero en el cashback normal, aplica por cuenta pagada, Como liverpool
- Cada cuenta solo puede ser registrada por **una persona**.

---

## 🔄 Flujo del proceso

### 1. Check-in del Usuario

- El usuario se identifica al llegar.
- El restaurante inicia un **check-in** a través del sistema.

### 2. Evaluación de elegibilidad

- El sistema verifica:
  - Número de visitas previas del usuario a ese restaurante.
  - Si existe una recompensa asociada a la próxima visita (`RewardsForVisit`).
  - Si la cuenta ya ha sido utilizada para otro usuario.

### 3. Presentación de recompensa

- Si hay una promoción disponible, el sistema muestra:
  - Descripción del beneficio (`otherReward`).
  - Puntos extra que recibirá (`pointsReward`).
  - Opción para marcar como "aplicada".

### 4. Aplicación de la recompensa

- El personal del restaurante marca la recompensa como **"aplicada"**.
- El usuario recibe su producto o beneficio en ese momento.
- Se registra la visita, puntos acumulados y si se activó una recompensa.

---

## 📘 Estructura de Registro

Cada evento de visita con promoción debe guardar:

| Campo                  | Tipo     | Descripción |
|------------------------|----------|-------------|
| `userId`               | `uuid`   | Usuario que realizó la visita. |
| `restaurantId`         | `uuid`   | Restaurante visitado. |
| `branchId`             | `uuid`   | Sucursal específica. |
| `visitNumber`          | `int`    | Número acumulado de visitas. |
| `rewardApplied`        | `bool`   | Si se aplicó una recompensa. |
| `rewardDetails`        | `object` | Información de la recompensa (opcional). |
| `ticketNumber`         | `string` | Número de cuenta/ticket validado. |
| `totalSpent`           | `decimal`| Monto total de consumo. |

---

## 🚫 Restricciones

- El beneficio no se puede aplicar si el usuario no consume.
- Solo se puede registrar un check-in por ticket.
- El sistema debe prevenir que el mismo ticket se use por múltiples usuarios.

---

## 🧠 Notas adicionales

- Las reglas de recompensas (`RewardsForVisit`) se definen por restaurante.
- Las promociones pueden ser acumulativas (puede haber una recompensa en visita 5, 10, 15, etc.).
- El beneficio puede ser puntos, productos gratis o cashback.

---

## 🚀 Endpoint sugerido

`POST /api/checkin`

Cuerpo:
```json
{
  "userId": "user-xyz",
  "restaurantId": "rest-123",
  "branchId": "branch-456",
  "ticketNumber": "F-9823",
  "totalSpent": 450.00
}
```

Respuesta:
```json
{
  "visitNumber": 5,
  "rewardAvailable": true,
  "rewardApplied": true,
  "reward": {
    "pointsReward": 30,
    "otherReward": "Bebida gratis"
  }
}
```

---
