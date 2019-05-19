# polyPodia `git` workflow

- branches:

  - `master` - working, public-facing version of the app. `dev` is merged into `master` when the codebase in `dev` represents a functional application that is ready to publish.
  - `dev` - stable development branch. feature branches are merged into here.
  - `dev/<feature>` - your feature branch. Make Pull Requests from `dev/<feature> --> dev` once you are 

- **never commit directly to main repo**. 

- Make an issue before making any PRs

- Make a fork and submit Pull Requests

- make feature branches of the format: `dev/<descriptive-feature-name>`

- use imperative tense in commit messages
  - From [Documentation/SubmittingPatches](https://git.kernel.org/pub/scm/git/git.git/tree/Documentation/SubmittingPatches?id=HEAD#n133) in the Git repo:

  	 > Describe your changes in imperative mood, e.g. "make xyzzy do frotz" instead of "[This patch] makes xyzzy do frotz" or "[I] changed xyzzy to do frotz", as if you are giving orders to the codebase to change its behavior.	

- make meaningful commit message with title and details

- use smart syntax for git references

  - @<username>
  - #<Issue Number>
  - #<Pull request number>
  - #<other-repo>/<Issue Number>

- format should be:

  ```git
  <Title>
  
  - <detail 1>
  - <detail 2>
  ```

  for example:

  ```git
  Fix race condtions with loader
  
  - switched to using Promise callbacks
  - removed broken Generator code
  - fixed code style
  - Close #24
  ```



labels

- bug
- duplicate
- enhancement
- help wanted
- invalid
- question
- Wont fix



