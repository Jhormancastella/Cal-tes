# Cal-tes

> Calculadora web para determinar el pago de electricidad de un apartamento con medidor individual (testigo), a partir del recibo total del inmueble.

## 🎯 ¿Qué hace?

Calcula el costo real que debe pagar un apartamento cuando el edificio tiene un único medidor general, pero cada unidad tiene su propio medidor de consumo. Usa la diferencia de lecturas (kWh), la tarifa por kWh, y suma cargos fijos y alumbrado público.

## 🚀 ¿Cómo usarla?

1. Ingresa el **valor total del recibo** de la empresa eléctrica.
2. Introduce la **lectura anterior** y **lectura actual** del medidor del apartamento (en kWh).
3. Indica el **valor por kWh** (aparece en el recibo).
4. Opcional: agrega **alumbrado público** y **cargo fijo**.
5. Haz clic en **"Calcular pago"**.
6. Revisa el desglose: consumo, subtotal, total a pagar, porcentaje y lo que resta para el edificio.

## 📝 Ejemplo rápido

| Campo               | Valor      |
|---------------------|------------|
| Recibo total        | $350.000   |
| Lectura anterior    | 90 kWh     |
| Lectura actual      | 140 kWh    |
| Valor kWh           | $542       |
| Alumbrado público   | $10.000    |

**Resultado:**  
- Consumo: 50 kWh → $27.100  
- Total apartamento: $37.100  
- Porcentaje del recibo: 10.6%  
- Restante para el edificio: $312.900

## ✨ Características

- Validaciones: lecturas negativas, consumo cero, superación del recibo total.
- Previsualización en vivo del consumo.
- Mensajes claros de error / éxito.
- Persistencia del último recibo (localStorage).
- Diseño responsive y barra de porcentaje.
- Botón para limpiar todo.

## 🛠️ Tecnología

HTML5, CSS3, JavaScript vanilla. Sin dependencias externas.

## 📄 Licencia

Uso libre. Modifica según necesites.
