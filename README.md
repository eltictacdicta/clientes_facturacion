# clientes_facturacion

Plugin de documentos de venta de cliente para [FSFramework](https://github.com/eltictacdicta/fs-framework).

Repositorio: https://github.com/eltictacdicta/clientes_facturacion

## Qué incluye

Capa de modelos para documentos comerciales de cliente:

- Presupuestos (`presupuesto_cliente`, `linea_presupuesto_cliente`)
- Pedidos (`pedido_cliente`, `linea_pedido_cliente`)
- Albaranes (`albaran_cliente`, `linea_albaran_cliente`)
- Facturas (`factura_cliente`, `linea_factura_cliente`)

Los controladores de administración extienden `fbase_controller` de `catalogo_core`. La integración contable y de proveedores vive en `facturacion_base` (opcional).

## Dependencias

```ini
require = "clientes_core"
```

Recomendado activar también `catalogo_core` para la UI de administración.

## Instalación

```bash
git clone https://github.com/eltictacdicta/clientes_facturacion.git plugins/clientes_facturacion
```

O desde el panel: **Admin → Tienda de Plugins → Descargar**.

## Licencia

LGPL-3.0-or-later
