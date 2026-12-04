# JANAJ Bodega — Estado actual

_Última actualización: 4 de diciembre de 2026 · versión `janaj-v1.4.6`_

## Historial

_Lo más reciente arriba. Cada entrada: fecha · versión · título, y debajo lo que se hizo._

### 4 dic 2026 · v1.4.6 · Deuda inicial al crear un cliente de fiado
- Fiado → "Nuevo cliente" pregunta **"¿Debe algo ahora?"** (No / Sí, tiene deuda). Por defecto: No.
- Con "Sí": monto en $ o Bs (se guarda en $ a la tasa de hoy, con vista previa de la conversión) y concepto (por defecto "Deuda anterior"). Si se marca "Sí" sin monto, avisa y no guarda.
- El cliente y su deuda se guardan en la misma transacción, así que se sincronizan juntos. La deuda queda como un movimiento "cargo" normal, igual que "Apuntar deuda".
- Al editar un cliente existente no aparece la pregunta (para eso sigue "Apuntar deuda").
- Probado en navegador con dos equipos: cliente con 500 Bs a tasa 40 → debe $12,50; cliente sin deuda → "Al día"; ambos llegan al otro equipo con su saldo.

### 4 dic 2026 · v1.4.5 · Botón "Sincronizar cambios" de resguardo
- Confirmado con el dueño en v1.4.4: un producto nuevo creado en el móvil aparece en el ordenador y el carrito en vivo funciona.
- Comprobado antes en navegador, con una nube simulada compartida entre dos equipos: producto, cliente, fiado y tasa de cobro llegan al otro equipo. La sincronización completa ya existía; el problema anterior era un producto creado por separado en cada equipo.
- Ajustes → Sincronización: el botón "Sincronizar ahora" (solo subía lo pendiente) pasa a ser **"Sincronizar cambios"**. Sube lo pendiente, vuelve a descargar los cambios de los últimos 7 días (`RESYNC_DAYS` en `js/sync.js`), aplica los que falten (lo que ya está al día no cambia) y reabre las escuchas de datos y carrito. Al terminar dice cuántos cambios revisó.
- Nuevo `pull(desde)` en `js/remote-firebase.js`: consulta puntual de los documentos con `t` posterior a esa fecha.
- Se limita a 7 días para no gastar las lecturas gratis de Firebase (50.000 al día): cada cambio revisado es una lectura.
- Probado en navegador: con el ordenador sin recibir en tiempo real, el móvil crea un cliente; al pulsar el botón en el ordenador, el cliente aparece.

### 4 dic 2026 · v1.4.4 · El carrito reconoce el producto aunque tenga otro id en cada equipo
Diagnóstico con el dueño: ambos equipos en v1.4.3 y "Carrito en vivo: conectado". Al añadir un producto en el móvil, en el ordenador se activaba el buscador (la pantalla se redibujaba, así que el carrito sí llegaba) pero no aparecía nada.
- Causa: el ordenador solo aceptaba líneas cuyo `pid` existiera en su inventario y descartaba el resto sin avisar. Si el producto se creó por separado en cada equipo, tiene un id distinto en cada uno.
- Ahora cada línea del carrito viaja con el nombre y el código de barras del producto (`ref`). Si el id no existe en el equipo que la recibe, se busca por código de barras y después por nombre (sin distinguir mayúsculas, tildes ni espacios de más).
- Si aun así no se encuentra, el carrito muestra un aviso con el nombre del producto que falta en lugar de no mostrar nada. Se reintenta solo cuando llegan productos nuevos por sincronización.
- Probado en navegador con una nube simulada: producto con el mismo código y otro id → aparece; mismo nombre escrito distinto (`Café  Fama de América` / `cafe fama de america`) → aparece; producto que solo está en el móvil → aviso. El carrito de vuelta del ordenador al móvil también se reconoce.
- Limitación: si el ordenador cambia el carrito mientras hay un producto que no reconoce, ese producto desaparece también del móvil (gana el último cambio).
- Pendiente de fondo: si hay productos duplicados con ids distintos, el stock de cada equipo va por separado. Conviene revisar el inventario y dejar uno solo.

