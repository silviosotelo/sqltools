# Ampersand — Layer 0 and Layer 1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** build the cold core and the shell of Ampersand: connect to Oracle through OCI, execute SQL off the UI thread, cancel it, and read the results in a docked SQL window that can be detached to a real OS window.

**Architecture:** a Cargo workspace with five crates. `ampersand-oracle` owns OCI and the debug/profiler plumbing; `ampersand-sql` owns the PL/SQL lexer and statement splitter; `ampersand-meta` owns the dictionary; `ampersand-persist` owns config, keyring and history; `ampersand-app` is the egui shell. Each connection is an actor on its own thread; the UI sends requests and receives events, and never blocks on OCI.

**Tech Stack:** Rust stable, `eframe`/`egui`, `egui_dock`, `egui_extras::TableBuilder`, `oracle` 0.6 (ODPI-C) over Oracle Instant Client, `serde`/`serde_json`, Windows `keyring`.

**Spec:** `docs/superpowers/specs/2026-12-01-plsql-developer-replacement-design.md`

## Global Constraints

- Product is **closed and proprietary**. No GPL/AGPL/LGPL dependency in the binary; allowed: MIT, Apache-2.0, BSD, ISC, UPL-1.0, Zlib.
- **No code copied** from the SQLTools repo (GPL-3.0). Only verified knowledge, and it is written down in `docs/notes/oracle-protocol.md` before it is used.
- **No asset, string, icon or binary** from PL/SQL Developer. Icons come from Lucide or Tabler (ISC/MIT) or are drawn here.
- The product name is **Ampersand**; the word "Oracle" appears only in descriptions, never in the product name or logo.
- **Windows 10/11 x64 only** for this version. Oracle Instant Client is **never bundled**: detect it or ask for the path.
- **UI text in English**, centralised in one catalogue; identifiers and code in English.
- Every action must be reachable by keyboard, and no two commands may share a shortcut.
- Accessibility claim is keyboard navigation only; no screen-reader certification.
- `cargo fmt --check` and `cargo clippy --workspace --all-targets -- -D warnings` are part of every task's gate.

## Review Focus

These are the inputs and conditions the spec implies but no single test covers end to end. Each one gets its test in the task that owns the code.

1. A query that returns **zero rows, only NULLs, a CLOB or an oversized NUMBER**: the grid shows the value and never panics (Tasks 4 and 9).
2. **Cancel pressed while idle, or twice in a row**: no deadlock, the session stays usable (Task 5).
3. **Connection lost mid-fetch**: the error reaches the UI, the actor exits, and the connection can be re-opened (Task 5).
4. **Instant Client missing or of the wrong bitness**: an actionable error appears before any connection attempt, and the app still starts (Task 2).
5. **The same document open as a tab and as a detached window**: one state, no double execution (Task 13).

---

## File Structure

```
C:\Users\sotelos\ampersand\
  Cargo.toml                    workspace, shared dependency versions
  rust-toolchain.toml           stable
  scripts\check.ps1             fmt + clippy + test + build
  docs\notes\oracle-protocol.md verified DBMS_DEBUG/DBMS_PROFILER facts
  crates\
    ampersand-oracle\
      src\lib.rs                re-exports; init_client
      src\error.rs              DbError, code parsing, help URL
      src\client.rs             Instant Client discovery and init
      src\connection.rs         Connection, QueryOptions, stream()
      src\value.rs              Column, Value, Batch
    ampersand-sql\
      src\lib.rs
      src\lexer.rs              token scanner shared by splitter and completion
      src\splitter.rs           Statement, split()
      src\sqlplus.rs            SQL*Plus built-ins: SET SERVEROUTPUT, DEFINE, /
    ampersand-meta\             (empty in this plan; created by Layer 2)
    ampersand-persist\
      src\lib.rs
      src\config.rs             AppConfig, ConnectionConfig
      src\keyring.rs            password storage
      src\paths.rs              %APPDATA%\Ampersand
    ampersand-app\
      src\main.rs               eframe entry
      src\shell.rs              App, dock, layout persistence
      src\documents.rs          DocumentState, DocumentKind, DocId
      src\commands.rs           Command registry, palette
      src\session.rs            SessionActor wiring, Event -> UI state
      src\views\sql_window.rs   editor + grid + messages
      src\views\command_window.rs  SQL*Plus-style log and input
      src\views\connections.rs  connection manager dialog
      src\views\window_list.rs  Ctrl+Tab overlay
    ampersand-flow\             integration binary against Oracle (env-gated)
      src\main.rs
```

