# NPP-UDL

User Defined Languages (UDL 2.1) and Function List parsers for Notepad++.

| Language | Folder | Tested with |
|---|---|---|
| IBM BASIC (InfoSphere DataStage 11.7 server / UniVerse BASIC) | [IBM-BASIC](IBM-BASIC) | Notepad++ 8.9 |

Each language folder mirrors the Notepad++ settings folders (`userDefineLangs`, `functionList`), so files can be copied straight into `%AppData%\Notepad++\`.

---

## IBM BASIC (DataStage)

### Install

1. Copy `IBM-BASIC\userDefineLangs\IBM_BASIC.udl.xml` to `%AppData%\Notepad++\userDefineLangs\`
2. Copy `IBM-BASIC\functionList\IBM_BASIC.xml` to `%AppData%\Notepad++\functionList\`
3. Add this line inside `<associationMap>` in `%AppData%\Notepad++\functionList\overrideMap.xml`:

   ```xml
   <association id="IBM_BASIC.xml" userDefinedLangName="IBM BASIC" />
   ```

4. Restart Notepad++ and choose **Language → IBM BASIC**. Files ending in `.dsb` or `.dsbasic` select it automatically; edit the `ext` attribute in the UDL file to add your own extensions.

### Highlighting

Keywords are matched case-insensitively.

| Group | Contents |
|---|---|
| Keywords1 | Structure and flow control: `IF/THEN/ELSE/END`, `LOOP/REPEAT`, `FOR/NEXT`, `GOSUB`, `CALL`, `DEFFUN`, `SETTING`, `LOCKED` … |
| Keywords2 | Statements: file and sequential I/O, `READ*`/`WRITE*`, `OPENSEQ`, `LOCATE`, select lists, `PRINT`/`CRT`, `EXECUTE` … |
| Keywords3 | Compiler directives: `$INCLUDE`, `$INSERT`, `$DEFINE`, `$IFDEF` … |
| Keywords4 | BASIC intrinsic functions: `ICONV`, `OCONV`, `FIELD`, `EREPLACE`, `TRIM`, `DCOUNT`, `FMT` … |
| Keywords5 | DataStage BASIC API: `DSAttachJob`, `DSRunJob`, `DSLogInfo`, `DSGetJobInfo` … |
| Keywords6 | System variables (`@FM`, `@VM`, `@INROWNUM` …) and routine arguments `Ans`, `ErrorCode`, `InputArg` |
| Keywords7 | Prefix match on `DSJ.`, `DSJS.`, `DSJE.`, `DSU.` (all DataStage API constants) |
| Keywords8 | DataStage macros (`DSJobName`, `DSHostName` …) and null functions (`IsNotNull`, `NullToEmpty` …) |
| Operators | `( ) [ ] { } < > = + - * / ^ : , # &` and `EQ NE LT GT LE GE AND OR MATCH MATCHES CAT` |
| Strings | `"…"`, `'…'`, `\…\` |
| Comments | `*` or `!` as the first non-blank character of a line; `;*` or `;!` after a statement |

### Function List

Shows `FUNCTION` / `SUBROUTINE` headers, alphanumeric labels (`ProcessRow:`) and numeric labels (`100:` or `100 Ans = …`). Commented-out lines are ignored.

### Folding

`BEGIN CASE`/`END CASE`, `LOOP`/`REPEAT`, `FOR`/`NEXT`, `BEGIN TRANSACTION`/`END TRANSACTION`, `$IFDEF`/`$ENDIF`.

### Known limitations

- `IF … THEN … END` blocks don't fold. The UDL engine can't tell a block `THEN` from a one-line `IF X THEN Y`.
- `REM` is highlighted as a keyword, not a comment marker, because it is also the `REM(x,y)` function and a comment marker would swallow any identifier starting with "Rem".
- End-of-line comments must be written `;*` (no space); `; *` is not recognised.
- Colours are chosen for a light theme. Default text and backgrounds follow your theme; adjust colours under **Language → User Defined Language → Define your language…**.
