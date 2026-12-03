# Antigravity CLI

Run `agy` from the target workspace. Keep the brief, output, and any per-run
settings in the run directory outside that workspace.
Documentation: [headless mode](https://antigravity.google/docs/cli/headless/),
[permissions](https://antigravity.google/docs/permissions?tab=cli),
[terminal sandbox](https://antigravity.google/docs/sandbox?tab=cli).

## Preflight

- Resolve `agy` with `Get-Command agy` in PowerShell or `command -v agy` in a
  POSIX shell. Check `agy --help` and record the installed version with
  `agy --version` if supported, or from `agy changelog`.
- Confirm the CLI supports `--input-format stream-json`. If it does not, use a
  version that does. Keep the brief off the command line.
- Check the model list with `agy models`. Headless runs require cached
  authentication. If sign-in is required, complete it interactively with the
  intended account before dispatch. Confirm any pinned model is available.
- Pass `--model <slug>` and `--effort <level>` where the project specifies them.
  Otherwise use the configured model when its provider and cost are settled.
  Check named agents with `agy agents` and pass `--agent <name>`. If the role
  file is not discoverable as an `agy` agent, tell the delegate to read it first.

## Instructions and configuration

`agy` discovers `AGENTS.md`, `GEMINI.md`, and `.agents/` in its workspace and
parent directories up to the repository root. Refer to deeper instructions in
the brief when they apply. Global rules, skills, hooks, plugins, and MCP
servers can also load. Check the effective configuration when those can affect
the task or its permission boundary.
[Customization discovery](https://antigravity.google/docs/customization-discovery/)

## Read-only run

For a local review using built-in file inspection, use the following deny
rules. Put them into an effective per-run settings file where the installed
CLI supports `--settings <path>`. Preserve existing restrictions when layering
settings. Use existing verified rules or an isolated environment if a per-run
override is unavailable.

In headless mode, an action that requires interactive approval is denied.
Inspect stderr and tool events because a denial can leave the exit status at 0.

```json
{
  "agentMode": "",
  "toolPermission": "request-review",
  "permissions": {
    "deny": ["write_file(*)", "command(*)", "unsandboxed(*)", "mcp(*)", "read_url(*)", "execute_url(*)"]
  }
}
```

Check that the delegate can read a file and that an attempted edit is denied
in a disposable workspace before relying on these rules with the installed
version. If the review needs Git history or other shell evidence, either
collect it yourself and include it in the brief, or use a verified configuration
that permits only the required inspection commands. An allow rule cannot
override `command(*)` in the deny list. Keep write-capable integrations and
hooks out of a run that requires enforced read-only access. Use an isolated
environment if the configured tools cannot enforce the required boundary.

`--mode=plan` changes the agent's planning behavior. The terminal sandbox
controls shell commands and can allow writes to workspace files. On unsupported
hosts `--sandbox` may have no effect. Use tool rules for file edits and check
the workspace after the run. `--dangerously-skip-permissions` is a blanket
approval option and must never be used to achieve read-only access.

## Write run

Use an authorized permission configuration that covers the intended edits and
the exact project checks. `accept-edits` approves edits inside the workspace.
Use the brief to limit the delegate to the requested files. Grant each check
command separately. For example, when the authorized scope is editing a fixture
and checking its diff, use this per-run `permissions.json` with the launch
example below. This allowed the edit and exact command in a disposable Git
workspace on Windows with `agy` 1.5.23.

```json
{
  "agentMode": "accept-edits",
  "toolPermission": "request-review",
  "permissions": {
    "allow": ["command(git diff --check -- check.txt)"],
    "deny": ["mcp(*)", "read_url(*)", "execute_url(*)"]
  }
}
```

Substitute the approved command and preserve existing restrictions. A matching
deny or ask rule takes precedence over an allow rule. Verify how the installed
CLI combines per-run settings with existing rules. On Windows, check matching
against the actual command line, especially for executables in paths with spaces.

For shell confinement, verify that the terminal sandbox is active on the installed
CLI and host. Use a separate isolation boundary when the task requires enforced
confinement and the available sandbox or loaded hooks and integrations make it
uncertain. Auto mode depends on the installed version, account, and terminal
sandbox. Use it only when its effective scope fits the authorization.
[Execution modes](https://antigravity.google/docs/cli/modes) ·
[Windows permission report](https://github.com/google-antigravity/antigravity-cli/issues/614)

## Launch

Start a fresh local project for the workspace with `--new-project --add-dir`
and the absolute workspace path. Check that the `init` event reports the
intended working directory. Send one `user` message with the brief on stdin,
then close the input stream. Use both `stream-json` flags and omit `-p`.
Apply the timeout and process monitoring described in the main skill.

PowerShell 7 example, from the workspace. Set `$RunDir` to the prepared run
directory. Save the settings for the intended permission level as
`permissions.json`. Include any model, effort, and agent options in
`$AgyOptions`.

```powershell
$BriefFile = Join-Path $RunDir 'brief.md'
$RunSuffix = ''
$AgyTarget = @('--new-project', '--add-dir', (Get-Location).ProviderPath)
$AgyOptions = @('--settings', (Join-Path $RunDir 'permissions.json'))

& {
    $Utf8 = [System.Text.UTF8Encoding]::new($false)
    $PreviousConsoleEncoding = [Console]::OutputEncoding
    $PSNativeCommandUseErrorActionPreference = $false
    $Brief = Get-Content -LiteralPath $BriefFile -Raw -Encoding utf8 -ErrorAction Stop
    $Message = @{ event = 'user'; message = @{ content = $Brief } } |
        ConvertTo-Json -Compress -Depth 4
    try {
        [Console]::OutputEncoding = $Utf8
        $OutputEncoding = $Utf8
        $Message | agy @AgyTarget @AgyOptions --input-format stream-json --output-format stream-json `
            > (Join-Path $RunDir "events$RunSuffix.jsonl") 2> (Join-Path $RunDir "stderr$RunSuffix.txt")
        $LASTEXITCODE | Set-Content -LiteralPath (Join-Path $RunDir "exit$RunSuffix.txt")
    } finally {
        [Console]::OutputEncoding = $PreviousConsoleEncoding
    }
}
```

In a POSIX shell, serialize the brief as one JSON line, for example with
`jq -cn --rawfile content "$RUN/brief.md" '{event:"user",message:{content:$content}}'`.
Save it under `$RUN`, redirect it to `agy` on stdin with the same CLI flags,
and save stdout, stderr, and the native exit status separately.

## Output and resume

- Each JSON line has a top-level `event` field. For `event: init`, record
  `conversation_id` and check `init.cwd`, `init.tools`, and `init.permission_mode`
  against the intended run. Tool availability by itself does not establish permission.
- For `event: step_update`, inspect `step_update.tool_info.error` and stderr
  for failures, including denials of required checks.
- Check stderr before accepting a result. In `agy` 1.5.23, a print timeout
  reported `AGY_ERROR` with reason `print_timeout` and returned a partial report
  even though the process exited 0 and `result.status` was `SUCCESS`. Treat a
  timeout diagnostic as incomplete and preserve the partial response and
  interruption record.
- Otherwise require exit 0 and a terminal `event: result` with the recorded ID
  in `result.conversation_id`, `result.status` equal to `SUCCESS`, a report in
  `result.response`, and no unresolved error that prevented the work. Check the
  report against the workspace and brief.
- For a follow-up, replace `$AgyTarget` with
  `@('--conversation', $ConversationId)` using the recorded ID, point
  `$BriefFile` to the follow-up brief, and set `$RunSuffix` to `'-2'` or another
  unused suffix. Repeat the authorized options and launch from the same
  workspace. Use `--continue` only under the main skill's most-recent rule.
- If timed out or canceled, keep the interruption record even if the run
  produced a result. Stop and verify the process tree using the main skill's
  procedure and inspect partial edits before retrying.
