# Choose a tool

| What you need | Start here |
| --- | --- |
| Find a Blueprint function or event graph | `ReadTurboMCPBlueprintLoad` with `Detail` set to `manifest`. |
| Find where an event or variable appears | `ReadTurboMCPNodeFind` restricted to the asset and graph. |
| Trace the inputs and downstream execution of one node | `ReadTurboMCPNodeContext` with the exact node ID from the reader. |
| See how nearby nodes and wires are arranged | `LookTurboMCPCapture`. Select a one-hop neighbourhood around a node. |
| Compare reflected values | `ReadTurboMCPDataAssetProperty` for an asset or loaded class defaults, or `ReadTurboMCPDataTable` for table rows. |
| Review a proposed change | Use that edit's `Preview` tool where available, then inspect the proposed effect before applying it. |
| Check a change before saving | Read back the affected content, compile Blueprints where applicable, and inspect the dirty packages. |

Start with the smallest useful scope. If a read reports a continuation cursor, limit, or skipped assets, follow the pages and account for skipped items before treating the search as complete.

Use `ReadTurboMCPToolSchema` with the registered toolset and exact tool names. If your client sends Unreal's `call_tool` directly, put the fields for the selected tool inside the inner `arguments` object. [Guide to discovery](https://flostyle.github.io/TurboMCP/guide.html#discovery) · [Tool reference](https://github.com/FloStyle/TurboMCP/blob/main/docs/user/tools.md) · [Request structure](https://github.com/FloStyle/TurboMCP/blob/main/docs/design/protocol.md)
