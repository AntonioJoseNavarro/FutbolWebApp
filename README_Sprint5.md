# FutbolWebApp: Sprint 5, JugadorPosición

| | |
|---|---|
| **Ramas** | `feature/posiciones-zoomjugador`, `feature/select-jugadorposicion`, `feature/documentacion-sprint5` |
| **Última actualización** | 10 de diciembre de 2026 |

Objetivo del sprint: asignar posiciones a los jugadores a través de la tabla intermedia `jugadorposicion`. Desde la ficha del jugador se ven sus posiciones y se abre una vista para añadirlas y quitarlas, usando búsquedas (`Request_Find`) y la variable global `Found`.

Archivos propios modificados:
- `AppSrc/ZoomJugador.wo`: apartado **Posiciones** con el botón **Editar Posiciones** y la lista de posiciones del jugador.
- `AppSrc/SelectJugadorPosicion.wo`: vista nueva para añadir y quitar posiciones.
- `AppSrc/WebApp.src`: registro de la vista nueva.

Cada bloque se hizo en su propia rama `feature`, se probó y se fusionó en `develop` con `git merge --no-ff`.

---

## 1. Posiciones en la ficha del jugador (`feature/posiciones-zoomjugador`, `feature/select-jugadorposicion`)
- `ojugadorposicion_DD` (hijo de `jugador` y de `posicion`) se acota al jugador cargado:
  - `Set Constrain_File to jugador.File_Number`: solo las posiciones de ese jugador.
  - `Set Ordering to 2`: ordenadas por el índice 2 (`uqJugadorPosicion`: `JugadorID` + `PosicionID`).
- Apartado **Posiciones** (título `TituloSeccion`) con:
  - Botón **Editar Posiciones** (estilo `BotonFutbol`), que navega a `oSelectJugadorPosicion`. Como `jugadorposicion` es hija de `jugador`, la navegación es desde el padre (`nfFromParent`) y la vista llega acotada al jugador. Solo se muestra si hay un jugador cargado.
  - Lista (`cWebList`) con el nombre de cada posición, que llega por el *relate* `jugadorposicion` → `posicion`.
- Se mantiene el botón **Ver posiciones** del Sprint 2.

## 2. Vista para asignar posiciones (`feature/select-jugadorposicion`)
- Creada con el asistente **Mobile Select Wizard** de Studio (tabla principal `jugadorposicion`) y adaptada después.
- **Dos listas con DDOs distintos:**
  - **Todas las posiciones**: un DDO de `posicion` independiente (`oTodasPosiciones_DD`). Como no forma parte de la estructura principal, no se carga solo: se carga al abrir la vista con `RefreshListFromDD` en `OnNavigateForward`.
  - **Posiciones del jugador**: `ojugadorposicion_DD`, acotado al jugador que llega de la ficha.
- **Añadir posición:**
  1. Toma el jugador cargado y la posición seleccionada en la lista de todas.
  2. Busca la combinación con `Request_Find` en modo `EQ` sobre el índice 2 (`JugadorID` + `PosicionID`) y guarda la variable global `Found` en una variable local.
  3. Si ya existe, muestra el aviso **"Posición ya asignada"** y no guarda (en MySQL la combinación es única).
  4. Si no existe, busca la posición en su DDO padre (`oposicion_DD`) y guarda la nueva fila con `Request_Save`.
- **Quitar posición:** borra con `Request_Delete` la posición seleccionada en la lista del jugador. Si no hay ninguna seleccionada, muestra un aviso.
- Después de añadir o quitar, la lista del jugador se refresca con `RefreshListFromDD`.

## Mejora visual
- Cabecera tipo **cromo**, como la de la ficha: franja con los colores del club, "Editar posiciones", el nombre del jugador y su equipo con la insignia. Reutiliza las clases del cromo de `application.css` y las funciones `ClaseEquipo` y `EquipoHtml` de `Banderas.pkg`, así que no hizo falta CSS nuevo.
- Botones **Añadir posición** y **Quitar posición** del mismo tamaño que los de la ficha del jugador.

## Pruebas
Con Thibaut Courtois (Portero y Defensa):

| Prueba | Resultado |
|---|---|
| Abrir la ficha | Botón **Editar Posiciones** y lista con Portero y Defensa |
| Pulsar **Editar Posiciones** | Se abre la vista con las dos listas y el cromo del jugador |
| Añadir Delantero | Aparece en la lista del jugador |
| Añadir otra vez Delantero | Aviso **"Posición ya asignada"**, no se duplica |
| Quitar Delantero | Desaparece de la lista |
| Volver a la ficha | La lista muestra solo Portero y Defensa |

---

## Base de datos
Para probar las listas se añadieron estas asignaciones de prueba en MySQL (GitHub guarda el código, no los datos):

```sql
INSERT INTO football.jugadorposicion (ID, JugadorID, PosicionID) VALUES
(3, 1, 1),  -- Courtois: Portero
(4, 1, 2),  -- Courtois: Defensa
(5, 2, 4);  -- Carvajal: Delantero
```