`ampersand-app` never imports `oracle::`; it talks to `ampersand-oracle` only.

---

### Task 1: Workspace, notes and the check script

**Files:**
- Create: `C:\Users\sotelos\ampersand\Cargo.toml`, `rust-toolchain.toml`, `scripts\check.ps1`
- Create: `crates\ampersand-oracle\Cargo.toml`, `crates\ampersand-sql\Cargo.toml`, `crates\ampersand-meta\Cargo.toml`, `crates\ampersand-persist\Cargo.toml`, `crates\ampersand-app\Cargo.toml`, `crates\ampersand-flow\Cargo.toml`
- Create: `crates\ampersand-oracle\src\lib.rs` (empty `pub fn placeholder() {}`), same for the others
- Create: `docs\notes\oracle-protocol.md`

**Interfaces:**
- Produces: the workspace and crate names every later task imports: `ampersand_oracle`, `ampersand_sql`, `ampersand_meta`, `ampersand_persist`, `ampersand_app`.

- [ ] **Step 1: Create the workspace and the six crates**

`Cargo.toml` lists the members and the shared versions: `serde`, `serde_json`, `thiserror`, `oracle = "0.6"`, `eframe`, `egui`, `egui_dock`, `egui_extras`, `keyring`. `rust-toolchain.toml` pins `channel = "stable"`.

- [ ] **Step 2: Add `scripts/check.ps1`**

Runs, in order and stops on the first failure: `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`, `cargo build -p ampersand-app`.

- [ ] **Step 3: Write `docs/notes/oracle-protocol.md`**

Records the facts already measured, each with the situation it was observed in: `set_breakpoint` returns `1` (`error_deferred`) before the program runs and installs it at synchronize; the breakpoint OUT binds are 5 (status) and 6 (number); `set_timeout` is a function that returns the **previous** timeout; `DETACH_SESSION` waits for a debug event (~13 s) and closing the target from another thread waits ~15 s, so stopping returns first and closes in the background; `debug_off` hangs without an attached debugger; `DBMS_PROFILER` needs `PLSQL_PROFILER_RUNNUMBER` and `proftab.sql` creates it.

- [ ] **Step 4: Run the check script**

Run: `powershell -NoProfile -File scripts\check.ps1`
Expected: exit 0, no warnings.

- [ ] **Step 5: Commit**

```bash
git init
git add -A
git commit -m "chore: workspace skeleton for Ampersand"
```

---

### Task 2: OCI client discovery and connection

**Files:**
- Create: `crates\ampersand-oracle\src\error.rs`, `src\client.rs`, `src\connection.rs`, `src\value.rs`
- Modify: `crates\ampersand-oracle\src\lib.rs`
- Test: unit tests in `src\error.rs`, `src\client.rs`; integration in `crates\ampersand-flow\tests\connect.rs`

**Interfaces:**
- Consumes: nothing.
- Produces:
  - `ampersand_oracle::DbError { code: Option<i32>, message: String, help: Option<String> }` with `DbError::from_oci(&oracle::Error) -> DbError` and `impl std::error::Error`.
  - `ampersand_oracle::init_client(path: Option<&std::path::Path>) -> Result<(), DbError>`.
  - `ampersand_oracle::ConnectSpec { user: String, password: String, target: String, sysdba: bool, prefetch: u32 }`.
  - `ampersand_oracle::Connection::open(&ConnectSpec) -> Result<Connection, DbError>`, `.execute(&self, sql: &str) -> Result<u64, DbError>`, `.stream(&self, sql: &str, opts: QueryOptions, on_columns: &mut dyn FnMut(Vec<Column>), on_rows: &mut dyn FnMut(Vec<Vec<Value>>)) -> Result<u64, DbError>`, `.break_execution(&self) -> Result<(), DbError>`.
  - `Column` and `Value` come from Task 4; Task 4 runs before this task (ruling: the value model is pure and makes the streaming signature expressible).
  - `QueryOptions { prefetch: u32, max_rows: u64 }` with `Default`.

- [ ] **Step 1: Write the failing tests**

`error.rs`: `ora_00942_becomes_code_and_help` — parse `"ORA-00942: table or view does not exist"` into `Some(942)` and a help URL ending in `ora-00942/`; `a_message_without_a_code_has_no_help` — `"something odd"` gives `None`.
`client.rs`: `a_missing_client_reports_an_actionable_error` — `init_client(Some(Path::new("C:/definitely/not/here")))` returns `Err` whose message contains `Instant Client` and the path.

