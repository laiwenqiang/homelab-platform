# macOS GUI-Session Runner (`gui-run`) & iOS Auto Re-Sign

## Problem
Over headless SSH on `mac` (`192.168.5.11`, user `laiwenqiang`), macOS denies access to the unlocked GUI login keychain (`User interaction is not allowed`), causing `codesign` and `xcodebuild` to fail with `errSecInternalComponent`.

## Reusable Solution: `~/bin/gui-run`
A user-level `LaunchAgent` (`com.laiwenqiang.agent-gui-runner`, `LimitLoadToSessionType=Aqua`) watches `~/Library/Application Support/agent-gui-runner/queue/` and executes submitted scripts inside the logged-in macOS GUI session where the login keychain is already unlocked.

No passwords are stored on disk, no network ports are opened, and no MCP server is required.

### Usage (for any agent or script)
```bash
# Single command
ssh mac '~/bin/gui-run "security find-identity -v -p codesigning"'

# Script file on mac
ssh mac '~/bin/gui-run --timeout 300 -f /path/to/build.sh'

# Script over stdin
ssh mac '~/bin/gui-run -' <<'EOF'
xcodebuild -project ~/path/to/App.xcodeproj -scheme App -destination "id=<UDID>" -allowProvisioningUpdates build
EOF
```
- Returns the job's stdout/stderr log and **exact exit code**.
- Default timeout: `300s` (override with `--timeout SEC`).
- Paths on `mac`:
  - CLI wrapper: `~/bin/gui-run`
  - Worker script: `~/Library/Application Support/agent-gui-runner/runner.sh`
  - LaunchAgent plist: `~/Library/LaunchAgents/com.laiwenqiang.agent-gui-runner.plist`
  - Queue / results / done / state: `~/Library/Application Support/agent-gui-runner/{queue,results,done,state}/` (permissions `700`)

### Operational Notes
- Requires the MacBook Pro (`192.168.5.11`) to be logged in to its GUI session.
- If the LaunchAgent ever needs reloading:
  ```bash
  ssh mac 'launchctl bootout gui/$(id -u)/com.laiwenqiang.agent-gui-runner 2>/dev/null || true; launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.laiwenqiang.agent-gui-runner.plist'
  ```

## FluentRead iOS Auto-Update & 7-Day Auto Re-Sign
Personal Apple ID signing expires every **7 days**. A companion LaunchAgent (`com.laiwenqiang.fluentread-resign`) runs daily at **10:00 PM (22:00)** inside the Aqua session and handles **both** version updates and re-signing:

- Script: `~/bin/resign-fluentread.sh`
- Plist: `~/Library/LaunchAgents/com.laiwenqiang.fluentread-resign.plist`
- Project: `~/github_repos/FluentRead-iOS/project/FluentRead/FluentRead.xcodeproj`
- Target device: `Lion` (`iPhone 16 Pro`, UDID `00008140-00110C390A3B801C`)
- Behavior:
  - Checks GitHub `releases/latest` for a new stable `FluentRead` release (`-safari-webextension-unsigned.zip`).
  - If a newer version exists **or** it has been `>= 5 days` since last signing (2-day buffer before 7-day expiry):
    - Defers cleanly if `Lion` is not reachable (USB or Wi-Fi) and retries at the next `22:00` run.
    - For updates: downloads zip + `SHA256SUMS.txt`, verifies checksum, runs `~/bin/patch-fluentread-ios.py` (reapplies the 3 idempotent iOS Safari fixes using content/glob matching; logs `skipped` cleanly if upstream refactors or fixes them), regenerates the Xcode project (keeping `project.prev` backup), fixes bundle ID casing & sets `DEVELOPMENT_TEAM`, then builds & installs onto `Lion`.
    - Updates `state/fluentread-last-signed.epoch` and `state/fluentread-installed-version.txt` only after install succeeds.
  - Note on remote/Tailscale installs: Apple's `devicectl` wireless deployment relies on local LAN Bonjour (`_remotepairing._tcp`) and does **not** work over Tailscale VPN alone. Builds/updates defer cleanly until `Lion` is back on home LAN or USB.
  - If the GitHub API is unreachable, logs a warning and still performs the 5-day re-sign check.
- Useful manual commands:
  ```bash
  # Dry-run check for a new version
  ssh mac '~/bin/resign-fluentread.sh --check-update'

  # Force rebuild, re-sign, and reinstall now
  ssh mac '~/bin/gui-run "~/bin/resign-fluentread.sh --force"'
  ```
- Log: `~/Library/Application Support/agent-gui-runner/results/fluentread-resign.log`
