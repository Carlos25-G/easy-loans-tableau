# Easy Loans — Riesgo y operaciones de préstamos

Trabajo académico del módulo de Business Intelligence con Tableau (Máster en Data Science, Big Data & Business Analytics, UCM). Caso práctico: analizar las operaciones de 2023 de una empresa ficticia de préstamos para detectar patrones de comportamiento, calidad de cartera y áreas de mejora.

## Contenido

- `Trabajo_Final_Tableau.twbx` — libro de trabajo de Tableau con los datos embebidos (no requiere archivos adicionales).

## Capa 1 · Modelado de datos

- Relación de las tablas de órdenes, comercios y reembolsos, filtrando solo operaciones en tiendas europeas.
- Campos calculados para promedio, suma, máximo, mínimo, valor acumulado y desviación respecto al promedio total.

## Capa 2 · Dashboard operativo

- KPI de préstamo promedio con su desviación frente al total, más KPIs de operaciones, comercios, máximos, mínimos y reembolsos.
- Mapa de préstamo promedio por país, evolución acumulada de préstamos y estado de las operaciones.
- Ranking de comercios con un parámetro Top N ajustable por el usuario.
- Filtros globales por país, status y fecha de creación.

## Capa 3 · Dashboard de riesgo (extra, no pedido en la consigna)

- Tasa de morosidad global y tasa de reembolso por comercio.
- Comercios de riesgo frente a volumen y evolución del status de las operaciones.
- Selector de métrica para alternar la visualización entre distintos indicadores sin salir del dashboard.

## Cómo abrir

Requiere Tableau Desktop o Tableau Reader (gratuito) para visualizar el `.twbx`.