- [ ] **Step 2: Run them and verify they fail**

Run: `cargo test -p ampersand-oracle`
Expected: FAIL, the functions do not exist.

- [ ] **Step 3: Implement the three modules**

`error.rs` scans `ORA-(\d{5})` and `PLS-(\d{5})` with a regex-free `find`; help URL `https://docs.oracle.com/error-help/db/ora-{code}/`. `client.rs` calls `oracle::InitParams::new().oracle_client_lib_dir(path)` and maps the failure. `connection.rs` wraps `oracle::Connection` and returns `DbError` on every call.

- [ ] **Step 4: Run the unit tests**

Run: `cargo test -p ampersand-oracle`
Expected: PASS.

- [ ] **Step 5: Add the env-gated connection test**

`crates\ampersand-flow\tests\connect.rs`: `#[ignore]` test reading `AMPERSAND_DB_USER`, `AMPERSAND_DB_PASSWORD`, `AMPERSAND_DB_TARGET`; opens, runs `select 1 from dual`, asserts the first column is `1`.

Run: `cargo test -p ampersand-flow --test connect -- --ignored`
Expected: PASS with the variables set; a clear "missing env" message without them.

- [ ] **Step 6: Commit**

```bash
git add crates/ampersand-oracle crates/ampersand-flow
git commit -m "feat(oracle): instant client discovery and connection"
```

---

### Task 3: PL/SQL-aware statement splitter

**Files:**
- Create: `crates\ampersand-sql\src\lexer.rs`, `src\splitter.rs`
- Modify: `crates\ampersand-sql\src\lib.rs`
- Test: unit tests in `src\splitter.rs`

**Interfaces:**
- Produces:
  - `ampersand_sql::Token { kind: TokenKind, start: usize, end: usize }`, `TokenKind { Word, Semicolon, Slash, String, QuotedIdent, LineComment, BlockComment, Other }`, `lex(&str) -> Vec<Token>`.
  - `ampersand_sql::Statement { text: String, start: usize, end: usize }`.
  - `ampersand_sql::split(&str) -> Vec<Statement>`.

- [ ] **Step 1: Write the failing tests**

In `splitter.rs`:
- `splits_two_sql_statements` — `"select 1 from dual; select 2 from dual"` → 2.
- `keeps_a_semicolon_inside_a_string` — `"select ';' from dual;"` → 1, text ends with `';'`.
- `ignores_semicolons_in_comments` — `"-- ;\nselect 1 from dual;"` → 1; `"/* ; */ select 1 from dual;"` → 1.
- `one_plsql_block_is_one_statement` — `"begin null; null; end;"` → 1.
- `nested_if_and_loop_do_not_split` — `"begin if 1=1 then null; end if; for i in 1..2 loop null; end loop; end;"` → 1.
- `a_unit_creation_is_one_statement` — `"create or replace procedure p is begin null; end;"` → 1.
- `a_slash_on_its_own_line_ends_the_block` — `"begin null;\nend;\n/\n"` → 1, and `"select 1 from dual\n/\n"` → 1.
- `drops_blank_and_comment_only_fragments` — `";;  -- x\n;"` → 0.

- [ ] **Step 2: Run them and verify they fail**

Run: `cargo test -p ampersand-sql`
Expected: FAIL, `split` does not exist.

- [ ] **Step 3: Implement `lex` and `split`**

`lex` walks bytes with states: single quote (with `''` escape), double quote, `--` to end of line, `/* ... */`, word characters, `;`, `/`. `split` keeps a depth counter: `begin`, `declare`, `if`, `loop`, `case` increment; `end`, `end if`, `end loop`, `end case` decrement; a `;` at depth 0 ends the statement; a `Slash` token on its own line ends it too. Fragments whose only tokens are comments or whitespace are dropped.

- [ ] **Step 4: Run the tests**

Run: `cargo test -p ampersand-sql`
Expected: PASS, 8 tests.

- [ ] **Step 5: Commit**

```bash
git add crates/ampersand-sql
git commit -m "feat(sql): PL/SQL-aware statement splitter"
```

---

### Task 4: Typed result model

**Files:**
- Create: `crates\ampersand-oracle\src\value.rs`
- Modify: `crates\ampersand-oracle\src\connection.rs`, `src\lib.rs`
- Test: unit tests in `src\value.rs`

