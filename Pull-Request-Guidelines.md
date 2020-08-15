# Overview

Open Tournament is a project that involves many disciplines and many different kinds of content. It's also a project in which we're hoping to involve many people from all over the world in a distributed team. However, to make this work, each team member needs to take special care to ensure that the work they're submitting to Open Tournament follows certain guidelines. This page aims to lay out recommendations for how GitHub **Pull Requests** should be structured, what information should be in them, and more.

---

# Pull Request Guidelines

## All Pull Requests

* Where possible, link your Pull Request to an Issue.
* Describe high-level intent of all changes
* Describe high-level all changes made

## Pull Requests with Text-Diffable Content

* Follow our Coding Standard, if applicable
* Ensure your work is commented to the best of your ability.
* Remove any temporary, work-in-progress, or graveyarded changes
* If the changes made are to a text-like format, or are simply value changes, then describe the change in the format, *SomeVariable* **PriorValue** -> **NewValue**

## Pull Requests with Non-Text-Diffable Content

The vast majority of Unreal Engine 4 content cannot be easily compared. This poses a problem for Pull Requests.  
Below is an attempt to elaborate types of non-text-diffable content. If you don't see the asset type in question here, please ask on Discord for guidance **and then** update this wiki page as needed.

#### 2D Artwork Source File (Bitmaps, JPG, PNG, PSD, and other)

* Include a **Before** and **After** screenshot in your Pull Request

#### 2D Artwork UAsset

* Include a **Before** and **After** screenshot
* **OR** Include a text list of changes, in the format PriorValue -> NewValue

#### Material or MaterialInstance UAsset

* Include a **Before** and **After** screenshot of your material
* **OR** Include a text list of changes, in the format PriorValue -> NewValue

#### 3D Artwork (FBX)

#### 3D Artwork UAsset

#### Animation Source File

#### Animation UAsset


#### Maps

* Include screenshots for changes to levels
* Include the *_BuiltData file associated with your .umap asset