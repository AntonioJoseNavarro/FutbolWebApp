# FutbolWebApp: Sprint 6, Filtros y subida de PDFs

| Dato | Detalle |
|---|---|
| **Ramas** | `feature/sprint6-filtros`, `feature/validacion-firma-pdf`, `feature/carpeta-temporal-pdf` |

Objetivo del sprint:
1. Filtrar las listas de `SelectJugador` y `SelectEntrenador` por **nacionalidad**, **equipo** y **liga**.
2. Crear una vista `oSubirFiles` para guardar PDFs en dos carpetas del proyecto (**blanco** y **negro**): con un botón que sube a `blanco` y con dos zonas (`cWebGroup`) a las que se arrastran los PDFs. Solo se admiten archivos PDF.

Archivos propios modificados:
- `AppSrc/SelectJugador.wo` y `AppSrc/SelectEntrenador.wo`: filtros.
- `AppSrc/SubirFiles.wo`: vista nueva para subir PDFs y, después, validación por la firma `%PDF` y subida a una carpeta temporal.
- `AppSrc/WebResourceManager.wo`: registro de las carpetas de subida (al final, solo `temporal`).
- `AppSrc/WebApp.src`: registro de la vista nueva y opción **Subir PDFs** en el menú.
- `AppHtml/CssStyle/application.css`: secciones 36 (filtros) y 37 (Subir PDFs) e iconos del menú.
- `.gitattributes`: los PDF se tratan como archivos binarios.
- Carpetas nuevas `blanco` y `negro`, con un PDF de prueba cada una, y `temporal` con las subcarpetas `blanco` y `negro` (cada una con un archivo `.gitkeep` para que Git guarde la carpeta vacía).

---

## 1. Filtros en SelectJugador y SelectEntrenador
Encima de la lista hay tres combos (**Nacionalidad**, **Liga** y **Equipo**) y los botones **Filtrar** y **Quitar filtros**. Las dos vistas tienen el mismo código; solo cambia la tabla principal (`jugador` o `entrenador`).

- **Combos rellenados a mano** en `OnFill`, recorriendo las tablas con búsquedas y añadiendo cada opción con `AddComboItem` (valor = clave, texto = nombre):
  - Nacionalidad: las nacionalidades distintas que tienen los jugadores (o los entrenadores). Se recorre la tabla, se descartan las repetidas con `SearchArray` y se ordenan con `SortArray`. Se guarda el código de CodeMast (`ESP`...) y se muestra su nombre con `TextoNacionalidad`.
  - Liga: todas las ligas (`liga.ID`, `liga.Nombre`).
  - Equipo: todos los equipos (`equipo.ID`, `equipo.Nombre`).
  - La primera opción de cada combo es **(Todas)** / **(Todos)**, con valor vacío.
- **Valores de los filtros en propiedades del servidor** (`{ WebProperty=Server }`): `psFiltroNacionalidad`, `piFiltroLiga` y `piFiltroEquipo`. Al pulsar **Filtrar** se leen los combos con `WebGet psValue` y se guardan con `WebSet`. Así `OnConstrain` no lee la pantalla directamente, como recomienda la documentación de DataFlex.
- **Filtros en `OnConstrain` de los DDOs:**
  - DDO de `jugador` / `entrenador`: `Constrain ... Nacionalidad eq` y `Constrain ... EquipoID eq`.
  - DDO de `equipo`: `Constrain equipo.LigaID eq`. El DDO hijo (jugador o entrenador) **hereda** este filtro de su padre.
  - Cada filtro solo se aplica si tiene valor. Si hay varios, se suman (AND).
- **Filtrar:** `Send Rebuild_Constraints` del DDO principal y `Send FindFromTop` de la lista, que se vuelve a llenar desde el principio.
- **Quitar filtros:** pone los combos y las propiedades en vacío, reconstruye los filtros y rellena la lista otra vez.
- Colocación: los cinco controles en una fila de 12 columnas (`piColumnSpan` y `piColumnIndex`).
- Un entrenador sin equipo no aparece al filtrar por liga o por equipo.

