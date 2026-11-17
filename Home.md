# TurboMCP handbook

Use TurboMCP to inspect an Unreal project, make a focused change, and check the result in the editor.

## Start with a feature

Try this request on a development project with an existing Pause and Settings menu:

> Add a Settings button below Resume. Selecting Settings must open the existing Settings screen. Back must return to Pause with Settings focused. Keep Resume working.

The agent first reads the menu's widgets, graphs, and input setup. It adds the button and connects the behavior. Then it compiles the changed Blueprints and tests the route in Play In Editor.

| Action | What to check |
| --- | --- |
| Navigate to Settings | Settings receives focus. |
| Select Settings | The Settings screen opens with the intended control focused. |
| Press Back | Pause returns with Settings focused. |

[Build and test the menu feature](Build-and-test-a-menu-feature) includes request examples, input simulation, screen captures, and stop conditions. It is an illustrative recipe, not a recorded passing demo.

## Find the task you need

| Your question | Start here |
| --- | --- |
| What happens after this Blueprint event? | [Follow the node and its connections](Blueprint-inspection). |
| Which assets reference a texture, or which Widget Blueprints contain a button class? | [Choose the right search](Choose-a-tool#find-assets-or-widget-instances). |
| How do I change one Data Asset field or DataTable row? | [Read, preview, and edit the value](Data-workflows). |
| Did my edit compile and save? | [Check the separate outcomes](Editing-and-verification). |
| Why did a tool disappear, refuse, or time out? | [Inspect the failure before retrying](Troubleshooting). |

## Connect an editor

[Install and connect](Install-and-connect) explains the project plugin, per-user enable setting, and local MCP connection. TurboMCP 1.0.0 is stable for Windows on the 5.8.4 source build; Launcher builds and Unreal 5.9 are not certified yet. Use the [current engine pin](https://github.com/FloStyle/TurboMCP/blob/main/engine.lock.json), the [1.0.0 release](https://github.com/FloStyle/TurboMCP/releases/tag/v1.0.0) and [release status](https://github.com/FloStyle/TurboMCP/blob/main/docs/release-1.0.0.md) when choosing a build.

The [field guide](https://flostyle.github.io/TurboMCP/guide.html) provides task examples and recorded graph captures. The [tool catalogue](https://flostyle.github.io/TurboMCP/#catalogue) lists source parameters and effects. Use your connected editor's schema for the exact tools available in that session.
