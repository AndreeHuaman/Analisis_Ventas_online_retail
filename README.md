# Dashboard de Análisis de Ventas y Seguimiento de Productos (Online Retail)

## 📊 Vista Previa del Dashboard
![Portada del Proyecto](dashboard_preview.png)

## 📋 Descripción del Problema
Este proyecto resuelve la necesidad de un negocio minorista de comercio electrónico que requería centralizar sus transacciones históricas para medir su salud financiera y realizar un seguimiento detallado de la rotación de sus productos.

## 🛠️ Pasos Técnicos Realizados
1. *Extracción y Limpieza (ETL):* Utilicé *Power Query* para transformar los datos crudos. Filtré cantidades negativas correspondientes a devoluciones, eliminé registros de clientes sin identificación (null) y convertí las fechas a formato cronológico correcto.
2. *Modelado de Datos:* Estructuré la información y creé métricas utilizando lenguaje *DAX* para optimizar el rendimiento del reporte.
3. *Visualización (UI/UX):* Diseñé una interfaz limpia orientada a la toma de decisiones ejecutivas.

## 🧮 Métricas Clave (DAX)
* *Ingresos Totales:* Total Revenue = SUMX(Principal, Principal[Quantity] * Principal[UnitPrice])
* *Unidades Vendidas:* Total Units = SUM(Principal[Quantity])
* *Total Pedidos:* Total Orders = DISTINCTCOUNT(Principal[InvoiceNo])