## 2. Vista Subir PDFs (`oSubirFiles`)
- **Carpetas:** `blanco` y `negro`, dentro de la carpeta del proyecto. La ruta se calcula con `psHome` del workspace (`phoWorkspace(ghoApplication)`), así no depende del ordenador.
- **Seguridad:** DataFlex solo deja subir archivos a carpetas registradas. En `WebResourceManager.wo` se registran las dos carpetas con `RegisterUploadFolder` en `End_Construct_Object`. Se registran solo esas dos, no la carpeta del proyecto entera.
- **Botón "Subir PDF a blanco"** (`cWebFileUploadButton`): en `OnFileUpload` se devuelve la ruta donde guardar el archivo (`blanco\nombre.pdf`).
- **Zonas para arrastrar** (`cWebGroup` **Carpeta blanco** y **Carpeta negro**): un `cWebDragDropFileHelper` las registra con `RegisterDropTarget` y `C_WebDropOnControl`. En `OnFileDrop` se mira el grupo en el que se ha soltado el archivo (`hoDropTarget`) y se devuelve la ruta de `blanco` o de `negro`.
- **Validación (solo PDFs):** la función `RutaSubida` comprueba que la extensión sea `.pdf` y el tipo `application/pdf`. Si no lo es, devuelve una ruta vacía (DataFlex cancela la subida) y muestra el aviso **"Archivo no válido"**.
- **Por qué no se usa `psAccept`:** `psAccept` filtra en el navegador. Cuando se arrastraba un archivo que no era PDF, el navegador lo quitaba antes de enviarlo y DataFlex mostraba su error interno *"999: No file details found to start upload"*. Sin `psAccept`, todos los archivos llegan al servidor y es el servidor el que valida y muestra el aviso. Además, la validación en el servidor no se puede saltar desde el navegador.
- Al terminar cada subida (`OnFileFinished`) sale el aviso **"PDF subido"** con la carpeta donde se ha guardado.
- **Menú:** opción **Subir PDFs** en la barra horizontal y en la hamburguesa, con el icono 📄, y marcada como activa al estar en la vista.

## 3. Mejora visual
- **Filtros** (sección 36 de `application.css`):
  - **Filtrar** dorado con lupa.
  - **Quitar filtros** solo con el borde dorado.
  - Los dos botones a la altura de los combos.
- **Subir PDFs** (sección 37):
  - Botón dorado con el icono 📤.
  - **Carpeta blanco** clara con borde gris discontinuo.
  - **Carpeta negro** oscura con borde dorado discontinuo.
  - Icono 📄 y texto centrado en cada zona.
  - Al pasar un archivo por encima, la zona se ilumina en dorado.
  - Se oculta el recuadro **"DROP FILES!"** que DataFlex dibuja sobre el botón de subida al arrastrar (texto interno en inglés). Para arrastrar están las dos zonas.

## 4. Git: PDFs como binarios
Al hacer `git add` de los PDFs de prueba, Git avisó de que cambiaría sus saltos de línea (LF a CRLF), como hace con los archivos de texto. En un PDF eso puede dañar el archivo. Se añade `.gitattributes` con `*.pdf binary` para que Git no toque nunca los PDFs.

## 5. Validación por la firma del archivo (`%PDF`) (`feature/validacion-firma-pdf`)
La extensión y el MIME solo miran el nombre del archivo: el MIME lo saca el navegador de la extensión. Un `.txt` renombrado a `.pdf` pasaba la validación aunque por dentro siguiera siendo texto.

- **Firma:** todo PDF real empieza por los caracteres `%PDF`. Después de subir el archivo se leen sus 4 primeros bytes y se comprueba que sean `%PDF`.
- **Cuándo:** en `OnFileFinished`, porque en `OnFileUpload` y `OnFileDrop` el archivo todavía no está en el servidor (solo se tiene el nombre, el tamaño y el MIME).
- **Función `FirmaPdf`:**
  - `Seq_New_Channel` pide un canal libre (`Use seq_chnl.pkg`).
  - `Direct_Input` con `"binary:"` abre el archivo tal cual, byte a byte.
  - `Read_Block` lee los 4 primeros bytes.
  - `Close_Input` y `Seq_Release_Channel` cierran el archivo y liberan el canal.