### 4 dic 2026 · v1.4.3 · El cobro ya no borra lo que llega del otro equipo
Para usar el móvil como escáner mientras se cobra en el ordenador.
- Antes, al confirmar una venta se vaciaba todo el carrito: si el móvil añadía algo durante el cobro (el siguiente cliente), se perdía sin aviso.
- Ahora solo se quita lo vendido. Lo que llegó durante el cobro se queda (también las unidades de más de un producto que ya estaba) y el aviso dice cuántos productos quedan.
- Probado en navegador (Chromium sin pantalla) con una nube simulada: el móvil sube el carrito y el ordenador lo muestra; y en un cobro con productos llegando a mitad, la venta registra solo lo del cliente y el resto se queda y se envía al móvil.
- Problema abierto en ese momento: el dueño añadía un producto en el móvil y no aparecía en el ordenador (resuelto en v1.4.4).

### 4 dic 2026 · v1.4.2 · Correcciones del estado del carrito en vivo
Revisión de la v1.4.1.
- Si un envío fallaba y el siguiente salía bien, quedaba "Error:" en rojo sin mensaje. Ahora vuelve a "conectado".
- Sin internet ponía "conectado" porque Firestore respondía desde su copia local. Ahora se mira `fromCache` (con `includeMetadataChanges`) y sale "sin conexión · cada equipo usa su propio carrito". Como esa opción hace que el mismo carrito llegue dos veces, se aplica solo una vez (se compara su `at`).
- Si la escucha del carrito se caía (Firestore la cierra tras un error), no volvía hasta recargar. Ahora se reabre a los 30 s, al volver internet o tras un envío correcto.
- Al cerrar sesión se borra el estado del carrito (antes quedaban las horas de la sesión anterior).
- "Acerca de" muestra la versión con la que arrancó la app (`state.appVersion`, anotada en `main.js` al arrancar) y avisa si ya se descargó otra que se aplicará al volver a abrir.
- Probado con un remoto simulado en Node (11 casos). Falta probarlo con Firebase real en el ordenador y el móvil.

### 24 nov 2026 · v1.4.1 · Estado del carrito en vivo (`3bc8f3a`)
- Ajustes → Sincronización muestra si el carrito en vivo está conectado o tiene un error, y la hora del último envío y de la última recepción. Antes los errores del carrito se perdían sin avisar.
- "Acerca de" muestra la versión real (antes ponía "1.1" fijo) y ya no dice que los datos no salen del equipo.

### 24 nov 2026 · v1.4.0 · Carrito compartido en vivo (`86d70c3`)
- El carrito de Vender se sincroniza al momento entre equipos (documento `shops/{uid}/docs/live~cart`, fuera de la cola `outbox`; gana el último cambio). Sirve para escanear con el móvil y cobrar en el ordenador.
- Solo funciona con internet; sin conexión cada equipo sigue con su carrito.

### 24 nov 2026 · v1.3.1 · Entrada de mercancía en $ o Bs y por paquete (`511d807`)
- Montos en $ o Bs (se guardan en $). Cada línea se puede comprar por unidad o por paquete ("trae N unds"); al stock entran las unidades sueltas y se guarda el costo por unidad.
- Sincronización probada entre ordenador y móvil: funciona.

### 24 nov 2026 · v1.3.0 · Icono para Android y precios en $ o Bs (`48b35df`)
- Icono "maskable" con margen (`icons/icon-maskable-*.png`) para que no se corte en el círculo de Android.
- Ficha de producto: precio y costo se pueden escribir en $ o Bs (se guardan en $ a la tasa actual). El costo puede ser por unidad o por paquete/caja/oferta indicando cuántas unidades trae; se guarda el costo por unidad y `packQty`.

### 21 nov 2026 · v1.2.0 · Importar desde Excel (`c00cb21`, `48d4f2c`)
Inventario → "Importar Excel".
- Lee CSV con `;`, `,` o tabulador, en UTF-8 o ANSI (Windows-1252). Las cabeceras se reconocen con o sin tildes.
- Si el producto ya existe (mismo código o, si no tiene código, mismo nombre) se actualiza; si no, se crea. Las celdas vacías no borran nada.
- Antes de guardar enseña cuántos productos se crean, cuántos se actualizan y qué filas tienen errores (sin precio, fecha imposible, código estropeado por Excel `7,59E+12`, repetidos). Las filas con error se saltan.
- Incluye plantilla descargable y exportación de los productos actuales, para editarlos en Excel y volver a importarlos.

