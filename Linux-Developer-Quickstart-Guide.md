# Linux Developer Quickstart Guide

> **⚠️ Important Notice:**
> **Windows is the primary development environment and platform** for Open Tournament.
> While Open Tournament attempts to support Linux Game/Server executables, the Linux Editor/Development environment is considered **experimental**. You may encounter platform-specific issues that do not exist on Windows.

Welcome to the **Open Tournament** Linux Developer Guide! This guide is intended for C++ engineers who wish to develop new features or write code for Open Tournament using the Linux OS.

---

Since the Epic Games Launcher is not natively available on Linux, you will likely need to build the engine from source or download the Linux binaries from the Unreal Engine website if available.

1. Link your GitHub account to your Epic Games account to access the UnrealEngine repository.
2. Clone the 5.x release branch
3. Run the setup scripts:
```bash
./Setup.sh
./GenerateProjectFiles.sh
make

```


*This process may take significant time (1-4 hours) depending on your hardware.*

---

## 2. Get the Open Tournament Code

1. **Fork the Repository**
2. **Clone Your Fork**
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

## 4. Running the Editor

Once the build finishes successfully, you can launch the Open Tournament Editor:

```bash
# Launch from the Engine binaries folder, pointing to your project
/path/to/UnrealEngine/Engine/Binaries/Linux/UnrealEditor "/path/to/OpenTournament/OpenTournament.uproject"

```

If successful, the Unreal Editor should open, and you will see the Open Tournament project loaded.

### Getting Help

If you get stuck, please join our [[Discord Server](https://discord.gg/Rw8evNT)](https://discord.gg/Rw8evNT) and ask in the **#development** channels. Be sure to mention you are attempting to build on **Linux**.

---

**[[Return to Developer Quickstart Guide](https://www.google.com/search?q=/OpenTournament/OpenTournament/wiki/Developer-Quickstart-Guide)](https://www.google.com/search?q=/OpenTournament/OpenTournament/wiki/Developer-Quickstart-Guide)**