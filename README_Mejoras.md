# FutbolWebApp: Mejoras

| Dato | Detalle |
|---|---|
| **Ramas** | `feature/menu-horizontal` |
| **Última actualización** | 15 de diciembre de 2026 |

Mejoras de la aplicación que no pertenecen a ningún sprint. Cada mejora se hace en su propia rama `feature`, se prueba y se fusiona en `develop` con `git merge --no-ff`.

Archivos propios modificados:
- `AppSrc/WebApp.src`: menú horizontal (`oMenuBarra`) y hamburguesa solo en móvil.
- `AppSrc/Dashboard.wo`: la vista se llama **Inicio**.
- `AppHtml/CssStyle/application.css`: sección 30 (estilo del menú horizontal).

---

## 1. Menú horizontal con submenús (`feature/menu-horizontal`)
Barra debajo de la cabecera con las opciones **Inicio**, **Competición** (Ligas, Equipos), **Plantillas** (Jugadores, Entrenadores) y **Posiciones**.

- **Por qué un `cWebHtmlBox` y no `cWebMenuBar`:** según la documentación de DataFlex, `cWebMenuBar` tiene que ir dentro de un `cWebCommandBar`, y este directamente en `cWebApp` (no en la cabecera). Además, en aplicaciones *drill-down* como esta se recomienda `cWebMenuButton` (la hamburguesa). Con un `cWebHtmlBox` se dibuja la barra en HTML y CSS y se coloca dentro de la cabecera (`oBreadcrumbPanel`).
- **Navegación:** como las tarjetas del Dashboard, cada opción lleva `data-ServerOnClick` con su nombre (`ligas`, `equipos`...). En `OnClick` se abre su vista con `Send NavigatePathBegin of ghoWebApp oSelectX False`, que usa las rutas `ntNavigateBegin` ya registradas en el menú de la hamburguesa.
- **Submenús:** se abren solo con CSS (`:hover` y `:focus-within`), sin JavaScript. Tarjeta oscura con borde dorado, flechita que apunta a su opción y subtítulo en cada opción.
- **Sección activa:** el objeto se registra en la pila de vistas (`Send AddClient of oViewStack Self`). En `OnUpdateViewStack` se mira la vista de arriba de la pila (`TopViewHandle`) y se marca su sección con la línea dorada (por ejemplo, en la ficha de un jugador se marca **Plantillas** y se resalta **Jugadores**).
- **Contadores:** cada opción de los submenús muestra el número de registros (ligas, equipos, jugadores y entrenadores), contados como en el Dashboard (`Vfind` por el índice 1). Se actualizan al cargar (`OnLoad`) y cada vez que se cambia de vista.
- **Colores:** los iconos van en círculos con el color de su tarjeta del Dashboard (sección 5 de `application.css`).
- **Móvil:** la barra se oculta con `WebSetResponsive pbRender rmMobile to False`.

## 2. "Inicio" en lugar de "Dashboard"
- `Dashboard.wo`: `psCaption` de la vista pasa a **Inicio** (título de la cabecera y barra de migas).
- `WebApp.src`: la opción del menú de la hamburguesa también se llama **Inicio**.

## 3. Hamburguesa solo en el móvil
En el ordenador la hamburguesa repetía lo mismo que la barra. En `OnUpdateViewStack` de `oMenuPanel` se cambió la condición:
- Antes: `(bTop or eMode < rmMobile)`, se veía siempre en el ordenador.
- Ahora: `(bTop and eMode >= rmMobile)`, solo en el móvil, en la vista principal.

## Pruebas

| Prueba | Resultado |
|---|---|
| Pasar el ratón por Competición y Plantillas | Se abren los submenús enteros, sin cortarse |
| Pulsar cada opción (Ligas, Equipos, Jugadores, Entrenadores, Posiciones, Inicio) | Se abre su vista |
| Abrir Ligas | Competición marcada y Ligas resaltada |
| Abrir la ficha de un jugador | Plantillas marcada |
| Contadores | 2 ligas, 6 equipos, 60 jugadores y 7 entrenadores (igual que el Dashboard) |
| Modo móvil del navegador (F12, 400 px) | La barra se oculta y queda la hamburguesa |
| Ordenador | La hamburguesa ya no aparece |

---

## Pendiente
Sustituir las tarjetas del Dashboard (ahora repiten la navegación de la barra) por otro contenido en la página de Inicio.