### 21 nov 2026 · Firebase verificado
- Correo/contraseña habilitado, Firestore creado (vacío) con las reglas del README y `adrimar8.github.io` en dominios autorizados.

### 21 nov 2026 · Seguridad de la clave de API
En Google Cloud Console, sin cambios en el código.
- Restricción de aplicaciones → Sitios web: `https://adrimar8.github.io/*`, `http://localhost/*`, `https://janaj-27925.firebaseapp.com/*`.
- Restricción de API: solo Identity Toolkit API, Token Service API y Cloud Firestore API (antes tenía 25).
- Comprobado con `curl`: sin Referer → 403 `ACCESS_DENIED`; Referer ajeno → 403 `API_KEY_HTTP_REFERRER_BLOCKED`; Referer de GitHub Pages → la clave pasa.

### 20 nov 2026 · Proyecto Firebase (`f283eef`)
- Creado el proyecto `janaj-27925` y puesta su configuración en `js/firebase-config.js`.

### 20 nov 2026 · Sincronización ordenador ↔ móvil (`672a3fb`)
- Cola `outbox`, fusión de cambios, stock por movimientos y pantalla de sincronización en Ajustes.

### 20 nov 2026 · v1 · Primera versión (`07fb30e`)
- TPV, inventario, tasas, fiado, caja, reportes y ajustes. PWA offline publicada en GitHub Pages.

## Qué es

App de punto de venta e inventario para la bodega JANAJ (Venezuela). Es una web instalable (PWA) que funciona **sin internet**: los datos se guardan en cada equipo y, si hay conexión, se sincronizan entre ordenador y móvil mediante Firebase.

- **En producción:** https://adrimar8.github.io/janaj-bodega/
- **Repositorio:** https://github.com/Adrimar8/janaj-bodega (público; GitHub Pages desde `main`)
- **Proyecto Firebase:** `janaj-27925` (cuenta propietaria: la Gmail personal de Adrián)

## Requisitos de partida (respuestas del dueño)

| Tema | Decisión |
|---|---|
| Equipos | Sobre todo Windows, algo de Android |
| Conexión | Cortes de luz e internet frecuentes, así que tiene que funcionar offline |
| Usuarios | Uno solo |
| Lector de códigos | Aún no comprado (la app admite lector USB/Bluetooth y la cámara del móvil) |
| Venta a peso | Sí, tiene balanza |
| Precios | Se fijan en USD y se cobran en Bs según tasa (por defecto BCV) |
| Tasas | BCV $, BCV €, paralelo, USDT Binance y promedio (BCV + paralelo) ÷ 2 |
| Formas de pago | Punto Banesco débito, Biopago BDV, pago móvil, efectivo Bs, efectivo $ y pagos mixtos |
| Vuelto | En la misma moneda en que pagó el cliente |
| Comisiones | Las asume él; el % real todavía no se conoce |
| Impuestos | Empieza este año; sin IGTF ni impuesto municipal; pendiente de hablarlo con el contable |
| Otros | Fiado, cierre de caja, reportes, stock bajo, proveedores y vencimientos. **Sin** impresión de tickets |
| Marca | "JANAJ" en rojo oscuro |
| Alojamiento | Gratuito |

## Cómo funciona

### Tecnología
- HTML, CSS y JavaScript con módulos ES. **Sin dependencias ni paso de compilación**: se sube la carpeta tal cual.
- **IndexedDB** guarda productos, ventas, compras, clientes, movimientos de fiado, cierres y ajustes.
- **Service worker** (`sw.js`) cachea la app para que abra sin conexión.
- **Firebase** (Auth con correo/contraseña + Firestore) para la sincronización. Se carga desde el CDN de Google solo si la sincronización está activada.

