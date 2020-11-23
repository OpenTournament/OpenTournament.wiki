# Overview

One of the most common challenges Developers face is interacting with Git (or GitHub) in order to participate in Open Tournament. This page is not meant to exhaustively teach Developers how to utilize Git, but provide some basics & reference materials for Git.

## Getting Started

### Create a GitHub Account

Text

### Create a GitHub Fork

#### What is a GitHub Fork?

Text



### Create a Git Branch

Text

### Create a GitHub Pull Request

Text

## Common Actions

### How do I update my Fork of Open Tournament?

## Uncommon Actions

### How do I fetch a PR Branch into a Local Branch?

When merging binary assets (.uassets) it may be necessary to do this. Here's how:

`git fetch <Repository e.g. origin or upstream> pull/<Pull Request #>/head:<NewLocalBranchName>`

ex.

`git fetch upstream pull/999/head:SomePRBranch`

### How do I merge LFS-managed LFS Files (e.g. .uassets)?

Resolving merge conflicts between LFS-managed files only resolves the conflicts in the pointers to those files. In order to successfully merge the LFS-managed files, it is required to check out the file from the desired branch (involved in the merge conflict). This can be done using the command:

`git checkout <branch>-- Path/To/UAsset.uasset`

Once this is completed the file may need to be staged.
For complex merges that don't involve simply taking one branch wholesale, further changes may need to be made, staged, and committed.

