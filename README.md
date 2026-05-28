# opencode-plugin-anti-loop

![Anti-loop plugin demo](image.png)

Detects when opencode issues the **exact same tool call twice in a row** (same tool name + same arguments) and aborts the second call with an explicit instruction to change strategy.

Cheap: one md5 per tool call.

## Install

### Quick install (global, copy-paste)

Adds the plugin to `~/.config/opencode/opencode.json` idempotently. Requires `jq`.

```bash
mkdir -p ~/.config/opencode && \
F=~/.config/opencode/opencode.json && \
[ -f "$F" ] || echo '{"$schema":"https://opencode.ai/config.json"}' > "$F" && \
tmp=$(mktemp) && jq '.plugin = ((.plugin // []) + ["github:Eri9523/opencode-plugin-anti-loop"] | unique)' "$F" > "$tmp" && mv "$tmp" "$F" && \
echo "Installed. Restart opencode."
```

### Manual (global)

Edit `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": ["github:Eri9523/opencode-plugin-anti-loop"]
}
```

Restart opencode after editing.

### Per-project

Same key in the project's `opencode.json` / `opencode.jsonc`. Project config merges with global.

### Pin to a version

```json
{ "plugin": ["github:Eri9523/opencode-plugin-anti-loop#v0.1.0"] }
```

### Local development

Drop `src/index.ts` (or a symlink) into the project's `plugin/` directory and opencode will load it directly.

## How it works

A hash of `tool name + normalized args` is computed before each tool execution. If it matches the previous call's hash, the call is aborted with a clear error so the model is forced to change approach.

Normalization:
- `description` is excluded (it is a UX hint that the model can vary freely without changing behavior).
- Object keys are sorted so `{a:1,b:2}` and `{b:2,a:1}` hash equal.

## License

MIT
