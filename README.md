# opencode-plugin-anti-loop

Detects when opencode issues the **exact same tool call twice in a row** (same tool name + same arguments) and aborts the second call with an explicit instruction to change strategy.

Cheap: one md5 per tool call.

## Install

In your project's `opencode.json` / `opencode.jsonc`:

```json
{
  "plugin": ["github:Eri9523/opencode-plugin-anti-loop"]
}
```

Or locally during development, drop the file into your project's `plugin/` directory.

## How it works

A hash of `tool name + normalized args` is computed before each tool execution. If it matches the previous call's hash, the call is aborted with a clear error so the model is forced to change approach.

Normalization:
- `description` is excluded (it is a UX hint that the model can vary freely without changing behavior).
- Object keys are sorted so `{a:1,b:2}` and `{b:2,a:1}` hash equal.

## License

MIT