### Pantallas
| Pantalla | Qué hace |
|---|---|
| **Vender** | Escanear o buscar productos, consultar precio, carrito (con productos a peso), cobro mixto y vuelto |
| **Inventario** | Alta y edición de productos, stock, stock mínimo, vencimientos, entradas de mercancía, proveedores e importación/exportación desde Excel (CSV) |
| **Tasas** | Descarga BCV $/€ y paralelo (`ve.dolarapi.com`) y USDT (`criptoya.com`, Binance P2P). Sin internet usa las últimas guardadas o se meten a mano. Incluye conversor |
| **Fiado** | Cuentas de clientes. La deuda se guarda **en dólares** para que no pierda valor |
| **Caja** | Cierre diario: efectivo esperado por moneda y total por método de pago |
| **Reportes** | Ventas, ganancias, comisiones e IVA estimado por periodo |
| **Ajustes** | Tasa de cobro, comisiones por método, impuestos, avisos de inventario, copias de seguridad y sincronización |

### Valores por defecto (`js/store.js`)
- Tasa de cobro: BCV.
- Comisiones: punto 1,5 %, biopago 1,5 %, el resto 0 %. **Son estimaciones.**
- IVA 16 % incluido en el precio. IGTF desactivado (3 % si se activa).
- Aviso de stock bajo: 5 unidades. Aviso de vencimiento: 7 días antes.

### Sincronización
- Cada equipo trabaja con sus datos locales. Cada cambio se apunta en una cola (`outbox`) dentro de la misma transacción y se sube a Firestore cuando hay internet. Los cambios de otros equipos llegan en tiempo real.
- Conflictos: gana el último cambio. El **stock** no se pisa: cada equipo lleva su contador de movimientos y el stock es "último conteo + movimientos de todos los equipos desde ese conteo".
- Datos en `shops/{uid}/docs/{tabla~id}`. El carrito en vivo está en `live~cart` (sin campo `t`, así no entra en la descarga de cambios). Hay una cuenta por bodega y se usa la misma en todos los equipos.
- Primer equipo: Ajustes → "Crear cuenta de la bodega" (sube sus datos). Los demás: "Entrar" (descargan los datos).
- Se sincroniza: productos, ventas, compras, clientes, fiado, cierres, ajustes (incluida la tasa de cobro) y fondos de caja. No se sincroniza: los valores de las tasas (cada equipo los descarga) ni lo propio de cada equipo (`deviceId`, cursor, última copia).
- Resguardo: Ajustes → "Sincronizar cambios" vuelve a revisar los cambios de los últimos 7 días.

### Estructura de archivos
```
index.html, manifest.webmanifest, sw.js
css/app.css
icons/                 iconos de la PWA
js/main.js             arranque y navegación
js/db.js               IndexedDB + cola de cambios
js/sync.js             sincronización (subir, recibir, fusionar)
js/remote-firebase.js  adaptador Firebase Auth + Firestore
js/firebase-config.js  configuración pública del proyecto Firebase
js/store.js            ajustes, tasas, productos y cálculos (IVA, comisiones)
js/scanner.js          lector USB/Bluetooth (como teclado) y cámara (BarcodeDetector)
js/ui.js               formato, modales, iconos
js/views/*.js          vender, inventario, tasas, fiado, caja, reportes, ajustes
js/views/import.js     importar/exportar productos en CSV (Excel)
```

## Qué falta

### Puesta en marcha
- [ ] Probar la importación con la lista real de productos del dueño.
- [ ] Revisar si hay productos duplicados entre equipos (mismo producto con distinto id) y dejar uno solo.
- [ ] Después, probar sin conexión: quitar el wifi del móvil (debe salir "sin conexión") y volver a ponerlo (debe volver a "conectado").

### Pendiente con el dueño o el contable
- [ ] Comisiones reales de Banesco (punto) y BDV (biopago), sacadas del estado de cuenta. Después, marcar `commissionsVerified`.
- [ ] Régimen fiscal: IVA incluido o sumado, y si aplica IGTF.

### Opcional
- [ ] Si se prueba en local con puerto (p. ej. `localhost:8765`), añadir `http://localhost:*/*` a los sitios permitidos de la clave.

## Notas de mantenimiento
- **Publicar** = commit + push a `main`. GitHub Pages lo sirve en uno o dos minutos.
- **Cada vez que cambie un archivo hay que subir `VERSION` en `sw.js`.** Si no, los equipos siguen con la copia antigua. El cambio se aplica la segunda vez que se abre la app.
- Probar en local: `python3 -m http.server 8765` y abrir `http://localhost:8765`.
- La configuración de Firebase en `js/firebase-config.js` no es secreta. Lo que protege los datos son las reglas de Firestore y el inicio de sesión.
