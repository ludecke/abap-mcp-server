# ITM Project Context

## Product

i18n Translation Manager (ITM) — a classic SAP Add-on for managing translations
in S/4HANA and ECC systems. It wraps and extends the SAP LXE (Translation Workbench)
API to support custom translation workflows, quality evaluation, and connector
integrations (e.g. XTM, SAP Translation Hub).

---

## Namespace & Package Structure

| Git Repo       | SAP Package          | Description                                                         |
|----------------|----------------------|---------------------------------------------------------------------|
| ITM            | /LUDECKE/ITM         | Core translation manager                                            |
| ITM4           | /LUDECKE/ITM4        | S/4-only code                                                       |
| ITM_LIBRARY    | /LUDECKE/ITM_LIBRARY | Shared utilities/library                                            |
| LTM            | /LUDECKE/LTM         | Older code from predecessor product, still in use                   |
| XTM_CONNECT    | /LUDECKE/XTM         | XTM connector (repo name ≠ package name)                            |
| XTM_LIBRARY    | /LUDECKE/XTM         | XTM utilities/library                                               |
| STH            | /LUDECKE/STH         | SAP Translation Hub connector                                       |
| CTR            | /LUDECKE/CTR         | Separate translation storage system, not connected to ITM           |
| OS_GIT         | /LUDECKE/OS_GIT      | Mostly unchanged open-source code from abapGit (Git connector)      |
| IDTM_GIT       | /LUDECKE/ITM_GIT     | Adapted abapGit code, customized for ITM                            |

**Packages not in git (containing only test data):** /LUDECKE/FIORI_TESTING, /LUDECKE/FIO_DEV

---

## Naming Conventions

| Object type       | Pattern                       | Example                        |
|-------------------|-------------------------------|--------------------------------|
| Classes           | /LUDECKE/CL_*                 | /LUDECKE/CL_LRDL               |
| Interfaces        | /LUDECKE/IF_*                 | /LUDECKE/IF_ITM_LIBRARY        |
| Exceptions        | /LUDECKE/CX_*                 | /LUDECKE/CX_ITM_EXCEPTION      |
| Definition ifaces | /LUDECKE/IF_ITMBG_DEFINITIONS | Background/batch layer types   |
|                   | /LUDECKE/IF_ITMUI_DEFINITIONS | UI layer types                 |
| Struct types      | ty_* inside interface         | ty_itm_objects                 |
| Table types       | tt_* suffix                   | /LUDECKE/NAMESPACES_TT         |
| Local variables   | lv_* prefix                   | lv_source_string               |
| Local work areas  | wa_* prefix                   | wa_target_languages            |
| Local objects     | lo_* prefix                   | lo_data                        |
| Local tables      | i_* prefix                    | i_target_languages             |

---

## Key SAP APIs Used *(incomplete list)*

| Function Module / Type                          | Purpose                                        |
|-------------------------------------------------|------------------------------------------------|
| `LXE_OBJ_LONG_PAIR_READ_GEN`                    | Read source/target text pairs by object type   |
| `LXE_T002_CHECK_LANGUAGE`                       | Convert ISO language to R3 SPRAS               |
| `LXE_XT_FINGERPRINT_CALCULATE`                  | Compute fingerprint hash of a text             |
| `IF_LXE_TRANSLATION_OBJECT_L=>TT_LONGTEXTPAIR`  | Long text pair table type                      |

---

## Common LXE Object Types

| Type   | Description                                                              |
|--------|--------------------------------------------------------------------------|
| `LRDL` | Long text in XLIFF format — `s_text` is a full XML, not plain text       |
| `FIOL` | Standard long text object (plain text rows)                              |
| `TLGS` | Standard short text object                                               |

---

## Text Structures

| Type                              | Table type suffix | Used for                         |
|-----------------------------------|-------------------|----------------------------------|
| `/LUDECKE/TEXTS_KEYS_CMMNTS`      | `_TT`             | Long texts and i18n files        |
| `/LUDECKE/PASSED_TEXTS_LONG`      | `_TT`             | Short texts                      |

---

## Error Handling Pattern

Always raise exceptions via T100 message class `/LUDECKE/ITM`:

```abap
wa_t100_key-msgid = '/LUDECKE/ITM'.
wa_t100_key-msgno = '065'.   " see message class for number reference
wa_t100_key-attr1 = lv_error_detail.
RAISE EXCEPTION TYPE /ludecke/cx_itm_exception
  EXPORTING textid = wa_t100_key.
```

For LXE object errors: catch `CX_LXE_OBJECT`, use `get_text( )` for `attr1`.

## Logging Pattern

```abap
            CALL METHOD /ludecke/cl_itm_utility=>write_log
              EXPORTING
                project_id = iv_project_id
                severity   = 'W'
                error      = TEXT-001
                objtype    = 'I18N'
                objname    = objname.
```

---

## Test Classes

- Unit tests are **global classes** in the dedicated package `/LUDECKE/ITM_TEST`
- This package is **not linked to any abapGit repo** — system-local only
- Naming pattern: `CLASS /ludecke/cl_test_* DEFINITION FOR TESTING DURATION SHORT RISK LEVEL HARMLESS`

---

## ABAP Version & Style

- **Minimum target:** ECC 6.0 EhP7
- **Preferred:** S/4HANA
- Use modern syntax where EhP7-compatible:
  - Inline declarations: `DATA(...)`
  - String templates: `|...|`
  - Value constructors: `VALUE #(...)`

---

## Development Systems

| System | SAP Release | Purpose                                      |
|--------|-------------|----------------------------------------------|
| CU4    | S/4 2025    | Primary dev — accessed via abap-adt MCP      |
| LU4    | S/4 2020    | Secondary dev — accessed via abap-adt MCP    |

Both systems commit to the Git repos listed above.

## Interaction instructions

### Responding to requests
- ask a question about code in the project
- ask you to check code for issues
- ask ho to do something

DO NOT make the change right away. Ask me first!

I will ask you specifically to make changes if I want you to change the code.