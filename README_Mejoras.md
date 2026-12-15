# FutbolWebApp: Mejoras

| Dato | Detalle |
|---|---|
| **Ramas** | `feature/menu-horizontal` |
| **Última actualización** | 15 de diciembre de 2026 |

Mejoras de la aplicación que no pertenecen a ningún sprint. Cada mejora se hace en su propia rama `feature`, se prueba y se fusiona en `develop` con `git merge --no-ff`.

Archivos propios modificados:
- `AppSrc/WebApp.src`: menú horizontal (`oMenuBarra`) y menú de la hamburguesa en español, con las mismas opciones que la barra.
- `AppSrc/Dashboard.wo`: la vista se llama **Inicio** y se quitan las tarjetas.
- `AppHtml/CssStyle/application.css`: sección 30 (menú horizontal), hamburguesa solo en móvil y sección 31 (menú de la hamburguesa).

---

## 1. Menú horizontal con submenús (`feature/menu-horizontal`)
Barra debajo de la cabecera con las opciones **Inicio**, **Competición** (Ligas, Equipos), **Plantillas** (Jugadores, Entrenadores) y **Posiciones**.

- **Por qué un `cWebHtmlBox` y no `cWebMenuBar`:** según la documentación de DataFlex, `cWebMenuBar` tiene que ir dentro de un `cWebCommandBar`, y este directamente en `cWebApp` (no en la cabecera). Además, en aplicaciones *drill-down* como esta se recomienda `cWebMenuButton` (la hamburguesa). Con un `cWebHtmlBox` se dibuja la barra en HTML y CSS y se coloca dentro de la cabecera (`oBreadcrumbPanel`).
- **Navegación:** cada opción lleva `data-ServerOnClick` con su nombre (`ligas`, `equipos`...). En `OnClick` se abre su vista con `Send NavigatePathBegin of ghoWebApp oSelectX False`, que usa las rutas `ntNavigateBegin` registradas en el menú de la hamburguesa.
- **Submenús:** se abren solo con CSS (`:hover` y `:focus-within`), sin JavaScript. Tarjeta oscura con borde dorado, flechita que apunta a su opción y subtítulo en cada opción.
- **Sección activa:** el objeto se registra en la pila de vistas (`Send AddClient of oViewStack Self`). En `OnUpdateViewStack` se mira la vista de arriba de la pila (`TopViewHandle`) y se marca su sección con la línea dorada (por ejemplo, en la ficha de un jugador se marca **Plantillas** y se resalta **Jugadores**).
- **Contadores:** cada opción de los submenús muestra el número de registros (ligas, equipos, jugadores y entrenadores), contados con `Vfind` por el índice 1. Se actualizan al cargar (`OnLoad`) y cada vez que se cambia de vista.
- **Colores:** los iconos van en círculos con los colores de las antiguas tarjetas del Dashboard.
- **Móvil:** la barra se oculta con `WebSetResponsive pbRender rmMobile to False`.

## 2. Página de Inicio
- `Dashboard.wo`: `psCaption` de la vista pasa a **Inicio** (título de la cabecera y barra de migas).
- **Se quitan las tarjetas** del Dashboard (Bienvenido, Posiciones, Ligas, Equipos, Entrenadores y Jugadores): repetían la navegación de la barra. Se quita también su código (contadores, `Register_Object` y `Open`). La vista queda con su panel vacío para el nuevo contenido.
- Las tarjetas se entregaron en la Tarea 1 y siguen en el historial de GitHub.

## 3. Hamburguesa solo en el móvil
En el ordenador la hamburguesa repetía lo mismo que la barra.
- **Primer intento (descartado):** cambiar la condición de `OnUpdateViewStack` a `(bTop and eMode >= rmMobile)`. No funcionaba en el móvil: al cargar la página el servidor todavía no conoce el modo (DataFlex lo detecta en el navegador), así que la hamburguesa no aparecía. Se dejó la condición original `(bTop or eMode < rmMobile)`.
- **Solución:** se oculta con CSS cuando la pantalla mide **580 px o más** (`@media (min-width: 580px)`). Es el mismo límite que usa DataFlex para el modo móvil (`MobRuleController.js`), así que la barra y la hamburguesa nunca salen juntas ni faltan las dos.

## 4. Menú de la hamburguesa (sección 31 de `application.css`)
`cWebMenuButton` abre un `WebMenuList`, que Df_Material pinta en blanco. Se cambia solo desde `application.css` (sin tocar `theme.css`):
- Tarjeta oscura con borde dorado y esquinas redondeadas, título en dorado.
- Opciones en blanco con **línea separadora** entre ellas; al pasar el ratón, fondo gris, franja y texto dorados.
- Esquinas: el panel flotante que contiene el menú (`WebFlPnl`) era blanco y asomaba; se hace transparente solo el que contiene un `WebMenuList` (`:has`).

## 5. Menú de la hamburguesa en español y como la barra
- Título **Menú** con `psMenuRootCaption`.
- Mismas opciones que la barra: **Inicio**, **Competición** (Ligas, Equipos), **Plantillas** (Jugadores, Entrenadores), **Posiciones** y **Cerrar sesión** (antes "View" y "Log Out").
- **Iconos con CSS:** cada opción tiene su `psCSSClass` (`MH_Inicio`, `MH_Liga`...) y el icono se dibuja delante del texto con `::before`. Primero se probó HTML en el texto (`pbAllowHtml`), pero DataFlex borra el primer `&` de cada opción (atajos de teclado) y rompía los emojis, y el título de los submenús mostraba el HTML.
- **"Back" → "Volver":** el texto lo pone DataFlex con su traducción interna; se oculta con CSS y se muestra "Volver".

## Pruebas

| Prueba | Resultado |
|---|---|
| Pasar el ratón por Competición y Plantillas | Se abren los submenús enteros, sin cortarse |
| Pulsar cada opción de la barra | Se abre su vista |
| Abrir Ligas / la ficha de un jugador | Competición / Plantillas marcada |
| Contadores de la barra | 2 ligas, 6 equipos, 60 jugadores y 7 entrenadores |
| Página de Inicio | Barra y césped, sin tarjetas |
| Ordenador | Barra sí, hamburguesa no |
| Modo móvil del navegador (F12, 510 px) | Barra no, hamburguesa sí |
| Abrir la hamburguesa | Menú oscuro en español con iconos y separadores |
| Competición / Plantillas en la hamburguesa | Ligas y Equipos / Jugadores y Entrenadores, con "Volver" |

---

## Pendiente
Añadir contenido nuevo en el centro de la página de Inicio (donde estaban las tarjetas).
