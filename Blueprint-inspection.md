# Inspect a Blueprint

For a question such as “What runs after Start Request?”, work from the event to the surrounding nodes.

1. Pass the Blueprint's object path in `Assets` to `ReadTurboMCPBlueprintLoad` with `Detail` set to `manifest`. Pick the exact graph name from the result.
2. Use `ReadTurboMCPNodeFind` with `Asset`, `GraphName`, and `Words` to locate the event. Copy an exact node ID into `ReadTurboMCPNodeContext`. Check input sources and the first outgoing execution links before increasing `NextHops`.
3. Capture that node's one-hop neighbourhood if the links are easier to follow visually. In the Pages example, execution reaches a Sequence whose first output reaches a delegate binding and whose second reaches a Branch. The delegate wire identifies the event being bound. [Search walkthrough](https://flostyle.github.io/TurboMCP/guide.html#blueprint-reading) · [Capture example](https://flostyle.github.io/TurboMCP/#examples)

Request template for `LookTurboMCPCapture`. Replace the asset, graph, and node ID with values from your project.

```json
{
  "Asset": "/Game/Examples/BP_Request.BP_Request",
  "GraphName": "EventGraph",
  "Mode": "neighbours",
  "Target": "<exact-node-id>",
  "Size": "1"
}
```

In `neighbours` mode, `Size` is a hop count. In `node` mode, it is an image size such as `1200x800`, so the capture can clip downstream nodes. Captures require a rendered editor. The reads and images describe the authored graph. Use Play In Editor (PIE) to observe which branch actually runs and what the player sees. [Capture modes](https://flostyle.github.io/TurboMCP/guide.html#vision)
