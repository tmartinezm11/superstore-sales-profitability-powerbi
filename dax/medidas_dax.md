# 📐 Catálogo de Medidas DAX (`_Metrics`) — Superstore US

Todas las métricas del modelo se han centralizado en una tabla dedicada (`_Metrics`) siguiendo las mejores prácticas de modelado tabular, evitando columnas calculadas innecesarias en la tabla de hechos (`Inv_Sales`) y garantizando evaluación dinámica según el contexto de filtro.

---

## 1. Métricas Base de Ventas y Rentabilidad

```dax
// Facturación bruta total del periodo o selección activa

Ventas Totales = 
SUM(Inv_Sales[Sales])

// Beneficio neto acumulado tras costes y descuentos

Beneficio total = 
SUM(Inv_Sales[Profit])

// Margen operativo relativo sobre las ventas totales

Margen % = 
DIVIDE(
    [Beneficio total], 
    [Ventas Totales], 
    0
)

// Conteo único de órdenes de compra (evita duplicar pedidos con múltiples líneas de producto)

Total pedidos = 
DISTINCTCOUNT(Inv_Sales[Order ID])

// Ingreso medio generado por cada pedido único

Ticket Promedio = 
DIVIDE(
    [Ventas Totales], 
    [Total pedidos], 
    0
)

// Ventas del mismo periodo en el año inmediatamente anterior

Ventas Año Anterior = 
CALCULATE(
    [Ventas Totales], 
    SAMEPERIODLASTYEAR(Dim_Calendar[Date])
)

// Tasa de crecimiento interanual (YoY Growth %)

Crecimiento Ventas = 
DIVIDE(
    [Ventas Totales] - [Ventas Año Anterior], 
    [Ventas Año Anterior], 
    0
)
// Descuento promedio aplicado por línea de transacción

Descuento Promedio % = 
AVERAGE(Inv_Sales[Discount])

// Tiempo medio de entrega en días naturales desde la fecha de pedido hasta el envío

Dias Promedio Envio = 
AVERAGEX(
    Inv_Sales, 
    DATEDIFF(Inv_Sales[Order Date], Inv_Sales[Ship Date], DAY)
)