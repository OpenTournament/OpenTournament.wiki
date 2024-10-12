A quick guide to help new contributors get started as developers for **Open Tournament**. See any subpages for This page assumes a developer working within Unreal Engine directly, but many roles may not need to interface directly with Unreal Engine.

----

## What You Need to Get Started
* Unreal Engine
* GitHub Account
* Git Client - [GitHub Desktop](https://desktop.github.com/download/) is recommended


## Unreal Engine
The Open Tournament project is built using Unreal Engine. It is recommended that you install Unreal Engine via the [Epic Games Launcher](https://store.epicgames.com/en-US/download).

### Installing Unreal Engine

Before you can run Open Tournament you will need to install the correct version of Unreal Engine.

#### Verify Open Tournament's Engine Version
* Open the OpenTournament.uproject file in a text editor (e.g., Notepad or Notepad++).
  * Find the line which says "EngineAssociation" and note the numerical value associated with it.
  * *Info Note*: At some points in development, the engine version may vary between different Git branches. Most developers should not need to worry about this, but it is possible you may want to have more than one Engine version installed if it occurs.

#### Install Unreal Engine Version
Once you know which version of Unreal to install, you will want to open the Epic Games Launcher.

* Select **Unreal Engine** tab on the Left sidebar
* Select the **Library** tab at the top bar.
* Select the **"+"** button next to Engine Versions and set it to the appropriate Engine version.
* **Install** Unreal Engine
   * Additional Installation Options
   * *Optional* Started Content
   * *Optional* Templates & Feature Packs

### GitHub Account

If you're reading this there's a good chance you already have a GitHub account, but if you don't then create an account on GitHub! 

## Git Client
* Git is a version control system utilized by the Open Tournament project. The Git tool can be interfaced through using the command line, or using graphical frontends such as GitKraken or Sourcetree
* [GitKraken](https://support.gitkraken.com/start-here/guide/) is Recommended for this Quickstart guide. Install GitKraken.
* Within GitKraken select from the menubar "File" -> "Clone Repo"
* The next section will walk you through obtaining the URL necessary to clone the Repository.

### Source Control
* Our primary source control method is a self-hosted GitLab server.
* Because we are utilizing GitLab, it's recommended that you first create an account with [GitLab](https://www.gitlab.com).
* The Open Tournament project's GitLab server can be reached at [gl.unrealprime.com](https://gl.unrealprime.com).
* Use your GitLab account to request access to the Open Tournament GitLab server. **Note**: By default, all requests to access will be blocked until manually enabled. Please message one of the maintainers on the Open Tournament Discord in order to request that your account is enabled.
* Once approved, you will have access to the Open Tournament project.
* Navigate from the GitLab site sidebar from "Project" -> "Open Tournament" -> "Details"
* While viewing the Open Tournament project front page, the clone URL can be found by clicking on the blue "Clone" button in the upper-right region of the page.
* Select the appropriate clone URL and paste it into the requested URL from GitKraken.

## Git Client
* Once you have correctly created your repo, you should ensure the remote repository is fully downloaded and set up to your machine.

## Visual Studio
* [Unreal Engine 4 Documentation](https://docs.unrealengine.com/en-US/Programming/Development/VisualStudioSetup/index.html)
* Download and Install Visual Studio 2017 or 2019
* Right click on the OpenTournament.uproject
  * Select "Generate Visual Studio project Files"
* Open the OpenTournament.sln file in Visual Studio
* Build the solution by opening the "Build" menu dropdown and selecting Build
* Once your initial project build is complete you should be able to double click on OpenTournament.uproject to open the project

----

## Development Processes

### Tasking
There are several ways to obtain tasking. Because Open Tournament is driven largely by volunteer efforts, developers are largely expected to work independently. The most recommended method of obtaining tasking is to participate in the Open Tournament Discord. Developers may also peruse the [Open Tournament Trello](https://trello.com/b/RviM3J39/open-tournament-public-taskboard) and select a task on the board to begin developing. A Developer might also begin simply by declaring (preferably on the Open Tournament Discord) that they'd like to develop a certain feature and begin working.

* Direct Communication (Discord, et al.)
* Trello & GitLab Issues Boards
* Self-Directed Tasking

### Source Control
Developers should utilize the [Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) workflow. The TL;DR on GitFlow is that all development work should begin by creating a branch off of the "development" branch. The branch should be named <Feature Name>-dev. Commit to source control as you develop the feature. Each commit will trigger a build in order to ensure commits do not break the build. If you would like to avoid the automated build, include the tag [ci-skip] in your commit message.

Once the feature is complete, or in an acceptable "milestone" state, it's recommended that you open a Merge Request.

### Feature Reviews
When you initiate a Merge Request, your feature will now be considered for review by team members. It's the responsibility of team developers & maintainers to pull your feature, review it, and provide feedback. Please notify others that you have an outstanding Merge Request / Feature Review. As comments are provided on your work, please address the issues by making requested changes or explaining your decisions.

We currently have no formal threshold for determining when to merge in features. Ultimately this is the decision of project maintainers.

## Continuous Integration
Currently our development process has continuous integration set up to test every commit pushed to the GitLab repository.

* To avoid CI on a given commit, tag your commit with [ci skip]

## Builds
We have two scheduled weekly builds:

* Master Branch
* Development Branch 

Builds are uploaded by the builder bot to: http://getme.unrealprime.com:8799/blds/\* and labeled by date/commit.

## Discord
Our Discord server can be found utilizing the following invite: https://discord.gg/p2GkV7a

### Discord Developer Roles:
We currently have several roles exclusive to Open Tournament Developers. Please notify administrators what role is appropriate given your skillset. This list is subject to change.

* Engineering 
* Art
* Design
* Everything else

### Development Channels
Developers have access to a number of private channels that are not visible to the public. Work-in-progress material should always be posted to private channels. Please do not distribute work-in-progress builds, screenshots, or other glimpses into development outside of these channels without discussing the matter with project administrators.
