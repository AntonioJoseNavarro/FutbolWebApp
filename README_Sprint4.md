# FutbolWebApp: Sprint 4, Data Dictionaries

| | |
|---|---|
| **Ramas** | `feature/clase-dd`, `feature/despedir-entrenador`, `feature/validacion-nacionalidad`, `feature/contador-equipos`, `feature/estilo-desplegables`, `feature/documentacion-sprint4`, `feature/nombre-solo-al-editar` |
| **Entrega** | 10 de diciembre de 2026 |
| **Cierre** | 17 de diciembre de 2026 |
| **Última actualización** | 9 de diciembre de 2026 |

Objetivo del sprint: trabajar con las clases Data Dictionary (constructor, atributos de tabla y de campo), el soporte de padres nulos, las tablas de validación (`CodeType` / `CodeMast`) y los eventos del guardado (`Request_Save`).

Archivos propios modificados:
- `DDSrc/*.dd`: los 6 Data Dictionaries (`liga`, `equipo`, `entrenador`, `jugador`, `posicion`, `jugadorposicion`).
- `AppSrc/ZoomEntrenador.wo`: botón **Despedir** y desplegable de nacionalidad.
- `AppSrc/ZoomJugador.wo`: desplegable de nacionalidad.
- `AppSrc/Banderas.pkg`: banderas y nombres a partir del código de nacionalidad.
- `AppHtml/CssStyle/application.css`: estilo de los desplegables (sección 29).

Cada bloque se hizo en su propia rama `feature`, se probó y se fusionó en `develop` con `git merge --no-ff`.

---

## 1. Construcción de la clase (`feature/clase-dd`, `feature/nombre-solo-al-editar`)
- **Clave primaria protegida** en las 6 tablas con `Set Key_Field_State Field tabla.ID to True`. El ID no se puede modificar desde la aplicación.
- **Nombre y Apellido solo se pueden escribir al crear el registro.** Al editar un registro existente quedan bloqueados. Se probaron las opciones en la ficha de Posición:

  | Opción | Escribir en un registro existente | Escribir en un registro nuevo |
  |---|---|---|
  | Sin opción | Sí | Sí |
  | `DD_NOENTER` | No | No |
  | `DD_NOPUT` | No | No |
  | `DD_DISPLAYONLY` | No | No |
  | `Key_Field_State` | No | Sí |

  Primero se usó **DisplayOnly**, pero bloquea el campo también al crear. El profesor confirmó que debe bloquearse solo al editar un registro existente, así que se cambió a **`Key_Field_State`** (protección de campo clave): solo deja escribir el valor cuando el registro se crea.
  - `posicion.Nombre`, `liga.Nombre`, `equipo.Nombre`
  - `entrenador.Nombre`, `entrenador.Apellido`
  - `jugador.Nombre`, `jugador.Apellido`
- Con el cambio vuelve a funcionar la lupa del nombre del equipo en las fichas de entrenador y jugador, que con DisplayOnly no se abría.
- Probado en las 5 tablas: en un registro existente no deja escribir y en uno nuevo sí. Crear un jugador y editar su nacionalidad guarda correctamente.
- **Campos obligatorios** (`DD_REQUIRED`) en los campos `NOT NULL`: muestran un asterisco rojo y el aviso de DataFlex en lugar de un error de base de datos.
  - `posicion.Nombre`
  - `liga.Nombre`, `liga.Pais`, `liga.EquiposMax` (`liga.Equipos` no, porque una liga nueva tiene 0 equipos)
  - `equipo.Nombre`, `equipo.LigaID`
  - `entrenador.Nombre`, `entrenador.Apellido`
  - `jugador.Nombre`, `jugador.Apellido`
  - `jugadorposicion.JugadorID`, `jugadorposicion.PosicionID`
  - `EquipoID` de entrenador y de jugador no es obligatorio, porque admite `NULL`.

## 2. Despedir entrenador (`feature/despedir-entrenador`)
- DataFlex no trabaja con `NULL`: guarda "sin equipo" como `0`, y en MySQL un `0` en la clave ajena da error (no existe el equipo 0).
- En `centrenadorDataDictionary.dd`:
  - `Set ParentNullAllowed equipo.File_Number to True`: el entrenador puede no tener equipo.
  - Evento `Attach_Main_File` (el último antes de enviar a MySQL): si `entrenador.EquipoID` es 0, se marca la columna con `DF_FIELD_IS_NULL` y se guarda `NULL`.