- **Procedimiento `ComprobarSubida`:** si la firma no es `%PDF`, borra el archivo con `EraseFile` (solo si la ruta no está vacía, porque `EraseFile` sin ruta borraría la carpeta entera) y avisa de que el contenido no es un PDF real. Si es correcta, muestra **"PDF subido"**.
- Los dos `OnFileFinished` (botón y arrastrar) llaman a `ComprobarSubida`.
- Así hay dos filtros: antes de subir, por el nombre (extensión y MIME), y después, por el contenido (firma).

## 6. Carpeta temporal (`feature/carpeta-temporal-pdf`)
En el punto 5 el archivo se guardaba directamente en `blanco` o `negro` y, si no era un PDF real, se borraba después. Ahora el archivo **nunca llega a la carpeta final** si no es un PDF real.

- **Subcarpetas:** `temporal\blanco` y `temporal\negro`. Sirven para saber, al terminar la subida, a qué carpeta final va cada archivo.
- **`RutaSubida`:** devuelve la ruta dentro de `temporal` (`temporal\blanco\nombre.pdf` o `temporal\negro\nombre.pdf`).
- **`ComprobarSubida`:** lee la firma del archivo en `temporal`:
  - Si no es `%PDF`, lo borra de `temporal` y avisa **"Archivo no válido"**.
  - Si es `%PDF`, lo copia a `blanco` o `negro` con `CopyFile`, lo borra de `temporal` con `EraseFile` y avisa **"PDF subido"**.
- **Más seguridad:** en `WebResourceManager.wo` solo se registra `temporal` con `RegisterUploadFolder`. Según la documentación de DataFlex, sus subcarpetas heredan el permiso. Así el navegador ya no puede subir nada directamente a `blanco` ni a `negro`; solo el programa mete ahí los PDFs, después de comprobarlos.
- Las subcarpetas de `temporal` siempre se quedan vacías.
- **Comprobación con el depurador de Studio:** con un punto de parada en la línea de `CopyFile`, al subir un PDF se ve en Locals que el archivo está en `temporal\blanco` (`sLocalPath`) y que va a `blanco` (`sDestino`). Al continuar, el archivo pasa a `blanco` y `temporal\blanco` queda vacía.

## Pruebas

| Prueba | Resultado |
|---|---|
| Jugadores: Alemán + LaLiga + Real Madrid | Solo Antonio Rüdiger |
| Jugadores: **Quitar filtros** | Vuelven a salir todos |
| Entrenadores: Liga = LaLiga | Ancelotti, Flick y Simeone |
| Entrenadores: LaLiga + Real Madrid | Ancelotti |
| Entrenadores: Nacionalidad = Italiano | Ancelotti |
| Botón **Subir PDF a blanco** con `pelota_blanca.pdf` | Aviso "PDF subido" y archivo en `blanco` |
| Arrastrar `pelota_negra.pdf` a **Carpeta negro** | Aviso "PDF subido" y archivo en `negro` |
| Arrastrar `prueba_no_pdf.txt` | Aviso **"Archivo no válido"**, no se guarda |
| PDF real (`documento.pdf`) | Aviso "PDF subido" y se guarda |
| PDF renombrado a `.txt` | Se rechaza antes de subir, por la extensión |
| `.txt` renombrado a `.pdf` | Se sube, pero no empieza por `%PDF`: se borra y avisa |
| Barra horizontal: opción **Subir PDFs** | Se abre la vista y la opción queda marcada |
| Botón con `porteria_blanca.pdf` (carpeta temporal) | Pasa por `temporal\blanco`, acaba en `blanco` y `temporal\blanco` queda vacía |
| Arrastrar `porteria_negra.pdf` a **Carpeta negro** (carpeta temporal) | Pasa por `temporal\negro`, acaba en `negro` y `temporal\negro` queda vacía |
| `.txt` renombrado a `.pdf` (carpeta temporal) | Se borra de `temporal` y no llega a `blanco` ni a `negro` |
