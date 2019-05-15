# Repository
The `secure-c` branch is the main branch for our work. `master` is in sync with upstream. All development should be done on a new branch and then submitted with a pull request to merge to `secure-c`.

# Issues
This project will utilize the [issues system](../../issues) to design and implement all features. Please keep all discussions documented in the appropriate issue to maximize discussion and retain all information.

* **Labels:** An issue should be tagged with one or more labels to clarify the type of issue
  * [bug](http://rnd-github-us.huawei.com/se-tools/secure-c/issues?q=is%3Aopen+is%3Aissue+label%3Abug)
  * [enhancement](http://rnd-github-us.huawei.com/se-tools/secure-c/issues?q=is%3Aopen+is%3Aissue+label%3Aenhancement)
  * [design](http://rnd-github-us.huawei.com/se-tools/secure-c/issues?q=is%3Aopen+is%3Aissue+label%3Adesign)
  * [question](http://rnd-github-us.huawei.com/se-tools/secure-c/issues?q=is%3Aopen+is%3Aissue+label%3Aquestion)
  * [proposal](http://rnd-github-us.huawei.com/se-tools/secure-c/issues?q=is%3Aopen+is%3Aissue+label%3Aproposal)
* **Projects:** An issue should be assigned to a project to help organize the individual components
  * [Secure-C Design](http://rnd-github-us.huawei.com/se-tools/secure-c/projects/5) - Related to the design of Secure-C itself (not implementation)
  * [secure-c](http://rnd-github-us.huawei.com/se-tools/secure-c/projects/2) - Related to the design and development of the secure-c tool
  * [securify](http://rnd-github-us.huawei.com/se-tools/secure-c/projects/3) - Related to the design and development of the securify tool
  * [Evaluation](http://rnd-github-us.huawei.com/se-tools/secure-c/projects/4) - Related to the evaluation of the Secure-C design and implementation

## Opening an issue

When opening a new issue, ensure that you:
* Provide a meaningful, yet short title
* Provide enough detail in the body for the assignee to fully understand
  * For bugs, a process for replicating the bug should be included
* Utilize markdown effectively to link, include code snippets, etc.
* Add at least one appropriate label
* Associate the issue with the correct project
* Assign the issue to someone

## Working on an issue
* When an issue is assigned to you, perform a quick triage
  * Request any obvious missing information from the submitter
  * Reassign to another developer if appropriate
* After triage, move the issue to the "To Do" column in the project
* Once you start working on the issue, move it to the "In Progress" column

## Closing an issue
* If the issue is invalid, duplicate, or will not be fixed, add the appropriate label, a comment, and close it
* Else, the issue should (usually) be closed with a Pull Request
* Write [good commit messages](https://chris.beams.io/posts/git-commit/)
  1. Separate subject from body with a blank line
  2. Limit the subject line to 50 characters
  3. Capitalize the subject line
  4. Do not end the subject line with a period
  5. Use the imperative mood in the subject line
  6. Wrap the body at 72 characters
  7. Use the body to explain what and why vs. how
  8. Include, e.g. "Resolves: #2", at the bottom of the body to automatically close an issue
     or "See: #3" to make sure this commit shows up in an issue
* Open a Pull Request to merge your branch to the main branch, `secure-c`

# Merge Requests
To maintain a high level of quality, and to improve our own software engineering practices:
* All merge requests must have at least one code review before being merged
* Eventually, we will have CI jobs that run and must pass before anything can be merged
* Always use the "Rebase and Merge" option to ensure a clean history

## Squashing Commits
While the code is being reviewed and changes are being made, we will often end up with many commits in the branch, which are actually all related to the same change in the code. To keep the repository clean, once all issues on the pull request have been resolved, the developer should squash related commits into one, and ensure that the commit message [follows our policies](#closing-an-issue). To do this, we can make use of git's interactive rebasing. For example, my branch has the following commits:

```
$ git log
commit 1b2dc7dd54031d3c5ee8ed2a3615d9404c5efd05 (HEAD -> vr-checker)
...
commit 64556bfac1956cf4c1f42f69a2c70596f65ff9dc
...
commit 29e4e82e4197703562eb8c110acd185efee8c11d
...
commit 403c0b5cd02cb949dd72942106c1602d048f3a84
...
commit ed31b2393db810275fb60257df969affb28bcc50
...
commit 4dca8781e73e38c625517d1f94d0b0404430c3a4
...
commit e60445c55044dcf6c61edd5d9fb3d629c94d0dac
```

The last commit shown (e60445c55044dcf6c61edd5d9fb3d629c94d0dac) is unrelated and already in the main branch. The others are all incremental changes to the same feature that I have been working on, and I need to merge them into one. To do that, I will rebase to the commit just before the set of commits I want to squash:

```
$ git rebase -i e60445c55044dcf6c61edd5d9fb3d629c94d0dac
 pick 4dca8781e73 Add checker for value_range constraints
 pick ed31b2393db Attempt using ASTMatchers
 pick 403c0b5cd02 Get svals for complex expressions
 pick 29e4e82e419 Fix test
 pick 64556bfac19 Start creating range conditions
 pick 1b2dc7dd540 Add static analyzer checker for value-range
```

In this case, I want to squash all of these into one, so I will change the word 'pick' on each line, except for the first, to 'squash' (or just 's'):

```
 pick 4dca8781e73 Add checker for value_range constraints
 squash ed31b2393db Attempt using ASTMatchers
 squash 403c0b5cd02 Get svals for complex expressions
 squash 29e4e82e419 Fix test
 squash 64556bfac19 Start creating range conditions
 squash 1b2dc7dd540 Add static analyzer checker for value-range
```

When I save this file, I am presented with the commit message for my new commit, which is a compilation of all of the commit messages that I squashed. I can clean this up to write my final commit message, then save. If I run `git log` again now, I can see that I only have one commit in place of the six originals.

Finally, I need to push this change to the server. Since the server already has all of my old commits, I will need to use a force push:

```
$ git push -f
```

Now I can verify in the pull request that there is a single commit and if all is well for the reviewer, the branch can be merged.

## Rebasing a Branch
If there were changes to the main branch (`secure-c`) after you split off your branch, you may need to rebase your branch on top of those changes before it can be merged. To do this:

```
$ git rebase secure-c
```

In most cases, git can safely replay your commits on top of the main branch, resulting in output like this:

```
$ git rebase secure-c
First, rewinding head to replay your work on top of it...
Applying: Add static analyzer checker for value-range
```

If git was unable to perform the rebase automatically, this likely means that there were changes to the same place or near to where your changes need to be applied. In that case, you will need to go into the code and manually resolve any conflicts. I recommend creating another branch as a backup of your changes before attempting to rebase with conflicts, just in case.

Finally, you can push the rebased branch back to the server, using a force push, since you will have changed it:

```
$ git push -f
```

# Coding Requirements
We should try to follow the [LLVM Coding Standards](https://llvm.org/docs/CodingStandards.html)

Code committed to the secure-c branch must be:
* Free from errors and warnings during the build process
* Formatted with `clang-format` to avoid any style issues

# Git Hooks
To help us comply with the coding requirements and commit message guidelines, I created these two hooks:
* [commit-msg](http://rnd-github-us.huawei.com/gist/b00901652/97b11dc5a26d5887ef2b258ad9e88e31)
  Check your commit message for the above rules
* [pre-commit](http://rnd-github-us.huawei.com/gist/b00901652/e30db55182ce85278e28105dabacae5c)
  Ensure `clang-format` has been run on your code before commiting

To install these, copy to .git/hooks at the base of your repository, then make them executable (`chmod +x commit-msg pre-commit`). Edits are welcome.

# Tasks/Assignments
The current task assignments are also tracked [here](assignments), as well as in the issues.