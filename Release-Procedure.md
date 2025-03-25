
* Push a commit to main (or via a PR) updating the [CHANGES.rst](https://github.com/spacetelescope/lcviz/blob/main/CHANGES.rst).
  * If there are commits milestoned to a bugfix release that is being skipped in favor of a minor release, move those changelog entries to the minor release.
  * Replace "unreleased" to the current date for the about-to-be-released section.
  * Commit message: "prep changelog for X.Y.Z release".
* [Create a new release](https://github.com/spacetelescope/lcviz/releases/new) and tag and name as `vX.Y.Z`, pasting release notes from the [changelog entry](https://raw.githubusercontent.com/spacetelescope/lcviz/refs/heads/main/CHANGES.rst), and clicking "Publish Release"
* Check [GitHub Release Actions](https://github.com/spacetelescope/lcviz/actions/workflows/publish.yml) to make sure that the new release triggered PyPI upload successfully. Also check that [files on PyPI](https://pypi.org/project/lcviz/#files) contain both the source tarball and the wheel for that release.
* Push a commit to main (or via a PR) to allow for development of the next releases
  * Add a new changelog section for the next minor and bugfix releases, as applicable, listed as "unreleased".
  * Commit message: "prep changelog for X.Y.Z.dev".
* If the new release was a major/minor release, create a new bugfix branch
  * Create a `v1.0.x` (replace with appropriate major/minor version) branch off of main
  * Remove the minor release section in the changelog
  * Commit message: "prep changelog for X.Y.x"
  * Push to the main repo (note: not a personal fork).
* Create new milestones for the next bugfix and minor release, as necessary.  Bugfix milestones should contain the following in their description: ``on-merge: backport to v1.0.x`` (replace with appropriate major/minor version targeting the branch created above).
* Go to [open pull requests](https://github.com/spacetelescope/lcviz/pulls) and filter any milestones that are no longer applicable, select all, and move to the new matching milestone.
* Go to [milestones](https://github.com/spacetelescope/lcviz/milestones) and _close_ any that are no longer applicable.