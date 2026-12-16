# FutbolWebApp: Sprint 2, Navegación

| Dato | Detalle |
|---|---|
| **Ramas** | `feature/nav-from-parent-boton`, `feature/nav-from-parent-lista`, `feature/nav-undefined` |

> **Nota:** este sprint se entregó en su momento como documento PDF, porque tenía dudas sobre si entregarlo en un documento o en un README. Este README se ha creado después, a partir de ese PDF y del código y el historial de Git del proyecto, para que la documentación de todos los sprints esté en el repositorio con el mismo formato.

Objetivo del sprint: entender cómo se navega entre vistas en una aplicación web *drill-down* de DataFlex y probar los cuatro tipos de navegación con las vistas del proyecto.

Conceptos del sprint:
- **Drill-down:** navegar desde lo más general hasta el sitio concreto al que se quiere llegar.
- **Mobile Touch:** aplicaciones web con estilo de móvil, con vistas sencillas por las que se va navegando.
- **Breadcrumb** (migas de pan): muestra dónde estás y de dónde vienes.
- **ViewStack:** pila (LIFO) con las vistas abiertas.
- **Participantes:** `InvokingView`, `InvokingObject`, `InvokedView`, `InvokedObject` y el `ViewStack`.
- **Modos de navegación:**
  - `ntNavigateForward`: hay intercambio de información entre las vistas.
  - `ntNavigateForwardCustom`: no hay intercambio de información.
  - `ntNavigateBegin` (menú de la hamburguesa): vacía la pila y empieza de nuevo, sin intercambio de información.
- **Eventos:** `OnGetNavigateForwardData` (InvokingObject), `OnNavigateForward` (InvokedView), `OnGetNavigateBackData` (InvokedObject) y `OnNavigateBack` (InvokingObject).
- El tipo de navegación (`nfFromMain`, `nfFromChild`, `nfFromParent`, `nfUndefined`) depende de la relación entre los DD de las vistas.

Archivos propios modificados:
- `AppSrc/ZoomLiga.wo`: botón **Ver equipos de esta liga** y, después, la lista **Equipos de esta liga**.
- `AppSrc/ZoomJugador.wo`: botón **Ver posiciones**.
- `AppHtml/CssStyle/application.css`: secciones 11 (`BotonFutbol`) y 12 (`TituloSeccion`).

Cada punto con código se hizo en su propia rama `feature`, se probó y se fusionó en `develop` con `git merge --no-ff`.

---

## 1. From Main (Select → Zoom). ¿Qué pasa con el InvokingObject?
- El **InvokingObject** es el objeto del Select que inicia la navegación (normalmente la lista).
- Como su DD y el del Zoom son de la misma tabla, la navegación es **`nfFromMain`**, y el Zoom muestra el mismo registro que estaba seleccionado en la lista.
- Al cerrar el Zoom, se vuelve al InvokingObject.

## 2. From Child (Zoom hijo → Select padre)
- Desde la ficha de un jugador (`ZoomJugador`), el botón de búsqueda del equipo (`pbPromptButton` y `WebRegisterPath ntNavigateForward oSelectEquipo`) abre `SelectEquipo`.
- `jugador` es hija de `equipo`, así que la navegación es **`nfFromChild`**. Al elegir un equipo en la lista, `OnRowClick` cierra la vista (`NavigateClose`) y el equipo elegido vuelve a la ficha del jugador.

## 3. From Parent (Zoom liga)
### 3.1. Botón en Zoom liga que muestra los equipos de esa liga (`feature/nav-from-parent-boton`)
- Botón **Ver equipos de esta liga** (`oVerEquiposBtn`) con `WebRegisterPath ntNavigateForward oSelectEquipo`.
- `equipo` es hija de `liga`, así que la navegación es **`nfFromParent`** y `SelectEquipo` llega acotado a los equipos de la liga cargada.
- El botón solo se muestra si hay una liga cargada (`pbRender` con `bHasRecord`).
- `oSelectEquipo` se declara con `Register_Object` (y no con `Use`) para evitar una inclusión circular: SelectEquipo → ZoomEquipo → SelectLiga → ZoomLiga.

### 3.2. En vez del botón, los equipos de esa liga dentro de Zoom liga (`feature/nav-from-parent-lista`)
- Se quita el botón y se añade un DD de `equipo` hijo del de `liga`:
  - `Set DDO_Server to oliga_DD`
  - `Set Constrain_File to liga.File_Number`: solo se ven los equipos de la liga cargada.
- Título **Equipos de esta liga** (`cWebLabel` con la clase `TituloSeccion`) y lista (`cWebList`) con el ID y el nombre del equipo con su insignia (`EquipoHtml`).

## 4. Undefined (Zoom jugador → Select posición) (`feature/nav-undefined`)
- Botón **Ver posiciones** (`oVerPosicionesBtn`) en `ZoomJugador`, con `WebRegisterPath ntNavigateForward oSelectPosicion`. Solo se muestra si hay un jugador cargado.
- **¿Hay relación entre ellas?** No directa. Las dos tablas son padres de la tabla intermedia `jugadorposicion` (relación N:M), pero ninguna es padre ni hija de la otra. Por eso DataFlex no puede intercambiar datos entre sus DD, la navegación es **`nfUndefined`** y `SelectPosicion` muestra todas las posiciones, sin filtrar por jugador.

## Mejora visual
- **Sección 11 de `application.css`:** clase `BotonFutbol` para los botones de navegación (dorado con borde blanco, estilo marcador, y sube un poco al pasar el ratón). La variante `IconoEquipos` añade el icono de una camiseta.
- **Sección 12:** clase `TituloSeccion` para los títulos dentro de las fichas (texto dorado en negrita con una línea inferior), por ejemplo **Equipos de esta liga**.

## Pruebas

| Prueba | Resultado |
|---|---|
| Ficha de Thibaut Courtois → búsqueda del equipo | Se abre la lista de equipos (From Child) |
| LaLiga → **Ver equipos de esta liga** | Real Madrid, FC Barcelona y Atlético de Madrid |
| Pulsar Real Madrid en esa lista | Se abre la ficha del Real Madrid |
| Ficha de LaLiga (sin botón) | Lista **Equipos de esta liga** con Real Madrid, FC Barcelona y Atlético de Madrid |
| Ficha de la Premier League | Manchester City, Liverpool FC y Arsenal FC |
| Ficha de Thibaut Courtois → **Ver posiciones** | Todas las posiciones, sin filtrar por jugador (Undefined) |
| Pulsar Portero en esa lista | Se abre la ficha de Portero |
