# Apply and verify an edit

1. **Read the current state.** Record the exact asset, graph, and nodes, pins, or properties you intend to change. Start with a small edit in a version-controlled project.
2. **Preview the proposed change.** Use the matching preview where available. For a graph connection, check which existing links would be displaced. If a preview reports stale input or a different change from the one you expected, read the target again before proceeding.
3. **Apply one edit and read it back.** Wait for the call to return, inspect the tool outcome, then read the affected content. For a wire, inspect both endpoints. If a response is lost, [inspect the state before retrying](Troubleshooting).
4. **Compile and try the behavior.** After Blueprint changes, use `EditTurboMCPCompile` and check each asset's result. When behavior matters, test it in PIE and stop PIE before saving. Compilation checks the Blueprint compiler's outcome. Runtime behavior requires its own observation.
5. **Save the intended packages.** Inspect `ReadTurboMCPDirtyList` and use `EditTurboMCPSave` with the intended asset paths. Check each save result. A batch can write some assets even if another fails. Review the resulting source-control changes.

Preview, edit, compile, and save are separate decisions. Some tools perform additional work as part of an edit. Check the current schema for the selected tool's side effects. [Graph connection preview](https://flostyle.github.io/TurboMCP/guide.html#graph-edits) · [Compile and save walkthrough](https://flostyle.github.io/TurboMCP/guide.html#results) · [Tool reference](https://github.com/FloStyle/TurboMCP/blob/main/docs/user/tools.md)