- En `ZoomEntrenador.wo`, botón **Despedir**: hace `Send Clear of oequipo_DD`, que vacía el equipo y, por propagación, la liga. Al pulsar **Guardar**, el *attach* copia el vacío a `EquipoID`.
- Comprobado en MySQL: el entrenador despedido queda con `EquipoID = NULL`.

## 3. Validación de nacionalidades (`feature/validacion-nacionalidad`)
- La columna `Code` de `CodeMast` admite 10 caracteres y "Mozambiqueño" tiene 12, así que se usan **códigos de 3 letras** (`ESP`, `ALE`, `HOL`...) con su nombre en `Description`, como en el ejemplo de clase.
- En `CodeType` se creó el tipo `NACION` y en `CodeMast` las 19 nacionalidades que tienen los jugadores y entrenadores (ver la sección [Base de datos](#base-de-datos)).
- Jugadores y entrenadores guardan ahora el **código** de su nacionalidad.
- En los DD de jugador y entrenador, un objeto `CodeValidationTable` con `Type_Value` `NACION` y `Set Field_Value_Table` en el campo `Nacionalidad`. Un valor que no está en la tabla da **"Invalid Value"** y no se guarda.
- En las fichas, el campo Nacionalidad es un **desplegable** (`cWebCombo`) que se rellena solo con la tabla de validación: muestra el nombre ("Español") y guarda el código (`ESP`).
- `Banderas.pkg`: `CodigoBandera` reconoce los códigos y la nueva función `TextoNacionalidad` busca el nombre en `CodeMast`, para que las listas y los cromos sigan mostrando bandera y nombre.

## 4. Contador de equipos por liga (`feature/contador-equipos`)
- En `cequipoDataDictionary.dd`, con los eventos del guardado:
  - `Backout`: se ejecuta con la liga **antigua** y le resta 1 a `liga.Equipos` (también al borrar un equipo).
  - `Update`: se ejecuta con la liga **nueva** y le suma 1 (también al crear un equipo).
  - `Validate_Save`: si la liga nueva supera `EquiposMax`, muestra el aviso **"Liga completa"** y cancela el guardado.
- Al ser una transacción, si el guardado se cancela se hace *rollback* y la resta y la suma también se deshacen.
- Probado: al pasar el Atlético de Madrid a la Premier League, LaLiga queda en 2 / 20 y la Premier en 4 / 20; con el máximo de LaLiga a 2 no deja devolverlo y el contador no cambia.

## Mejora visual (`feature/estilo-desplegables`)
- Desplegables de nacionalidad con texto blanco como el resto de campos y la lista abierta en modo oscuro, con la opción elegida en dorado (`application.css`, sección 29).

---

## Base de datos
Estos cambios están solo en MySQL (GitHub guarda el código, no los datos). Para reproducir la aplicación hay que ejecutarlos en la base de datos `football`:

```sql
-- Tipo de validacion
INSERT INTO football.codetype (Type, Description, Comment)
VALUES ('NACION', 'Nacionalidad', NULL);

-- Nacionalidades validas
INSERT INTO football.codemast (Type, Code, Description) VALUES
('NACION', 'ALE', 'Alemán'),
('NACION', 'ARG', 'Argentino'),
('NACION', 'BEL', 'Belga'),
('NACION', 'BRA', 'Brasileño'),
('NACION', 'COL', 'Colombiano'),
('NACION', 'EGI', 'Egipcio'),
('NACION', 'ESC', 'Escocés'),
('NACION', 'ESL', 'Esloveno'),
('NACION', 'ESP', 'Español'),
('NACION', 'FRA', 'Francés'),
('NACION', 'HUN', 'Húngaro'),
('NACION', 'ING', 'Inglés'),
('NACION', 'ITA', 'Italiano'),
('NACION', 'MOZ', 'Mozambiqueño'),
('NACION', 'HOL', 'Neerlandés'),
('NACION', 'NOR', 'Noruego'),
('NACION', 'POL', 'Polaco'),
('NACION', 'POR', 'Portugués'),
('NACION', 'URU', 'Uruguayo');

-- Cambiar el nombre de la nacionalidad por su codigo
UPDATE football.jugador j
JOIN football.codemast c
  ON c.Type = 'NACION' AND c.Description = j.Nacionalidad
SET j.Nacionalidad = c.Code
WHERE j.ID > 0;

UPDATE football.entrenador e
JOIN football.codemast c
  ON c.Type = 'NACION' AND c.Description = e.Nacionalidad
SET e.Nacionalidad = c.Code
WHERE e.ID > 0;
```