**Interfaces:**
- Produces:
  - `Column { name: String, type_name: String, nullable: bool }`.
  - `Value { Null, Text(String), Number(String), Timestamp(String), Raw(Vec<u8>) }` with `Value::display(&self) -> &str` (`""` for `Null`, `<BLOB n>` for `Raw`).
  - `pub fn column_from_info(info: &oracle::ColumnInfo) -> Column` and `pub fn value_from_row(row: &oracle::Row, index: usize) -> Value` — the mapping `Connection::stream` uses.

- [ ] **Step 1: Write the failing tests**

- `a_null_displays_as_empty` — `Value::Null.display() == ""`.
- `a_blob_displays_its_size` — `Value::Raw(vec![0; 3]).display() == "<BLOB 3>"`.
- `a_number_keeps_its_text` — `Value::Number("123.4500".into()).display() == "123.4500"`.
- `an_oversized_text_is_not_truncated_by_the_model` — a 1 MiB `Text` keeps its full length.

- [ ] **Step 2: Run them and verify they fail**

Run: `cargo test -p ampersand-oracle value`
Expected: FAIL.

- [ ] **Step 3: Implement `value.rs` and map `oracle::Row` into it**

Use `row.sql_values()`/`column_info()` from the `oracle` crate; map by type name: `NUMBER`/`BINARY_*` → `Number`, `DATE`/`TIMESTAMP*` → `Timestamp`, `RAW`/`BLOB` → `Raw`, everything else → `Text`. Bytes are read with a cap of 1 MiB and marked in `display` when cut.

- [ ] **Step 4: Run the tests**

Run: `cargo test -p ampersand-oracle value`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add crates/ampersand-oracle
git commit -m "feat(oracle): typed result model"
```

---

### Task 5: Session actor with cancellation

**Files:**
- Create: `crates\ampersand-oracle\src\actor.rs`
- Modify: `crates\ampersand-oracle\src\lib.rs`
- Test: unit tests in `src\actor.rs` with a fake engine

**Interfaces:**
- Produces:
  - `pub trait Engine: Send + Sync { fn stream(&self, sql: &str, on_columns: &mut dyn FnMut(Vec<Column>), on_rows: &mut dyn FnMut(Vec<Vec<Value>>)) -> Result<u64, DbError>; fn cancel(&self); }`
  - `Request { Execute(String), Cancel, Commit, Rollback, Close }`.
  - `Event { Columns(Vec<Column>), Rows(Vec<Vec<Value>>), Output(Vec<String>), Finished { rows: u64, elapsed: std::time::Duration }, Error(DbError) }`.
  - `SessionActor::spawn(engine: std::sync::Arc<dyn Engine>, events: std::sync::mpsc::Sender<Event>, repaint: Box<dyn Fn() + Send + Sync>) -> ActorHandle`.
  - `ActorHandle { pub fn send(&self, request: Request); pub fn cancel(&self); }` — `send` queues, `cancel` calls the engine directly from the caller's thread, because a long `next_batch` is not reading the queue.
  - `Engine::stream` is a callback, not a pull handle: `oracle::ResultSet` borrows the connection, and owning it would need a self-referential crate.

- [ ] **Step 1: Write the failing tests**

With `FakeEngine`:
- `execute_streams_columns_then_rows_then_finished` — columns, then two row batches, then `Finished`.
- `an_error_is_reported_and_the_actor_stays_alive` — first query errors, second succeeds.
- `cancel_while_idle_does_nothing_and_does_not_block` — send `Cancel` twice, then `Execute`; the execution completes.
- `cancel_during_a_batch_reaches_the_engine` — the fake sets a flag in `cancel()`; call `handle.cancel()` while the fake sleeps 50 ms between rows; the flag is set and `Finished` still arrives.
- `a_lost_connection_ends_the_actor` — the fake returns an error after the first row batch; an `Error` event arrives and the handle's channel reports closed after `Close`.

- [ ] **Step 2: Run them and verify they fail**

Run: `cargo test -p ampersand-oracle actor`
Expected: FAIL.

- [ ] **Step 3: Implement the actor**

One thread owns the `Arc<dyn Engine>`; it reads requests from an `mpsc` channel and pushes events. `ActorHandle` keeps a clone of the `Engine` so `cancel()` can interrupt a running batch; the actor also stops fetching after a cancel. `repaint` is called after every event. On `Close` or on a transport error the thread exits and drops its clone.

- [ ] **Step 4: Run the tests**

Run: `cargo test -p ampersand-oracle actor`
Expected: PASS, 5 tests.

- [ ] **Step 5: Commit**

```bash
git add crates/ampersand-oracle
git commit -m "feat(oracle): session actor with cancellation"
```

---

### Task 6: Real engine and the flow binary

**Files:**
- Create: `crates\ampersand-oracle\src\engine.rs`
- Modify: `crates\ampersand-oracle\src\lib.rs`
- Create: `crates\ampersand-flow\src\main.rs`
- Test: `crates\ampersand-flow\tests\flow.rs` (`#[ignore]`)

