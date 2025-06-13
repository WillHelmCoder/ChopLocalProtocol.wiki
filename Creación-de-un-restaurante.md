
# 📄 Crear un Restaurante - JSON de Referencia

Este documento describe el formato JSON utilizado para crear un restaurante en el sistema de lealtad de **ChopLocal**.
EL json es tentativo pero nos da una idea de que va.

---

## 🧾 Ejemplo de JSON

```json
{
  "name": "Tacos El Patrón",
  "ownerId": "user-123e4567-e89b-12d3-a456-426614174000",
  "validated": false,
  "categories": ["mexican", "tacos", "casual"],
  "branches": [
    {
      "name": "Sucursal Centro",
      "validated": false,
      "location": {
        "address": "Av. Reforma 100, CDMX",
        "latitude": 19.4326,
        "longitude": -99.1332
      }
    },
    {
      "name": "Sucursal Roma",
      "validated": false,
      "location": {
        "address": "Calle Álvaro Obregón 150, CDMX",
        "latitude": 19.4172,
        "longitude": -99.1621
      }
    }
  ],
  "settings": {
    "referrerReward": 50,
    "refereeReward": 20,
    "cashbackPercentage": 10,
    "rewardsForVisits": [
      {
        "numberOfVisits": 5,
        "pointsReward": 30,
        "otherReward": "Bebida gratis"
      },
      {
        "numberOfVisits": 10,
        "pointsReward": 100,
        "otherReward": "Comida gratis"
      }
    ]
  }
}
```

---

## 🧱 Descripción de campos

| Campo                  | Tipo           | Descripción |
|------------------------|----------------|-------------|
| `name`                 | `string`       | Nombre del restaurante. |
| `ownerId`              | `uuid`         | ID del usuario dueño del restaurante. |
| `categories`           | `string[]`     | Categorías que describen el tipo de comida o experiencia. |
| `branches`             | `array`        | Lista de sucursales con nombre y ubicación. |
| `settings`             | `object`       | Configuraciones de lealtad para este restaurante. |
| `validated`             | `bool`       | Indica que choplocal ya validó que la sucursal o restaurante existe. |

---

## 📍 Campos obligados de `branches`

Cada sucursal debe incluir:

- `name`: Nombre de la sucursal.
- `location`:
  - `address`: Dirección física.
  - `latitude` / `longitude`: Coordenadas geográficas.

---

## 🎁 Detalles de `settings`

Las configuraciones permiten definir cómo se otorgan puntos:

| Campo                  | Tipo     | Significado |
|------------------------|----------|-------------|
| `referrerReward`       | `int`    | Puntos que gana quien recomienda a un nuevo cliente. |
| `refereeReward`        | `int`    | Puntos que gana el cliente nuevo por ser referido. |
| `cashbackPercentage`   | `int`    | Porcentaje de puntos ganados por cada compra. |
| `rewardsForVisits`     | `array`  | Bonificaciones por número acumulado de visitas. |

Cada objeto en `rewardsForVisits` incluye:

- `numberOfVisits`: Visita # en la que se activa la recompensa.
- `pointsReward`: Puntos adicionales otorgados.
- `otherReward`: Texto libre para premio no-puntual (ej. “Bebida gratis”).

---

## ✅ Reglas del sistema

- Todos los puntos acumulados son específicos por restaurante.
- Todas las sucursales son un solo restaurante y comparten las mismas configuraciones de recompensa.
- Las configuraciones se pueden cambiar posteriormente desde el panel de administración del restaurante y fectan todas las branches.
- Cada restaurante y cada branch deben ser validados por el equipo SOP de ChopLocal antes de activarse en el sistema.
-La validación la haremos nosotros de forma manual desde la base de datos para no desarrollar un módulo SOP de momento

---



