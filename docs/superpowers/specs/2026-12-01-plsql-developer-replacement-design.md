# Reemplazo de PL/SQL Developer 17 — diseño

- **Estado:** propuesto. Pendiente de revisión del dueño antes de escribir el plan de implementación.
- **Fecha:** 2026-12-01
- **Repo del proyecto nuevo:** todavía no existe. Este documento vive acá hasta que se cree.
- **Nombre:** **Ampersand**. Repo privado `ampersand`; búsqueda de marca y dominio antes de publicar.

## 1. Objetivo y criterio de éxito

Construir una aplicación de escritorio para desarrollar y administrar Oracle desde Windows, con la misma
libertad de trabajo que PL/SQL Developer 17: varias conexiones y ventanas a la vez, editor PL/SQL con
asistente de código, browser de objetos, compilación con errores, debugger real, edición de datos,
profiling, proyectos, reportes y administración de objetos.

**Éxito:** el dueño deja de abrir PL/SQL Developer para su trabajo diario. No es "tener las features en una
lista": es operar el flujo completo (abrir conexión → editar un paquete → compilar → corregir → depurar →
consultar datos → exportar) sin otra herramienta.

**Cobertura:** las 23 áreas del inventario de paridad (`docs/parity/plsql-developer-17.md`), con estado y
evidencia por área, igual que se hizo en SQLTools.

## 2. Restricciones legales y de licencia

- Producto **cerrado y propietario**. No se publica como open source.
- **No se copia** código, binarios, íconos, textos, sonidos ni recursos de PL/SQL Developer. Tampoco se
  descompila para reproducir su implementación.
- La UI comparte **arquitectura de información y flujos** (árbol de objetos, ventanas de SQL, grilla,
  menús por objeto, atajos); la identidad visual es propia: tipografía, colores, íconos de un set abierto
  (Lucide o Tabler, licencia ISC/MIT) y textos propios.
- El nombre y el logo no pueden evocar ni confundirse con PL/SQL Developer ni con Oracle. "Oracle",
  "PL/SQL" y "SQL*Plus" son marcas de Oracle; el nombre del producto no las usa.
- Del proyecto SQLTools se reutiliza **conocimiento verificado** (documentado en `docs/notes/`), no código:
  el repo viejo es GPL-3.0 y este producto es propietario.
- Dependencias permitidas: MIT, Apache-2.0, BSD, ISC, UPL-1.0, Zlib. Nada GPL/AGPL/LGPL en el binario.
  Verificado: `oracle` 0.6.3 = `UPL-1.0/Apache-2.0`; `egui`, `eframe` = `MIT/Apache-2.0`; `egui_dock` = MIT.
- Oracle Instant Client **no se empaqueta** (licencia de Oracle): se detecta o se pide la ruta.

## 3. No objetivos

- Copiar la estética pixel a pixel de PL/SQL Developer.
- Compatibilidad binaria con su formato de proyecto o sus archivos internos.
- Modo *thin* de Oracle: sin OCI no hay `DBMS_DEBUG` ni profiler.
- macOS/Linux en la primera versión (el stack lo permite; la validación es Windows).
- Lector de pantalla / certificación WCAG: `egui` no lo soporta. La navegación por teclado sí es requisito.

## 4. Stack y consecuencias

| Componente | Elección | Motivo |
|---|---|---|
| UI | `egui` + `eframe` | un solo binario, dibujo propio, densidad controlable |
| Paneles | `egui_dock` | docking y pestañas sin escribir un window manager |
| Tablas | `egui_extras::TableBuilder` | grillas virtualizadas de miles de filas |
| Editor | `egui::TextEdit` con layouter propio; si no alcanza, editor sobre `ropey` (capa 3) | resaltado, folding y completado son el componente más caro |
| Oracle | crate `oracle` (ODPI-C) sobre Instant Client | OCI real: `DBMS_DEBUG`, profiler, cancelación |
| Persistencia | JSON para configuración y layout; JSONL para historial | sin base de datos propia hasta que haga falta |

**Consecuencias aceptadas:** dependencia de Instant Client; accesibilidad limitada; sin MDI con
cascade/tile (ver §6).