**Interfaces:**
- Consumes: `Connection`, `Column`, `Value`, `Engine`, `SessionActor`.
- Produces: `ampersand_oracle::OciEngine::open(&ConnectSpec) -> Result<OciEngine, DbError>` implementing `Engine`; `ampersand-flow` exits 0 only if every scenario passes.

- [ ] **Step 1: Write the failing integration test**

`flow.rs` reads the three env vars and asserts: (1) `select 1 from dual` returns one row; (2) `select * from dual where 1=0` returns columns and zero rows; (3) a 10-second `dbms_lock.sleep` is cancelled in under 2 s and the session still answers `select 1 from dual` afterwards.

- [ ] **Step 2: Run it and verify it fails**

Run: `cargo test -p ampersand-flow --test flow -- --ignored`
Expected: FAIL, `OciEngine` does not exist.

- [ ] **Step 3: Implement `OciEngine` and the flow main**

`OciEngine` holds the `Connection`; `stream` forwards the two callbacks to `Connection::stream`; `cancel` calls `break_execution()`. The flow binary prints `PASS <scenario>` or `FAIL <scenario>: <error>` and sets the exit code.

- [ ] **Step 4: Run it against Oracle**

Run: `cargo test -p ampersand-flow --test flow -- --ignored`
Expected: PASS, 3 scenarios.

- [ ] **Step 5: Commit**

```bash
git add crates/ampersand-oracle crates/ampersand-flow
git commit -m "feat(oracle): OCI engine and end-to-end flow"
```

---

### Task 7: Configuration, connections and keyring

**Files:**
- Create: `crates\ampersand-persist\src\paths.rs`, `src\config.rs`, `src\keyring.rs`
- Modify: `crates\ampersand-persist\src\lib.rs`
- Test: unit tests with `tempfile` for config, and an env-gated keyring round trip

**Interfaces:**
- Produces:
  - `app_dir() -> PathBuf` = `%APPDATA%\Ampersand`, created if missing.
  - `ConnectionConfig { id: String, label: String, user: String, target: String, sysdba: bool, read_only: bool, environment: Option<String> }`.
  - `AppConfig { connections: Vec<ConnectionConfig> }` with `load() -> AppConfig` (defaults on missing/corrupt), `save(&self) -> Result<(), String>`.
  - `save_password(id: &str, password: &str) -> Result<(), String>`, `load_password(id: &str) -> Result<Option<String>, String>`, `delete_password(id: &str)`.

- [ ] **Step 1: Write the failing tests**

- `a_missing_config_is_the_default` — a temp dir with no file yields an empty connection list.
- `a_corrupt_config_does_not_panic` — write `{not json`, load, expect defaults.
- `connections_round_trip` — save one, load, same `id` and `label`.
- `the_file_never_contains_a_password` — save a config, read the raw file, assert it has no `password` key.

- [ ] **Step 2: Run them and verify they fail**

Run: `cargo test -p ampersand-persist`
Expected: FAIL.

- [ ] **Step 3: Implement the three modules**

`paths.rs` uses `std::env::var("APPDATA")` with a `HOME` fallback. `config.rs` writes with a temp file plus rename (a crash must not truncate the config). `keyring.rs` uses the `keyring` crate with service `com.ampersand.app` and the connection id as account.

- [ ] **Step 4: Run the tests**

Run: `cargo test -p ampersand-persist`
Expected: PASS, 4 tests.

- [ ] **Step 5: Commit**

```bash
git add crates/ampersand-persist
git commit -m "feat(persist): config, connections and keyring"
```

---

### Task 8: Shell with dock, documents and layout

**Files:**
- Create: `crates\ampersand-app\src\main.rs`, `src\shell.rs`, `src\documents.rs`
- Test: unit tests in `src\documents.rs`; harness test in `src\shell.rs` with `egui_kittest`

