# XML Log Validator Tool (C# CLI)

## Overview

This tool validates Siemens-generated XML logs by checking whether specific compile messages exist.
It is designed to run in automation (Siemens TA) and return deterministic exit codes.

---

## What it does

* Finds the **latest XML log file** (based on timestamp in filename)
* Extracts log entries from XML (`//Entry/@Text`)
* Checks for required compile success messages
* Outputs:

  * `PASS` → all messages found
  * `FAIL` → missing messages
  * `ERROR` → unexpected issue (XML, IO, etc.)

---

## Exit Codes

| Code | Meaning                               |
| ---- | ------------------------------------- |
| 0    | PASS                                  |
| 2    | FAIL (missing expected strings)       |
| 1    | ERROR (exception, invalid file, etc.) |

---

## How it works (high-level)

1. Locate logs folder:

   ```
   C:\Testautomation\workdir\TA-S7Plus\logs
   ```
2. Select latest XML file using timestamp in filename
3. Parse XML and extract all `Text` attributes
4. Check required strings using substring match
5. Return result via exit code

---

## Required Strings

Hardcoded in the program (example):

```
TD7onCPU\Diagnostics (FC125) - Description: Block was successfully compiled.
TD7onCPU\Distribute (FC124) - Description: Block was successfully compiled.
...
```

---

## Output Files

* `issue.txt` → created on FAIL
* `error.txt` → created on ERROR

Location:

* Same folder as log file OR configured path

---

## Running Locally

```powershell
& "C:\path\to\inspect.exe"
echo $LASTEXITCODE
```

---

## Siemens Integration

### Recommended: RunPowerShellInline

```powershell
$ErrorActionPreference = "Stop"

& "C:\Users\Administrator\Desktop\inspect.exe"

$code = $LASTEXITCODE

[Environment]::Exit($code)
```

---

### Siemens Configuration

Expected exit codes:

```
0, 2, 1
```

---

## Important Notes

* Do NOT use relative paths (`..\`) → unreliable in automation
* Do NOT suppress exceptions → leads to false PASS
* Always propagate exit codes correctly
* Ensure logs folder exists before execution

---

## Troubleshooting

### Tool always passes

* Check if exceptions are being swallowed
* Ensure FAIL path calls `Environment.Exit(2)`

### Exit code issues (e.g. -196608)

* Use `[Environment]::Exit($code)` in PowerShell
* Avoid `StartPowershellScript` wrapper

### File not found

* Verify logs path exists
* Ensure correct execution context

---

## Tech Stack

* C#
* .NET CLI
* XML parsing (XPath)
* PowerShell (automation integration)

---

## Future Improvements

* Config-driven required strings
* JSON output for richer reporting
* Structured logging
* Multi-file validation

---

## Author Notes

Built for Siemens automation validation.
Focus is reliability, deterministic behavior, and integration safety.
