# IBM i COBOL Examples — project notes

## IBM i ILE COBOL with embedded SQL (.sqlcblle)

### JSON_TABLE — working syntax on this system (V7R5M0 220415)

- Use `JSON_TABLE` with double-quoted path strings: `PATH "$.field"` not
  single-quoted
- Use `NESTED PATH "$.array[*]" COLUMNS (...)` to expand array elements
- Parent scalar columns repeat on every array row (fetch once per row, copy on
  first row only)
- `SYSTOOLS.JSON2BSON` / `SYSTOOLS.JSON_VAL` are NOT installed on this system
- `JSON_VALUE ... RETURNING` is NOT recognized by the SQL precompiler on this
  PTF level

### SQL host variable rules

- Declare all SQL host variables inside `EXEC SQL BEGIN DECLARE SECTION` /
  `END DECLARE SECTION`
- Group-subordinate items and OCCURS-subscripted items CANNOT be SQL host
  variables — use flat `WS-` fields and MOVE
- Cursor names CANNOT contain hyphens: `JSON-CUR` → `JSON_CUR` or `JSONCUR`

### SQLCA / SQL options boilerplate

Must appear inside `WORKING-STORAGE SECTION` at Area B (column 12+):

```cobol
    EXEC SQL SET OPTION COMMIT = *NONE END-EXEC.
    EXEC SQL INCLUDE SQLCA END-EXEC.
    EXEC SQL BEGIN DECLARE SECTION END-EXEC.
01 SQL-host-var ...
    EXEC SQL END DECLARE SECTION END-EXEC.
```

- `SET OPTION` must come before `INCLUDE SQLCA`
- `INCLUDE SQLCA` must be inside `WORKING-STORAGE SECTION`, not between sections

### Build / test

- Compile: `CRTSQLCBLI OBJ(lib/JPARSEI) SRCFILE(lib/QCBLLESRC) COMMIT(*NONE)`
- Run: `CALL JPARSEI` from an IBM i 5250 session or via `system "CALL JPARSEI"`
  from PASE
