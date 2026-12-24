# userplugins

Six custom plugins for [Equicord](https://equicord.org/). Source files only.

**[Plugins](#plugins) · [Windows](#windows) · [Linux](#linux) · [Existing installation](#existing-installation)**

---

## Plugins

| Plugin | Description |
| --- | --- |
| [AutoUnmute](autoUnmute/) | Voice mute-state utilities. |
| [FakeSwitcher](fakeAccount/) | Local account-switcher interface. |
| [FakeDM](fakeDM/) | Local mock conversations. No messages are sent to other users. |
| [FakeVoice](FakeVoice/) | Voice-state customization. |
| [MessageCleaner](messageCleaner/) | Manage and clean up your own messages. |
| [QuestMaster](questMaster/) | Quest dashboard and automation. |

## Installation

You need Discord Desktop, [Git](https://git-scm.com/downloads), [Node.js](https://nodejs.org/en/download) 22 or newer, and pnpm. These are source plugins, so Equicord must be built from source.

### Windows

Install the prerequisites from PowerShell:

```powershell
winget install --id Git.Git -e
winget install --id OpenJS.NodeJS.LTS -e
```

Close that terminal and open a new PowerShell window **without administrator rights**.

```powershell
$ErrorActionPreference = "Stop"
mkdir "$HOME\equicord-work" -Force
cd "$HOME\equicord-work"
git clone https://github.com/Equicord/Equicord.git
if ($LASTEXITCODE -ne 0) { throw "Equicord clone failed" }
git clone https://github.com/anarch10s/userplugins.git
if ($LASTEXITCODE -ne 0) { throw "Plugin clone failed" }
cd Equicord
npm.cmd install -g pnpm
pnpm.cmd install --frozen-lockfile
New-Item -ItemType Directory -Force src\userplugins
```

Your plugin sources are now in the sibling `userplugins` folder. To add a plugin that you have reviewed, copy its folder into `Equicord/src/userplugins/`, then rebuild. Do not overwrite an existing plugin without a backup.

```powershell
pnpm.cmd build
```

If the build succeeded, run `pnpm.cmd inject`, select your Discord installation, then fully restart Discord.

### Linux

Install Git and Node.js 22+ through your distribution or the official Node.js packages. Verify `git --version`, `node --version` and `npm --version` first.

```bash
set -e
mkdir -p ~/equicord-work
cd ~/equicord-work
git clone https://github.com/Equicord/Equicord.git
git clone https://github.com/anarch10s/userplugins.git
cd Equicord
npm install -g pnpm
pnpm install --frozen-lockfile
mkdir -p src/userplugins
```

Copy the reviewed plugin folders you want from `../userplugins/` into `src/userplugins/`. Build using your normal user account:

```bash
pnpm build
pnpm inject
```

Select the Discord Desktop installation. For Equibop, use its developer settings to select the newly built `dist` directory instead. See the [official installation guide](https://docs.equicord.org/installing/).

### Existing installation

Keep your current Equicord source checkout; there is no need to replace it. Place each selected plugin in its own folder under `src/userplugins/`. Run `pnpm build` (Windows: `pnpm.cmd build`) from the Equicord root and restart Discord.

Open **User Settings → Equicord → Plugins** to find the added plugins.

## Compatibility

Reference build: Equicord 1.15.23.0 (December 2026). Discord changes frequently; compatibility with newer versions or Linux has not been independently tested. Stop on the first build error. This repository is not affiliated with Discord or Equicord. Client modifications and quest automation may violate Discord rules; use responsibly. Existing copyright notices remain intact.
