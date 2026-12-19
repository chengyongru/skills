# Process probes

For subprocess timeout, cancellation or stream collection, exercise the actual CLI or execution tool with an unbuffered child (`python -u`). Synchronize on stdin or a task-owned file. Capture stdout and stderr, including partial bytes where relevant, the finish reason, timing and owned PIDs.

For inherited pipes, let a parent exit after spawning a child that holds both streams open. Observe the tool before and after releasing the child. In another run trigger the configured stop while the child is blocked. Check the descendant actually exits, not just the root return code. Reap owned processes even if the probe fails.

Optional PowerShell helpers, run from the target checkout with outputs outside the plugin:

```powershell
& '<skill>/scripts/collect-context.ps1' -Root $repo -OutDir $evidence
& '<skill>/scripts/find-free-port.ps1' -Count 2
& '<skill>/scripts/run-with-log.ps1' -OutDir $evidence -Name 'probe' -CommandLine $trustedCommand
```
