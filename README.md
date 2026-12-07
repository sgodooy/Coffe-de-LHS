# Coffe-de-LHS
Aplicativos para administrar y gestionar el flujo del Coffee

App para la caja y la barra del coffee.

- **Caja:** cobra, calcula el vuelto, guarda las ventas del día y envía las bebidas calientes a la barra con el nombre del vaso.
- **Barra:** muestra los pedidos en grande. Una persona toca "Lo preparo yo" y las demás ven quién lo está haciendo.

Cada celular escoge su modo la primera vez. Las ventas se guardan solo en el celular de la caja. Los pedidos viajan por ntfy.sh (gratis, sin cuentas).

## Libreta de líderes (`/lideres/`)

App aparte para Nata, Jhonatan y Jennifer: cronograma y encuesta del mes, lista de compras, reportes de caja y fiados, semáforo de la bodega con fotos del cierre, banco de frases para los vasos y manual de funciones.

- Entra con una clave común y el nombre de quien anota.
- Lee la lista "Faltan" de la app de caja/barra por ntfy.sh, solo lectura. No envía nada a ese canal ni cambia la app de caja.
- Los datos compartidos van en Firebase Realtime Database (constante `DB_URL`). Sin ella, todo queda solo en el equipo.
