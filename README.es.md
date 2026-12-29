# Análisis de Ventas de Classic Models con SQL y Power BI

**Español** | [English](README.md)

![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-JOINs%20%C2%B7%20CTEs%20%C2%B7%20Window%20Functions-336791)

![Resumen del dashboard de Classic Models](images/dashboard-resumen.png)

Análisis end-to-end de la base de datos de ejemplo **Classic Models** (un distribuidor de modelos a escala): exploración y limpieza en **MySQL**, seguido de un dashboard interactivo en **Power BI**. El proyecto cubre ingresos por **$9.60M** en 326 pedidos, líneas de producto, concentración de clientes, estacionalidad, desempeño de entregas y problemas de calidad de datos.

---

## Problema de negocio y KPIs

El distribuidor quiere una vista clara de dónde vienen los ingresos, quiénes son sus mejores clientes, cómo se comporta la demanda estacional y si la operación entrega a tiempo.

| KPI | Por qué importa |
|---|---|
| Ingresos, pedidos, clientes activos | Tamaño del negocio y actividad de clientes |
| Ingresos por línea de producto | Foco del portafolio y planificación de inventario |
| Concentración de clientes (share top 10) | Riesgo de cuenta y gestión de cuentas clave |
| Estacionalidad de pagos | Flujo de caja y planificación de inventario para Q4 |
| Días entre pedidos | Cadencia de recompra y riesgo de churn |
| Entregas tardías | Desempeño del nivel de servicio |

**Datos:** base de datos de ejemplo Classic Models de 8 tablas (customers, orders, orderdetails, products, productlines, payments, employees, offices). El script de la base **no está incluido**; se enlaza desde su fuente original abajo.

---

## Resultados principales

| Métrica | Valor |
|---|---:|
| Ingresos del dashboard | **$9.60M** |
| Pedidos / clientes activos | **326 / 98** (de 122 clientes totales) |
| Clientes sin pedidos | **24 (~20%)** |
| Top 3 líneas de producto | **~70.5%** de los ingresos |
| Línea Classic Cars | **~40%** ($3.85M) |
| Cliente principal (Euro+ Shopping Channel) | **8.55%** de los ingresos |
| Top 10 clientes | **27.9%** de los ingresos |
| Crecimiento de pagos 2003 → 2004 | **+32.7%** |
| Participación nov–dic en pagos | **~47%** (2003) y **~39%** (2004) |
| Entregas tardías | **1 de 312 pedidos enviados (0.32%)** — pedido 10165, 56 días tarde |
| Promedio de días entre pedidos de un cliente | **~211 días** (mediana 224) |

---

## Hallazgos y recomendaciones

### Ingresos y mezcla de productos

- **Classic Cars ≈ 40%** de los ingresos; **Vintage Cars 18.7%** y **Motorcycles 11.7%** llevan al top 3 a **~70.5%**. **Trains** es la línea más pequeña con **~2%**.
- **Recomendación:** proteger stock y margen en las tres líneas principales; revisar la gama de Trains para racionalizarla o hacer marketing de nicho.

### Clientes y cuentas

- **Euro+ Shopping Channel (8.55%)** y **Mini Gifts Distributors (6.16%)** son las cuentas más grandes; el **top 10 genera 27.9%** de los ingresos.
- **24 de 122 clientes (~20%) nunca han pedido** y **22 clientes no tienen representante de ventas asignado**. Cada representante maneja actualmente entre 5 y 10 cuentas.
- **Los clientes vuelven cada ~211 días** en promedio (mediana 224); las cuentas más grandes compran mucho más seguido: **Euro+ cada ~34 días**, **Mini Gifts cada ~50 días**.
- **Recomendación:** asignar los 22 clientes sin representante y ejecutar una campaña de recuperación para las 24 cuentas inactivas; crear planes de cuenta y recordatorios de recompra para las cuentas principales; replicar la cadencia de las mejores cuentas (surtido/condiciones) en clientes de nivel medio.

### Estacionalidad y operaciones

