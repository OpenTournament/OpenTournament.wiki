

# Linux Developer Quickstart Guide

> **⚠️ Important Notice:**
> **Windows is the primary development environment and platform** for Open Tournament.
> While Open Tournament attempts to support Linux Game/Server executables, the Linux Editor/Development environment is considered **experimental**. You may encounter platform-specific issues that do not exist on Windows.

Welcome to the **Open Tournament** Linux Developer Guide! This guide is intended for C++ engineers who wish to develop new features or write code for Open Tournament using the Linux OS.

---

## Prerequisites

Before you begin, ensure you have the following:

* **GitHub Account**: [[Sign up here](https://github.com/)](https://github.com/).
* **Git Client**: CLI or a GUI like GitKraken/SmartGit.
* **Unreal Engine 5.5** (Source Build recommended).
* **IDE**: [[JetBrains Rider](https://www.jetbrains.com/rider/)](https://www.jetbrains.com/rider/) (Highly Recommended) or [[Visual Studio Code](https://code.visualstudio.com/)](https://code.visualstudio.com/).
* **Compiler/Toolchain**: Clang and standard Linux build tools (Make, CMake, etc.).

### System Requirements

Ensure your Linux distribution (Ubuntu 22.04 LTS or newer recommended) has the necessary dependencies for building Unreal Engine. You can generally install them via terminal:

```bash
sudo apt-get install build-essential clang-16 lld-16 g++-multilib cmake

```

*(Note: Refer to the [[Unreal Engine Linux Quick Start](https://www.google.com/search?q=https://dev.epicgames.com/documentation/en-us/unreal-engine/linux-development-quick-start-for-unreal-engine)](https://www.google.com/search?q=https://dev.epicgames.com/documentation/en-us/unreal-engine/linux-development-quick-start-for-unreal-engine) for the most up-to-date dependency list).*

---

## 1. Unreal Engine Setup

Since the Epic Games Launcher is not natively available on Linux, you will likely need to build the engine from source or download the Linux binaries from the Unreal Engine website if available.

**We currently target Unreal Engine 5.5.**

### Option A: Build from Source (Recommended)

1. Link your GitHub account to your Epic Games account to access the [[UnrealEngine repository](https://www.google.com/search?q=https://github.com/EpicGames/UnrealEngine)](https://www.google.com/search?q=https://github.com/EpicGames/UnrealEngine).
2. Clone the 5.5 release branch:
```bash
git clone --depth 1 -b 5.5 https://github.com/EpicGames/UnrealEngine.git
cd UnrealEngine

```


3. Run the setup scripts:
```bash
./Setup.sh
./GenerateProjectFiles.sh
make

```


*This process may take significant time (1-4 hours) depending on your hardware.*

---

## 2. Get the Open Tournament Code

1. **Fork the Repository**:
* Go to [[OpenTournament/OpenTournament](https://github.com/OpenTournament/OpenTournament)](https://github.com/OpenTournament/OpenTournament).
* Click the **Fork** button in the top right.


2. **Clone Your Fork**:
Open your terminal and clone your forked repository.
```bash
git clone https://github.com/<YourUsername>/OpenTournament.git
cd OpenTournament

```


3. **Initialize Git LFS**:
Open Tournament uses Git LFS for assets. Ensure it is pulled correctly:
```bash
git lfs install
git lfs pull

```



---

## 3. Building Open Tournament on Linux

Unlike Windows, we do not ship pre-compiled Linux binaries in the repository. You must compile the project yourself.

1. **Generate Project Files**:
Navigate to your Unreal Engine directory and run the `GenerateProjectFiles.sh` script, pointing it to the Open Tournament `.uproject` file.
```bash
# Example path - adjust to where you installed UE and OT
/path/to/UnrealEngine/Engine/Build/BatchFiles/Linux/GenerateProjectFiles.sh -project="/path/to/OpenTournament/OpenTournament.uproject" -game -engine

```


2. **Compile the Editor**:
Navigate back to the **OpenTournament** root directory. You should now see a `Makefile` (or you can use the one in the Engine folder if using a monolithic workspace).
Run `make` specifying the Editor target:
```bash
make OpenTournamentEditor

```


*Alternatively, if you are using Rider, open the `OpenTournament.uproject` file and build the "OpenTournamentEditor" configuration.*

---

## 4. Running the Editor

Once the build finishes successfully, you can launch the Open Tournament Editor:

```bash
# Launch from the Engine binaries folder, pointing to your project
/path/to/UnrealEngine/Engine/Binaries/Linux/UnrealEditor "/path/to/OpenTournament/OpenTournament.uproject"

```

If successful, the Unreal Editor should open, and you will see the Open Tournament project loaded.

---

## Troubleshooting

### Common Issues

* **"Missing Modules"**: If prompted to build missing modules on launch, select **Yes**. If this fails, check your terminal output for compilation errors.
* **Asset Incompatibility**: Ensure you are on the correct Branch/Engine version. If the main branch is on 5.5, trying to load it with 5.4 will cause errors.
* **Graphical Glitches**: Linux GPU drivers (especially Nvidia) can sometimes be finicky with Vulkan. Ensure your drivers are up to date.

### Getting Help

If you get stuck, please join our [[Discord Server](https://discord.gg/Rw8evNT)](https://discord.gg/Rw8evNT) and ask in the **#development** channels. Be sure to mention you are attempting to build on **Linux**.

---

**[[Return to Developer Quickstart Guide](https://www.google.com/search?q=/OpenTournament/OpenTournament/wiki/Developer-Quickstart-Guide)](https://www.google.com/search?q=/OpenTournament/OpenTournament/wiki/Developer-Quickstart-Guide)**