## 5. Arquitectura

### 5.1 Crates

```
ampersand-app        shell egui, vistas, comandos, atajos, layout, i18n
ampersand-oracle     conexión, sesión, ejecución, cancelación, DBMS_DEBUG, profiler
ampersand-sql        léxico PL/SQL: corte de sentencias, contexto de completado, formato
ampersand-meta       catálogo (ALL_*/USER_*), DDL, dependencias, compilación, errores
ampersand-persist    conexiones, keyring, preferencias, historial, proyectos
```

Reglas de dependencia: `app` depende de todos; los demás no dependen de `app` ni entre sí salvo
`sql`→nada y `meta`→`oracle`. `app` nunca importa `oracle::` directamente: usa la fachada del crate.

### 5.2 Hilos y actores

La UI nunca bloquea ni toca OCI.

```
UI (hilo principal)
 ├─ envía Command al SessionActor de cada conexión
 ├─ recibe Event por canal y llama ctx.request_repaint()
 └─ DebugActor y ProfileActor en hilos propios

SessionActor (un hilo por conexión)
 ├─ dueño de la Connection OCI (OCI no admite llamadas concurrentes)
 ├─ serializa Execute / Fetch / Commit / Rollback / Cancel
 └─ emite Columnas → Lotes → Fin | Error
```

- **Cancelar:** `break_execution()` sobre una sentencia en curso funciona y es el botón de cancelar.
  Excepción conocida y medida: sobre un objetivo **suspendido en `DBMS_DEBUG`**, cerrar/romper espera
  ~15 s. Por eso el debugger detiene en segundo plano y la UI responde al instante.
- **Debugger:** dos conexiones (objetivo + supervisora). Entrar/salir usan `break_any_call` (12) y
  `break_any_return` (512); el breakpoint lee los OUT 5/6; `set_timeout` es función y devuelve el timeout
  anterior, no un estado. `DETACH_SESSION` espera un evento (~13 s): no se usa para detener.
- **Profiler:** `DBMS_PROFILER` con el lock de ejecución tomado durante todo el ciclo; nunca crea DDL.

### 5.3 Modelo de error

Un solo tipo cruza la fachada:

```rust
struct DbError { code: Option<i32>, message: String, help: Option<String> }
```

`code` = ORA-/PLS- cuando existe; `help` = `https://docs.oracle.com/error-help/db/ora-NNNNN/`. La UI
muestra el mensaje y, si hay `code`, el enlace. Los errores de compilación son un tipo aparte
(`CompileError { line, position, text }`) porque se navegan desde el editor.

### 5.4 Persistencia

- `%APPDATA%/<producto>/config.json`: preferencias, conexiones (sin contraseña), atajos.
- Keyring del SO para contraseñas y clave de AI, por conexión/proveedor.
- `layout.json`: `DockState` + ventanas desacopladas.
- `history.jsonl`: una línea por sentencia ejecutada (append-only, truncado por tamaño).
- Proyectos: un `.json` por proyecto en `%APPDATA%/<producto>/projects/`.

## 6. Shell y ventanas

- `egui_dock` con zonas: **izquierda** (browser), **centro** (documentos), **derecha** (contexto:
  columnas, errores, variables, dependencias), **abajo** (resultados, mensajes, profiler, to-do).
- **Documentos:** SQL Window, Command Window, Test Window, Diagrama, Reporte, Editor de objeto. Cada uno
  tiene id, tipo, título, estado sucio y un `DocumentState` serializable.
- **Desacople:** "Abrir en ventana" crea un viewport de egui que renderiza el mismo `DocumentState`. La
  pestaña y la ventana son vistas del mismo modelo; cerrar una no destruye el estado.
- **Window List:** `Ctrl+Tab` superpone la lista de documentos (acoplados y desacoplados) con búsqueda.
- **Comandos:** una tabla única `Command { id, label, shortcut, when, run }`. Menús, paleta (`Ctrl+Shift+P`)
  y atajos la consumen. `when` decide disponibilidad (conectado, hay documento, hay selección).
