# Open Tournament Project Wiki
Welcome to the Open Tournament Project Wiki! (Under construction)

----

## Table of Contents
[[_TOC_]]

----

## What is Open Tournament?
The Open Tournament project is an attempt to create a spiritual successor to the Unreal Tournament series of games. The core objective of this project is to create an action-oriented First Person Shooter that appeals to existing fans while also drawing in new players.

### Frequently Asked Questions
* [[Frequently Asked Questions]]

## Documentation Overview

### Game Pillars
* [[Open Tournament Game Pillars]]

### Game Story & Lore
* [[Open Tournament Setting]]

### Game Systems
* [[Open Tournament Game Systems]]

### Application Systems
* Miscellaneous Systems

## Technical Overview

### Developer Quickstart
* [[Developer Quickstart Guide]]

### Unreal Engine

#### Version
* Current Unreal Engine Project Version: 4.24
* We intend to maintain parity with the most recent major Unreal Engine version releases
* Sub-version releases (4.24._X_) should be compatible, but it's nevertheless recommended to be up-to-date in your local working repository

#### Required UE4 Content Packs
* First Person CPP (FPS Shooter Template)
  * [Download FP Content](https://www.opentournamentgame.com/assets/ContentFirstPerson.zip)
* Starter Content
  * [Download Starter Content](https://www.opentournamentgame.com/assets/StarterContent.zip)

#### Optional UE4 Content Packs
* PrototypeWeaps
* SciFiWeaponLight

#### Policy Concerning UE4 Content Packs
Please do not upload content from UE4 content packs directly to the repository in the content pack path. If you are utilizing this content in Open Tournament, move the assets from the Content/AssetPack/* path to the appropriate path within Content/OpenTournament. The appropriate path may not exist, and there is not a good formal process for content organization yet. Use your best judgement.

### Code and Asset Style Guide
* [Code Style Guide](https://docs.unrealengine.com/en-US/Programming/Development/CodingStandard/index.html) - Please follow the Epic style guidelines for most code submissions, except where otherwise specified.
* [Asset Style & Naming Guide](https://github.com/Allar/ue4-style-guide/blob/master/README.md) - Please follow these guidelines for Blueprints and other asset types
* Code and Asset style & formatting is an important task and is the responsibility of everyone on the team. Please refer to the above style guides. If you intend to begin moving assets please let other contributors know, to try and avoid conflicts.

### GitLab
GitLab is our primary version control system. Our self-hosted instance on [gl.unrealprime.com](https://gl.unrealprime.com) is also the main hub for issue-tracking and our project wiki.

### Discord
Discord is one of our primary communication tools. Team members should be on our Discord. [Join Discord Here](https://discord.gg/jxRrDbu).

### Trello
We have a publicly-available Trello visible [here](https://trello.com/b/RviM3J39/open-tournament-public-taskboard). In order to gain access to the Trello to assign tasks to yourself, or update the status of tasks, please request access via Discord.

### Media

* [Official Website](https://www.opentournamentgame.com/)
* [Reddit](https://www.reddit.com/r/opentournament/)
* [Saidit](https://www.saidit.com/s/opentournament/)

### Game Builds
Currently our development process creates builds on a weekly basis. We have two scheduled weekly builds:
* Master Branch
* Development Branch
Builds are uploaded by the builder bot to: http://getme.unrealprime.com:8799/blds/* and labeled by date/commit.
