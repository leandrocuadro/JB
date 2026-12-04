# Changelog

Registro de versiones de la aplicación.

## [1.2.0] - 2026-12-04

### Cambios
- **Nro. Cliente y Cliente / Empresa** pasan a ser campos opcionales de texto libre. Ya no se validan contra una base de clientes ni muestran sugerencias.
- **Sin consultas a repositorios de GitHub:** se eliminaron la carga de la base de productos y de la base de clientes, y el autocompletado de Detalle y Marca por código de artículo. Detalle y Marca se cargan a mano.
- **Importación de Excel:** las filas se importan tal cual, sin buscar datos en un catálogo.
- **Condiciones comerciales:** nuevos campos Condición de pago, Plazo de entrega y Observaciones generales, antes del módulo de Cotizaciones de Referencia.
- **PDF:** recuadro "Condiciones comerciales" debajo del total, con condición de pago, plazo de entrega (si se cargaron), moneda de cotización y observaciones generales (si se cargaron).
- Las condiciones comerciales se guardan en el autoguardado y en los respaldos, y se borran con "Limpiar encabezado".

### Sin cambios
- Cálculo de descuentos, márgenes, IVA, monedas y totales.
- Exportación a CSV y PDF.

## [1.0.0] - 2026-12-04

### Estado inicial
- Versión base de `index.html` tal como está en el repositorio al comenzar el trabajo de mantenimiento.
