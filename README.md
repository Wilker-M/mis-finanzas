# Mis Finanzas — PWA de control de gastos y ahorros

App web instalable (PWA) para iPhone, sin dependencias ni build: HTML + CSS + JavaScript puro en un solo archivo.

## Archivos
- `index.html` — toda la app (estilos, lógica y vistas).
- `sw.js` — service worker: guarda la app en caché para que funcione sin internet (red primero, caché si no hay conexión).
- `manifest.webmanifest` — nombre, colores e íconos para "Agregar a pantalla de inicio".
- `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` — íconos.

## Datos
- Se guardan en `localStorage` con la clave `misfinanzas.v1` (solo en el dispositivo).
- El código no contiene datos personales: arranca vacío y los datos se cargan con Ajustes → Importar (archivo `.json`).
- Estructura del estado `S`: `settings` (tcCompra, tcVenta, ingresoFijo), `cuentas`, `tarjetas`, `categorias`, `catIngreso`, `movs`, `cobros`, `metas`, `proy`, `escenarios`.
- Los saldos de cuentas y deudas de tarjetas NO se guardan: se calculan como `base + movimientos`. "Ajustar saldo" modifica `base`.
- Tipo de cambio: los dólares que tienes se valoran a tipo **compra**; deudas y gastos en dólares a tipo **venta**.

## Organización de `index.html`
1. Utilidades (formato de moneda, fechas).
2. `seed()` / `load()` / `save()` — estado inicial y persistencia.
3. Cálculos: `saldoCuenta`, `deuda`, `resumen(mes)`, `global()`.
4. `INFO` y `TIPS` — textos didácticos.
5. Vistas: `vInicio`, `vMovs`, `vPres`, `vMas`, `vCuentas`, `vTarjetas`, `vCobros`, `vMetas`, `vProy`, `vSim`, `vCats`, `vAjustes`.
6. Hojas inferiores (formularios) y objeto `A` con todas las acciones.

## Probar localmente
Servir la carpeta por HTTP (el service worker necesita http/https):
```
python3 -m http.server 8000
```
y abrir http://localhost:8000 (en el navegador, modo de dispositivo iPhone 12: 390×844).
