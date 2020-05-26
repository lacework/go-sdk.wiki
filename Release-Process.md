Follow these instructions to create a new release of this repository! 💯

## Prepare Release
Releases must be generated from the `master` branch, make sure that your local master  
branch is up-to-date, then run the command:

```
$ make release-prepare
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

The `release-prepare` make command generates the release notes at `RELEASE_NOTES.md`,  
updates the `CHANGELOG.md` and removes the `-dev` tag from the `VERSION` file.

This step requires human intervention to update and/or add relevant documentation to  
the release notes, look at previous releases for guidance:  
- https://github.com/lacework/go-sdk/releases 💯 ⭐ 📝 

Once finished updating, open a Pull Request by following the URL:
* https://github.com/lacework/go-sdk/pull/new/release

This will allow team members to do any final review, once having a +1 you can merge it! 🙌🏽

## Publish Release
```
make release-publish
```
## Build and Publish Docker Images
```
make release-containers
```
## Update Version: Add `-dev` Tag 
```
make release-patch-version
```