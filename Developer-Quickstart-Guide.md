Welcome to the **Open Tournament** Developer Quickstart Guide! This guide is designed to help new contributors get started with developing for Open Tournament. Please refer to any subpages for more detailed instructions for particular roles.

* [[Engineering Developer Quickstart Guide]] - For C++ Engineers
* [[Linux Developer Quickstart Guide]] - For C++ Engineers Looking to Develop on Linux
* [[Level Designer Quickstart Guide]] - For Developers looking to create Levels/Maps

---

## What You Need to Get Started

To begin contributing to Open Tournament, ensure you have the following:

- **GitHub Account**
- **Git Client**: e.g., [GitHub Desktop](https://desktop.github.com/download/)
- **Open Tournament Repository**
- **Unreal Engine**

## GitHub Account

If you don’t already have a GitHub account, create one at [GitHub](https://github.com/).

## Git Client

Git is the version control system used by the Open Tournament project. We recommend using **GitHub Desktop** for ease-of-use.

- [Download GitHub Desktop](https://desktop.github.com/download/)
- [Installing GitHub Desktop](https://docs.github.com/en/desktop/installing-and-authenticating-to-github-desktop/setting-up-github-desktop)

## Open Tournament Repository

To work with Open Tournament, follow these steps:

1. **Fork the Repository**: 
   - Navigate to the [Open Tournament](https://github.com/OpenTournament/OpenTournament) repository on GitHub: https://github.com/OpenTournament/OpenTournament
   - Click the **Fork** button in the upper-right corner of the repository page to create your own copy.

https://github.com/user-attachments/assets/35e10561-4fca-4b4c-9650-15925c1739ba

2. **Clone the Repository**:
   - In your GitHub Desktop, select "File" -> "Clone Repository".
   - On the **GitHub.com** tab and find and **select** `<YourUsername>/OpenTournament`
   - Choose a local path for the repository to be saved and click **Clone**

https://github.com/user-attachments/assets/d7f48511-7455-4438-9b40-1cf255d5e0a9

3. **Download**:
   - Wait until the repository is fully downloaded to the specified path on your machine
   - Be sure to initialize with Git LFS
   - We will now move on to installing the Unreal Engine version needed to run Open Tournament

![image](https://github.com/user-attachments/assets/4c3b2aa1-8d13-4ba9-b2ca-9d47a3752610)


## Unreal Engine

The Open Tournament project is built using Unreal Engine. In order to run Open Tournament you must have a copy of Unreal Engine on your local computer.
It is recommended that you install Unreal Engine via the [Epic Games Launcher](https://store.epicgames.com/en-US/download).

### Installing Unreal Engine

Before you can run Open Tournament, you need to install the correct version of Unreal Engine. This step assumes you have already completed the previous steps and set up a local Open Tournament repository.

#### Verify Open Tournament's Engine Version

Within your Open Tournament repository, you will find a project called `OpenTournament.uproject`.

1. Open the `OpenTournament.uproject` file in a text editor (e.g., Notepad or Notepad++).
2. Find the line with `"EngineAssociation"` and note the numerical value associated with it (e.g., `5.4`).

*Info Note*: The engine version may vary between different Git branches. Most developers should not need to worry about this, but having multiple Engine versions installed might be necessary.

#### Install Unreal Engine Version

Once you know which version of Unreal Engine to install:

1. Open the Epic Games Launcher.
2. Select the **Unreal Engine** tab on the left sidebar.
3. Click the **Library** tab at the top.
4. Click the **"+"** button next to Engine Versions and set it to the correct version.
5. Click **Install** Unreal Engine.
   - Consider installing additional options like Starter Content, Templates, Plugins, and Feature Packs as needed.

https://github.com/user-attachments/assets/068b8ffd-af00-4071-9fbc-684365cbe58c

**Note**: The Unreal Engine versions depicted in this video are for illustration only, and might not represent the current required engine version

## Running Open Tournament

If everything has been set up correctly, you can now run Open Tournament by double-clicking on `OpenTournament.uproject` inside of the local Git repository you just created.

https://github.com/user-attachments/assets/22e015e3-8b59-4b1e-8a60-b88ec1a250c8


## Troubleshooting

If something went wrong at any stage of this process, it's recommended that you ask for help in our [Discord](https://discord.gg/Rw8evNT).

## Next Steps

Run the contributor setup script after cloning:
   - Windows: `.\SetupContributor.ps1`
   - Linux/macOS/Git Bash: `./SetupContributor.sh`

If everything went successfully, you are now set up to develop content for Open Tournament! Here are some suggestions for how to get started.

- [[Developer Quickstart - Finding Tasking]]
- [[Developer Quickstart - Starting a Task]]
- [[Developer Quickstart - Submitting Finished Work]]

----

### Additional Resources

- **GitHub Documentation**: [GitHub Help](https://docs.github.com/)
- **Unreal Engine Documentation**: [Unreal Engine Documentation](https://docs.unrealengine.com/)
- **GitHub Desktop Guide**: [Using GitHub Desktop](https://docs.github.com/en/desktop)

---

This guide should provide you with a solid foundation to start developing for Open Tournament. If you encounter any issues, don't hesitate to reach out to the community or project maintainers for assistance. Happy developing!