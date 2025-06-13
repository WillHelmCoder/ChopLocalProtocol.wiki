
# 🎯 Protocolo de Canje y Acumulación de Puntos - ChopLocal

Este documento define el protocolo para **acumular** y **canjear puntos** en el sistema de lealtad de **ChopLocal**, estas operaciones son realizadas por los administradores o dueños de restaurante con la participación de los usuarios solo identificandose.

---

## 🧾 Principios Generales

- **Valor de los puntos:** 1 punto = 1 unidad monetaria (peso o dólar, según región).
- **Identificación del usuario:** El usuario se identifica al momento de redimir o acumular puntos (por QR, código, email, etc.).
- **El canje lo autoriza el dueño del restaurante**, no el cliente.

---

## 🟢 Acumulación de Puntos

El usuario se basa en el ticket o número de cuenta. El sistema calcula los puntos a otorgar con base en el porcentaje configurado por el restaurante (`cashbackPercentage`).

### 📤 Proceso de acumulación:

1. El usuario proporciona:
   - Número de cuenta o ticket.
   - Total de consumo.

2. El sistema:
   - Calcula puntos = `total * (cashbackPercentage / 100)`.
   - Registra una `Visit`.
   - Suma los puntos al `UserBalance`.

### ✅ Ejemplo

| Total de consumo | Cashback (%) | Puntos otorgados |
|------------------|---------------|-------------------|
| $500             | 10%           | 50 puntos         |

---

## 🔁 Canje de Puntos

El usuario solicita redimir puntos. El dueño del restaurante valida y autoriza el canje.

### 📤 Proceso de redención:

1. El usuario proporciona:
   - Número de cuenta o ticket.
   - Total de la cuenta.
   - Cantidad de puntos que desea redimir.

2. El sistema:
   - Verifica si tiene suficientes puntos acumulados en ese restaurante.
   - Calcula el **nuevo total a pagar**:  
     `totalAPagar = total - puntosRedimidos`
   - Aplica **cashback solo sobre el monto pagado en dinero**, no sobre los puntos.

3. El sistema:
   - Resta los puntos usados del `UserBalance`.
   - Otorga puntos nuevos solo sobre la parte en efectivo.

---

### ✅ Ejemplo de redención

| Total de cuenta | Puntos usados | Total en efectivo | Cashback (%) | Nuevos puntos ganados |
|------------------|----------------|-------------------|---------------|------------------------|
| $500             | 200            | $300              | 10%           | 30 puntos              |

---

## 🧾 Registro del Canje

## 🚫 Restricciones

- El usuario **no puede redimir más puntos de los que tiene** en ese restaurante.
- No se permite redención parcial en múltiples restaurantes.
- No se permite cashback sobre el total original, solo sobre el pago real en dinero.
- Una cuneta solo se puede aplicar a un monedero. En mesas de muchas personas, tendrian que dividir la cuenta para que cada quien reciba sus puntos.

---

## 🧠 Recomendación

El sistema deberá poder enviar un corte de caja en excel que ayude al restaurante  ver las cuentas afectadas durante  operación para validar.

---
