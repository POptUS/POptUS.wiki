__TODO__: This is very much a work in progress.

### Plan Release
* Determine who will lead release effort
* Determine state of actions
  * What test setups are presently excluded and can/should we address those?
* Review current code coverage by line and by requirements
* Review current set of Issues
  * Close issues that are finished or no longer valid
  * Add comments needed to bring Issues up-to-date
* All gatekeepers should converge on set of high-level tasks/goals for release
* One mandatory task is always to review and update compatible/supported Python and external dependencies
  * [Python version support](https://devguide.python.org/versions)
  * [Numpy version support](https://numpy.org/neps/nep-0029-deprecation_policy.html#support-table)
  * Check support/compatability in [Scipy release notes](https://docs.scipy.org/doc/scipy/release.html)
  * Check `pyproject.toml` including Python version classifiers
  * `tox.ini`
* An associated mandatory task is to modernize all repository actions in accord with changes to supported versions and updated GH action infrastructure
  * [Supported action runner images](https://github.com/actions/runner-images)
* Where necessary, create an issue for each tasks that will need to be done to support release
* Classify all current issues as release, post-release cleanup, or long term.
* Create and populate a new release Issue and document release
  * Seed format and some content from previous release's Issue
  * For each pending release task add link to this Issue in the release's issue
* Create a post-release Issue that will be used to store a list of Issues of work that should not be included in the release but that should be done shortly thereafter to pay off technical debt
  * For each pending post-release task add link to this Issue in the release's issue

### Task Execution
As work proceeds,
* Update issues with discussions and decisions made to address its contents/tasks
* Document verification and verification discussions in PRs
* Add a link to each PR next to its associated subissue's link
* If it is determined that a task should no longer be part of the release, remove it from the release Issue and
  * transfer it to the post-release issue or
  * update it's documentation if necessary to note that it is now a long term task
* If new tasks arise, create an issue.
  * If the task should be done as part of the release or post release, add it to the appropriate issue.
  * Otherwise, include in the documentation that it is a long term task

### Pre-release Procedure
* Determine new version based on changes made since last release (semantic versioning)
* Confirm that changes made in release do not break an xSDK requirements
* Review README including badges for necessary cleaning/updates
  * New references?
  * Assess authorship and update citation?
* Confirm that all actions passing on last commit in `main`
* Confirm that all `tox` tasks function correctly
* Review content of post-release Issue to ensure that it has captured all changes/additions
* Review content of release Issue and all subissues/PRs to assess state of release
  * All tasks that needed to be done for release have been performed with acceptable verification
  * All tasks were carried out in mutually consistent way
  * All changes to documentation and examples required by the tasks were made
* Perform any review of the action logs deemed necessary based on the changes included in the release
* Perform any review of the artifacts created by the actions deemed necessary based on the changes included in the release
* Review contents of Sphinx docs
  * From RTD rendering of last PR into `main`
  * Generated locally with `tox`
* Review contents of Jupyter book including interactivity
  * Generated locally with `tox`
* Create a draft release
* Tag latest commit on `main` with the release's version `vX.Y.Z`
* Confirm that all actions have passed
* Review logs of release candidate action
* Download release candidate artifact created by that action
  * These are the files that will be uploaded to PyPI
* Manually check contents of source distribution and universal wheel
  * Confirm inclusion of LICENSE file
  * Confirm correct, minimal contents
  * Confirm correct metadata
  * Confirm correct version in names and throughout contents
* Gatekeepers and others to beta test by manually installing, testing, and using the package using official procedures.
  * This should include installing/testing each of the release candidate distributions in clean venvs
  * This should include installing/testing from local clone
  * Confirm correct version throughout testing
  * Check metadata

### Release Procedure
* Convert draft release to publish and review its contents
* Since the release candidates were studied pre-release, confirm that the build/publish release action did not run
* Confirm that the Sphinx action ran and that the official User and Developer Guide were published to RTD
  * Confirm published with the release's version
  * Review the content
* Confirm that the publish Jupyter book action ran and that the book was published to the GH page.
  * Confirm published with the release's version
  * Review the content
  * Check that all possible notebook interactions function
* Upload release distributions to TestPyPI and confirm readiness.
* Upload release distributions to PyPI and confirm correct content on package's PyPI page.
* Gatekeepers and others to repeat beta testing by using installations from PyPI
  * This should include installing/testing each of the release candidate distributions in clean venvs

### Post-release Procedure
* Announce release if necessary
* Review current set of Issues
  * Close issues that are finished or no longer valid
  * Add comments needed to bring Issues up-to-date
* Execute all post-release tasks as dictated in the post-release
* If not already done as post-release task, update documentation to capture lessons learned and incorporate these