- **Atajos:** por defecto los de PL/SQL Developer donde no choquen con Windows; reconfigurables.
- **i18n:** UI en inglés, textos centralizados en un catálogo; el catálogo queda listo para agregar español sin tocar código.

## 7. Modelo de dominio

- **Connection:** id, etiqueta, usuario, alias/TNS o connect string, modo (normal/sysdba), color de
  entorno, sólo lectura. Varias a la vez; cada una con su actor y su transacción.
- **Session state:** conectada, ejecutando, transacción pendiente (commit/rollback habilitados), cerrada.
- **Query:** SQL, opciones (prefetch, max rows, sustitución de variables), resultado en lotes tipados.
- **Catalog:** por esquema, carga perezosa; árbol por tipo; panel de objeto con pestañas.
- **Object editor:** formulario que **genera** DDL y lo pone en el editor; nunca ejecuta por su cuenta.

## 8. Capas

Cada capa termina con la app usable para ese nivel y con su verificación corrida.

| Capa | Entrega | Criterio de salida (observable) |
|---|---|---|
| **0. Núcleo** | actor de sesión, splitter de sentencias, modelo de resultado, errores, cancelación, keyring | las notas del protocolo volcadas en `docs/notes/oracle-protocol.md`; un binario de prueba conecta, ejecuta `select`, cancela una consulta larga y muestra el error ORA con su enlace |
| **1. Shell** | dock, pestañas, SQL Window (sólo lectura), Command Window, conexiones, mensajes, paleta | consultar y leer resultados; abrir dos SQL Window y desacoplar una |
| **2. Catálogo** | árbol completo, panel de objeto, recompilar, DDL, dependencias, to-do, export de DDL | navegar el esquema y recompilar un paquete inválido sin salir de la app |
| **3. Editor** | resaltado, folding, autocompletado por diccionario, outline, formato, compilar con errores, ir a definición | editar un paquete, compilar, saltar al error y corregirlo |
| **4. Debugger** | dos sesiones, breakpoints, call stack, variables, step, hasta excepción | depurar un paquete real de punta a punta |
| **5. Datos y performance** | grilla editable tipada, QBE, export/import, comparar datos, profiler, estadísticas | corregir una fila con conflicto detectado y perfilar una sentencia |
| **6. Objetos y admin** | create/alter de todos los tipos, scheduler (crear/ejecutar), sesiones, usuarios/roles | crear una tabla y un job desde la UI |
| **7. Proyecto** | proyectos, worksets, archivos (rename/delete/VCS), reportes paginados + CLI, templates, macros | abrir un proyecto, compilar todo y generar un reporte |
| **8. Paridad restante** | diagramas, query builder, test manager, monitores, AI, comparador | las 23 áreas con estado y evidencia |

## 9. Cobertura de las 23 áreas

