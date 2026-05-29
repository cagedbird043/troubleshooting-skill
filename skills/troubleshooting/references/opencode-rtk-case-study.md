# OpenCode Desktop + RTK Case Study

This is a compact worked example for the layer convergence framework.

## Symptom

OpenCode Desktop loaded a shell tool plugin, but command rewriting did not
work. The same `rtk` command worked in an interactive terminal.

## Initial signals

Server logs showed three categories of messages:

- Runtime noise: SQLite experimental warning.
- Module loading noise: typeless package JSON warning for a TypeScript plugin.
- Active failure: plugin logged that the `rtk` binary was not found and disabled
  itself.

The active failure was highest priority because it directly explained why the
plugin could not work.

## Layer 1: external tool

The external CLI was verified in an interactive shell:

```bash
command -v rtk
rtk --version
rtk rewrite ls
rtk rewrite 'cat path/to/plugin.ts'
```

This proved the CLI existed and simple rewrite rules worked outside OpenCode.

## Layer 2: host process visibility

The desktop server did not inherit the same PATH as the interactive shell.
That explained why `rtk` worked in terminal but not inside OpenCode Desktop.

The plugin was changed to resolve the binary at startup:

- Scan `process.env.PATH`.
- Add platform-appropriate fallback binary directories.
- Check executability before using a candidate.
- Store the resolved path and reuse it.

This fixed plugin startup, but did not yet prove runtime rewriting.

## Layer 3-5: plugin, hook, and data shape

Temporary probes showed:

```text
plugin active
tool.execute.before triggered
tool=bash
argKeys=command,description
commandPreview=...
rewrite threw; command passed through unchanged
```

These probes eliminated several hypotheses:

- The plugin was loaded.
- The hook name was correct.
- The shell tool was seen as `bash`.
- The command lived at `args.command`.
- The failure happened after the hook received valid command data.

The remaining suspicious boundary was the call from the plugin to `rtk rewrite`.

## Layer 6: integration call

The old implementation effectively did this:

```typescript
await $`rtk rewrite ${command}`.quiet().nothrow()
```

That passed a full shell command through another shell template. If the original
command contained spaces, pipes, quotes, redirection, globbing, variables, or
subcommands, the plugin-side shell could reinterpret it before `rtk` received
the input.

The correct contract was:

```text
argv[0] = resolved rtk binary
argv[1] = rewrite
argv[2] = original command string
```

The stable implementation used argv boundaries:

```typescript
const result = spawnSync(rtkBinary, ["rewrite", command], {
  encoding: "utf8",
})
```

This preserved the original command as a single argument and avoided shell
double parsing.

## Layer 7: writeback

The plugin only wrote back when rewrite returned a non-empty changed command.
If rewrite failed or returned no useful output, the original command stayed
unchanged.

Representative verification:

```text
ls -> rtk ls
cat path/to/plugin.ts -> rtk read path/to/plugin.ts
true -> no rewrite
```

## Lessons

- Terminal PATH and desktop/service PATH are different truths.
- Clean initialization logs do not prove runtime behavior.
- Hook instrumentation should answer one question per line.
- A bridge should call the external tool with argv, not shell string
  interpolation.
- Temporary probes must be removed before declaring the fix complete.
- Do not blame the upstream tool until it has been tested outside the
  integration boundary.
