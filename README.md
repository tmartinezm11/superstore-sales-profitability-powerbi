# 📊 Diagnóstico de Rentabilidad y Optimización Comercial — Superstore US (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query%20M-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data Modeling](https://img.shields.io/badge/Star%20Schema-1B365D?style=for-the-badge)

> **Análisis integral de ventas, márgenes, política de descuentos y eficiencia logística** sobre 9.994 transacciones de retail en Estados Unidos (2014–2017), diseñado bajo arquitectura de **Modelo Estrella** para identificar fugas de rentabilidad y proponer acciones con impacto financiero cuantificado.

---

## 🎥 Demo Interactiva del Dashboard

> 💡 *Nota al subir a GitHub: Arrastra aquí directamente el archivo `video_1.mp4` en el editor web de GitHub para que se renderice el reproductor interactivo, o explora el informe completo en PDF:*  
> 📄 **[Ver Informe Completo de 3 Páginas en PDF](assets/01_resume_ejecutivo_rentabilidad_descuentos_geografia_logistica.pdf)**

---

## 🎯 Contexto y Problema de Negocio

Durante el periodo 2014–2017, la división retail de Superstore US alcanzó una facturación acumulada de **$2,30 mill.** con un crecimiento interanual destacado (**+46,88%** en 2017 frente a 2014). Sin embargo, el beneficio neto total se situó en **$286,40 mil**, manteniendo un **margen global del 12,47%** sobre **5.009 pedidos** procesados[cite: 4, 6].

El objetivo de este proyecto es responder a cuatro preguntas críticas de dirección operativa:
1. **Descuentos:** ¿A partir de qué porcentaje de descuento promedio las líneas de producto entran en pérdidas?
2. **Mix de producto:** ¿Qué categorías y subcategorías sostienen el beneficio real y cuáles destruyen margen?
3. **Geografía:** ¿Qué estados lideran la rentabilidad nacional y cuáles concentran el déficit?
4. **Logística:** ¿Cómo impacta cada modalidad de envío (*Ship Mode*) en los tiempos de entrega y el margen operativo?

---

## 🏗️ Arquitectura de Datos y Proceso ETL (Enfoque SQL $\rightarrow$ BI)

En lugar de conectar una tabla plana directamente a los visuales, se aplicó normalización relacional en **Power Query (Lenguaje M)** para construir un **Modelo Estrella (*Star Schema*)** limpio, escalable y libre de redundancias:

* **Tabla de Hechos (`Inv_Sales` — 9.994 filas exactas):** Centraliza las claves foráneas (`Order Date`, `Customer ID`, `Product ID`, `Geo_ID`), atributos transaccionales (`Order ID`, `Ship Date`, `Ship Mode`) y métricas cuantitativas (`Sales`, `Quantity`, `Discount`, `Profit`)[cite: 3].
* **Dimensiones (`Dim_*`):**
  * `Dim_Calendar`: Tabla de fechas continua (`Date`, `Año`, `Año-Mes`, `Mes`, `Mes Corto`) marcada como tabla de fechas oficial[cite: 3].
  * `Dim_Products`: Catálogo normalizado (`Product ID`, `Category`, `Sub-Category`, `Product Name`)[cite: 3].
  * `Dim_Clients`: Maestro de clientes (`Customer ID`, `Customer Name`, `Segment`)[cite: 3].
  * `Dim_Geography`: Jerarquía territorial (`Geo_ID`, `Geo_Key`, `Country`, `Region`, `State`, `City`, `Postal Code`) con categorización geográfica explícita para precisión cartográfica[cite: 3].
* **Integridad Referencial y Claves Subrogadas:** Para evitar duplicidad de registros en los cruces (*joins*) por ciudades homónimas en distintos estados, se generó una clave compuesta normalizada (`Geo_Key`) y un índice único (`Geo_ID`) mediante `Table.Buffer`, garantizando relaciones `1:*` estrictas[cite: 3].

![Modelo Estrella](assets/00_star_schema.png)

---

## 📐 Métricas y Lógica DAX (`_Metrics`)

Todas las medidas se centralizaron en una tabla dedicada `_Metrics` siguiendo buenas prácticas de organización y separación de responsabilidades[cite: 3]:

| Métrica | Fórmula DAX | Propósito de Negocio |
| :--- | :--- | :--- |
| **Ventas Totales** | `SUM(Inv_Sales[Sales])` | Facturación bruta del periodo seleccionado[cite: 3, 4]. |
| **Beneficio total** | `SUM(Inv_Sales[Profit])` | Resultado neto tras costes y descuentos[cite: 3, 4]. |
| **Margen %** | `DIVIDE([Beneficio total], [Ventas Totales], 0)` | Rentabilidad relativa sobre ventas. |
| **Total pedidos** | `DISTINCTCOUNT(Inv_Sales[Order ID])` | Volumen real de órdenes únicas (`5.009` pedidos totales)[cite: 3, 6]. |
| **Ventas Año Anterior** | `CALCULATE([Ventas Totales], SAMEPERIODLASTYEAR(Dim_Calendar[Date]))` | Base comparativa interanual (*Time Intelligence*)[cite: 3]. |
| **Crecimiento Ventas** | `DIVIDE([Ventas Totales] - [Ventas Año Anterior], [Ventas Año Anterior], 0)` | Tasa de crecimiento interanual (`46,88%`)[cite: 4]. |
| **Descuento Promedio %** | `AVERAGE(Inv_Sales[Discount])` | Presión promocional media aplicada[cite: 3, 5]. |
| **Dias Promedio Envio** | `AVERAGEX(Inv_Sales, DATEDIFF(Inv_Sales[Order Date], Inv_Sales[Ship Date], DAY))` | Eficiencia operativa entre pedido y despacho (`3,96` días de media)[cite: 3, 6]. |

---

## 🔍 Hallazgos Clave (*Insights*)

### 1. Política de descuentos destructiva a partir del 20%
* El análisis de dispersión demuestra que **a partir de un 20% de descuento promedio, las líneas entran sistemáticamente en pérdidas**[cite: 5].
* El Top 10 de productos con mayores pérdidas netas acumula **$120,88 mil** en ventas con descuentos agresivos de entre el **40% y el 70%**, generando una pérdida neta conjunta de **-$29,46 mil** (**-24,37% de margen**), encabezados por *Cubify CubeX 3D Printer Double Head Print* (**-$8,88 mil**, -80,00% de margen)[cite: 5].

### 2. La paradoja de *Furniture* y subcategorías deficitarias
* **Technology** lidera el beneficio neto mientras que **Furniture** factura un volumen similar pero apenas deja margen[cite: 4].
* A nivel de subcategoría, **Copiers**, **Phones** y **Accessories** encabezan la rentabilidad, mientras que tres subcategorías (**Tables**, **Bookcases** y **Supplies**) destruyen **$22,4K** de beneficio neto[cite: 5].
* Por segmento de cliente, **Consumer** concentra el **50,56%** de la facturación total, seguido de **Corporate** (**30,74%**) y **Home Office** (**18,70%**)[cite: 4].

### 3. Concentración geográfica de pérdidas y eficiencia logística
* **California** y **New York** lideran el beneficio nacional, mientras que **5 estados deficitarios** (**Texas**, **Ohio**, **Pennsylvania**, **Illinois** y **North Carolina**) restan **$78,4K** al resultado global[cite: 6].
* En logística, **Standard Class** mueve el **59,77%** de los pedidos (**2.994** órdenes) con una media de **5,01 días** de entrega y un margen del **12,08%**, mientras que **First Class** entrega en **2,18 días** (menos de la mitad de tiempo) logrando el mayor margen operativo (**13,93%**)[cite: 6].

---

## 💡 Recomendaciones Estratégicas e Impacto Estimado

1. **Establecer un tope de descuento automático del 20%:** Bloquear en el sistema comercial cualquier descuento superior al 20% sin aprobación expresa de dirección[cite: 5].
2. **Renegociar costes y política promocional en *Tables* y *Bookcases*:** Revisar precios base y proveedores en *Furniture* para frenar la erosión de **$22,4K** en subcategorías deficitarias[cite: 4, 5].
3. **Auditar las campañas comerciales regionales:** Intervenir los topes de descuento y tarifas de envío en Texas, Ohio, Pennsylvania, Illinois y North Carolina para recuperar hasta **$78,4K** en beneficio regional[cite: 6].
4. **Potenciar *First Class* en pedidos de alto valor:** Aprovechar su rentabilidad superior (**13,93%**) y rapidez (**2,18 días**) frente al envío estándar[cite: 6].

---

## 📁 Estructura del Repositorio

```text
superstore-sales-profitability-powerbi/
├── assets/
│   ├── 00_star_schema.png
│   ├── 01_resume_ejecutivo_rentabilidad_descuentos_geografia_logistica.pdf
│   └── 02_demo_dashboard.mp4
├── powerbi/
│   └── 01_superstore_dashboard.pbix
├── data/
│   └── Sample - Superstore.csv
├── dax/
│   └── medidas_dax.md
├── video_1.mp4
└── README.md

## 👤 Autor

**Toni Martínez** — *Junior Cybersecurity & Data Analyst | SQL • Power BI • DAX • Power Query*  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tonimartinezmartinez/) [![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/tmartinezm11)