**Interfaces:**
- Produces:
  - `DocId(u64)`, `DocumentKind { SqlWindow, CommandWindow }`.
  - `DocumentState { id: DocId, kind: DocumentKind, title: String, sql: String, dirty: bool }`.
  - `App::new(cc: &eframe::CreationContext) -> App`; `App::open_document(kind) -> DocId`; `App::document(id) -> Option<&DocumentState>`; `App::document_mut(id) -> Option<&mut DocumentState>`.
  - Layout saved to `%APPDATA%\Ampersand\layout.json` on exit and restored on start; a corrupt layout falls back to the default split.

- [ ] **Step 1: Write the failing tests**

- `opening_a_document_makes_it_active` — `open_document(SqlWindow)` returns an id and `active()` equals it.
- `document_ids_are_unique` — two opens give different ids.
- `a_corrupt_layout_falls_back_to_the_default` — `DockState::from_json("{bad")` path returns the default tree.
- Harness: `the_shell_draws_the_four_zones` — `egui_kittest::Harness` runs the shell once and asserts the four panel titles are present in the accessibility tree of the frame.

- [ ] **Step 2: Run them and verify they fail**

Run: `cargo test -p ampersand-app`
Expected: FAIL.

- [ ] **Step 3: Implement `documents.rs` and `shell.rs`**

`shell.rs` owns `DockState<DocId>` with `left`, `center`, `right`, `bottom`; draws a menu bar, a command palette placeholder and the window list placeholder. `documents.rs` keeps the documents in a `BTreeMap<DocId, DocumentState>` and a `next_id` counter.

- [ ] **Step 4: Run the tests**

Run: `cargo test -p ampersand-app`
Expected: PASS, 4 tests.

- [ ] **Step 5: Run the app**

Run: `cargo run -p ampersand-app`
Expected: a window with the four zones; closing and reopening restores the split.

- [ ] **Step 6: Commit**

```bash
git add crates/ampersand-app
git commit -m "feat(app): dock shell and document model"
```

---

### Task 9: SQL window with a read-only grid

**Files:**
- Create: `crates\ampersand-app\src\views\sql_window.rs`, `src\views\mod.rs`
- Modify: `crates\ampersand-app\src\shell.rs`
- Test: unit tests for the view model; harness test for the grid

**Interfaces:**
- Consumes: `DocumentState`, `Column`, `Value`, `Batch`.
- Produces:
  - `ResultView { columns: Vec<Column>, rows: Vec<Vec<Value>>, status: String, error: Option<DbError> }`.
  - `SqlWindow::ui(&mut self, ui: &mut egui::Ui, doc: &mut DocumentState, result: &ResultView)`.
  - Row height fixed at `18.0`; column width from the header text with a 60 px minimum.

- [ ] **Step 1: Write the failing tests**

- `an_empty_result_shows_columns_and_zero_rows` — columns drawn, no panic.
- `a_null_cell_is_rendered_as_blank` — `Value::Null` produces an empty string.
- `a_huge_text_cell_is_clipped_in_the_cell_but_kept_in_the_model` — display is truncated for the cell, the `Value` is untouched.
- Harness: `the_grid_shows_the_first_row` — feed one row and assert the cell text is visible.

- [ ] **Step 2: Run them and verify they fail**

Run: `cargo test -p ampersand-app sql_window`
Expected: FAIL.

- [ ] **Step 3: Implement the view**

`TableBuilder` with `striped(true)`, a horizontal scroll area, and the status line under the grid (`"N rows · M ms"` or the `DbError` message with its help link).

- [ ] **Step 4: Run the tests**

Run: `cargo test -p ampersand-app sql_window`
Expected: PASS, 4 tests.

- [ ] **Step 5: Commit**

```bash
git add crates/ampersand-app
git commit -m "feat(app): SQL window with read-only grid"
```

---

### Task 10: Command window, SQL*Plus built-ins and DBMS_OUTPUT

**Files:**
- Create: `crates\ampersand-sql\src\sqlplus.rs`, `crates\ampersand-app\src\views\command_window.rs`
- Modify: `crates\ampersand-sql\src\lib.rs`, `crates\ampersand-oracle\src\connection.rs`, `crates\ampersand-app\src\views\mod.rs`, `src\shell.rs`
- Test: unit tests in `src\sqlplus.rs`; harness test in the view

