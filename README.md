# Panel de reservas hoteleras · Power BI

Proyecto propio de práctica: un panel que muestra de qué canal y en qué meses llegan los ingresos de tres alojamientos.

> Los datos son inventados. No corresponden a clientes ni a reservas reales.

![Panel](img/dashboard.png)

## Qué responde

- ¿Qué canal genera más ingresos?
- ¿Qué meses son los más fuertes?

## Resultados

- 241 reservas y 66.736 € de ingresos en 2026
- Booking aporta 35.672 €, el 53% del total
- Julio y agosto son la temporada alta

## Cómo está hecho

1. **Extraer:** un Excel con cuatro tablas (`reservas_ejemplo.xlsx`).
2. **Transformar:** Power Query. La fecha de entrada llegaba como número y la convertí a tipo fecha.
3. **Cargar y modelar:** modelo en estrella, con `reservas` como tabla de hechos y `alojamientos`, `clientes` y `canales` como dimensiones.

![Modelo en estrella](img/modelo.png)

Medida DAX:

```dax
Ingresos = SUM(reservas[importe])
```

## Cómo abrirlo

Descarga el archivo `.pbix` y ábrelo con Power BI Desktop (gratis, para Windows).

## Herramientas

Power BI Desktop, Power Query, DAX y Excel
