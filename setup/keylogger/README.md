# Windows Keylogger

The keylogger is source-only. No compiled binary is stored in this template.

## Build and run

```powershell
cd setup\keylogger\Windows
.\build.ps1
.\run.ps1
.\check.ps1
```

`build.ps1` requires Visual Studio Build Tools with the C++ workload. `run.ps1` starts the
keylogger in the background. `check.ps1` reports BUILT / RUNNING / LOGGING.

Logs are written to `setup/keylogger/Windows/logs/YYYY-MM-DD__HH-MM-SS.log`. `*.log` is
ignored by the root `.gitignore`.

The commit workflow reports only whether a log exists and never reads or displays log
contents. It must not expose credentials, secrets, or keylogger log contents.