**Interfaces:**
- Produces:
  - `ampersand_sql::sqlplus::SqlPlus { SetServerOutput(bool), Define { name: String, value: String }, Repeat, Run(String) }` and `parse(line: &str) -> SqlPlus`.
  - `Connection::set_server_output(&self, on: bool) -> Result<(), DbError>` and `Connection::output_lines(&self, max: usize) -> Result<Vec<String>, DbError>`.
  - `pub trait QuerySink { fn execute(&mut self, sql: &str); fn cancel(&mut self); }` in `views/mod.rs`.
  - `CommandWindow { log: Vec<String>, input: String, last: String, defines: std::collections::BTreeMap<String, String> }` with `ui(&mut self, ui: &mut egui::Ui, doc: &mut DocumentState, sink: &mut dyn QuerySink)`.

- [ ] **Step 1: Write the failing tests**

- `set_server_output_parses_both_spellings` — `"SET SERVEROUTPUT ON"` and `"set serveroutput off"`.
- `define_keeps_the_raw_value` — `"DEFINE n = 42"` → `Define { name: "n", value: "42" }`.
- `a_slash_alone_repeats` — `"/"` → `Repeat`; `"select 1 from dual"` → `Run("select 1 from dual")`.
- `comments_and_blank_lines_are_ignored` — `"-- hi"` and `"   "` → `Run("")` with an empty payload.
- Harness: `the_command_log_shows_the_session_line` — a log entry `SQL> select 1 from dual` renders.

- [ ] **Step 2: Run them and verify they fail**

Run: `cargo test -p ampersand-sql sqlplus`
Expected: FAIL, `parse` does not exist.

- [ ] **Step 3: Implement `parse`, the oracle calls and the view**

`parse` trims, upper-cases only for keyword comparison, and returns `Run` with the original text otherwise. The view appends `SQL> <line>` to the log, sends the statement through the session, renders `Event::Output` lines and the `Finished` summary, and on `Repeat` re-sends `last`. `DEFINE` values are substituted into `&name` before sending and echoed in the log.

- [ ] **Step 4: Run the tests**

Run: `cargo test -p ampersand-sql sqlplus && cargo test -p ampersand-app command_window`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add crates/ampersand-sql crates/ampersand-oracle crates/ampersand-app
git commit -m "feat(app): command window with SQL*Plus built-ins"
```

---

### Task 11: Command registry, palette and shortcut rules

**Files:**
- Create: `crates\ampersand-app\src\commands.rs`
- Modify: `crates\ampersand-app\src\shell.rs`
- Test: unit tests in `src\commands.rs`

**Interfaces:**
- Produces:
  - `Command { id: &'static str, label: &'static str, shortcut: Option<egui::KeyboardShortcut>, run: fn(&mut App) }`.
  - `commands() -> &'static [Command]`.
  - `App::run_command(id: &str) -> bool`.
  - Palette overlay on `Ctrl+Shift+P`, filtered by label and id.

- [ ] **Step 1: Write the failing tests**

- `ids_are_unique` — no duplicate `id`.
- `every_command_is_in_the_palette` — the palette list is built from `commands()`; assert the same length.
- `no_two_commands_share_a_shortcut` — collect the `Some` shortcuts, assert uniqueness.
- `an_unknown_id_returns_false` — `run_command("nope")` is `false`.

- [ ] **Step 2: Run them and verify they fail**

Run: `cargo test -p ampersand-app commands`
Expected: FAIL.

- [ ] **Step 3: Implement the registry**

Start with `File.NewSqlWindow`, `File.CloseDocument`, `Window.NextDocument`, `Connection.Connect`, `Query.Execute`, `Query.Cancel`. The menu bar and the global shortcut handler read from `commands()`; nothing is hard-coded twice.

- [ ] **Step 4: Run the tests**

Run: `cargo test -p ampersand-app commands`
Expected: PASS, 4 tests.

- [ ] **Step 5: Commit**

```bash
git add crates/ampersand-app
git commit -m "feat(app): command registry and palette"
```

---

### Task 12: Connection manager and the session in the UI

**Files:**
- Create: `crates\ampersand-app\src\views\connections.rs`
- Modify: `crates\ampersand-app\src\shell.rs`, `src\session.rs`
- Test: harness test plus unit tests for the state machine

**Interfaces:**
- Consumes: `SessionActor`, `AppConfig`, `save_password`, `load_password`.
- Produces:
  - `SessionState { Disconnected, Connecting, Connected, Failed(String) }`.
  - `App::connect(config: &ConnectionConfig) -> Result<(), String>` spawns the actor and stores its handle by `id`.
  - `App::execute(sql: &str)` sends one `Request::Execute`; events update the active document's `ResultView`.
  - `App::cancel()` sends `Request::Cancel`.
  - `SessionLink` implements `QuerySink`, so the Command Window runs statements through the same path as the SQL Window.

