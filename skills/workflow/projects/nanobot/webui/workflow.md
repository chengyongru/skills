# Nanobot WebUI Verify

Verify the built WebUI through the real gateway and a headless browser.

1. Inspect the diff and select the changed user flow plus its highest-risk edge.
2. Run focused WebUI tests and `bun run build` from `webui`.
3. Start an isolated gateway from the repository root:

```powershell
$root = (Get-Location).Path
$helper = "<skill>\scripts\webui_runtime.py"
$runId = "{0}-{1}" -f $PID, ([guid]::NewGuid().ToString('N').Substring(0, 8))
$evidenceDir = Join-Path $root "webui\.verify-evidence-$runId"
$started = python $helper start --repo $root --evidence-dir $evidenceDir --run-id $runId | ConvertFrom-Json
```

4. Use `$started.url` and `$started.session_name` with `playwright-cli`. Set both `NO_PROXY` and `no_proxy` to include `localhost,127.0.0.1`. Check visible state, interaction, console errors and persistence after refresh where relevant.
   - On WSL, bare `bunx` can select Windows Bun. From `webui`, use a verified Linux executable, e.g. `~/.local/bin/bun x --no-install playwright test <spec> --workers=1`.
   - To isolate a spec, choose a free port and keep the same proxy exclusions. For example, if 41837 is free, run `NANOBOT_BROWSER_TEST_PORT=41837 ~/.local/bin/bun run test:browser browser/archive-rows.spec.ts --workers=1`.
5. For persisted chat replay, use a deterministic built-in command such as `/model` and prove replay through `GET /api/sessions/<encoded-key>/webui-thread`. Seed isolated JSONL as UTF-8 with no BOM when legacy backfill is the target.
6. Always finish with:

```powershell
python $helper cleanup --manifest $started.manifest
```

Cleanup passes when `runtime_removed` and `ports_released` are true. Close only the run's `$started.session_name` browser session, not all browser sessions or unrelated gateways. Use `status` for ownership conflicts. Preserve evidence, report its path, and run `purge-evidence` after the user approves deletion.

## Linux and WSL cleanup after a process title change

If `cleanup` refuses a command-line mismatch, `setproctitle` may have replaced the gateway arguments with `nanobot-gateway`. Never kill by title or PID alone.

1. Run `status --manifest <this-run-manifest>`. For its `gateway_pid`, match `/proc/<pid>/cwd` to the manifest's `repo` and file descriptors `/proc/<pid>/fd/1` and `/proc/<pid>/fd/2` to `gateway.stdout.log` and `gateway.stderr.log` in this exact `runtime_dir`.
2. Leave any ambiguous process alone. Otherwise recheck ownership immediately before sending SIGTERM to this PID only.
3. Wait for exit and both ports to be reusable (`TIME_WAIT` may outlast the process). Rerun `cleanup` with the same manifest and verify both flags.
