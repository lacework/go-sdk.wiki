The release process of this repository is straightforward 🙌🏽 . Almost every step has been
automated 💯, releases must be triggered from the `main` branch, make sure
that you are located in this branch and that the branch is up-to-date.

# Release it!
To trigger a new release, run the command:
```
$ make release

...

remote: Resolving deltas: 100% (3/3), completed with 3 local objects.
remote:
remote: Create a pull request for 'release' on GitHub by visiting:
remote:      https://github.com/lacework/go-sdk/pull/new/release
remote:
To github.com:lacework/go-sdk.git
 * [new branch]      release -> release
--> go-sdk:
--> go-sdk: Follow the above url and open a pull request
```

This `make` command automatically generates the release notes at `RELEASE_NOTES.md`,  
it updates the `CHANGELOG.md`, updates the `VERSION` file to clear the `-dev`
tag and opens a pull request to review.

This will allow team members to do any final review, wait for at least one approval,  
then proceed to merge your PR! 🙌🏽 :shipit: ✨

## Success!
After merging your Pull Request, you are pretty much done! 🌟

📈 The pipeline will automatically handle the release.