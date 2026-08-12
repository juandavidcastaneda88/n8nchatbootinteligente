# PROYECTON8N · DeliveryBot

**Sistema de pedidos para cafetería institucional, construido 100 % sobre n8n + Telegram + Google Sheets.**

Sin servidor propio, sin base de datos, sin aplicación móvil. El cliente pide desde su puesto de trabajo con botones de Telegram, la cocina recibe la comanda al instante y el administrador recibe cada noche un informe de ventas.

```
Telegram  ←→  n8n (2 workflows)  ←→  Google Sheets (5 pestañas)
```

> ### 📦 Esto es una plantilla, no una instancia en marcha
>
> Los JSON de este repositorio **no traen credenciales, ni token, ni ID de hoja, ni identificador de workflow**, y vienen desactivados. Están así a propósito, por dos motivos:
>
> 1. **Seguridad:** no se publica ningún secreto.
> 2. **Aislamiento:** importarlos en un n8n donde ya corre este bot **no puede tocar la instalación existente**. Sin credenciales no pueden conectarse a Telegram ni a Google Sheets, sin `id` no sobrescriben ningún workflow, y al llegar inactivos no le quitan el webhook a nadie.
>
> Para ponerlos a funcionar hay que seguir la [instalación](#instalación) completa: crear las credenciales y rellenar el nodo `Config`.
>
> ⚠️ **Telegram permite un solo webhook por bot.** Si vas a probar esta plantilla en un n8n donde ya tienes el bot corriendo, **crea un bot nuevo en @BotFather para las pruebas**. Si usas el mismo token en dos workflows, el último que actives dejará mudo al otro.

---

## Índice

1. [Los dos sistemas](#los-dos-sistemas)
2. [Sistema 1 · Motor de Pedidos](#sistema-1--motor-de-pedidos)
3. [Sistema 2 · Reporte Diario de Ventas](#sistema-2--reporte-diario-de-ventas)
4. [Base de datos (Google Sheets)](#base-de-datos-google-sheets)
5. [Instalación](#instalación)
6. [Configuración](#configuración)
7. [Comandos](#comandos)
8. [Decisiones técnicas](#decisiones-técnicas)
9. [Seguridad](#seguridad)
10. [Estructura del repositorio](#estructura-del-repositorio)

---

## Los dos sistemas

El proyecto son **dos workflows independientes** que comparten la misma hoja de cálculo. Se pueden importar y activar por separado.

| | **Sistema 1 · Motor de Pedidos** | **Sistema 2 · Reporte Diario** |
|---|---|---|
| Archivo | `PROYECTON8N_Motor_de_Pedidos.json` | `PROYECTON8N_Reporte_Diario_de_Ventas.json` |
| Disparador | Telegram Trigger (mensaje o botón) | Schedule Trigger · cron `0 20 * * *` |
| Se ejecuta | Cada vez que alguien escribe o pulsa un botón | Una vez al día, 8:00 PM |
| Nodos | 21 (16 funcionales + 5 notas) | 10 (9 funcionales + 1 nota) |
| Qué hace | Atiende la conversación, gestiona carrito, stock y estados | Calcula métricas del día, las envía y las archiva |
| Escribe en | `SESSIONS`, `USUARIOS`, `PEDIDOS`, `MENU` | `REPORTES` |
| Destinatario | Cliente + chat de cocina | Todos los `ADMIN_IDS` |

Se comunican **solo a través de Google Sheets**: el Motor escribe los pedidos, el Reporte los lee. No hay llamadas directas entre workflows, así que si uno falla el otro sigue funcionando.

---

## Sistema 1 · Motor de Pedidos

### Flujo de nodos

```
Telegram Trigger
      ↓
   Config ......................... todas las variables del proyecto en un solo sitio
      ↓
Leer MENU → Leer USUARIOS → Leer SESSIONS → Leer PEDIDOS ...... carga del "estado del mundo"
      ↓
Motor DeliveryBot .................. TODA la lógica (nodo Code, ~1.200 líneas)
      ↓
Guardar SESSION → Guardar USUARIO .. persistencia del carrito y del perfil
      ↓
Enrutador de Acciones (Switch)
      ├── CREAR_PEDIDO ──→ Registrar PEDIDO → Preparar Descuento de Stock → Descontar Stock ─┐
      ├── CAMBIAR_ESTADO ─→ Actualizar Estado del Pedido ───────────────────────────────────┤
      └── SOLO_RESPONDER ───────────────────────────────────────────────────────────────────┤
                                                                                            ↓
                                                            Preparar Envios → Enviar a Telegram
```

Los cuatro nodos de lectura van **en cadena, no en paralelo**, para que el nodo Code pueda referenciarlos con `$('Leer MENU')`, `$('Leer PEDIDOS')`, etc. El nodo `Motor DeliveryBot` devuelve **un solo item** con esta forma:

```json
{
  "accion": "CREAR_PEDIDO | CAMBIAR_ESTADO | RESPONDER",
  "sesion": { "telegram_id": "...", "pantalla_actual": "...", "carrito_temporal": "{json}" },
  "usuario": { "telegram_id": "...", "nombre_completo": "...", "departamento": "...", "puntos_lealtad": 0 },
  "pedido": { "id_pedido": "PED-20260811-001", "...": "..." },
  "stock_updates": [ { "id_producto": "P1", "stock": 7 } ],
  "envios": [ { "method": "sendMessage", "payload": { "chat_id": "...", "text": "...", "reply_markup": {} } } ]
}
```

El campo `envios[]` es la clave del diseño: el nodo Code **no envía nada**, solo describe qué llamadas hay que hacer a la API de Telegram. Un único nodo HTTP Request las ejecuta todas.

### Cómo se ve funcionando

#### 1. El menú: categorías generadas desde la hoja

Al escribir cualquier cosa o pulsar «Ver menú», el bot lee la pestaña `MENU`, agrupa por la columna `categoria` y construye los botones al vuelo. Junto a cada categoría muestra **cuántos productos hay disponibles** (stock > 0) y **el precio más bajo**. Si añades una categoría nueva en la hoja, aparece sola: no hay que tocar el workflow.

![Menú principal con categorías dinámicas]<img width="688" height="493" alt="image" src="https://github.com/user-attachments/assets/f064fc58-e921-45a9-b4ff-4d13b3a1805e" />


#### 2. La carta de una categoría

Cada producto muestra nombre, precio y descripción tal como están en la hoja. El icono de la cabecera se deduce del nombre de la categoría mediante un diccionario de coincidencias. Los productos agotados se marcan con 🚫 y su botón deja de agregar al carrito.

![Listado de Comidas corrientes]<img width="640" height="508" alt="image" src="https://github.com/user-attachments/assets/cd900634-f9fb-4e6e-b068-5632696c756a" />


Cada producto de la lista tiene su propio botón con el precio incluido, así que el cliente nunca tiene que escribir nada:

![Comidas corrientes con los botones de producto]<img width="649" height="493" alt="image" src="https://github.com/user-attachments/assets/83dae3bf-79ac-4358-aa0a-9aacca6c030d" />


#### 3. Otra categoría, mismo comportamiento

La misma función `pantallaProductos()` genera todas las categorías. Bebidas se ve idéntica porque no hay código específico por categoría:

![Categoría Bebidas]<img width="532" height="531" alt="image" src="https://github.com/user-attachments/assets/4ab5ea02-4e60-447d-a159-453b3d141e0f" />


#### 4. Selección de cantidad con control de stock

Al tocar un producto, el bot calcula `disponible = stock − lo que ya llevas en el carrito` y genera botones **solo hasta esa cantidad**, con tope en `MAX_CANTIDAD`. Si ya tienes unidades de ese producto en el carrito te lo recuerda («Ya llevas 1 en el carrito»).

![Selector de cantidad con stock disponible]<img width="667" height="345" alt="image" src="https://github.com/user-attachments/assets/5d58af24-38db-4493-bc23-48d1a60874b6" />


A partir de aquí el flujo continúa con el carrito (subtotal, descuento, IVA y total), la pregunta de la oficina de entrega —que solo se hace **una vez, al confirmar el primer pedido**— y la confirmación con número de orden `PED-AAAAMMDD-NNN`, hora estimada de entrega y barra de progreso.

### La máquina de estados

La conversación se controla con el campo `pantalla_actual` de la hoja `SESSIONS`:

```
INICIO ──→ CATEGORIAS ──→ PRODUCTOS ──→ CANTIDAD ──→ CARRITO ──→ PEDIR_OFICINA ──→ INICIO
   ↑                                                     │
   └──────────── QUITAR / EDIT_NOMBRE / EDIT_OFICINA ─────┘
```

El carrito se guarda serializado como JSON en la columna `carrito_temporal`, así que sobrevive a reinicios de n8n y el cliente puede retomar el pedido horas después.

### Estados del pedido

```
RECIBIDO → PREPARACION → EN_CAMINO → ENTREGADO
     └──────────────────────────────→ CANCELADO
```

Cuando entra un pedido, la cocina recibe la comanda con botones. Cada botón cambia el estado en la hoja `PEDIDOS` **y notifica al cliente automáticamente** con un mensaje distinto para cada transición. La comanda del grupo de cocina se reescribe en el sitio (`editMessageText`) mostrando los botones que quedan disponibles.

### Lo que hace el nodo Code, por bloques

| Bloque | Responsabilidad |
|---|---|
| Utilidades | Escapado HTML, parser de números tolerante (`$15.000`, `15,000`, `15000`), formato de moneda por *locale*, fecha/hora en la zona horaria configurada |
| Entrada | Distingue mensaje de texto, comando `/xxx` y `callback_query`; detecta si es admin y si el chat es un grupo |
| Datos | Normaliza `MENU`, `USUARIOS`, `SESSIONS`, `PEDIDOS` y descarta filas vacías o con error |
| Precios | Subtotal → descuento por umbral → IVA → total, con redondeo según `DECIMALES` |
| Teclados | 9 constructores de *inline keyboards* (inicio, categorías, productos, cantidad, carrito, quitar, admin, comanda) |
| Pantallas | 6 vistas en HTML de Telegram |
| Autodiagnóstico | `/diag` comprueba las 4 hojas, cuenta filas, reporta el error exacto de Google Sheets y explica cómo arreglarlo |
| Router | ~25 rutas: comandos, callbacks, wizard de pedido, panel admin y *fallback* que nunca deja al usuario atascado |

### Robustez

- **Si no hay menú**, el bot no entra en bucle: explica que falta la hoja `MENU` y ofrece reintentar.
- **`/diag`** funciona incluso con la base de datos caída, porque no depende de ella.
- **Revalidación de stock al confirmar**: entre añadir al carrito y confirmar pueden pasar minutos; se vuelve a comprobar contra la hoja antes de registrar el pedido.
- **En grupos solo actúan los administradores**, para que nadie ajeno al personal cambie estados.
- **Botones caducados** caen en el *fallback* y devuelven el menú en vez de fallar.
- **`neverError: true`** en el HTTP Request: un error de Telegram en un envío no tumba la ejecución completa.

---

## Sistema 2 · Reporte Diario de Ventas

### Flujo de nodos

```
Cada día a las 8 PM (cron 0 20 * * *)
      ↓
Config Reporte
      ↓
Leer PEDIDOS → Leer USUARIOS → Leer MENU
      ↓
Generar Reporte (nodo Code)
      ├──→ Preparar Envios → Enviar Reporte   (a todos los ADMIN_IDS)
      └──→ Archivar Reporte                    (fila nueva en la pestaña REPORTES)
```

Una sola salida del nodo Code alimenta **dos ramas en paralelo**: el envío por Telegram y el archivado histórico. Así el número queda registrado aunque Telegram falle.

### Qué calcula

| Métrica | Detalle |
|---|---|
| Resumen financiero | Total vendido, pedidos válidos, ticket promedio, cancelados |
| Productos más vendidos | Top 5 por unidades, desempate por ingreso |
| Producto estrella | El primero del top, con sus unidades |
| Mayor ingreso | Top de productos por dinero facturado (no por unidades) |
| Hora pico | Franja horaria con más pedidos |
| Distribución horaria | Histograma en caracteres `█`, escalado al máximo del día |
| Top clientes | Los que más gastaron, resueltos a nombre real vía `USUARIOS` |
| Inventario | Agotados, stock bajo y valor total del inventario |
| Estados de hoy | Cuántos pedidos hay en cada estado |

Los pedidos `CANCELADO` se excluyen de los totales pero se cuentan aparte.

### Cómo se ve el reporte

![Reporte diario · parte superior]<img width="583" height="541" alt="image" src="https://github.com/user-attachments/assets/be9313dc-dd50-4f6b-a745-21fb7b113ed9" />


![Reporte diario · parte inferior]<img width="549" height="523" alt="image" src="https://github.com/user-attachments/assets/e37e1004-6f93-4acd-a2b3-0ab79fa6476f" />


Dos detalles visibles en la captura: la **distribución horaria** dibujada con bloques (`21h ████████ 1`) y el **valor del inventario** ($6.130.000), que se recalcula multiplicando precio × stock de toda la hoja `MENU`.

### Probarlo sin esperar a las 8 PM

Pulsa **Execute Workflow** en n8n. Para reprocesar un día pasado, escribe la fecha en el campo `FECHA_OBJETIVO` del nodo `Config Reporte` con formato `AAAA-MM-DD`; déjalo vacío para volver al comportamiento normal (día de hoy).

> El mismo reporte, pero solo del día en curso y bajo demanda, está también dentro del Motor de Pedidos: comando `/reporte` o botón «Ventas de hoy» del panel de administración.

---

## Base de datos (Google Sheets)

Un único documento con cinco pestañas. **Los nombres van en MAYÚSCULAS** y la primera fila debe contener los encabezados exactos.

### `MENU`

| id_producto | nombre | descripcion | precio | categoria | stock | activo |
|---|---|---|---|---|---|---|
| P1 | Pechuga | Pechuga a la plancha con arroz, ensalada y papa | 22000 | Comidas corrientes | 10 | SI |

`activo = NO` oculta el producto sin borrarlo. El `stock` lo descuenta el bot automáticamente al confirmar cada pedido.

### `PEDIDOS`

| id_pedido | id_usuario | detalles_pedido | total_pago | estado | fecha | hora |
|---|---|---|---|---|---|---|
| PED-20260811-001 | 79792… | `{"items":[…],"subtotal":66000,…}` | 66000 | RECIBIDO | 2026-08-11 | 21:14:03 |

`detalles_pedido` guarda el JSON completo del carrito: así el reporte puede desglosar por producto sin necesidad de cruces entre hojas.

### `USUARIOS`

| telegram_id | nombre_completo | departamento | puntos_lealtad |
|---|---|---|---|

No hay registro previo: la fila se crea sola en el primer contacto y la oficina se pide únicamente al confirmar el primer pedido.

### `SESSIONS`

| telegram_id | pantalla_actual | carrito_temporal | ultimo_cambio |
|---|---|---|---|

### `REPORTES`

| fecha | total_vendido | pedidos | cancelados | ticket_promedio | producto_estrella | unidades_estrella | hora_pico |
|---|---|---|---|---|---|---|---|

---

## Instalación

1. **Google Sheet** — crea el documento con las cinco pestañas y sus encabezados. Copia el ID desde la URL:
   `https://docs.google.com/spreadsheets/d/`**`ESTE_ES_EL_ID`**`/edit`
2. **Bot de Telegram** — habla con [@BotFather](https://t.me/BotFather), usa `/newbot` y guarda el token.
3. **Tu ID de Telegram** — escríbele a [@userinfobot](https://t.me/userinfobot).
4. **Importar los workflows** — en n8n: *Workflows → Import from File* con los dos archivos de `workflows/`. Se crean como workflows nuevos e inactivos; no modifican nada de lo que ya tengas.
5. **Credenciales** — crea una credencial *Telegram API* (con tu token) y una *Google Sheets OAuth2*, y asígnalas:
   - Telegram API → nodo `Telegram Trigger`
   - Google Sheets OAuth2 → los 9 nodos de Sheets del Motor y los 4 del Reporte
6. **Rellenar `Config` y `Config Reporte`** con tus valores (ver la tabla siguiente). Sustituye los tres marcadores: `TU_TOKEN_DE_TELEGRAM`, `TU_GOOGLE_SHEET_ID` y `TU_TELEGRAM_ID`.
7. **Activar** los dos workflows y escribirle `/start` al bot.

> Antes de activar, comprueba que **ningún otro workflow activo use el mismo token de bot**. Si lo hay, desactívalo primero: el webhook de Telegram es exclusivo y se lo queda el último que se active.

Si algo no responde, escribe **`/diag`** desde una cuenta administradora: el bot dirá exactamente qué hoja falla y por qué.

---

## Configuración

Todo se toca en **un solo nodo por workflow**. Ningún otro nodo tiene valores escritos a mano.

### Nodo `Config` (Motor de Pedidos)

| Variable | Ejemplo | Para qué sirve |
|---|---|---|
| `SHEET_ID` | `1AbC…` | ID del Google Sheet. Todos los nodos lo leen de aquí |
| `API_URL` | `https://api.telegram.org/bot<TOKEN>` | Base de la API de Telegram · **contiene el token** |
| `NOMBRE_NEGOCIO` | `Cafeteria Institucional` | Aparece en las cabeceras de los mensajes |
| `ADMIN_IDS` | `123456,789012` | IDs con acceso al panel y a los botones de estado |
| `CHAT_COCINA` | `-100123…` | Grupo donde llegan las comandas. Vacío → primer admin |
| `ZONA_HORARIA` | `America/Bogota` | Base de todas las fechas y horas |
| `LOCALE` | `es-CO` | Formato de separadores de miles |
| `SIMBOLO_MONEDA` / `DECIMALES` | `$` / `0` | Presentación de precios |
| `IVA_PCT` | `0` | % de IVA sobre la base. `0` lo desactiva |
| `DESCUENTO_PCT` / `DESCUENTO_DESDE` | `10` / `50000` | Descuento automático por umbral de compra |
| `PUNTOS_POR_MONEDA` | `0.01` | Puntos de lealtad por unidad monetaria |
| `MINUTOS_PREPARACION` | `15` | Tiempo estimado que se le promete al cliente |
| `MAX_CANTIDAD` | `10` | Tope de unidades por producto en un pedido |
| `ALERTA_STOCK_BAJO` | `5` | Umbral para los avisos de inventario bajo |

### Nodo `Config Reporte` (Reporte Diario)

Repite `SHEET_ID`, `API_URL`, `NOMBRE_NEGOCIO`, `ADMIN_IDS`, `ZONA_HORARIA`, `LOCALE`, `SIMBOLO_MONEDA` y `DECIMALES`, y añade `FECHA_OBJETIVO` (vacío = hoy).

> ⚠️ **`SHEET_ID`, `API_URL` y `ADMIN_IDS` deben ser idénticos en los dos workflows.** Es el error más fácil de cometer: si `ADMIN_IDS` no coincide, el panel de administración responde a una cuenta y el reporte diario llega a otra, y cuesta darse cuenta porque ninguno de los dos da error.
>
> Con `CHAT_COCINA` vacío, las comandas de cocina van al primer ID de `ADMIN_IDS` hasta que configures un grupo.

---

## Comandos

### Cliente

| Comando | Acción |
|---|---|
| `/start` · `/inicio` | Pantalla principal |
| `/menu` | Ver la carta y pedir |
| `/carrito` | Revisar el carrito |
| `/pedidos` | Historial (últimos 8) |
| `/estado` | Seguimiento en tiempo real |
| `/puntos` | Puntos de lealtad y consumo total |
| `/perfil` | Cambiar nombre u oficina |
| `/cancelar` | Vaciar carrito y reiniciar |
| `/ayuda` | Ayuda |

### Administrador

| Comando | Acción |
|---|---|
| `/admin` | Panel de control |
| `/pendientes` | Pedidos en curso, con botones de estado |
| `/stock` | Inventario bajo y valor total |
| `/reporte` | Ventas de hoy |
| `/diag` | Diagnóstico de la conexión con Google Sheets |

Todo funciona también con botones; los comandos son un atajo.

---

## Decisiones técnicas

**Toda la lógica en un solo nodo Code.** Repartirla entre nodos IF/Switch habría producido un lienzo inmanejable y estado disperso. Con un Code el flujo conversacional se lee de arriba abajo y se versiona como código.

**HTTP Request en vez del nodo nativo de Telegram.** El nodo nativo no permite `reply_markup` dinámico. Con un HTTP Request genérico apuntando a `{{ API_URL }}/{{ $json.method }}` el mismo nodo atiende `sendMessage`, `editMessageText` y `answerCallbackQuery`, que es lo que hace posible la interfaz de botones.

**Google Sheets como base de datos.** Para el volumen de una cafetería es suficiente y le da al administrador algo que ya sabe usar: puede editar precios, stock o el menú desde el móvil sin tocar n8n.

**Callbacks con formato `OP|arg1|arg2`.** Telegram limita `callback_data` a 64 bytes, así que se usan operaciones cortas (`P`, `Q`, `C`, `ST`) en vez de nombres descriptivos.

**Sesión persistida en la hoja, no en memoria.** n8n no mantiene estado entre ejecuciones; el carrito vive en `SESSIONS`.

**Un item de salida, muchos envíos.** El Code devuelve `envios[]` y un nodo Code auxiliar lo expande a un item por llamada. Añadir un mensaje nuevo es añadir un elemento al array, no un nodo al lienzo.

---

## Seguridad

Los archivos JSON de este repositorio están **sanitizados**: el token del bot, el ID de la hoja y los IDs de Telegram fueron reemplazados por marcadores.

| Marcador | Dónde está | Reemplázalo por |
|---|---|---|
| `TU_TOKEN_DE_TELEGRAM` | `API_URL` de `Config` y `Config Reporte` | El token que te dio @BotFather |
| `TU_GOOGLE_SHEET_ID` | `SHEET_ID` de `Config` y `Config Reporte` | El ID de tu Google Sheet |
| `TU_TELEGRAM_ID` | `ADMIN_IDS` de `Config` y `Config Reporte` | Tu ID numérico (te lo da @userinfobot) |

Además se eliminaron de los archivos: las **credenciales vinculadas**, el **`webhookId`**, el **`id` de cada workflow** y el **`instanceId`** de la instancia de n8n. Nada aquí apunta a una instalación concreta.

> 🔴 **Si vienes de una versión anterior de estos archivos:** el token del bot estaba escrito en texto plano dentro del nodo `Config`. Si ese archivo estuvo alguna vez en un repositorio, en un chat o en un correo, **revoca el token en @BotFather con `/revoke` y genera uno nuevo**. Quien tenga ese token controla el bot por completo.
>
> Ten en cuenta que borrar un secreto en un *commit* nuevo **no lo elimina del historial de Git**. Si ya lo subiste, revocar el token es el único remedio real.

Antes de cada `git push`, comprueba que no se te ha colado nada:

```bash
grep -rn "api.telegram.org/bot[0-9]" . && echo "HAY UN TOKEN EXPUESTO"
```

El `.gitignore` incluido ya excluye `*.local.json` y `.env`, pensados para guardar tu copia con credenciales reales fuera del control de versiones.

---

## Estructura del repositorio

```
PROYECTON8N/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── imagenes/
│       ├── 01-menu-categorias.png
│       ├── 02-comidas-corrientes-detalle.png
│       ├── 03-bebidas.png
│       ├── 04-comidas-corrientes-completo.png
│       ├── 05-selector-cantidad.png
│       ├── 06-reporte-diario-superior.png
│       └── 07-reporte-diario-inferior.png
└── workflows/
    ├── PROYECTON8N_Motor_de_Pedidos.json
    └── PROYECTON8N_Reporte_Diario_de_Ventas.json
```

Los dos JSON están formateados con indentación de 2 espacios para que los *diffs* de Git sean legibles, y llegan con `active: false` para que importarlos no active nada por accidente.

---

## Publicar en GitHub

```bash
cd PROYECTON8N
git init
git add .
git commit -m "DeliveryBot: motor de pedidos y reporte diario en n8n"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/PROYECTON8N.git
git push -u origin main
```
