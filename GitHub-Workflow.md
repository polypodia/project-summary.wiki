# GitHub Workflow

## Branches

### `master` 

Working, public-facing version of the app. `dev` is merged into `master` when the codebase in `dev` represents a functional application that is ready to publish.

### `dev`

Stable development branch. Feature branches are merged into here.

### `dev-<feature>` 

Your feature branch. Make Pull Requests from `dev-<feature> --> dev` once you are 

## Feature Development and Merge Strategy

> **never make any commits directly to `dev` or `master`!**

Merging will be handed by [@deconstructionalism](https://github.com/deconstructionalism/)

### Workflow

1. Clone the repo locally
2. Checkout to `dev`
3. To make any changes to code or content, first make an [issue with the appropriate labels](#issues) if it does not already exist
4. Make local feature branches of the format: `dev-<descriptive-feature-name>` or work on an existing feature branch. If you plan to work on an existing feature branch,  be sure to communicate with maintainer of that branch before you start
5. Make regular and [descriptive commit messages](#commit-messages) 
6. Push your feature branch regularly to avoid losing your work in case of hardware failure
7. Once your feature branch is ready to be merged, submit a Pull Request from feature branch to `dev`
8. Your commits will undergo a code review. You may be asked for revisions before your commits are merged
9. If your feature is merged, everyone on the team should rebase the feature branches they are working on with `origin dev`


## Commit Messages

- use imperative tense in commit messages
  - From [Documentation/SubmittingPatches](https://git.kernel.org/pub/scm/git/git.git/tree/Documentation/SubmittingPatches?id=HEAD#n133) in the Git repo:

  	 > Describe your changes in imperative mood, e.g. "make xyzzy do frotz" instead of "[This patch] makes xyzzy do frotz" or "[I] changed xyzzy to do frotz", as if you are giving orders to the codebase to change its behavior.	

- make meaningful commit message with title and details

  ```git
  <Title>
  
  - <detail 1>
  - <detail 2>
  ```

  for example:

  ```git
  Fix race conditions with loader
  
  - switched to using Promise callbacks
  - remove broken Generator code
  - fix code style
  - Close #24
  ```

- use smart syntax for git references

  - `@<username>` to reference a user
  - `\cc @<username>` to cc one or more users
  - `#<Issue/PR Number>` to reference an existing issue or existing pull request
  - `#<organization/username>/#<Issue/PR Number>` to reference an existing issue or existing pull request in another repo
  - `Close #<issue number>` to automatically close and issue on merge`

## Issues

### Labels	

These are the labels we will use for our issues. The best way to understand these labels are to read their descriptions starting with _"This is a ..."_

![](https://user-images.githubusercontent.com/25888097/57987621-12090a00-7a52-11e9-831a-fed1e54cbc08.png)

## _TO DO_

- issue templates?
- project board usage
- code review process