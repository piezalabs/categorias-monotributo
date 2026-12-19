# Categorías del Monotributo (Argentina) en JSON y CSV

Tabla de categorías del Monotributo vigente **desde el 1/8/2026** (próxima actualización: febrero 2027), en formato
para usar desde código o planillas: tope de ingresos brutos anuales y cuota mensual total por categoría (A a K),
para servicios y para venta de cosas muebles. Montos en pesos.

- `categorias.json` — la tabla con fecha de vigencia y fuente.
- `categorias.csv` — la misma tabla en CSV (se abre en Excel o Google Sheets).

| Columna | Qué es |
|---|---|
| `categoria` | A … K |
| `ingresos_brutos_anuales_max` | tope de facturación de los últimos 12 meses para esa categoría |
| `cuota_mensual_servicios` | cuota mensual total (impositivo + jubilación + obra social) para locaciones y prestaciones de servicios |
| `cuota_mensual_venta_de_cosas_muebles` | ídem para venta de cosas muebles |

**Fuente:** tabla publicada por ARCA en <https://www.arca.gob.ar/monotributo/categorias.asp> (verificada el 2026-11-28).
Es un dato informativo y no oficial: verificá siempre contra ARCA antes de recategorizarte o presentar algo.
No es asesoramiento contable.

## Actualización
ARCA actualiza los montos dos veces por año (febrero y agosto). El repo se actualiza con la misma tabla que usa la
calculadora de abajo; si ves una diferencia con ARCA, abrí un issue.

## Calculadora
Si no querés programar nada: en <https://monotributo.piezalabs.com/> cargás lo que facturaste en los últimos 12 meses y
te dice tu categoría, cuánto margen te queda hasta el tope y qué cuota pagás. Gratis, sin registro, los datos no salen
de tu navegador. La mantiene PiezaLabs.

## Licencia
Datos de dominio público (fuente: ARCA). Este README y el formato: CC0.
