# Build and test a menu feature

This example adds one feature to an existing menu. It assumes the project already has Pause and Settings screens, a Resume button, and gamepad navigation.

**Example specification**

> Add a Settings button below Resume in the Pause menu. Selecting it opens the existing Settings screen. Back returns to Pause and focuses Settings. Resume must still close the menu.

This is a recipe to adapt to your project. No recorded end-to-end run accompanies it.

## 1. Find the existing menu

Ask the agent to identify the Widget Blueprint, the panel that contains Resume, and the code that changes screens.

Use `ReadTurboMCPWidgetTree` to locate the controls. Read their relevant properties with `ReadTurboMCPWidgetProperty`. Use the Blueprint manifest to find the menu graphs:

```json
{
  "toolset_name": "TurboMCP.TurboMCPReadToolset",
  "tool_name": "ReadTurboMCPBlueprintLoad",
  "arguments": {
    "Assets": "/Game/Examples/WBP_Menu.WBP_Menu",
    "Detail": "manifest"
  }
}
```

Use `ReadTurboMCPNodeFind` and `ReadTurboMCPNodeContext` to follow the existing screen-change and Back logic. Record the exact graph names, node IDs, and pins.

Before editing, identify three things: the destination Settings screen, the button class, and the input that means Back. Stop if the project does not provide them. That missing setup needs its own implementation decision.

## 2. Add the button and its behavior

Use the same compatible button class as the menu's existing controls. Preview adding the button to the named panel:

```json
{
  "toolset_name": "TurboMCP.TurboMCPPreviewToolset",
  "tool_name": "PreviewTurboMCPWidgetAdd",
  "arguments": {
    "Asset": "/Game/Examples/WBP_Menu.WBP_Menu",
    "Parent": "<panel-name-from-widget-tree>",
    "WidgetClass": "<button-class-path-from-this-project>",
    "Name": "SettingsButton"
  }
}
```

`WidgetAdd` appends to an existing panel. It does not create a root or automatically place the button below Resume. Check the panel order and layout before applying the matching edit.

Set the supported label and layout properties through their matching previews and edits. For a custom button, inspect how that class exposes its label.

Create the handler with `EditTurboMCPFunctionAdd` if the feature needs a new function. The new function starts without the requested behavior.

Build its body with `PreviewTurboMCPGraphAppend` and `EditTurboMCPGraphAppend`. Reuse the project's screen-change and focus logic. Discover exact node types and pin names before constructing the graph text.

Connect the activation event through the appropriate graph delegate tools. `BindFunction` can connect an existing compatible handler through a Create Event node. The consuming Bind node must also execute.

Do not use `WidgetBindAdd` for multicast `OnClicked`: that tool refuses it. For CommonUI, use the actual delegate and route found in this project.

Inspect the added widget and changed connections. Confirm that Resume still uses its original route. Arrange new nodes if needed.

## 3. Compile the changed Blueprints

Call `EditTurboMCPCompile` for the changed assets. Check each asset's compiler result. If compilation fails, correct the reported problem before starting the runtime test.

## 4. Start Play In Editor

Use Unreal's native `StartPIE` tool for the open test level. Your client may display it as `startPIE`. Use its registered schema for the session options.

Choose ordinary Play In Editor, with one in-process world and one local player. Wait for startup to complete. Then list the available input targets:

```json
{
  "toolset_name": "TurboMCP.TurboMCPReadToolset",
  "tool_name": "ReadTurboMCPPlayInputState",
  "arguments": { "Target": "list" }
}
```

Copy the returned target token. Read that target again to inspect focus and the menu's runtime button paths. Open Pause through the project's existing route.

Check that Pause is visible and Resume has focus. Do not send the test input while another screen or application owns focus.

## 5. Test navigation, activation, and Back

Slate is Unreal's UI input system. For a menu that uses standard Slate gamepad navigation, this example sends a short Down input:

```json
{
  "toolset_name": "TurboMCP.TurboMCPEditToolset",
  "tool_name": "EditTurboMCPPlayInput",
  "arguments": {
    "Target": "<target-token-from-list>",
    "Action": "hold",
    "Key": "Gamepad_LeftY",
    "Value": "-1",
    "Seconds": "0.1"
  }
}
```

The tool releases the hold automatically. Let normal editor frames run, then read the same target again. Confirm that Settings has focus before continuing. A hold can repeat, so do not assume it moves exactly one row.

If the project's confirm mapping uses `Gamepad_FaceButton_Bottom`, send it with `Action="hold"`, `Value=""`, and `Seconds="0.1"`. Use the project's actual mapping when it differs.

Capture the viewport after the input completes:

```json
{
  "toolset_name": "TurboMCP.TurboMCPLookToolset",
  "tool_name": "LookTurboMCPCapture",
  "arguments": {
    "Asset": "",
    "GraphName": "",
    "Mode": "viewport",
    "Target": "pie",
    "Size": ""
  }
}
```

Read focus again. Check that Settings is visible and that the intended control has focus. Then send the project's Back key with another short hold.

Check the screen and focus after Back. Test Resume as well.

| Test | Required result |
| --- | --- |
| Navigate Down from Resume | Settings receives focus. |
| Confirm Settings | The existing Settings screen opens and receives its intended initial focus. |
| Back from Settings | Pause returns with Settings focused. |
| Select Resume | The menu closes and gameplay resumes as before. |

Read relevant retained editor messages with `ReadTurboMCPEditorLog`. Use the test time and category to distinguish these messages from earlier activity. If the project emits route messages, compare them with the observed screen. An empty or truncated log does not prove that nothing ran.

`EditTurboMCPMenuActivate` can help test a named runtime button independently of navigation. It focuses that button and sends a short confirm press. It does not test whether Down reaches the button.

## 6. Finish or stop at the failed step

Record each test as passed, failed, or not observed. A successful input response alone is not a passed menu test.

If focus or the screen is wrong, stop the sequence. Read the state before retrying. `focus` and `activate_gameplay` move focus to the gameplay viewport, so they can interfere with menu testing.

If input remains active, use `Action="release"` for its owning target with empty `Key`, `Value`, and `Seconds`. Stop PIE with Unreal's native `StopPIE`. Check `ReadTurboMCPEditQueue` before changing assets again. A stop error can describe an EndPlay script failure even when PIE has stopped. Tokens from the old session cannot be reused.

After the checks pass, inspect `ReadTurboMCPDirtyList`. Save the intended packages with `EditTurboMCPSave` and check each save result. Report changed assets, compiler results, observed tests, and any remaining failure.


[Choose a tool](Choose-a-tool) · [Inspect a Blueprint](Blueprint-inspection) · [Apply and verify an edit](Editing-and-verification)

The [tool declarations](https://github.com/FloStyle/TurboMCP/blob/main/Plugins/TurboMCP/Source/TurboMCP/Public/Tools/TurboMCPToolsets.h) describe the input, widget, graph, and capture operations used here. The connected editor determines which native and TurboMCP tools are available.
