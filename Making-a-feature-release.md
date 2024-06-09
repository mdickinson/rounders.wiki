New feature releases are made directly from the main branch.

Prior to release: check that the changelog is up to date, and run `scriv collect` to collect news fragments if necessary.

To make a feature release:

- Check out the commit intended for release. Typically, this will be the latest commit on the `main` branch.
- Tag the release with an *annotated* tag: `git tag -a 1.2.3`. Note that tags do not have a `v` prefix. Add release notes to the commit message.
- Push the tag: `git push --tags`.
- Run `scriv github-release`.