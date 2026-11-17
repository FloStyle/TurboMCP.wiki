# Choose a tool

Choose the tool from the question you need to answer.

| Question | Tool and useful result |
| --- | --- |
| Which graph contains the menu event? | `ReadTurboMCPBlueprintLoad` with `Detail="manifest"` lists graphs. |
| Where is the event or function call? | `ReadTurboMCPNodeFind` returns matching node IDs within the requested search scope. |
| What feeds this node, and what runs next? | `ReadTurboMCPNodeContext` reports input sources and nearby execution links. |
| How do the nodes and wires fit together? | `LookTurboMCPCapture` shows the graph, a node, or its neighbours. |
| Which control has focus in PIE? | `ReadTurboMCPPlayInputState` reports focus for the selected local player. |
| What will an edit change? | The matching Preview tool explains the proposed operation where supported. |
| Did the change work? | Read the changed content, compile affected Blueprints, then observe the behavior in PIE. |

## Find assets or widget instances

These searches answer different concrete questions.

### Which saved packages reference this texture?

Use `ReadTurboMCPRefsBatch` with these arguments:

```json
{
  "Assets": "/Game/Examples/UI/T_MenuIcon.T_MenuIcon",
  "Direction": "referencers",
  "Kinds": "hard,soft",
  "Depth": 1,
  "PageSize": 50,
  "IncludeSeeds": false
}
```

The result lists saved package references and their kinds. Copy `nextCursor` into the next request until it is empty. Keep the other inputs unchanged.

This does not identify the exact widget displaying the texture. Unsaved, configuration, and dynamic references can be absent.

### Which Widget Blueprints contain a Button?

Use `ReadTurboMCPWidgetInventory` with these arguments:

```json
{
  "Rules": "{\"class\":\"/Script/UMG.Button\"}",
  "Folder": "/Game/UI",
  "Recursive": true,
  "MatchMode": "all",
  "PageSize": 8,
  "Cursor": "first",
  "LoadUnloaded": true
}
```

The class rule also matches subclasses. Each `matches` entry identifies an asset and the evidence found within it. Inspect `matchedRules`, `evidence`, and `pageIssues`. Continue with `nextCursor` until it is empty.

The scan covers owned designer trees and graphs. Embedded widget internals, inherited trees, native implementations, and dynamic references are outside its scope. Some collection contents are also excluded. Loading candidate assets can run project code and dirty packages.

Use the returned asset and widget information to inspect the exact control. Use PIE to check whether that control appears in the running menu.

## Construct the request

The examples above contain tool arguments only. If your client uses Unreal's `call_tool` bridge, place them inside its `arguments` object:

```json
{
  "toolset_name": "TurboMCP.TurboMCPReadToolset",
  "tool_name": "ReadTurboMCPRefsBatch",
  "arguments": {
    "Assets": "/Game/Examples/UI/T_MenuIcon.T_MenuIcon",
    "Direction": "referencers",
    "Depth": 1
  }
}
```

Check the connected tool's schema when constructing a call. Read its effects as well as its parameters.

[Search walkthrough](https://flostyle.github.io/TurboMCP/guide.html#inventory) · [Tool reference](https://github.com/FloStyle/TurboMCP/blob/main/docs/user/tools.md) · [Build and test a menu](Build-and-test-a-menu-feature)
