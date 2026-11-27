# Getting Started with Dart and Flutter

## Environment Setup (Dart & Flutter Web Only)

The commands below set up a lightweight development environment for **Dart** and **Flutter Web**, no Android Studio, SDKs, or emulators required yet. Because the Flutter SDK bundles the Dart SDK inside it, installing basic Flutter gives you everything needed for this Dart series. When we move into mobile app development later, we will add the mobile device and emulator setup guide.

---

### 1. Install Git, VS Code, Dart & Flutter

#### Windows (PowerShell)

Open **PowerShell** (Run as Administrator recommended) and execute:

```powershell
# 1. Install Git and VS Code via built-in winget
winget install --id Git.Git -e --source winget
winget install --id Microsoft.VisualStudioCode -e --source winget

# 2. Fetch the latest stable Windows Flutter zip URL
$releases = Invoke-RestMethod -Uri "[https://storage.googleapis.com/flutter_infra_release/releases/releases_windows.json](https://storage.googleapis.com/flutter_infra_release/releases/releases_windows.json)"
$stableHash =$releases.current_release.stable
$latest = $releases.releases \vert{} Where-Object {$_.hash -eq $stableHash } \vert{} Select-Object -First 1$downloadUrl = "$($releases.base_url)/$($latest.archive)"

# 3. Download and extract to C:\src\flutter
New-Item -ItemType Directory -Path "C:\src" -Force | Out-Null
$zipPath = "$env:TEMP\flutter.zip"
Invoke-WebRequest -Uri $downloadUrl -OutFile$zipPath
Expand-Archive -Path $zipPath -DestinationPath "C:\src" -Force
Remove-Item $zipPath

# 4. Permanently add Flutter & Dart to your User PATH
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
if ($userPath -notlike "*C:\src\flutter\bin*") {
    [Environment]::SetEnvironmentVariable("Path", "$userPath;C:\src\flutter\bin", "User")
}
$env:Path += ";C:\src\flutter\bin"
```

#### Linux (Ubuntu / Debian Bash)

Open your **Terminal** and execute:

```bash
# 1. Install required CLI tools and dependencies
sudo apt update && sudo apt install -y curl git unzip xz-utils zip libglu1-mesa

# 2. Fetch the latest stable Linux Flutter archive URL
DOWNLOAD_URL=$(curl -sL [https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json](https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json) | python3 -c "
import sys, json
data = json.load(sys.stdin)
stable_hash = data['current_release']['stable']
archive = next(r['archive'] for r in data['releases'] if r['hash'] == stable_hash)
print(f\"{data['base_url']}/{archive}\")
")

# 3. Download and extract to ~/src/flutter
mkdir -p "$HOME/src"
curl -fSL "$DOWNLOAD_URL" -o /tmp/flutter.tar.xz
tar -xf /tmp/flutter.tar.xz -C "$HOME/src"
rm /tmp/flutter.tar.xz

# 4. Permanently add Flutter & Dart to your PATH
if ! grep -q 'src/flutter/bin' "$HOME/.bashrc"; then
    echo 'export PATH="$PATH:$HOME/src/flutter/bin"' >> "$HOME/.bashrc"
fi
export PATH="$PATH:$HOME/src/flutter/bin"
```

*(Optional for Linux)* Install VS Code via Snap if you do not have it installed yet:

```bash
sudo snap install --classic code
```

---

### 2. Verify Installation

Close and reopen your terminal (or VS Code), then run:

```bash
dart --version
flutter --version
flutter doctor
```

* **Expected result:** Both `dart --version` and `flutter --version` print version numbers without "command not found" errors. In `flutter doctor`, **Flutter** and **Chrome** (for web) should show checkmarks—you can ignore warnings about **Android toolchain** or **Android Studio** for now.

---

### 3. Install VS Code Extensions (Debugging & Hot Reload)

Open VS Code, press `Ctrl + Shift + X` to open **Extensions**, and install:

* **Dart** (`Dart-Code.dart-code`)
* **Flutter** (`Dart-Code.flutter`)

Alternatively, install both from your terminal in one step:

```bash
code --install-extension Dart-Code.dart-code --install-extension Dart-Code.flutter
```