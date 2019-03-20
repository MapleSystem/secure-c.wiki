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
* Write [good commit messages](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53)
  * Separate subject from body with a blank line
  * Do not end the subject line with a period
  * Capitalize the subject line and each paragraph
  * Use the imperative mood in the subject line
  * Wrap lines at 72 characters
  * Use the body to explain what and why you have done something. In most cases, you can leave out details about how a change has been made.
  * Include, e.g. "Fixes #2", at the bottom of the body to automatically close an issue or "See #3" to make sure this commit shows up in an issue.
* Open a Pull Request to merge your branch to the main branch, `secure-c`

# Merge Requests
To maintain a high level of quality, and to improve our own software engineering practices:
* All merge requests must have at least one code review before being merged
* Eventually, we will have CI jobs that run and must pass before anything can be merged
* Always use the "Rebase and Merge" option to ensure a clean history

# Coding Requirements
We should try to follow the [LLVM Coding Standards](https://llvm.org/docs/CodingStandards.html)

Code committed to the secure-c branch must be:
* Free from errors and warnings during the build process
* Formatted with `clang-format` to avoid any style issues

# Tasks/Assignments
The current task assignments are also tracked [here](assignments), as well as in the issues.