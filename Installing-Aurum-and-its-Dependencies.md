This is an overview on how to install an instance of Aurum and its dependancies.

## System Requirements

Aurum's core package uses few resources in it of itself. A Raspberry Pi can run a couple instances for small to medium servers assuming the plugins aren't too demanding. To run, Aurum needs:

- Architecture:
  - A *nix system
    - If you're wanting to run this on a Windows machine, an x86 Windows 10 machine.
- Dependencies
  - **bash** (this one will **not** be fetched by the installer)
  - go
  - git
  - curl or wget
  - tmux
  - Note: The installer will try to get these for you automatically if you have a popular package manager.
- A consistent internet connection.
  
## Setting Up

Aurum comes with an installer written in bash. Simply download it and do what it says. While it will try to download all system-level dependencies, if it cannot please make sure you have the Dependencies listed in the system requirements.

### Running on Windows

Due to the fact that windows is ~~stupid~~ "unique" in the way it does... everything, you will have to install a virtual machine running a *nix OS either through the Microsoft store  (recommended) or use a 3rd party system like VirtualBox or VMWare. To do this:
1. Open PowerShell as an Administrator and run `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`
2. Go to the Microsoft Store and install "Ubuntu" from Canonical Group Limited.
3. Open ubuntu, allow it to install, and create a system account. This does not need to be the same as your Windows 10 credentials.
4. Follow the steps in the next header.

### Running on a *nix System

1. download the latest release `goaurum` from the [releases page](https://github.com/aurumbot/core/releases). 
2. Run `goaurum init` to install dependancies. You only have to do this once.
3. To setup a new Aurum instance, run `goaurum install` and follow the prompts. This should create a new file system called $BOTNAME seen below:

```
$BOTNAME
├── LICENSE
├── README.md
├── $BOTNAME
├── dat
│   ├── cfg
│   │   └── aurum
│   │       └── preferences.json
│   └── logs
└── plugins

```

4. Congrats! You've done it! Now simply start the bot via `goaurum start`