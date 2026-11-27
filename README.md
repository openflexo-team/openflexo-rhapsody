# openflexo-rhapsody — Rhapsody technology adapter

**Status:** Retired <!-- Active · Frozen · POC · Deprecated · Retired: same as TA-CATALOG.md -->

Reads IBM Rhapsody projects with a SableCC grammar of its own; read only, with no FML role or action exposed.

| | |
|---|---|
| Technology | IBM Rhapsody projects (.rpy) |
| Libraries | none |
| Family | `DOC` · `R` (see the classification of `openflexo-technology-adapters/TA-CATALOG.md`) |
| Resource factories | `RPYProjectResourceFactory` (.rpy) |
| Test resource center | `http://openflexo.org/rhapsody-test` |

## FML surface

| Model slot | FML name | Roles | Edition actions and behaviours | Fetch requests |
|---|---|---|---|---|
| `RPYModelSlot` | `RPYModelSlot` | — | — | — |

## Example

No VirtualModel nor script in the test resource center yet.

## Modules

| Module | Content |
|---|---|
| `rhapsody-ta` | adapter, model slots, resources, domain model, dictionaries |
| `rhapsody-ta-parser` | SableCC grammar of the files |
| `rhapsody-ta-ui` | controller, icons, module views, inspectors |
| `rhapsody-ta-test` | tests |
| `rhapsody-ta-test-rc` | test resource center |

## Build and test

From `openflexo-dev` (local sources of the whole platform):

    ./gradlew --continue :openflexo-rhapsody:rhapsody-ta-test:cleanTest :openflexo-rhapsody:rhapsody-ta-test:test

Tests run with `ignoreFailures = true`: read the `Results:` line, not the exit status.

## Known defects and backlog

- Known defects: [KNOWN_DEFECTS.md](KNOWN_DEFECTS.md) (`RHAPSODY-D-<n>`), fixed ones in `FIXED_DEFECTS.md` (created with the first fixed defect).
- Features, evolutions and user requests: [BACKLOG.md](BACKLOG.md) (`RHAPSODY-F-<n>`).
- Issues: https://github.com/openflexo-team/openflexo-rhapsody/issues

## License

Dual-licensed under the EUPL (1.1 or later) and the GNU GPL (3 or later), as stated in the header of each source file;
[LICENSE](LICENSE) holds the text of the GPL.
