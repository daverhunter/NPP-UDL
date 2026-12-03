# NPP-UDL

User Defined Languages (UDL 2.1) and Function List parsers for Notepad++.

| Language | Folder | Tested with |
|---|---|---|
| IBM BASIC (InfoSphere DataStage 11.7 server / UniVerse BASIC) | [IBM-BASIC](IBM-BASIC) | Notepad++ 8.9 |
| TWS Composer (IBM Workload Scheduler 10.2.8 `composer create` output) | [TWS-Composer](TWS-Composer) | Notepad++ 8.9 |
| TWS Security (IBM Workload Scheduler 10.2.8 `dumpsec` and role-based security objects) | [TWS-Security](TWS-Security) | Notepad++ 8.9 |
| TWS Optman (IBM Workload Scheduler 10.2.8 `optman ls` output) | [TWS-Optman](TWS-Optman) | Notepad++ 8.9 |

Each language folder mirrors the Notepad++ settings folders (`userDefineLangs`, `functionList`), so files can be copied straight into `%AppData%\Notepad++\`.

Notepad++ chooses a language from the file's **last** extension only, so `jobs.twsjob.txt` is treated as `.txt`. Save exports with the extension listed for each language (for example `jobs.twsjob`), or pick the language from the **Language** menu.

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

---

## TWS (IBM Workload Scheduler 10.2.8)

Built from the IBM Workload Automation 10.2.8 documentation: the *User's Guide and Reference* ("Defining scheduling objects") for composer, and the *Administration* guide ("Configuring user authorization (Security file)" and "Global options") for security and optman.

### Install

| Language | Copy to `%AppData%\Notepad++\userDefineLangs\` | Copy to `%AppData%\Notepad++\functionList\` | Extensions |
|---|---|---|---|
| TWS Composer | `TWS-Composer\userDefineLangs\TWS_Composer.udl.xml` | `TWS-Composer\functionList\TWS_Composer.xml` | `.tws` `.twsjob` `.twssched` |
| TWS Security | `TWS-Security\userDefineLangs\TWS_Security.udl.xml` | `TWS-Security\functionList\TWS_Security.xml` | `.twssec` `.dumpsec` |
| TWS Optman | `TWS-Optman\userDefineLangs\TWS_Optman.udl.xml` | (none) | `.optman` `.twsopt` |

Add these lines inside `<associationMap>` in `%AppData%\Notepad++\functionList\overrideMap.xml`, then restart Notepad++:

```xml
<association id="TWS_Composer.xml" userDefinedLangName="TWS Composer" />
<association id="TWS_Security.xml" userDefinedLangName="TWS Security" />
```

### TWS Composer

For files from `composer create file.txt <object>=...`: jobs (`$JOBS`), job streams (`SCHEDULE`), workstations (`CPUNAME`), workstation classes (`CPUCLASS`), domains, users (`USERNAME`), calendars (`$CALENDAR`), folders, variables (`$PARM`), variable tables (`VARTABLE`), prompts (`$PROMPT`), resources (`$RESOURCE`), run cycle groups (`RUNCYCLEGROUP`) and workload applications (`WAT`).

- **Highlighting:** object keywords, job stream keywords, job definition keywords, workstation attributes, enumerated values, iCalendar rules (`FREQ=DAILY;INTERVAL=2`, also inside quotes), `$MASTER`/`$THISCPU`/`$RCG`, job states (`SUCC`, `ABEND` ...), `^VAR^` variables and `${property}` references, strings, and `#`/`*` comment lines. `#` inside a line is the workstation separator (`CPU#JOB`).
- **JSDL:** an embedded job definition from `<?xml` to `</jsdl:jobDefinition>` is shown as one grey block.
- **FTA workstations:** any text from `FTA` up to and including the next `#` is shown bold on a yellow background, e.g. `FTA_LON01#` in `FTA_LON01#JOB1`. If no `#` follows on the line, the highlight stops at the end of the line.
- **Function List:** each job stream with its jobs underneath, plus job definitions, workstations, variable tables, run cycle groups, users, folders, calendars, variables, prompts and resources.
- **Folding:** `SCHEDULE`, `CPUNAME`, `CPUCLASS`, `RUNCYCLEGROUP`, `WAT`, `USERNAME` ... `END`, and `JOIN` ... `ENDJOIN`.
- **Event rules** (`composer create rules.txt eventrule=@`) are XML; open them with Notepad++'s built-in XML language.
- **Security objects** (`securityrole`, `securitydomain`, `accesscontrollist`) use the TWS Security language.

### TWS Security

For the classic security file written by `dumpsec` and for role-based security objects written by composer.

- **Highlighting:** stanza keywords (`USER`, `BEGIN`, `END`, `CONTINUE`, `ACCESS`, `SECURITYROLE` ...), object types, user and object attributes, all access keywords, attribute values (`GLOBALOPTS`, report names, workstation types ...), variables (`$MASTER`, `$THISCPU`, `$USER`, `$OWNER` ...), operators `= , + ~ @ ?`, strings and `#`/`*` comments.
- **Function List:** every `USER`, `SECURITYROLE`, `SECURITYDOMAIN` and `ACCESSCONTROLLIST`.
- **Folding:** `BEGIN` ... `END` and the role-based blocks ... `END`.

### TWS Optman

For `optman ls` output, one option per line: `longName / shortName = value`.

- **Highlighting:** all 86 global option names and their short names, values `YES NO ALL BOTH FILE DB PERSERVER PERJOB BYWORKSTATION`, numbers, and IBM message IDs (any word starting `AWS`).

### Known limitations

- **Column 1 layout:** the Function List treats any line starting in column 1 that isn't a known attribute keyword as an object name, which matches how composer writes its output. Hand-written files that put other text in column 1 may list extra entries.
- **Unbalanced folding:** `DOMAIN`, `VARTABLE` and `FOLDER` blocks don't fold, because the same words also appear inside workstation and job stream definitions. Their closing `END` has no matching fold.
- **`CONTINUE` stanzas:** a classic security stanza that ends with `CONTINUE` instead of `END` won't close its fold.
- **Light theme:** colours are chosen for a light theme. Default text and backgrounds follow your theme.
