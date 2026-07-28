# 📊 Business Intelligence — Ventas AdventureWorks 2015-2017
 
Este proyecto presenta un análisis integral del desempeño comercial de
**AdventureWorks**, documentando todo el ciclo de vida de los datos: desde la
**preparación y modelado (ETL en Power Query)** hasta la **visualización
estratégica en Power BI** orientada a la toma de decisiones comerciales.
 
## 🚲 Contexto de Negocio
 
AdventureWorks es una empresa dedicada a la venta de bicicletas, accesorios y
componentes de montaña, con operaciones en varios países. La dirección
comercial necesita entender cómo evolucionan sus ventas, qué tan rentable es
el negocio, qué productos y territorios impulsan los ingresos, y qué tanto le
están costando las devoluciones, para poder priorizar inversión, ajustar
precios y diseñar campañas de fidelización con datos y no con intuición.
 
A partir de 9 archivos fuente (ventas 2015-2017, clientes, productos,
devoluciones y territorios) se construyó un modelo de datos y un dashboard en
Power BI que traduce más de 55,000 registros de venta en indicadores
accionables para la toma de decisiones.
 
---
 
## 🧑‍💻 Tecnologías Utilizadas
 
- **Herramienta principal:** Power BI Desktop
- **ETL / Modelado:** Power Query (M), modelado relacional estrella
- **Lenguaje de cálculo:** DAX (medidas de ingresos, costos, utilidad, rentabilidad y tasa de devolución)
- **Fuente de datos:** CSV (dataset público AdventureWorks)
---
 
## 📐 Arquitectura del Pipeline (ETL & BI)
 
| Fase | Descripción |
|---|---|
| **Extract** | Carga de 9 archivos CSV (ventas 2015/2016/2017, clientes, productos, categorías, subcategorías, devoluciones y territorios) |
| **Transform** | Anexado de las 3 tablas de ventas en una sola tabla de hechos, validación de tipos de dato, conversión de fechas a `MM/DD/YYYY`, creación de tabla calendario |
| **Load** | Carga del modelo estrella al motor de Power BI (VertiPaq) |
| **Business Intelligence** | Medidas DAX + 8 visualizaciones estratégicas distribuidas en un dashboard ejecutivo |
 
---
 
## 🗄️ Datasets Utilizados
 
| Archivo | Descripción | Registros Aprox. |
|---|---|---|
| `AdventureWorks_Sales_2015/2016/2017.csv` | Detalle de líneas de venta por año (1/1/2015 – 30/6/2017) | 56,048 |
| `AdventureWorks_Returns.csv` | Devoluciones por producto y territorio | 1,809 |
| `AdventureWorks_Customers.csv` | Datos demográficos y de contacto de clientes | 18,148 |
| `AdventureWorks_Products.csv` | Catálogo de productos (costo, precio, atributos) | 293 |
| `AdventureWorks_Product_Subcategories.csv` / `_Categories.csv` | Jerarquía de producto | 37 / 4 |
| `AdventureWorks_Territories.csv` | Territorios de venta (región, país, continente) | 10 |
| `AdventureWorks_Calendar.csv` | Tabla calendario para análisis temporal | 912 días |
 
---
 
## 🔧 Transformaciones Realizadas
 
| Transformación | Detalle |
|---|---|
| **Anexado de ventas** | Consolidación de `Sales_2015`, `Sales_2016` y `Sales_2017` en una sola tabla de hechos |
| **Normalización de fechas** | Conversión de formato inglés a `MM/DD/YYYY` en `OrderDate`, `StockDate` y `ReturnDate` |
| **Validación de tipos** | Corrección de columnas numéricas y de texto mal tipadas |
| **Tabla calendario** | Creación de dimensión de tiempo (año, mes, día, día de la semana) para análisis temporal |
| **Modelo estrella** | Relación de la tabla de hechos `Sales` con Customers, Products (→ Subcategory → Category), Territories, Calendar y Returns |
 
![Modelo de datos](picture/modelado_datos.png)
 
---
 
## 📊 Resultados y Visualizaciones
 