- [ ] **Step 1: Write the failing tests**

- `connecting_without_a_client_shows_the_error` — a missing client path leaves `SessionState::Failed` with `Instant Client` in the message and the app alive.
- `execute_without_a_connection_is_refused` — returns an error, no panic.
- `the_cancel_command_is_enabled_only_while_executing` — the `when` predicate for `Query.Cancel`.
- Harness: `the_connection_dialog_lists_saved_connections`.

- [ ] **Step 2: Run them and verify they fail**

Run: `cargo test -p ampersand-app connections`
Expected: FAIL.

- [ ] **Step 3: Implement the dialog and the event pump**

The dialog edits a `ConnectionConfig` and a password field; `Connect` loads the password from the keyring when the field is empty. The event pump drains the channel on every frame, updates `ResultView`, and calls `ctx.request_repaint()` from the actor callback.

- [ ] **Step 4: Run the tests**

Run: `cargo test -p ampersand-app connections`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add crates/ampersand-app
git commit -m "feat(app): connection manager and session wiring"
```

---

### Task 13: Detached windows and the window list

**Files:**
- Create: `crates\ampersand-app\src\views\window_list.rs`
- Modify: `crates\ampersand-app\src\shell.rs`
- Test: harness test

**Interfaces:**
- Consumes: `DocumentState`, `DocId`.
- Produces:
  - `App::detach(id: DocId)`, `App::attach(id: DocId)`, `App::detached() -> &[DocId]`.
  - Window list overlay on `Ctrl+Tab`, listing docked and detached documents with a filter; Enter activates.
  - A detached viewport title is the document title; closing it attaches the document back instead of dropping it.

- [ ] **Step 1: Write the failing tests**

- `detaching_keeps_the_same_document` — detach then `document(id)` still returns the same `sql`.
- `a_document_cannot_be_open_twice` — detach an already detached id is a no-op.
- `the_window_list_contains_docked_and_detached` — one of each gives two entries.
- Harness: `closing_a_detached_window_attaches_the_document`.

- [ ] **Step 2: Run them and verify they fail**

Run: `cargo test -p ampersand-app detach`
Expected: FAIL.

- [ ] **Step 3: Implement the viewports and the overlay**

`egui::ViewportBuilder` with `with_title`; the deferred viewport draws `SqlWindow::ui` with the same `DocumentState`. The overlay is a centred panel with a text filter and a list.

- [ ] **Step 4: Run the tests**

Run: `cargo test -p ampersand-app detach`
Expected: PASS, 4 tests.

- [ ] **Step 5: Commit**

```bash
git add crates/ampersand-app
git commit -m "feat(app): detachable documents and window list"
```

---

### Task 14: Layer 1 verification

**Files:**
- Modify: `crates\ampersand-flow\src\main.rs`
- Create: `crates\ampersand-app\tests\snapshots.rs`
- Create: `docs\notes\layer-1-evidence.md`

**Interfaces:**
- Consumes: everything above.
- Produces: the evidence file the next layer's plan starts from.

- [ ] **Step 1: Extend the flow binary with the UI-facing scenarios**

Add: split a two-statement script and run both; cancel a long query and run another; a query with a CLOB and a NULL returns through the actor without panicking; closing the connection and reopening works.

- [ ] **Step 2: Run the flow against Oracle**

Run: `cargo test -p ampersand-flow --test flow -- --ignored`
Expected: PASS, 7 scenarios, exit 0.

- [ ] **Step 3: Add the snapshot harness**

`snapshots.rs` renders the shell at 1440×900 and 1024×700 with `egui_kittest` and compares against the committed PNGs; a mismatch writes the new image next to it and fails.

Run: `cargo test -p ampersand-app --test snapshots`
Expected: PASS.

- [ ] **Step 4: Operate the app and look at it**

Run: `cargo run -p ampersand-app`. Connect with the saved connection, run `select * from a11 where rownum <= 50`, detach the window, reopen the app and confirm the layout came back.

Capture screenshots at 1440×900 and 1024×700 and record them in `docs/notes/layer-1-evidence.md` with the exact commands and their output.

- [ ] **Step 5: Run the full gate**

Run: `powershell -NoProfile -File scripts\check.ps1`
Expected: exit 0; paste the command and the result in the evidence file.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "test: layer 1 evidence and snapshots"
```
