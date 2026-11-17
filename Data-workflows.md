# Work with data

## Read or edit a Data Asset

Read the exact object path and reflected property path with `ReadTurboMCPDataAssetProperty`. Use `Source` set to `asset` and `Mode` set to `legacy` to obtain the current value and revision for an edit. Use `values` or `keys` to browse a collection and follow `nextOffset` until it is `-1`.

Request template for `PreviewTurboMCPDataAssetProperty`. This assumes a reflected numeric field and the revision returned by the read.

```json
{
  "Asset": "/Game/Examples/DA_Tuning.DA_Tuning",
  "Property": "Settings.RetryLimit",
  "Operation": "set",
  "Key": "",
  "Value": "4",
  "Revision": "<revision-from-read>"
}
```

Inspect the proposed value before calling `EditTurboMCPDataAssetProperty` with the same arguments. A stale revision requires a fresh read and another review. Read the value back after editing. [Read examples](https://flostyle.github.io/TurboMCP/guide.html#data-read) · [Property preview](https://flostyle.github.io/TurboMCP/guide.html#data-edit)

## Inspect Blueprint class defaults

For `ReadTurboMCPDataAssetProperty`, use `Source` set to `blueprint_defaults`, `Mode` set to `values`, a full Blueprint or generated-class path, and the exact property. The tool reads the existing loaded class default object. The values reflect the compiled class and can lag behind uncompiled editor changes. Read placed actor or live instance values separately when investigating runtime differences.

## Change a DataTable row

Call `ReadTurboMCPDataTable` with `Include` set to `schema`. Find the row and the exact reflected field. Use the default `lossless` text mode when inspecting localized text values for a later edit.

Request template for `PreviewTurboMCPDataTableRows`. Confirm that `Potion` is the intended row and `Health` is a reflected field in the table.

```json
{
  "Asset": "/Game/Examples/DT_Items.DT_Items",
  "Rows": ["Potion = Health=100"]
}
```

A set preserves omitted fields on existing rows and creates a missing row using struct defaults for omitted fields. Apply a reviewed operation with `EditTurboMCPDataTableRows`, then read back the selected row. [Table walkthrough](https://flostyle.github.io/TurboMCP/guide.html#data-tables)