| # | Pregunta de negocio | Insight | KPI |
|---|---|---|---|
| 1 | 📈 ¿Cómo evolucionaron las ventas 2015-2017? | Crecimiento sostenido de ingresos y unidades vendidas año a año | Ingresos: **S/ 24.91 mill.** |
| 2 | 💰 ¿Cuál es la rentabilidad del negocio? | Margen saludable de casi la mitad del ingreso convertido en utilidad | Rentabilidad: **41.97 %** · Utilidad: **S/ 10.46 mill.** |
| 3 | 🚵 ¿Qué productos/categorías generan más ingreso? | La línea *Mountain-200* lidera el top 10 (S/1.2 mill. c/u); *Bikes* concentra el 95% de las ventas | Categoría dominante: **Bikes (95%)** |
| 4 | 🌎 ¿Qué territorios crecen más? | EE.UU. y Australia concentran la mayor parte de los ingresos (S/ 7.94 mill. y S/ 7.42 mill.) | Top país: **United States** |
| 5 | 🔁 ¿Cuál es el impacto de las devoluciones? | Tasa de devolución baja en general, pero *Road 650 Red, 52* llega a 11.76% | Tasa de devolución: **2.17 %** |
| 6 | 🏆 ¿Quiénes son los clientes de mayor valor? | Jay Suri, Wendy Ortega y Franklin Xu encabezan el ranking de facturación (S/ 6.4 mil c/u) | Cantidad de órdenes: **84 mil** |
 
![Dashboard principal AdventureWorks](picture/dashboard.png)
 
---
 
## 💡 Insights de negocio
 
Este análisis no se queda en el reporte: convierte los datos transaccionales
en decisiones concretas que la dirección comercial de AdventureWorks puede
ejecutar de inmediato:
 
- **Diversificación de portafolio**: con el 95% de los ingresos concentrados en *Bikes*, el negocio está expuesto a un solo segmento. El dashboard permite cuantificar cuánto ingreso adicional podría capturarse impulsando *Accessories* y *Clothing*, reduciendo el riesgo de dependencia de una sola categoría.
- **Priorización de inversión por territorio**: al identificar que EE.UU. y Australia concentran ~62% de los ingresos, marketing y logística pueden priorizar presupuesto y stock hacia esos mercados en lugar de repartirlo de forma pareja.
- **Reducción de costos por devoluciones**: aislar que *Road 650 Red, 52* tiene una tasa de devolución de 11.76% (5x el promedio general) permite a control de calidad y compras enfocar la investigación en un producto puntual, en vez de auditar todo el catálogo.
- **Retención de cuentas clave**: el ranking de top clientes identifica a quiénes dirigir programas de fidelización de alto ROI, en lugar de campañas masivas indiferenciadas.
- **Seguimiento de rentabilidad en tiempo real**: al tener ingresos, costos y utilidad conectados a un modelo actualizable, la gerencia puede monitorear el margen (41.97%) por período, categoría o territorio sin depender de reportes manuales en Excel.
- **Base para análisis predictivo**: el modelo estrella y la tabla calendario ya construidos dejan el terreno listo para incorporar forecasting de ventas o de devoluciones como siguiente iteración del proyecto.
---
 
## ✅ Conclusiones y Recomendaciones
 
- El **95%** de las ventas provienen de la categoría *Bikes*; se recomienda diversificar o potenciar otras categorías.
- Fortalecer estrategias de fidelización para los clientes de mayor valor (Jay Suri, Wendy Ortega, Franklin Xu).
- Implementar controles y reducción de devoluciones, priorizando el producto *Road 650 Red, 52* (11.76%).
- Priorizar categorías y territorios con mayor margen.
- Incorporar análisis predictivo para mejorar la planificación comercial.
---
 
## 📁 Estructura del Repositorio
 
```
BI-Adventure-Works/
├── datasets/
│   ├── AdventureWorks_Calendar.csv
│   ├── AdventureWorks_Customers.csv
│   ├── AdventureWorks_Product_Categories.csv
│   ├── AdventureWorks_Product_Subcategories.csv
│   ├── AdventureWorks_Products.csv
│   ├── AdventureWorks_Returns.csv
│   ├── AdventureWorks_Sales_2015.csv
│   ├── AdventureWorks_Sales_2016.csv
│   ├── AdventureWorks_Sales_2017.csv
│   └── AdventureWorks_Territories.csv
├── picture/
│   ├── dashboard.png
│   └── modelado_datos.png
├── WE_PBIA_GRUPO_08_25022026.pbix         # Modelo + dashboard de Power BI
└── README.md
```
 
 
 
---
 
## ▶️ Cómo usar este proyecto
 
1. Clonar el repositorio  con los archivos .csv de `datasets/`
2. Abrir `WE_PBIA_GRUPO_08_25022026.pbix` con **Power BI Desktop**.
3. Si Power BI solicita la ruta de los archivos de origen, actualizar la ubicación de la carpeta `datasets/` en el editor de Power Query y refrescar el modelo.
---
 
## 👥 Autores

- Mendoza Granda, Juan Pablo

 