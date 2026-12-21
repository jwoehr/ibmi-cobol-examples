# IBM i ILE COBOL with Embedded SQL

Rules and gotchas for `.cbl`, `.cblle`, and `.sqlcblle` programs on IBM i V7R5M0 220415.

## JSON_TABLE — working syntax on this system

- Use `JSON_TABLE` with **double-quoted** path strings: `PATH "$.field"`, not
  single-quoted `'$.field'`
- Use `NESTED PATH "$.array[*]" COLUMNS (...)` to expand array elements inline
- Parent scalar columns repeat on every array row; copy them only on the first
  row (`IF TRAN-IDX = 1`)
- `SYSTOOLS.JSON2BSON` / `SYSTOOLS.JSON_VAL` are **not installed** on this
  system — do not attempt to use them
- `JSON_VALUE ... RETURNING` is **not recognized** by the SQL precompiler at
  this PTF level — do not use it

## SQL host variable rules

- Declare all SQL host variables inside `EXEC SQL BEGIN DECLARE SECTION` /
  `EXEC SQL END DECLARE SECTION`
- Group-subordinate items (inside a group `01`) and OCCURS-subscripted items
  **cannot** be SQL host variables — declare flat `SQL-` or `WS-` fields and
  MOVE after fetching
- Cursor names **cannot contain hyphens**: use `JSON_CUR` or `JSONCUR`, not
  `JSON-CUR`

## SQLCA / SQL options boilerplate

Place the following inside `WORKING-STORAGE SECTION` at Area B (column 12+), in
this order:

```cobol
    EXEC SQL SET OPTION COMMIT = *NONE END-EXEC.
    EXEC SQL INCLUDE SQLCA END-EXEC.
    EXEC SQL BEGIN DECLARE SECTION END-EXEC.
01  SQL-host-var ...
    EXEC SQL END DECLARE SECTION END-EXEC.
```

- `SET OPTION` must come **before** `INCLUDE SQLCA`
- `INCLUDE SQLCA` must be **inside** `WORKING-STORAGE SECTION`, not between
  divisions or sections — if placed outside a section the SQLCA expansion lands
  in invalid territory and all of `SQLCODE`, `SQLSTATE`, `SQLERRD`, `SQLCA` will
  be undefined at compile time

## Fixed-format column rules

- Area A: columns 8-11 — division/section headers, level-01/77 items, paragraph
  names
- Area B: columns 12-72 — statements, subordinate data items, `EXEC SQL` blocks
- `EXEC SQL` must start at column 12 or later (Area B)