| # | Área | Capa | Entregable |
|---|---|---|---|
| 1 | Editor PL/SQL | 3 | resaltado, folding, autocompletado, outline, formato, renombrar un identificador en la unidad, macros |
| 2 | Debugger | 4 | step in/over/out, breakpoints, call stack, variables, hasta excepción |
| 3 | AI Assistant | 8 | funciones predefinidas y definidas por el usuario, clave en keyring por proveedor |
| 4 | Beautifier | 3 | reglas configurables, opcional al compilar/guardar |
| 5 | SQL Window | 1 y 5 | múltiples sentencias, grilla editable por ROWID, QBE, historial |
| 6 | Command Window | 1 | SQL*Plus: `SET SERVEROUTPUT`, `/`, `@`, `@@`, `DEFINE` |
| 7 | Reports | 7 | reportes guardados, vista paginada, export, runner CLI |
| 8 | Diagrams | 8 | selección de objetos y relaciones, usado como workspace |
| 9 | Projects | 7 | buffers + objetos + notas + opciones, compilar todo, mover entre bases |
| 10 | Test Manager | 8 | sets de prueba, correr, abrir debugger al fallar |
| 11 | To-Do Items | 2 | notas en fuentes, por objeto y por proyecto |
| 12 | Object Browser | 2 | árbol configurable, DDL, dependencias, recompilar, habilitar/deshabilitar, drag&drop |
| 13 | File Browser | 1 y 7 | árbol de carpetas, abrir/guardar/renombrar/borrar, acciones externas configurables (git/svn) por comando |
| 14 | Connection List | 1 | múltiples conexiones, jerárquica, ventanas por conexión |
| 15 | Scheduler | 6 | jobs/programas/ventanas: listar, crear, habilitar, ejecutar |
| 16 | Performance | 5 | profiler por línea, estadísticas de SQL y de programas |
| 17 | Oracle Manuals | 1 y 8 | F1 contextual; manuales locales si están instalados |
| 18 | Non-PL/SQL Objects | 6 | create/alter de tablas, secuencias, sinónimos, directories, jobs, queues, usuarios, roles |
| 19 | Templates | 7 | insertar código, crear archivos desde plantilla |
| 20 | Query Builder | 8 | SELECT gráfico con joins por FK |
| 21 | Compare User Objects | 2 (motor) y 8 (UI) | diff de DDL, ventana, aplicar o guardar script |
| 22 | Export User Objects | 2 | DDL de una selección a archivo |
| 23 | Tools | 2, 5, 6 y 8 | buscar objeto, inválidos, import/export de tablas, generador de datos, ODBC, comparar datos, monitores, sesiones |

## 10. Verificación

Nada se declara hecho sin observarlo. Por capa:

1. **Unitarios:** `cargo test --workspace` (lexer, splitter, diff, DDL, mapeo de errores).
2. **UI headless:** `egui_kittest` con `Harness` para estados críticos (árbol, grilla, editor vacío, error,
   diálogo) y snapshots de imagen de las vistas principales.
3. **Integración Oracle:** binario `flow` que usa la **API de comandos** (sin UI) contra `anamnesis@desa02`:
   conectar, ejecutar, cancelar, transacción, compilar con error, debug de un paquete, profiler, conflicto
   de edición. Sale por código ≠ 0 si algo falla. Los tests que necesitan credenciales van `#[ignore]`.
4. **Visual:** capturas a 1440×900, 1280×800 y 1024×700, escala 100 % y 125 %; sin paneles recortados ni
   texto cortado. Se revisan a ojo: la suite no reemplaza ver la pantalla.
5. **Teclado:** test que recorre la tabla de comandos y falla si un comando no está en la paleta o tiene un
   atajo duplicado.
6. **Regresión por capa:** el binario `flow` completo + `cargo test` + build de release, sobre el SHA final.

## 11. Riesgos y mitigación

| Riesgo | Impacto | Mitigación |
|---|---|---|
| El editor en `egui` no alcanza para folding/multi-cursor/popup | alto | capa 3 con `TextEdit` + layouter; si falla, editor propio sobre `ropey` con render en `egui` |
| `egui_dock` no cubre ventanas desacopladas con estado compartido | medio | el estado vive en `DocumentState`; el viewport sólo lo dibuja |
| Instant Client ausente o incompatible | alto | detección en registro/PATH, ruta manual, mensaje accionable; nunca empaquetarlo |
| Debugger: protocolo con tiempos raros (ya medidos) | alto | notas verificadas en `docs/notes/`; stop en segundo plano; pruebas contra Oracle real |
| Grilla editable con tipos no textuales | medio | binds tipados o celda de sólo lectura; nunca comparar DATE como texto |
| Alcance total (23 áreas) | alto | capas con criterio de salida; ninguna capa se abre sin cerrar la anterior |

## 12. Decisiones abiertas (con valor por defecto)

| Decisión | Default hasta que se defina |
|---|---|
| Nombre y repo | **Ampersand**, repo privado `ampersand`; búsqueda de marca antes de publicar |
| Distribución | instalador firmado + zip portable; sin auto-update en la v1 |
| i18n | UI en inglés; catálogo preparado para español |
| Importar preferencias INI de PL/SQL Developer | sí, sólo lectura, en la capa 7 |
| Accesibilidad | navegación por teclado completa; sin certificación de lector de pantalla |