- Los pagos crecieron **+32.7%** de 2003 a 2004, con una estacionalidad marcada: **noviembre–diciembre = ~47% de los pagos de 2003 y ~39% de 2004**.
- **1 de 312 pedidos enviados** llegó tarde (0.32%): pedido **10165**, **56 días tarde**. El caso único puede ser una anomalía de datos, pero debe investigarse.
- **Recomendación:** planificar inventario, caja y capacidad de despacho antes de Q4; verificar el registro de entrega tardía; monitorear el % de entregas a tiempo cada mes.

### Calidad de datos

- Al agrupar clientes por país apareció **Noruega dos veces**: algunas filas tenían espacios al final (`"Norway  "` = 8 caracteres vs `"Norway"` = 6), así que SQL los trataba como países distintos.
- Se corrigió con **`TRIM(country)` en SQL** y **Trim en Power Query** antes de cargar en Power BI.
- **Recomendación:** agregar validaciones de espacios en blanco e integridad al pipeline SQL o ETL.

### Producto más vendido

- El **1992 Ferrari 360 Spider red** es el producto más vendido por unidades (**1,808**), un buen artículo estrella para merchandising y planificación de stock.

---

## Análisis SQL

[`ClassicModels/Consultas_ClassicModels.sql`](ClassicModels/Consultas_ClassicModels.sql) contiene las consultas comentadas por pregunta de negocio; los resultados están guardados en [`ClassicModels/Resultados_Consultas.txt`](ClassicModels/Resultados_Consultas.txt). Las técnicas incluyen `JOIN`s entre las 8 tablas, subconsultas, CTEs, funciones de ventana, `TRIM` para limpieza y aritmética de fechas para intervalos de recompra.

## Dashboard de Power BI

El dashboard incluye tarjetas resumen (ingresos, pedidos, clientes activos, ticket promedio, costo, margen), tendencia mensual de ingresos e ingresos por línea de producto. Los totales se validaron contra SQL: **$9.60M de ingresos, 326 pedidos y 98 clientes activos**.

> El archivo de Power BI está guardado en `images/classicmodels.pbix` en este repositorio.

---

## Estructura del repositorio

```text
classicmodels-sql-powerbi/
├── ClassicModels/
│   ├── Consultas_ClassicModels.sql
│   └── Resultados_Consultas.txt
├── images/
│   ├── classicmodels.pbix
│   └── dashboard-resumen.png
└── README.md
```

## Cómo reproducir

1. Descargar el script de la base Classic Models desde [mysqltutorial.org](https://www.mysqltutorial.org/) (*MySQL Sample Database*).
2. Ejecutarlo en MySQL Workbench (*File → Run SQL Script*).
3. Ejecutar `ClassicModels/Consultas_ClassicModels.sql` para reproducir el análisis.
4. Abrir `images/classicmodels.pbix` en Power BI Desktop, apuntarlo a tu instancia de MySQL y actualizar.

## Limitaciones y notas

- **Pagos vs pedidos:** el análisis de tendencia SQL usa la tabla **payments** ($8.85M), mientras que los ingresos del dashboard se calculan desde **orders** ($9.60M); la brecha puede venir de pedidos cancelados, en espera o impagos.
- **Último mes incompleto:** junio de 2005 está incompleto, así que su caída no representa un declive real.
- **Límite de crédito:** la comparación usa compras históricas totales, no el saldo pendiente, por lo que no identifica clientes “en mora”.
- **Entregas tardías:** un caso único puede ser una anomalía de datos.
- **Estados de pedido:** los totales incluyen pedidos en todos los estados (incluyendo cancelados y en espera).
- **Base de ejemplo:** los resultados describen la muestra Classic Models, no una empresa real; no hay datos de marketing, inventario ni satisfacción de clientes.
- **Siguientes pasos:** conciliar pagos vs pedidos por estado, agregar análisis de margen por línea de producto, análisis de cohortes/recompra y un pronóstico de demanda para Q4.

## Autor

**Edwin Mejía** — [@EdwinMejiaMarin](https://github.com/EdwinMejiaMarin) · [LinkedIn](https://www.linkedin.com/in/edwin-andres-mejia-marin-6a3646368/) · edwinandresmejiamarin@gmail.com · edwin.mejia@utp.edu.co
